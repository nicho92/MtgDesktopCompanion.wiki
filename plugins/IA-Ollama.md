# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/ia/Ollama.conf
* Category : IA
* Version : 1.11.0
* Status : BETA
* Need Authenticator : No


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
TEMPERATURE|You can think of temperature like randomness, with low value is being least random (or most deterministic) and max being most random (least deterministic)|Text|0.7|Any value between 0 and 1<br>|
LOG|enable chat model logger|Boolean|false|true<br>false<br>|
MAX_TOKEN|Maximum size of the prompt||2000|Any value between 50 and 5000<br>|
MODEL|model used for generation by Oolama|Text|llama3.1|gemma<br>gemma2<br>llama2<br>llama3<br>llama3.1<br>mistral<br>mixtral<br>deepseek-r1<br>llava<br>llava-phi3<br>neural-chat<br>codellama<br>dolphin-mixtral<br>mistral-openorca<br>llama2-uncensored<br>phi<br>phi3<br>orca-mini<br>deepseek-coder<br>dolphin-mistral<br>vicuna<br>wizard-vicuna-uncensored<br>zephyr<br>openhermes<br>qwen<br>qwen2<br>wizardcoder<br>llama2-chinese<br>tinyllama<br>phind-codellama<br>openchat<br>orca2<br>falcon<br>wizard-math<br>tinydolphin<br>nous-hermes<br>yi<br>dolphin-phi<br>starling-lm<br>starcoder<br>codeup<br>medllama2<br>stable-code<br>wizardlm-uncensored<br>bakllava<br>everythinglm<br>solar<br>stable-beluga<br>sqlcoder<br>yarn-mistral<br>nous-hermes2-mixtral<br>samantha-mistral<br>stablelm-zephyr<br>meditron<br>wizard-vicuna<br>stablelm2<br>magicoder<br>yarn-llama2<br>nous-hermes2<br>deepseek-llm<br>llama-pro<br>open-orca-platypus2<br>codebooga<br>mistrallite<br>nexusraven<br>goliath<br>nomic-bed-text<br>notux<br>alfred<br>megadolphin<br>wizardlm<br>xwinlm<br>notus<br>duckdb-nsql<br>all-minilm<br>codestral<br>|
URL|accessible url for ollama endpoint|Url|http://localhost:11434||
