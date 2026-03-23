# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/ia/ClaudeIA.conf
* Category : IA
* Version : 1.12.2
* Status : BETA
* Need Authenticator : Yes


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
TEMPERATURE|You can think of temperature like randomness, with low value is being least random (or most deterministic) and max being most random (least deterministic)|Text|0.7|Any value between 0 and 1<br>|
LOG|enable chat model logger|Boolean|false|true<br>false<br>|
MAX_TOKEN|Maximum size of the prompt|Number|2000|Any value between 50 and 5000<br>|
MODEL|choose langage model|Text|CLAUDE_SONNET_4_5_20250929|CLAUDE_OPUS_4_6<br>CLAUDE_SONNET_4_6<br>CLAUDE_OPUS_4_5_20251101<br>CLAUDE_SONNET_4_5_20250929<br>CLAUDE_HAIKU_4_5_20251001<br>CLAUDE_OPUS_4_1_20250805<br>CLAUDE_OPUS_4_20250514<br>CLAUDE_SONNET_4_20250514<br>CLAUDE_3_HAIKU_20240307<br>|


# Configure the authenticator

API_KEY

