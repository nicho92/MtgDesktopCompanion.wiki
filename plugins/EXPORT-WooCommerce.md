# Technical information
* File Location : $USER_HOME/.magicDeskCompanion/export/WooCommerce.conf
* Category :EXPORT
* Version :1.0
* Status : STABLE
* Need Authenticator : Yes


# Configure the plugin

| Key | Description | Type | Default Value | Allowed Values|
|------|---------------|-------|-----------------|------------------|
CATEGORY_ID|Woocommerce category id you want to import|Text|||
STOCK_MANAGEMENT|enable (or note) the stock management of the product|Boolean|true|true<br>false<br>|
DEFAULT_STATUT|select default status of the exported product|Text|private|private<br>public<br>|
BATCH_SIZE|number of items by batch if threshold is reached|Number|75|Any value between 50 and 100<br>|
CARD_LANG_DESCRIPTION|Choose lang for the card's data|Text|English||
BATCH_THRESHOLD|items threshold when api will use the batch endpoint|Number|50|Any value from 2<br>|
CATEGORY_EDITION_MAPPING|create a category for each card's set|Boolean|true|true<br>false<br>|


# Configure the authenticator

WEBSITE

CONSUMER_KEY

CONSUMER_SECRET

