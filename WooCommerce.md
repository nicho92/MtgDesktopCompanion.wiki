The WooCommerce REST API is a powerful tool for connecting your WooCommerce shop to external systems and resources. Unless you’re a developer, in most cases the integration you’re working with will only require you to generate API keys for you to enter in their system, and you’ll be connected to the external service!

This document covers the basics of using the REST API from a merchant perspective. With links to developer documentation for more advanced topics.

Developers, find the [technical documentation for the REST API on Github](https://woocommerce.github.io/woocommerce-rest-api-docs/).


Requirements
WordPress permalinks must be set to something that is easily human readable at: Settings > Permalinks.

Day and name is a great default, but anything aside from Plain should work

Permalinks
Generate API keys
The WooCommerce REST API works on a key system to control access. These keys are linked to WordPress users on your website.


To create or manage keys for a specific WordPress user:

Go to: WooCommerce > Settings > Advanced > REST API.
Note: Keys/Apps was found at WooCommerce > Settings > API > Key/Apps prior to WooCommerce 3.4.
Select Add Key. You’ll be taken to the Key Details screen.

Add a Description.
Select the User you would like to generate a key for in the dropdown.
Select a level of access for this API key:
Read access,
Write access, or;
Read/Write access.
Select Generate API Key, and WooCommerce creates API keys for that user.
Now that keys have been generated, you should see Consumer Key and Consumer Secret keys, a QRCode, and a “Revoke Key” button.
The Consumer Key and Consumer Secret may be entered in the application you’ll be connecting to using the WooCommerce REST API. The the app should also request your URL.

[Test if the API is working](https://woocommerce.com/document/woocommerce-rest-api/#test-if-the-api-is-working)
Use this [step-by-step guide](https://github.com/woocommerce/woocommerce/wiki/Getting-started-with-the-REST-API) to test whether the REST API on your site is working.

[Enable legacy REST API](https://woocommerce.com/document/woocommerce-rest-api/#enable-legacy-rest-api)
NOTE: [The Legacy REST API will move to a dedicated extension in WooCommerce 9.0](https://href.li/?https://developer.woocommerce.com/2023/10/03/the-legacy-rest-api-will-move-to-a-dedicated-extension-in-woocommerce-9-0/). Webhooks configured to use the Legacy REST API will also stop working starting with WooCommerce 9.0 unless the dedicated extension is installed.


To enable the legacy REST API within WooCommerce, go to WooCommerce > Settings > Advanced > Legacy API and tick the Enable the legacy REST API checkbox.

Note: legacy REST API was found at WooCommerce > Settings > API prior to WooCommerce 3.4.

Legacy REST API is deprecated and should be removed from WooCommerce soon, as an alternative there’s a new REST API that integrates the WordPress REST API, this is the WooCommerce current REST API and it’s also enabled by default.