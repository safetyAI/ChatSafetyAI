### USER VARIABLES
#### Edit these values for your environment    

```bash
# Azure Portal locations:
# - Subscription ID: Azure Portal -> Subscriptions -> <your subscription> -> Overview
# - Tenant ID: Azure Portal -> Microsoft Entra ID -> Overview -> Tenant ID
#   or: Subscriptions -> <your subscription> -> click Directory name -> copy Tenant ID

TENANT_ID=""                                     # Azure Tenant ID (Directory ID)
SUBSCRIPTION_ID=""                               # Azure Subscription ID
LOCATION="eastus"                                # Azure region
RESOURCE_GROUP="csai-mre"                        # Resource group name
ACR_NAME="chatsafetyaimreacr"                    # Container Registry (lowercase, no dashes)
STORAGE_ACCOUNT="chatsafetyaimrestorage"         # Storage Account (lowercase, no dashes)
CONTAINERAPPS_ENV="csai-acaenv-mre"              # Container Apps Environment
LOG_WORKSPACE="csai-mre-logs"                    # Log Analytics workspace name
AISERVICES_NAME="csai-aiservices-mre"            # Azure Cognitive Services resource
COMPANY_NAME="CompanyTest"                       # Company name for dashboard
APP_SERVICE_PLAN="csai-mre-plan"                 # For APIs
SEARCH_SERVICE_NAME="csai-search-mre"            # For Search Service
SEARCH_INDEX="rag-index"                         # ..
SEARCH_INDEXER="rag-indexer"                     # ..
SEARCH_DATASOURCE="blob-datasource"              # ..
SEARCH_SKILLSET="rag-skillset"                   # ..
CHATBOT_WORKLOAD_PROFILE="chatbot-d4-mre"
# Model endpoints. Set an override when the deployment is outside AISERVICES_NAME
# or uses a different path or API version. Step 9 supplies the main-resource defaults.
TEXT_RESPONSES_URL=""
AUDIO_TRANSCRIPTIONS_URL=""
# Optional image generation. Set both values from Foundry to enable it in Step 9.
# Leave both empty to skip image settings when creating or updating these apps.
IMAGE_DEPLOYMENT=""
IMAGE_GENERATIONS_URL=""
```

### Log into the Azure Command Line Interface (CLI)

#### Note: tenant ID is also known as directory ID
```bash
az login --tenant $TENANT_ID
```

#### Note: run "az account list --output table" to list accessible subscriptions
```bash
az account set --subscription $SUBSCRIPTION_ID
```

## Azure-Managed Services

#### 1) Create resource group
```
az group create --name $RESOURCE_GROUP --location $LOCATION
```

#### 2) Create Azure Container Registry. Note: name cannot contain dashes

##### Register the resource provider for Container Registry
```bash
az provider register --namespace Microsoft.ContainerRegistry --wait
az provider register --namespace Microsoft.CognitiveServices --wait
```
```bash
az acr create \
  --name $ACR_NAME \
  --resource-group $RESOURCE_GROUP \
  --sku Standard \
  --admin-enabled true \
  --location $LOCATION
```

#### 3) Create Storage Account.
```bash
az storage account create \
  --name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --sku Standard_ZRS \
  --location $LOCATION \
  --kind StorageV2 \
  --enable-hierarchical-namespace false
```

##### In Azure Portal:
In the "Properties" tab of the landing page of the service, leave everything default except:
- Blob soft delete (enable it with the duration of your choice everywhere, e.g. 30 days), and make sure versioning and point in time restore are disabled.
- Set minimum TLS version to 1.2
- In "Containers", add a container named "database"
- Create the blob `database/ChatSafetyAI_user_data/chatsafetyai_admin_users_list.txt` containing one email address per line (small group of admin users who will manage company-wide custom databases, typically those who will be given access to the dashboard). Note that 3 other directories will automatically be created by the chatbot: "custom_databases", "custom_db_extracted_imgs", and "session_logs".


#### 4) Create AI Foundry multi-service for OpenAI, Content Safety, Computer Vision, and Language
```bash
az cognitiveservices account create \
  --name $AISERVICES_NAME \
  --resource-group $RESOURCE_GROUP \
  --kind AIServices \
  --sku S0 \
  --location $LOCATION \
  --assign-identity \
  --yes
```

In Azure Portal:
- a) Click "Generate Custom Domain name" to be able to use managed identities. Use the resource name (here, `$AISERVICES_NAME`), as the custom domain name.

- b) Open the Azure AI Foundry portal and use **Models + endpoints** to check availability, quota and existing deployments for each role. The Step 9 examples use the text model names below as deployment names.
  - `gpt-6.2-sol` for chatbot main replies and Utilities per-conversation safety analytics
  - `gpt-6.2-astra` for the chatbot HECA and photo annotation specialist
  - `gpt-6-luna` for fast calls on both services and for Utilities dashboard insights
  - `gpt-4o-transcribe` for audio transcription and `text-embedding-3-large` for search embeddings
  - For optional image generation, use `gpt-image-2.6-sunburst` if available with the required Images API support, or a compatible GPT Image deployment such as `gpt-image-2.5-flare`. Verify that the deployment returns base64 PNG with automatic size, quality and moderation. Copy its actual deployment name into `IMAGE_DEPLOYMENT` and its full HTTPS Images API generation URL into `IMAGE_GENERATIONS_URL`. The URL path must end in `/images/generations`. Include the API version if the deployment URL requires one.
  - **NOTE**: if giving custom names to your deployments, abide by [these rules](https://github.com/safetyAI/ChatSafetyAI/blob/main/GPT6_migration_guide.md#2-azure-deployment-name-naming-convention)
  - NOTE: due to region availability, Azure may silently deploy one or more models in a different resource than `AISERVICES_NAME`. Save the names of the new resources created by Azure. At the beginning of Step 9, list each one in `OUTSIDE_RESOURCES` if the chatbot calls it and in `UTILITIES_OUTSIDE_RESOURCES` if Utilities calls it. If both services call it, include it in both lists. An external image-generation resource goes in the Utilities list.
  - NOTE: in "Customize", for all models:
    - Opt out of automatic model version upgrades !!!
    - Check quotas! If less than 1k requests per minute (RPM) and 1M tokens per minute (TPM), request increase here: https://aka.ms/oai/quotaincrease

- c) For each resource associated with model deployments: In "Guardrails + controls", create a new content filter with all thresholds set to minimum; jailbreak and indirect attacks set to "annotate only"; and "protected material for text" and "protected material for code" also set to "annotate only". Groundedness (Preview) should be left turned off (default). Do that for input and output, and apply filter to all deployments.

## SafetyAI-Managed Services

#### 5) Upload Docker images to container registry
```bash
# Automatically retrieve ACR credentials and log in
ACR_USERNAME=$(az acr credential show --name $ACR_NAME --query username --output tsv)
ACR_PASSWORD=$(az acr credential show --name $ACR_NAME --query passwords[0].value --output tsv)

# We use the retrieved credentials to log docker in with sudo permissions
sudo docker login $ACR_NAME.azurecr.io --username $ACR_USERNAME --password $ACR_PASSWORD
```
Enter credentials (found in the Azure Portal page of the container registry, under "Access keys").

```bash
for image in \
  chatsafetyai \
  dashboard \
  safetyai_attribute_detection \
  safetyai_prediction \
  chatsafetyai_utilities
do
  sudo docker tag $image $ACR_NAME.azurecr.io/$image:latest
  sudo docker push $ACR_NAME.azurecr.io/$image:latest
done
```

For reference: how to delete untagged manifests (old digests). 
```bash
echo "Cleaning up old manifests to prevent pipeline caching..."
az acr run --registry $ACR_NAME \
  --cmd "acr purge --filter '.*:.*' --ago 0d --keep 1 --untagged" /dev/null
```

#### 6) Create Azure Container Apps environment

```bash
az extension add --name containerapp
az provider register -n Microsoft.OperationalInsights --wait
```

##### a. Create Log Analytics workspace
```bash
az monitor log-analytics workspace create \
  --resource-group $RESOURCE_GROUP \
  --workspace-name $LOG_WORKSPACE \
  --location $LOCATION
```

##### b. Get workspace ID and key
```bash
WORKSPACE_ID=$(az monitor log-analytics workspace show \
  --resource-group $RESOURCE_GROUP \
  --workspace-name $LOG_WORKSPACE \
  --query customerId \
  --output tsv)

WORKSPACE_KEY=$(az monitor log-analytics workspace get-shared-keys \
  --resource-group $RESOURCE_GROUP \
  --workspace-name $LOG_WORKSPACE \
  --query primarySharedKey \
  --output tsv)

# VERIFY they are not empty
if [[ -z "$WORKSPACE_ID" || -z "$WORKSPACE_KEY" ]]; then
  echo "❌ ERROR: Failed to retrieve Workspace ID or Key."
  echo "Check if workspace '$LOG_WORKSPACE' exists in group '$RESOURCE_GROUP'."
else
  echo "✅ Success! ID: $WORKSPACE_ID"
  echo "✅ Key found (hidden)"
fi

```

##### c. Create Container Apps environment with system-assigned identity and logging
```bash
az containerapp env create \
  --name $CONTAINERAPPS_ENV \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --mi-system-assigned \
  --logs-workspace-id $WORKSPACE_ID \
  --logs-workspace-key $WORKSPACE_KEY \
  --enable-workload-profiles

# Verify D4 is available in the selected region
az containerapp env workload-profile list-supported \
  --location "$LOCATION" \
  --output table

# Add one fixed D4 instance to the ACA environment
az containerapp env workload-profile add \
  --resource-group "$RESOURCE_GROUP" \
  --name "$CONTAINERAPPS_ENV" \
  --workload-profile-name "$CHATBOT_WORKLOAD_PROFILE" \
  --workload-profile-type D4 \
  --min-nodes 1 \
  --max-nodes 1
```



##### d. Retrieve the new Environment Unique String
```bash
ACA_SUFFIX=$(az containerapp env show \
  --name $CONTAINERAPPS_ENV \
  --resource-group $RESOURCE_GROUP \
  --query properties.defaultDomain \
  --output tsv)

echo "✅ Environment Domain: $ACA_SUFFIX"
```

#### 7) Create services

##### Find a region that will allow an App Service Plan
```bash
# ==============================================================================
# SAFE REGION PROSPECTOR (Finds a region with B-series Quota)
# ==============================================================================
# Regions to test (prioritizing those close to East US)
REGIONS=("eastus2" "northcentralus" "canadacentral" "westus3" "westcentralus" "francecentral")

TEMP_RG="rg-quota-finder-temp"
TEST_PLAN="quota-test-plan"

echo "--- Starting Safe Region Prospector ---"

for REGION in "${REGIONS[@]}"; do
    echo ""
    echo "Testing Region: $REGION..."
    
    # 1. Create a temporary RG (Fast & Free)
    az group create --name "$TEMP_RG" --location "$REGION" --output none
    
    # 2. Try to create a B1 Plan (Cheapest valid tier)
    az appservice plan create \
        --name "$TEST_PLAN" \
        --resource-group "$TEMP_RG" \
        --location "$REGION" \
        --sku B1 \
        --is-linux > /dev/null 2>&1
    
    # 3. Check Result
    if [ $? -eq 0 ]; then
        echo "✅ SUCCESS! Region '$REGION' allowed creating a B1 plan."
        echo "-------------------------------------------------------"
        echo ">>> WINNING REGION: $REGION"
        echo "-------------------------------------------------------"
        
        # Cleanup
        az group delete --name "$TEMP_RG" --yes --no-wait
        
        # EXPORT THE VARIABLE SO WE CAN USE IT
        export APP_LOCATION=$REGION
        break
    else
        echo "❌ Failed in $REGION (Quota Blocked)."
        az group delete --name "$TEMP_RG" --yes --no-wait
    fi
done

if [ -z "$APP_LOCATION" ]; then
    echo "☹️ Bad news: All tested regions are blocked. You may need to file a support ticket."
else
    echo "🎉 Ready to proceed! APP_LOCATION is set to: $APP_LOCATION"
fi
```

##### a. Create App Service Plan for APIs
```bash
az appservice plan create \
  --name $APP_SERVICE_PLAN \
  --resource-group $RESOURCE_GROUP \
  --location $APP_LOCATION \
  --sku B3 \
  --is-linux
```

##### b. Create API Web Apps
```bash
# Format: "App-Name Image-Name Port"
api_configs=(
  "csai-mre-prediction safetyai_prediction 4387"
  "csai-mre-attribute-detection safetyai_attribute_detection 4388"
  "csai-mre-utilities chatsafetyai_utilities 4386"
)

for config in "${api_configs[@]}"; do
  read -r app_name image_name port <<< "$config"
  
  echo "Deploying Web App: $app_name..."
  
  # Create Web App (automatically goes to West US 3 because of the Plan)
  az webapp create \
    --name "$app_name" \
    --resource-group "$RESOURCE_GROUP" \
    --plan "$APP_SERVICE_PLAN" \
    --deployment-container-image-name "$ACR_NAME.azurecr.io/$image_name:latest" \
    --assign-identity "[system]"

  az webapp config set \
    --resource-group "$RESOURCE_GROUP" \
    --name "$app_name" \
    --always-on true \
    --query alwaysOn \
    --output tsv

  # Configure Port & Registry Access
  az webapp config appsettings set \
    --name "$app_name" \
    --resource-group "$RESOURCE_GROUP" \
    --settings \
      WEBSITES_PORT=$port \
      WEBSITES_CONTAINER_START_TIME_LIMIT=600 \
      DOCKER_REGISTRY_SERVER_URL="https://$ACR_NAME.azurecr.io"
done
```

##### c. Create Container Apps (Chatbot & Dashboard)
```bash
# Chatbot -> Dedicated D4 workload profile
az containerapp create \
  --name csai-mre-chatbot \
  --resource-group "$RESOURCE_GROUP" \
  --environment "$CONTAINERAPPS_ENV" \
  --workload-profile-name "$CHATBOT_WORKLOAD_PROFILE" \
  --image "$ACR_NAME.azurecr.io/chatsafetyai:latest" \
  --target-port 3838 \
  --ingress external \
  --registry-server "$ACR_NAME.azurecr.io" \
  --registry-identity system \
  --system-assigned

az containerapp ingress sticky-sessions set \
  --name csai-mre-chatbot \
  --resource-group "$RESOURCE_GROUP" \
  --affinity sticky

# Dashboard -> Default Consumption workload profile
az containerapp create \
  --name csai-mre-dashboard \
  --resource-group "$RESOURCE_GROUP" \
  --environment "$CONTAINERAPPS_ENV" \
  --workload-profile-name "Consumption" \
  --image "$ACR_NAME.azurecr.io/dashboard:latest" \
  --target-port 3838 \
  --ingress external \
  --registry-server "$ACR_NAME.azurecr.io" \
  --registry-identity system \
  --system-assigned

az containerapp ingress sticky-sessions set \
  --name csai-mre-dashboard \
  --resource-group "$RESOURCE_GROUP" \
  --affinity sticky
```

#### 8) Create Search Service
If a pipeline is used to create and assign roles to the Search Service, the script `configure_azure_search_enterprise.sh` should be used below (location argument not needed), and that README should be followed for detailed instructions: https://github.com/safetyAI/ChatSafetyAI/blob/main/configure_azure_search_enterprise_README.md

```bash
# 1. Make the script executable
chmod +x configure_azure_search.sh

# 2. Get AI Services Subdomain
# This returns the full URL, e.g., "https://csai-mre-aiservices.cognitiveservices.azure.com/"
FULL_ENDPOINT=$(az cognitiveservices account show \
  --name $AISERVICES_NAME \
  --resource-group $RESOURCE_GROUP \
  --query "properties.endpoint" \
  --output tsv)

# Clean the URL to get just the domain (remove 'https://' and trailing '/')
# Result: "csai-mre-aiservices.cognitiveservices.azure.com"
CLEAN_DOMAIN=$(echo "$FULL_ENDPOINT" | sed -e 's|^https://||' -e 's|/$||')

echo "✅ Detected Domain: $CLEAN_DOMAIN"

# We use this same valid domain for both OpenAI and General Skills
AOAI_SUBDOMAIN="$CLEAN_DOMAIN"
AISERVICES_SUBDOMAIN="$CLEAN_DOMAIN"

# 3. Run the Configuration Script (requires a few consecutive runs, waiting a few mins between each run, for everything to execute properly)
# Argument order: Tenant, Sub, RG, Loc, Storage, Container, AISvc, AOAI_Sub, AI_Sub, SearchName, FuncName, VirtDir, DS, Idx, Skill, Idxr, ContainerAppName, RbacMode, EnableImageVectors
# RbacMode is false because it's not possible to disable keys programmatically, do it manually in the Azure Portal if needed
./configure_azure_search.sh \
  "$TENANT_ID" \
  "$SUBSCRIPTION_ID" \
  "$RESOURCE_GROUP" \
  "$LOCATION" \
  "$STORAGE_ACCOUNT" \
  "database" \
  "$AISERVICES_NAME" \
  "$AOAI_SUBDOMAIN" \
  "$AISERVICES_SUBDOMAIN" \
  "$SEARCH_SERVICE_NAME" \
  "custom_databases" \
  "$SEARCH_DATASOURCE" \
  "$SEARCH_INDEX" \
  "$SEARCH_SKILLSET" \
  "$SEARCH_INDEXER" \
  "csai-mre-chatbot" \
  "false" \
  "false"

# ==================
# CLEAN UP TMP FILES
# ==================

# Cleanup temporary JSON files
rm index.json index.json.bak \
   skillset.json skillset.json.bak \
   indexer.json indexer.json.bak \
   2>/dev/null

# =====================
# VERIFICATION COMMANDS
# =====================

# 1. Check current progress (clean table format)
az rest --method get \
  --resource https://search.azure.com \
  --url "https://$SEARCH_SERVICE_NAME.search.windows.net/indexers/${SEARCH_INDEXER}/status?api-version=2024-11-01-preview" \
  --query "lastResult.{Status:status, ItemsProcessed:itemsProcessed, ItemsFailed:itemsFailed, StartTime:startTime}" \
  --output table

# 2. View execution history (if you want to see past runs)
az rest --method get \
   --resource https://search.azure.com \
   --url "https://$SEARCH_SERVICE_NAME.search.windows.net/indexers/${SEARCH_INDEXER}/status?api-version=2024-11-01-preview" \
   --query "executionHistory[*].{Status:status, Items:itemsProcessed, Start:startTime, End:endTime}" \
   --output table

# 3. Print errors (if ItemsFailed > 0)
az rest --method get \
   --resource https://search.azure.com \
   --url "https://$SEARCH_SERVICE_NAME.search.windows.net/indexers/${SEARCH_INDEXER}/status?api-version=2024-11-01-preview" \
   --query "lastResult.errors" \
   --output json

# 3b. Print warnings (for diagnosing 'transient' failures or throttling)
az rest --method get \
   --resource https://search.azure.com \
   --url "https://$SEARCH_SERVICE_NAME.search.windows.net/indexers/${SEARCH_INDEXER}/status?api-version=2024-11-01-preview" \
   --query "lastResult.warnings" \
   --output json

# =================================================================================
# Inspecting Parent Document Metadata
# We need to verify that the Parent Document row was created correctly. In our 
# hybrid architecture, the parent row serves TWO critical purposes:
# 1. It acts as a fully searchable entity containing the 'full_text' and the dense 
#    'full_doc_vector'.
# 2. It holds the custom bidirectional metadata from Blob Storage (specifically 
#    the 'child_images' string for multimodal UI injection).
# 
# We filter by 'doc_id ne null'. Because of our Index Projections, ONLY parent 
# document rows are assigned a 'doc_id', whereas chunk rows are assigned a 'parent_id'. 
# This completely isolates the parent row. (Note: We cannot filter by 'child_images 
# ne null' because we explicitly set it to non-filterable to save Azure compute costs).
# =================================================================================
az rest --method post \
    --resource https://search.azure.com \
    --url "https://$SEARCH_SERVICE_NAME.search.windows.net/indexes/${SEARCH_INDEX}/docs/search?api-version=2024-11-01-preview" \
    --headers '{"Content-Type": "application/json"}' \
    --body '{"search": "*", "filter": "doc_id ne null", "top": 1, "select": "file_name, user_id, user_folder, child_images"}'

# =================================================================================
# Verifying Document Chunking (The Parallel Track
# In multimodal hybrid RAG, Parent Documents handle image vectors and metadata, but 
# Text Chunks handle the actual dense semantic text search. We must prove that the 
# Azure Split Skill successfully cracked the text, chunked it, and linked it back.
#
# We filter by 'parent_id ne null'. Only chunk rows possess a 'parent_id' (which 
# points back to the main document). We select the chunk text to ensure it isn't empty.
# =================================================================================
az rest --method post \
    --resource https://search.azure.com \
    --url "https://$SEARCH_SERVICE_NAME.search.windows.net/indexes/${SEARCH_INDEX}/docs/search?api-version=2024-11-01-preview" \
    --headers '{"Content-Type": "application/json"}' \
    --body '{"search": "*", "filter": "parent_id ne null", "top": 1, "select": "chunk_id, parent_id, chunk"}'
```

Note: in case of any change (resetting the database, changing storage paths...), re-run the configuration script for a full index reset!

#### 9) Set arguments and environment variables needed by each service

```bash
MAIN_ENDPOINT=$(az cognitiveservices account show \
  --name "$AISERVICES_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query properties.endpoint \
  --output tsv)

# Verify where each deployment actually lives. In particular, set the audio override
# above for an MRE whose transcription deployment is in another resource.
TEXT_RESPONSES_URL="${TEXT_RESPONSES_URL:-${MAIN_ENDPOINT%/}/openai/responses?api-version=2025-04-01-preview}"
AUDIO_TRANSCRIPTIONS_URL="${AUDIO_TRANSCRIPTIONS_URL:-${MAIN_ENDPOINT%/}/openai/deployments/gpt-4o-transcribe/audio/transcriptions?api-version=2025-03-01-preview}"

# Validate optional image settings before updating either service.
if [[ -n "$IMAGE_DEPLOYMENT" || -n "$IMAGE_GENERATIONS_URL" ]]; then
    : "${IMAGE_DEPLOYMENT:?Set IMAGE_DEPLOYMENT to the Foundry image deployment name}"
    : "${IMAGE_GENERATIONS_URL:?Set IMAGE_GENERATIONS_URL to the full Foundry image generation URL}"
fi

# --- DEFINE OUTSIDE RESOURCES ---
# List all your outside resources inside the parentheses, separated by spaces.
# Example: OUTSIDE_RESOURCES=('resource1-name' 'resource2-name')
# If all models were deployed in AISERVICES_NAME, leave both arrays empty: ().
# List each resource once per service that calls it. Both services may call text
# and audio models. Only Utilities calls the image-generation model.
OUTSIDE_RESOURCES=()            # Chatbot, e.g. ('my-external-audio')
UTILITIES_OUTSIDE_RESOURCES=()  # Utilities, e.g. ('my-external-audio' 'my-external-images')

# Verify they all exist
for resource in "${OUTSIDE_RESOURCES[@]}" "${UTILITIES_OUTSIDE_RESOURCES[@]}"; do
    echo "🔍 Verifying existence of Outside Resource: '$resource'..."
    check_rg=$(az cognitiveservices account list --query "[?name=='$resource'].resourceGroup" --output tsv)
    
    if [ -z "$check_rg" ]; then
        echo "❌ ERROR: Could not find resource '$resource'. Please check the name."
        exit 1
    else
        echo "   ✅ Found in group: $check_rg"
    fi
done
```

##### a. Utilities API

The chat-sync worker uses `OPENAI_MODEL_NAME_MAIN` twice per analyzed conversation. The first pass extracts safety situations, hazards and controls. The second extracts conversation insights and safety-meeting assessments. The company dashboard report uses `DASHBOARD_INSIGHTS_MODEL` when configured and falls back to the main model when that setting is empty.

**Preserve existing conversation analytics during a model upgrade.** Before changing Utilities’ `OPENAI_MODEL_NAME_MAIN`, record its exact current value. If older Utilities images produced analytics under custom deployment names, add those names to `ANALYTICS_LEGACY_MODEL_NAMES` as a comma-separated list, preserving any existing entries. For example, an old deployment called `company-sol-prod` would use `ANALYTICS_LEGACY_MODEL_NAMES=company-sol-prod`. Utilities automatically recognizes `gpt-6.1-sol`, `gpt-6.2-sol` and the currently configured deployment name. If these cover your history, you can leave the variable unset. Otherwise, keep the list in place for recovery of older results. Future model upgrades do not require adding names to it.

Older Utilities images include the model name in the analytics version, so switching models on an older image can start a paid backfill. Make sure the updated image is the first one to run with the new model setting. When the updated image is already at the tag configured on the Web App, apply the Utilities settings together and verify the image at restart. It retains current results and applies the selected model to new or edited conversations and to work that was already pending. Changes to extraction instructions, schema, domain knowledge, reasoning effort or validator version can still require re-analysis.

```bash
HOST_UTILITIES=$(az webapp show \
  --name csai-mre-utilities \
  --resource-group $RESOURCE_GROUP \
  --query defaultHostName \
  --output tsv)

az webapp config appsettings set \
  --name csai-mre-utilities \
  --resource-group "$RESOURCE_GROUP" \
  --output none \
  --settings \
    AZURE_STORAGE_ACCOUNT="$STORAGE_ACCOUNT" \
    AZURE_STORAGE_ACCOUNT_CONTAINER_NAME=database \
    USE_MANAGED_IDENTITY=TRUE \
    IS_AZURE=TRUE \
    MAX_UPLOAD_MB=40 \
    UTILITIES_ADDRESS="https://$HOST_UTILITIES/" \
    OPENAI_MODEL_NAME_FAST="gpt-6-luna" \
    OPENAI_MODEL_NAME_MAIN="gpt-6.2-sol" \
    DEBUG_LLM_PAYLOAD=FALSE \
    AZURE_DOC_INTEL_ADDRESS="${MAIN_ENDPOINT}" \
    AZURE_MODERATION_ADDRESS="${MAIN_ENDPOINT}contentsafety/text:analyze?api-version=2024-09-01" \
    AZURE_VISION_ADDRESS="${MAIN_ENDPOINT}" \
    AZURE_LANGUAGE_ADDRESS="${MAIN_ENDPOINT}" \
    AZURE_OPENAI_RESPONSES_ADDRESS="$TEXT_RESPONSES_URL" \
    AZURE_OPENAI_ADDRESS_AUDIO="$AUDIO_TRANSCRIPTIONS_URL" \
    ${IMAGE_DEPLOYMENT:+"AZURE_OPENAI_IMAGE_DEPLOYMENT=$IMAGE_DEPLOYMENT"} \
    ${IMAGE_GENERATIONS_URL:+"AZURE_OPENAI_ADDRESS_IMAGES=$IMAGE_GENERATIONS_URL"}
```

When you supply both image values, this command configures the Utilities Web App to call the image model. Bash omits those two arguments when the values are empty, preserving any existing settings.

Keep `DEBUG_LLM_PAYLOAD=FALSE` on both services and `DEBUG_TOOL_CONTEXT=FALSE` on the chatbot for client deployments. If you temporarily enable `DEBUG_LLM_PAYLOAD` for initial verifications, set it back to `FALSE` afterwards to limit logging of submitted questions and detailed request diagnostics. Apply the settings to each Azure environment, including when promoting an existing Docker image. Changing a setting affects processes started with the new configuration and future logs. `RECORD_LOGS=TRUE` retains chatbot session diagnostics. Disabling session recording still allows container console output.

`DEBUG_TOOL_CONTEXT=TRUE` adds chatbot context diagnostics that can include search terms and retrieved text. Automatic multi-tool calls work with the existing model, endpoint and tool settings. They require no additional environment variable.

Routine diagnostics include operations, HTTP status, retry information and correlation IDs. The privacy update omits proprietary instruction text from request previews and suppresses signed access links in diagnostics even with payload debugging enabled.

To enable chat search and memory recording, add these settings to Utilities. The same chat-sync worker produces per-conversation safety analytics. `MIRROR_CHAT_HISTORY_INTERVAL` is in minutes. Both extraction passes use `OPENAI_MODEL_NAME_MAIN` at high reasoning effort, fixed in code. The optional `ANALYTICS_MAX_CHATS_PER_CYCLE` (default 25) and `ANALYTICS_MAX_CONCURRENT_CONVERSATIONS` (4) control throughput. `ANALYTICS_MAX_ATTEMPTS_PER_VERSION` (3), `ANALYTICS_FAILURE_COOLDOWN_AFTER` (3 failures) and `ANALYTICS_FAILURE_COOLDOWN_HOURS` (6) control retries.

```bash
az webapp config appsettings set \
  --name csai-mre-utilities \
  --resource-group "$RESOURCE_GROUP" \
  --output none \
  --settings \
    MIRROR_CHAT_HISTORY_INTERVAL=5 \
    SEARCH_ENDPOINT="https://${SEARCH_SERVICE_NAME}.search.windows.net" \
    SEARCH_INDEXER="$SEARCH_INDEXER"
```

For the optional SharePoint integration, add these additional variables (the SEARCH_* variables above are shared by both features):

```bash
CUSTOM_DB_EXTRACTED_IMGS_DIR="custom_db_extracted_imgs" \
MIRROR_SHAREPOINT_INTERVAL=5 \
COMPANY_NAME="$COMPANY_NAME" \
SHAREPOINT_HOSTNAME="yourcompany.sharepoint.com" \
SHAREPOINT_SITE_NAME="TargetSiteName" \
SHAREPOINT_AZURE_TENANT_ID="$TENANT_ID" \
SHAREPOINT_AZURE_CLIENT_ID="<your-app-client-id>" \
SHAREPOINT_AZURE_CLIENT_SECRET="<your-app-client-secret>"
```

Optional SharePoint engine controls (add to the App Service settings only if needed):

```bash
SHAREPOINT_DRIVE_ID=""           # Optional: Target a specific document library drive ID (defaults to root drive)
TEST_MAX_FILES_PER_FOLDER=5      # Optional: Set file limit per folder for testing (remove for production)
```

IMPORTANT: The Utilities API's managed identity must also have the "Search Service Contributor" RBAC role on the Azure AI Search service to trigger and inspect indexers.

And place the JSON file below in `_sync_state/config.json`:

SharePoint may provision or expose infrastructure Document Libraries depending on the site template and enabled features (Pages, Site Assets, Style Library, Form Templates, WebPartPages, Site Collection Images, Apps for SharePoint, etc.).
We don't want to mirror these (hence the `excluded_drives` below).
We deliberately don't make them part of `excluded_folders` to avoid ignoring a legitimate folder inside a legitimate drive, e.g., `Legal/Contracts/Form Templates`.

```json
{
  "exclusion_rules": {
    "excluded_drives": [
      "Pages",
      "Site Collection Images",
      "All Site Images",
      "WebPartPages",
      "Site Assets",
      "Style Library",
      "Apps for SharePoint",
      "Translation Packages",
      "Form Templates",
      "Header"
    ],
    "excluded_folders": [],
    "excluded_extensions": [],
    "excluded_filenames": [],
    "excluded_regions": []
  }
}
```

Exclusions are applied dynamically and case-insensitively. `excluded_drives` is evaluated at the Document Library / drive level. Folder and region exclusions are evaluated recursively at every folder depth; filename and extension exclusions are evaluated for every discovered file.

The mirror strategy is **whitelist-first**.

* **`excluded_drives`**: Defines SharePoint Document Libraries to skip entirely. This is the appropriate place for built-in/infrastructure libraries because excluding the same names as folders could unintentionally prune legitimate business folders inside another library. If a previously mirrored drive is added to this list later, its corresponding mirrored files are automatically purged from Azure Storage on the next sync pass.
* **`excluded_folders`**: Defines folder names to skip. The crawler uses branch pruning—encountering a matching folder name immediately halts recursion, skipping that folder and all nested subfolders/files regardless of depth. If a previously mirrored folder name is added to this list later, its corresponding files are automatically purged from Azure Storage on the next sync pass.
* **`excluded_extensions`**: Defines specific file extensions to ignore (normally without leading dots) *within* the set of supported file types, `ALLOWED_DB_EXTENSIONS` (e.g., `pdf`, `docx`, `xlsx`). A leading dot is also tolerated by the implementation. Files whose extensions are not in `ALLOWED_DB_EXTENSIONS` are ignored automatically. The `excluded_extensions` parameter is therefore evaluated only for otherwise-supported file types.
* **`excluded_filenames`**: Defines exact file names to bypass (including extensions). Filters out system-generated artifacts or temporary clutter across all directories regardless of location.
* **`excluded_regions`**: Defines regional folder names to skip. The engine infers regions **strictly from folder naming conventions along the directory path** (e.g., `/Policies/APAC/`), without querying custom SharePoint metadata columns. If any folder in the hierarchy matches an entry in this list, branch pruning halts recursion and skips that entire subtree. Files and folders not explicitly nested under an excluded region name remain eligible for ingestion.

**Full Reset Procedure**
Needed when updating folder naming conventions, or performing structural changes requiring a fresh sync across Azure Blob Storage and Azure AI Search.

- Update environment variables (if needed)
- Push the updated Docker image (if needed)
- Stop the Utilities App Service
- Delete the Azure Storage Account target folders (all the folders that start with, e.g., `SPAuto`)
- Delete `_sync_state/sharepoint_delta_state.json`
- Rerun the Search Service configuration script (you may use [these commands](https://github.com/safetyAI/ChatSafetyAI/blob/main/configure_azure_search_enterprise_README.md#verification--debugging-commands) to check everything went fine)
- Start the Utilities App Service, check the logs, visit `<utilities-service-address>/debug/sharepoint_sync`

**Enable company-level dashboard insights.** With storage and model access configured, the Utilities publisher needs `DASHBOARD_INSIGHTS_ENABLED=TRUE` (default `FALSE`) and an in-house company name. Use the chatbot’s company name in `COMPANY_NAME`. An existing `AZURE_COMPANY_NAME` also supplies it. Set `DASHBOARD_INSIGHTS_MODEL` explicitly to select Luna. When omitted, it uses `OPENAI_MODEL_NAME_MAIN`. This applies even when SharePoint is disabled.

**Changing `DASHBOARD_INSIGHTS_MODEL`.** When dashboard insights are enabled, switching the effective reporting model triggers a company report refresh at the next normal scheduler check, even if the source conversations are unchanged. The publisher reads the saved per-conversation analytics and computes report results for the new model. This can incur new LLM charges. The last completed report stays published until its replacement is ready. If a job is in progress, Utilities archives its checkpoint. Leaving the setting empty makes the reporting model follow `OPENAI_MODEL_NAME_MAIN`, so changing `OPENAI_MODEL_NAME_MAIN` can also trigger a report refresh if `DASHBOARD_INSIGHTS_MODEL` is unspecified.

```bash
az webapp config appsettings set \
  --name csai-mre-utilities \
  --resource-group "$RESOURCE_GROUP" \
  --output none \
  --settings \
    COMPANY_NAME="$COMPANY_NAME" \
    DASHBOARD_INSIGHTS_ENABLED=TRUE \
    DASHBOARD_INSIGHTS_MODEL="gpt-6-luna" \
    DASHBOARD_INSIGHTS_MAX_NEW_CALLS=100 \
    DASHBOARD_INSIGHTS_INTERVAL_SECONDS=43200 \
    DASHBOARD_INSIGHTS_MIN_CHANGED_CONVERSATIONS=1 \
    DASHBOARD_INSIGHTS_MAX_REPORT_AGE_HOURS=12
```

**Debugging Endpoints**
Query the endpoints below to see:
- The progress of the SharePoint cloning process: `/debug/sharepoint_sync`
- Which sessions are served by which replica, with RAM metrics: `/replica_session_stats?lookback_minutes=30&include_sessions=1`
- How the asynchronous file ingestion process goes: `/debug/tasks`
- How the chat scraping and memory collection goes: `/debug/chat_sync`
- How many LLM calls the API makes: `/debug/llm_usage`
- How the LLM-based qualitative analyses for the dashboard go: `/debug/dashboard_insights`
- To dump an export of the logs to `/utilities_api_logs/latest.txt` in the Storage Account: `debug/utilities_logs/export`

---


##### b. ChatSafetyAI

###### NOTES:

- **Session Affinity**: Enable session affinity in the app's page on the Azure Portal, under "Ingress".

- **API Addresses (Dynamic Fetching)**:
  - `UTILITIES_ADDRESS`, `PREDICTIONS_ADDRESS`, and `NLP_ADDRESS` can be found in the respective overview pages of the apps in the Azure Portal ("Application Url") - they must end with a "/".
  - The commands below automatically fetch these addresses using `az webapp show` (since they are all Web Apps), no action needed.

- **Azure OpenAI Endpoints**:
  - `AZURE_OPENAI_RESPONSES_ADDRESS`: Resource-level static URL of the form: `{YOUR_ENDPOINT}openai/responses?api-version=2025-04-01-preview`
  - `AZURE_OPENAI_ADDRESS_AUDIO`: It requires an explicit deployment path of the form: `{YOUR_ENDPOINT}openai/deployments/gpt-4o-transcribe/audio/transcriptions?api-version=2025-03-01-preview`
  - Each service sends text and reasoning calls to its own configured `AZURE_OPENAI_RESPONSES_ADDRESS`. The deployment names selected for that service must exist on the resource addressed by that URL. Steps 9a and 9b use the same text resource. Audio and image generation each have a separate endpoint, so they can be deployed elsewhere.
  - **Note:** `YOUR_ENDPOINT` can vary depending on whether the resource was deployed in your primary region or an outside resource silently selected due to regional availability. Always double-check your target endpoints directly in Azure AI Foundry.

- **AI Services Endpoints**:
  - `AZURE_MODERATION_ADDRESS`, `AZURE_VISION_ADDRESS`, and `AZURE_LANGUAGE_ADDRESS` can be found in the "Keys and Endpoint" tab of the Azure AI Foundry service, under the "AI Services" subtab at the bottom of the page.
  - They are the same endpoint (`MAIN_ENDPOINT` as defined above), except that `contentsafety/text:analyze?api-version=2024-09-01` should be appended to `AZURE_MODERATION_ADDRESS`.

- **Resource Limits**:
  - RAM usage within a replica is a baseline of roughly 350/400 MB (shared by all sessions hosted by that replica), plus approximately 110 MB per session
  - It's therefore recommended to use 0.5 vCPU and 2 GB RAM per replica. Each replica can thus serve 3 concurrent sessions before seeing performance degradation (CPU being the bottleneck here). There's a small risk of stalling due to all sessions within the same replica sharing the same R process. Work is in progress to move blocking operations to an asynchronous endpoint in the Utilities API. Allow for stalls from synchronous operations when sizing the current release.
  - A D4 [dedicated workload profile]([https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview](https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview#dedicated-profile-details)) has 4 vCPU and 16 GB RAM, allowing 7 replicas to start and thus `7 x 3 = 21` concurrent users before seeing performance degradation.
  - The Azure scaling mechanism doesn't know which replicas are hosting active sessions or not, it only starts and stops replicas based on global metrics and thresholds (e.g., CPU load, HTTP requests). This can cause app greyouts (sudden crash) when Azure reclaims a replica that has an active session in it (the container stops and the websocket connection is terminated). The only way to prevent that is to forbid Azure to scale-in, by setting `min nb of replicas = max nb of replicas`. This doesn't increase cost, as the cost of a dedicated workload profile instance is based on the number of instances reserved rather than on replica runtime.
  - With this strategy, make sure to stop the application before triggering a new revision: in single-revision mode, Azure's zero-downtime keeps the old revision running while bringing the new revision up to the same replica count, temporarily requiring capacity for twice the replicas. The following Azure CLI commands can be used at the beginning / the end of the pipeline:

```bash
APP_NAME="csai-mre-chatbot"
# Stop the Container App
az rest --method POST \
  --url "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.App/containerApps/$APP_NAME/stop?api-version=2026-01-01"

# Wait until it is fully stopped
while [ "$(az containerapp show -g "$RESOURCE_GROUP" -n "$APP_NAME" --query properties.runningStatus -o tsv)" != "Stopped" ]; do
  echo "Waiting for Container App to stop..."
  sleep 5
done
```

```bash
az rest --method POST \
  --url "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.App/containerApps/$APP_NAME/start?api-version=2026-01-01"
```

  - Finally, there should be no HTTP probes configured (e.g., liveness / health), as they can cause replica restarts which can also cause greyouts. Only Azure's default TCP probes should be enabled.

```bash
# --- Dynamic URL Fetching for APIs (All are Web Apps) ---

# 1. Fetch Web App Hostname (Utilities)
HOST_UTILITIES=$(az webapp show --name csai-mre-utilities --resource-group $RESOURCE_GROUP --query defaultHostName --output tsv)
UTILITIES_ADDRESS="https://$HOST_UTILITIES/"

# 2. Fetch Web App Hostname (Prediction)
HOST_PREDICTION=$(az webapp show --name csai-mre-prediction --resource-group $RESOURCE_GROUP --query defaultHostName --output tsv)
PREDICTIONS_ADDRESS="https://$HOST_PREDICTION/"

# 3. Fetch Web App Hostname (Attribute Detection / NLP)
HOST_NLP=$(az webapp show --name csai-mre-attribute-detection --resource-group $RESOURCE_GROUP --query defaultHostName --output tsv)
NLP_ADDRESS="https://$HOST_NLP/"

az containerapp update \
  --name csai-mre-chatbot \
  --resource-group $RESOURCE_GROUP \
  --cpu 0.5 \
  --memory 2.0Gi \
  --min-replicas 7 \
  --max-replicas 7 \
  --set-env-vars \
    IS_LOCAL=FALSE \
    IS_AZURE=TRUE \
    IN_HOUSE_COMPANY_NAME="$COMPANY_NAME" \
    USE_MANAGED_IDENTITY=TRUE \
    CHECK_LOCK_FILE=TRUE \
    MAX_INACTIVE_TIME=24 \
    MAX_RECORDING_TIME_MINS=5 \
    DISABLE_KEEPALIVE=TRUE \
    RECORD_LOGS=TRUE \
    DEBUG_LLM_PAYLOAD=FALSE \
    DEBUG_TOOL_CONTEXT=FALSE \
    CHECK_USER_BUDGETS=FALSE \
    SHOW_CUSTOM_DB=TRUE \
    UTILITIES_ADDRESS="$UTILITIES_ADDRESS" \
    PREDICTIONS_ADDRESS="$PREDICTIONS_ADDRESS" \
    NLP_ADDRESS="$NLP_ADDRESS" \
    OPENAI_MODEL_NAME_MAIN=gpt-6.2-sol \
    OPENAI_MODEL_NAME_FAST=gpt-6-luna \
    OPENAI_MODEL_NAME_HECA_ANNOTATION=gpt-6.2-astra \
    USE_HECA_ANNOTATION_SPECIALIST=TRUE \
    SEARCH_ENDPOINT="https://$SEARCH_SERVICE_NAME.search.windows.net" \
    SEARCH_INDEXER="$SEARCH_INDEXER" \
    SEARCH_INDEX="$SEARCH_INDEX" \
    AZURE_STORAGE_ACCOUNT_CONTAINER_NAME=database \
    AZURE_STORAGE_ACCOUNT=$STORAGE_ACCOUNT \
    AZURE_MODERATION_ADDRESS="${MAIN_ENDPOINT}contentsafety/text:analyze?api-version=2024-09-01" \
    AZURE_VISION_ADDRESS="${MAIN_ENDPOINT}" \
    AZURE_LANGUAGE_ADDRESS="${MAIN_ENDPOINT}" \
    AZURE_OPENAI_RESPONSES_ADDRESS="$TEXT_RESPONSES_URL" \
    AZURE_OPENAI_ADDRESS_AUDIO="$AUDIO_TRANSCRIPTIONS_URL" \
    SHOW_MEMORIES=TRUE \
    SHOW_CHAT_SEARCH=TRUE \
    USE_FILE_API=TRUE \
    ${IMAGE_DEPLOYMENT:+ENABLE_IMAGE_GENERATION=TRUE}
```

With the image deployment configured in Step 9a, this update enables the image-generation tool on the chatbot. After Step 10, ask the chatbot to generate a workplace safety illustration, then open the PNG from the chat and check its entry in the Library.

##### c. Dashboard

```bash
az containerapp update \
  --name csai-mre-dashboard \
  --resource-group $RESOURCE_GROUP \
  --set-env-vars \
    AZURE_COMPANY_NAME=$COMPANY_NAME \
    AZURE_STORAGE_ACCOUNT=$STORAGE_ACCOUNT \
    AZURE_STORAGE_ACCOUNT_CONTAINER_NAME=database \
    IS_AZURE=TRUE \
    IS_LOCAL=FALSE \
    USE_MANAGED_IDENTITY=TRUE
```


##### Optional — Force a full dashboard safety analytics scan

The dashboard maintains a persistent numerical safety analytics
cache to reduce startup time and Azure Blob Storage operations.

During the first initialization, the dashboard scans all authorized
users' safety analytics directories. Subsequent sessions normally
use incremental updates to avoid repeatedly scanning every user.

The optional `DEVELOPER_FORCE_SCAN` environment variable forces
the dashboard to check every authorized user's safety analytics
directory, regardless of recent ChatSafetyAI consumption.

This can be useful when:

- The initial historical analytics extraction was still in progress
  when the dashboard was first opened.
- Some analytics files were generated after the dashboard's previous
  incremental update.
- Historical analytics files were modified or deleted.
- An administrator needs to investigate potentially stale numerical
  dashboard statistics.

The scan compares file versions against previously cached records.
Unchanged records are reused when reliable version information is
available.

**This operation does not trigger LLM requests, regenerate
conversation analytics, or regenerate qualitative company reports.**

It can increase dashboard startup time and Azure Blob Storage
operations, especially for deployments with many users.

**Enable temporarily**

```bash
az containerapp update \
  --name csai-mre-dashboard \
  --resource-group "$RESOURCE_GROUP" \
  --set-env-vars DEVELOPER_FORCE_SCAN=TRUE
```

After the updated revision becomes active, open the dashboard and
allow the analytics synchronization to complete.

Check the dashboard diagnostics and application logs for listing,
download, parsing or cache persistence errors.

**Disable after successful reconciliation**

```bash
az containerapp update \
  --name csai-mre-dashboard \
  --resource-group "$RESOURCE_GROUP" \
  --set-env-vars DEVELOPER_FORCE_SCAN=FALSE
```

The default value is `FALSE`.

Do not leave this setting enabled during normal operation because
it forces a full analytics scan for every new dashboard session.

This setting applies specifically to the numerical safety analytics
cache. It does not independently rebuild every legacy usage-statistics
cache or initiate qualitative report generation.

###### IMPORTANT: Dashboard initialization and historical conversations

The Utilities API extracts safety analytics from conversations asynchronously.
The dashboard maintains a separate numerical analytics cache to ensure fast
startup and avoid repeatedly downloading thousands of JSON files.

**For new installations with no historical conversations**, no special
initialization procedure is required.

**For installations with existing historical conversations**, follow the
procedure below once storage permissions and authentication are configured.

1. Deploy and configure the Utilities API, including chat synchronization.
2. Allow Utilities to finish processing historical conversations.
3. Monitor extraction progress through `GET /debug/chat_sync`. Check
   `recent_runs[0].analytics_progress` for completed processing, with
   `checked` equal to `total_conversations` and `deferred=0`. Investigate
   outstanding failures, blocked conversations and other deferred records.
4. Only then open the dashboard for the first time. Its initial session
   automatically scans all authorized users and establishes the historical
   numerical analytics cache.
5. Verify the dashboard logs as described below.

**Why does initialization order matter?**

After initialization, the dashboard normally checks analytics directories
only for new users and users whose chatbot consumption has increased.
Processing historical conversations through Utilities does not increase
chatbot consumption.

Consequently, opening the dashboard before historical extraction finishes
can leave previously existing conversations missing from the numerical
analytics.

Subsequent chatbot consumption by an affected user naturally triggers a
reconciliation of their entire analytics directory. However, inactive users
may retain missing records indefinitely.

###### One-off recovery with DEVELOPER_FORCE_SCAN

If the dashboard was initialized prematurely, or following a substantial
historical migration, backfill or regeneration of analytics, a one-off
forced reconciliation may be necessary.

First confirm that Utilities has finished producing the expected analytics
files.

During a maintenance window, temporarily enable the following environment
variable on the **dashboard**.

```bash
az containerapp update \
  --name csai-mre-dashboard \
  --resource-group "$RESOURCE_GROUP" \
  --set-env-vars DEVELOPER_FORCE_SCAN=TRUE
```

Open the dashboard once and allow initialization to finish. Avoid refreshing
the page or opening additional sessions during this operation.

Check the dashboard logs for `[SA] Result` and verify that:

- `scan_users` and `successful_listings` match the authorized user count.
- `failed_listings=0`
- `diagnostics=0`
- `initial_full_scan_complete=TRUE`
- `cache_saved=TRUE` whenever `write_attempted=TRUE`.

Wait for `[STARTUP] ready` and investigate any reported errors.

**Immediately restore normal operation after the attempt**, including
if the reconciliation failed.

```bash
az containerapp update \
  --name csai-mre-dashboard \
  --resource-group "$RESOURCE_GROUP" \
  --set-env-vars DEVELOPER_FORCE_SCAN=FALSE
```

The forced scan:

- Checks every authorized user's analytics directory.
- Reuses unchanged cached JSON files.
- Downloads missing and modified analytics files.
- Removes obsolete cache entries when deletions are confirmed.
- Preserves company-level access restrictions.
- Makes no LLM calls and does not regenerate qualitative reports.
- Cannot generate analytics files that Utilities has not yet produced.

Depending on the number of users and conversations, this operation may
take several minutes or longer and incur Azure Storage charges.

**Never leave `DEVELOPER_FORCE_SCAN=TRUE` during normal operation.**
Every new dashboard session would trigger a full scan, significantly
degrading startup performance.

Routine daily full scans are deliberately avoided to preserve dashboard
responsiveness. Occasional delays in numerical analytics availability are
an accepted trade-off for fast incremental updates.

#### 10) Assign managed identity roles 

```bash
# Helper shell function
assign_role_to_containerapp_identity() {
  local containerapp_name="$1"
  local target_resource_group="$2"  # Renamed for clarity: matches the Target Resource
  local target_resource_name="$3"
  local target_resource_type="$4"   # e.g., 'storage', 'search', 'cognitiveservices'
  local role_name="$5"

  echo "🔍 Resolving principal ID for $containerapp_name..."
  # NOTE: We use the global $RESOURCE_GROUP for the app identity, as apps are always in the main group.
  # We try Container App first, then fall back to Web App (for Utilities API).
  principal_id=$(az containerapp show \
    --name "$containerapp_name" \
    --resource-group "$RESOURCE_GROUP" \
    --query identity.principalId \
    --output tsv 2>/dev/null)

  if [ -z "$principal_id" ]; then
      echo "   ...not found as Container App, checking Web App..."
      principal_id=$(az webapp identity show \
        --name "$containerapp_name" \
        --resource-group "$RESOURCE_GROUP" \
        --query principalId \
        --output tsv 2>/dev/null)
  fi

  if [ -z "$principal_id" ]; then
      echo "❌ ERROR: Could not find identity for $containerapp_name. Check if the app exists."
      return 1
  fi

  echo "🔍 Resolving resource ID for $target_resource_name ($target_resource_type) in $target_resource_group..."
  case "$target_resource_type" in
    storage)
      scope=$(az storage account show \
        --name "$target_resource_name" \
        --resource-group "$target_resource_group" \
        --query id \
        --output tsv)
      ;;
    keyvault)
      scope=$(az keyvault show \
        --name "$target_resource_name" \
        --resource-group "$target_resource_group" \
        --query id \
        --output tsv)
      ;;
    cognitiveservices)
      scope=$(az cognitiveservices account show \
        --name "$target_resource_name" \
        --resource-group "$target_resource_group" \
        --query id \
        --output tsv)
      ;;
    search)
      scope=$(az search service show \
        --name "$target_resource_name" \
        --resource-group "$target_resource_group" \
        --query id \
        --output tsv)
      ;;
    *)
      echo "❌ Unsupported resource type: $target_resource_type"
      return 1
      ;;
  esac

  echo "🔐 Assigning role '$role_name' to identity..."
  if az role assignment list \
    --assignee "$principal_id" \
    --scope "$scope" \
    --role "$role_name" \
    --query "[].id" \
    --output tsv | grep -q .
  then
    echo "✅ Role already assigned — skipping"
  else
    az role assignment create \
      --assignee-object-id "$principal_id" \
      --assignee-principal-type ServicePrincipal \
      --role "$role_name" \
      --scope "$scope"
  fi
}

# Format: `app_name target_resource_group target_resource_name target_resource_type role_name`
assignments=(
  # ChatSafetyAI (chatbot)
  "csai-mre-chatbot $RESOURCE_GROUP $STORAGE_ACCOUNT storage 'Storage Blob Data Contributor'"
  "csai-mre-chatbot $RESOURCE_GROUP $AISERVICES_NAME cognitiveservices 'Cognitive Services OpenAI User'"
  "csai-mre-chatbot $RESOURCE_GROUP $AISERVICES_NAME cognitiveservices 'Cognitive Services User'"
  "csai-mre-chatbot $RESOURCE_GROUP $SEARCH_SERVICE_NAME search 'Search Index Data Contributor'"
  
  # Dashboard
  "csai-mre-dashboard $RESOURCE_GROUP $STORAGE_ACCOUNT storage 'Storage Blob Data Contributor'"
  
  # Utilities
  "csai-mre-utilities $RESOURCE_GROUP $STORAGE_ACCOUNT storage 'Storage Blob Data Contributor'"
  "csai-mre-utilities $RESOURCE_GROUP $AISERVICES_NAME cognitiveservices 'Cognitive Services OpenAI User'"
  "csai-mre-utilities $RESOURCE_GROUP $AISERVICES_NAME cognitiveservices 'Cognitive Services User'"
  
  # === !!! FOR CHAT SEARCH ENGINE AND OPTIONAL SHAREPOINT INTEGRATION !!! ===
  # Required to trigger Azure AI Search indexer runs and inspect their execution status
  "csai-mre-utilities $RESOURCE_GROUP $SEARCH_SERVICE_NAME search 'Search Service Contributor'"
)

# --- Apply Standard Assignments ---
echo "=== Applying Standard Role Assignments ==="
for assignment in "${assignments[@]}"; do
  read -r app target_rg resource_name resource_type role_name <<< "$assignment"
  # Remove surrounding single quotes from role_name
  role_name=${role_name//\'/}
  assign_role_to_containerapp_identity "$app" "$target_rg" "$resource_name" "$resource_type" "$role_name"
done

# --- [CONDITIONAL] Apply Outside Resource Permissions ---
# Iterate through the two arrays defined in Step 9. An empty list skips outside
# role assignments for that identity. The standard grants above cover AISERVICES_NAME.
grant_outside_inference() {
  local app_name="$1" resource_name target_rg
  shift
  for resource_name in "$@"; do
    # 1. Dynamically find the Resource Group for this specific outside resource
    target_rg=$(az cognitiveservices account list \
      --query "[?name=='$resource_name'].resourceGroup | [0]" --output tsv) || return 1
    if [[ -z "$target_rg" ]]; then
      echo "Could not locate Foundry resource $resource_name" >&2
      return 1
    fi
    # 2. Call the helper with the resource group found above and the calling app
    assign_role_to_containerapp_identity "$app_name" "$target_rg" "$resource_name" \
      cognitiveservices "Cognitive Services OpenAI User" || return 1
  done
}
grant_outside_inference csai-mre-chatbot "${OUTSIDE_RESOURCES[@]}" &&
  grant_outside_inference csai-mre-utilities "${UTILITIES_OUTSIDE_RESOURCES[@]}"
```

##### Optional compatibility and reasoning settings

Leave all six variables unset to use the current defaults. The first two settings are **presence-based**. Even an empty value or `FALSE` enables the older behavior. Remove the variable to restore the default.

| Environment variable | Service | Default when unset | Effect of an override |
| --- | --- | --- | --- |
| `ENABLE_IMAGE_OFF_TOPIC_CHECK` | Utilities and the chatbot's legacy image-processing path | Topic screening off | Defining the variable restores image topic screening. Image safety checks remain active either way. |
| `USE_LEGACY_PHOTO_ANNOTATIONS` | Chatbot | Numbered markers and a shared legend | Defining the variable restores per-object colors and inline labels on newly annotated photos. |
| `TOOL_WORKFLOW_CONTINUATION` | Chatbot | `TRUE` | Set to `FALSE` to disable follow-up tool planning. |
| `WEB_SEARCH_SINGLE_TOOL_DIRECT_RESPONSE` | Chatbot | `TRUE` | Set to `FALSE` to use a separate final-answer step for a single web search. This switch applies only when continuation is disabled and no custom database is selected. |
| `HECA_REASONING_EFFORT` | Chatbot | `medium` | Set to `high` to restore the previous effort for the specialist's combined HECA assessment and photo annotation. Standalone specialist photo annotation stays at `high`. |
| `WEB_SEARCH_REASONING_EFFORT` | Chatbot | `low` | Applies to web searches, regulatory searches and searches for replacement links. Set to `medium` to restore the previous effort. |

`HECA_REASONING_EFFORT` accepts `medium` or `high`. `WEB_SEARCH_REASONING_EFFORT` accepts `none`, `low`, `medium` or `high`. Choose a value supported by the deployed model. Blank or invalid values fall back to the defaults above. Invalid values also produce a warning.

##### Verify managed identities and permissions in the Azure portal

1. Open each Container App and the Utilities Web App. Under **Identity → System assigned**, verify that **Status** is **On** and record the **Object (principal) ID**.
2. On each target resource (Azure AI Search, Foundry and Storage), open **Access control (IAM) → Role assignments**. Verify that each app's principal ID has the roles assigned in Step 10.
3. If a model is deployed on a separate Foundry resource, verify **Cognitive Services OpenAI User** on that resource for the app that calls it. For image generation, check the Utilities identity.


#### 11) Set up Azure Entra ID for the two user-facing apps

##### a. Register apps in Entra ID, create service principals

```bash
# Loop for both apps
for app in csai-mre-chatbot csai-mre-dashboard; do
  echo "Configuring Entra ID for $app..."

  # 1. Get the proper FQDN (URL) of the Container App
  FQDN=$(az containerapp show --name $app --resource-group $RESOURCE_GROUP --query properties.configuration.ingress.fqdn -o tsv)
  REDIRECT_URI="https://$FQDN/.auth/login/aad/callback"
  echo "   Redirect URI: $REDIRECT_URI"

  # 2. Register the App in Entra ID
  # We use AzureADMyOrg (Single Tenant) which matches the "Workforce" default
  appId=$(az ad app create \
    --display-name "$app" \
    --web-redirect-uris "$REDIRECT_URI" \
    --sign-in-audience AzureADMyOrg \
    --query appId -o tsv)

  # 3. Enable ID Tokens (Automates Step 11c)
  az ad app update --id $appId --enable-id-token-issuance true

  # 4. Create Service Principal
  az ad sp create --id $appId --output none

  echo "   ✅ Registered. App ID: $appId"
done
```

##### b. Configure Authentication in the Azure Portal (Manual)

Perform this step manually for **both** `csai-mre-chatbot` and `csai-mre-dashboard`.

**Phase 1: Generate the Secret**
1.  In the Azure Portal, search for and open **App registrations**.
2.  Click the **All applications** tab and select your app (e.g., `csai-mre-chatbot`).
3.  **Copy the "Application (client) ID"** from the Overview blade.
4.  In the left menu, select **Certificates & secrets**.
5.  Click **+ New client secret**.
    * *Description:* `AuthKey`
    * *Expires:* **24 months** (730 days).
    * Click **Add**.
6.  **Important:** Immediately copy the **Value** (not the Secret ID).

**Phase 2: Link to Container App**
1.  Navigate to your Container App resource (e.g., `csai-mre-chatbot`).
2.  In the left menu, select **Authentication**.
3.  Click **Add identity provider**.
4.  Select **Microsoft**.
5.  **App registration type**: Select **Provide the details of an existing app registration**.
    * *Note: Do not use "Pick an existing..." as it prevents manual secret management.*
6.  **Application (client) ID**: Paste the ID you copied in Phase 1.
7.  **Client secret (value)**: Paste the Secret Value you copied in Phase 1.
8.  **Issuer URL**:
    * If the Portal auto-fills this (e.g., with `https://sts.windows.net/...`), **leave it as is**.
    * If it is empty, use: `https://login.microsoftonline.com/<TENANT_ID>/v2.0` (replace `<TENANT_ID>` with your actual Tenant ID).
9.  Click **Add**.

*Repeat Phase 1 & 2 for `csai-mre-dashboard`.*

#### 12) For debugging the chatbot container app, configure logging as shown in:
[csai_azure_container_apps_diagnostics.md](https://github.com/safetyAI/ChatSafetyAI/blob/main/csai_azure_container_apps_diagnostics.md)
