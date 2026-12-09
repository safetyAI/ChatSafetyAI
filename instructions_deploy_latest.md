###  12/09/26 - Instructions to deploy the latest version of the ChatSafetyAI ecosystem

1. **Foundry**

Deploy:
- `gpt-6.2-sol`
- `gpt-6.2-astra`
- `gpt-image-2.6-sunburst` or, if not available, an inferior model like `gpt-image-2.5-flare`

2. **Utilities**

- **IMPORTANT**: Copy the exact value of `OPENAI_MODEL_NAME_MAIN` and set `ANALYTICS_LEGACY_MODEL_NAMES` to that value.

- verify that `DEBUG_LLM_PAYLOAD` is FALSE or unset
- set `OPENAI_MODEL_NAME_MAIN` to the 6.2 Sol deployment name
- keep `OPENAI_MODEL_NAME_FAST` set to the 6 Luna deployment name
- set `AZURE_OPENAI_IMAGE_DEPLOYMENT` to the image generation deployment name, and `AZURE_OPENAI_ADDRESS_IMAGES` to the target URI of that deployment. In case that deployment was made in another resource due to lack of availability, make sure that the Utilities identity has Cognitive Services OpenAI User on it.

Check that `MIRROR_CHAT_HISTORY_INTERVAL` is set to 5 and set:
- `DASHBOARD_INSIGHTS_ENABLED` to TRUE
- `COMPANY_NAME` to the same value as for the chatbot's `IN_HOUSE_COMPANY_NAME`
- `DASHBOARD_INSIGHTS_MODEL` to the 6 Luna deployment name
- `DASHBOARD_INSIGHTS_INTERVAL_SECONDS` to 43200
- `DASHBOARD_INSIGHTS_MAX_NEW_CALLS` to 100
- `DASHBOARD_INSIGHTS_MAX_REPORT_AGE_HOURS` to 12
- `DASHBOARD_INSIGHTS_MIN_CHANGED_CONVERSATIONS` to 1

3. **Chatbot.**
- verify that `DEBUG_LLM_PAYLOAD` and `DEBUG_TOOL_CONTEXT` are FALSE or unset.
- set `OPENAI_MODEL_NAME_MAIN` to the 6.2 Sol deployment name
- set `OPENAI_MODEL_NAME_HECA_ANNOTATION` to the 6.2 Astra deployment name
- set `ENABLE_IMAGE_GENERATION` to TRUE
- keep `OPENAI_MODEL_NAME_FAST` set to the 6 Luna deployment name
- keep `USE_HECA_ANNOTATION_SPECIALIST` set to TRUE.

