# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/ia/ChatGPT.conf
* Category : IA
* Version : v1
* Status : STABLE
* Need Authenticator : Yes


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
TEMPERATURE|You can think of temperature like randomness, with 0 being least random (or most deterministic) and 2 being most random (least deterministic)|Text|0|Any value between 0 and 2<br>|
MAX_TOKEN|Maximum size of the prompt|Number|2000|Any value between 50 and 5000<br>|
MODEL|choose langage model|Text|gpt-3.5-turbo|gpt-4o<br>gpt-4o-mini<br>gpt-4-turbo<br>gpt-4<br>gpt-3.5-turbo<br>|
SYSTEM_MSG|contextual prompt for the chatbot|Text|You are a helpful assistant that generate Magic the gathering card in json format.||


# Configure the authenticator

TOKEN

