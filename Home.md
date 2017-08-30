Welcome to the Zao WooCommerce QuickBooks Online Integration plugin wiki!

---

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [What this plugin does](#what-this-plugin-does)
- [Initial Setup](#initial-setup)
- [QuickBooks Woo Integration Settings](#quickbooks-woo-integration-settings)
    - [Zao WooCommerce Wholesale Settings](#zao-woocommerce-wholesale-settings)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## What this plugin does

Once [setup](#quickbooks-woo-integration-settings), this plugin provides functionality for integrating with your QuickBooks Online company. Some of those features include:

* Search for and import a Product (or service) from QuickBooks.

	[![Search for and import a Product (or service) from QuickBooks.](images/search-import-product.png)](images/search-import-product.png)

* Update your connected product with data from QuickBooks, or disconnect a product.

	[![Update your connected product with data from QuickBooks, or disconnect a product.](images/quickbooks-product-buttons.png)](images/quickbooks-product-buttons.png)

* Search for and import a Customer from QuickBooks.

	[![Search for and import a Customer from QuickBooks.](images/search-import-customer.png)](images/search-import-customer.png)

* Update your connected user with data from QuickBooks, or disconnect a customer.

	[![Update your connected user with data from QuickBooks, or disconnect a customer.](images/quickbooks-user-buttons.png)](images/quickbooks-user-buttons.png)

* Generates QuickBooks invoices from orders.
	
	[![Generates QuickBooks invoices from orders.](images/quickbooks-invoice-button.png)](images/quickbooks-invoice-button.png)

* Provides [settings for Zao WooCommerce Wholesale](#zao-woocommerce-wholesale-settings) plugin integration.


## Initial Setup

In order to use the QuickBooks Online Integration, the following steps will be required:

1. If you do not have one, you will need to create an [Intuit Developer account](https://developer.intuit.com/docs/0100_quickbooks_online/0100_essentials/000100_create_an_intuit_developer_account).

1. Create a [QuickBooks App](https://developer.intuit.com/docs/0100_quickbooks_online/0100_essentials/000200_create_an_app). If you already have one, you can access them and get your API keys in your Developer dashboard. [More info](https://developer.intuit.com/docs/0100_quickbooks_online/0100_essentials/000800_manage_your_apps).

1. Install this plugin and visit the QuickBooks Online Connect plugin page. It can be found under the Settings menu. There you will find the Redirect URI you will need for the next steps.

1. Using this Redirect URI, you will need to go to the app setting page, and add it to the list. (_hint:_ For the sandbox environment, this list can include http://localhost URIs).

1. Back on the QuickBooks Online Connect plugin page, enter your [App's OAuth Keys](https://developer.intuit.com/docs/0100_quickbooks_online/0100_essentials/000300_your_first_request/0100_get_auth_tokens) also found on your app settings page.
	
	**Note:** You will use the Development Keys during testing, and leave the plugin's "Sandbox Mode" setting checked. When you are ready for production, you will uncheck that setting, and switch to the Production Keys.

1. Once you have the Keys entered, you can then connect to your QuickBooks app. You can see screenshots of this authorization process [here](https://github.com/zao-web/quickbooks-online-connect-ui#screenshots).

1. You are now able to perform QuickBooks Customer and Product searches/imports as well as configure the way Invoices are created for orders on the QuickBooks Woo Integration Settings page. This page can also be found under the Settings menu, along with the tabbled menu in any of the QuickBooks Integration pages.

## QuickBooks Woo Integration Settings

There are a few settings on this page that may be exposed depending on your site or your QuickBooks configuration. In order to create invoices from orders, The Inventory asset account, Income account, and Expense account for Items will need to be defined. If you only have one account setup in QuickBooks for each category, the settings will not display.

#### Zao WooCommerce Wholesale Settings

If you have the [Zao WooCommerce Wholesale](https://github.com/zao-web/zao-woocommerce-wholesale) plugin installed, you will have some additional settings exposed specific to the wholesale orders, products, and customers.

* **Import Customers as Wholesalers?** - [Wholesaler is a custom role](https://github.com/zao-web/zao-woocommerce-wholesale/wiki#wholesaler-user-role) introduced by the Wholesale plugin. Checking this will make sure any users imported through QuickBooks are given the wholesaler role.
* **Import Products as Wholesale?** - Determines if a [Wholesale Category](https://github.com/zao-web/zao-woocommerce-wholesale/wiki#wholesale-category) is defined for Items imported through Quickbooks.
* **Limit wholesale customers to QuickBooks customers?** - By default, the wholesaler users are **not** limited to users with connected QuickBooks customers.
* **Disable invoice creation for non-wholesale orders.** - By default, all orders will generate a corresponding QuickBooks Invoice, and auto-create an associated QuickBooks Customer from the order customer.

