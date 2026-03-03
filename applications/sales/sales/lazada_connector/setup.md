> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/lazada_connector/setup.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/lazada_connector/setup.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/lazada_connector/setup.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/lazada_connector/setup.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/lazada_connector/setup.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/lazada_connector/setup.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/lazada_connector/setup.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/lazada_connector/setup.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/lazada_connector/setup.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/lazada_connector/setup.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/lazada_connector/setup.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/lazada_connector/setup.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/lazada_connector/setup.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/lazada_connector/setup.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/lazada_connector/setup.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/lazada_connector/setup.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/lazada_connector/setup.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/lazada_connector/setup.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/lazada_connector/setup.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/lazada_connector/setup.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/lazada_connector/setup.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](manage.html)|
- [previous](features.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Lazada Connector](../lazada_connector.html)»
- [Lazada Connector Configuration]()

# Lazada Connector Configuration[](#lazada-connector-configuration)

This guide explains how to set up the** Lazada Connector** in Odoo to integrate your Lazada Seller account(s) and manage multiple marketplaces efficiently in Southeast Asia. Follow these steps to configure your account, synchronize your product catalog, and prepare your shop for go-live.

## Prerequisites[](#prerequisites)

Before configuring the** Lazada Connector**, ensure you have:

- 

A Lazada Seller account (Personal Self-Developed or Enterprise Self-Developed).

- 

A valid email address and phone number for verification.

- 

A digital copy of your business license (for Enterprise Self-Developed accounts).

- 

A brief description of your integration purpose (e.g., “Connecting Odoo ERP to our Lazada store for order and inventory synchronization”).

Note

 The* Lazada Open Platform* account for API access is separate from your* Lazada Seller account*.

## Create a Lazada Open Platform Account[](#create-a-lazada-open-platform-account)

- 

Navigate to Lazada Open Platform: Go to[ https://open.lazada.com/](https://open.lazada.com/)and click Create Account or Sign Up.

- 

Select Account Type: Choose either:

  - 

Personal Self-Developed: For individuals without a business license.

  - 

Enterprise Self-Developed: For businesses with a registered license.

Important

 Do** not** select other service provider types, as they are not applicable for Odoo integration.

- 

Complete Registration:

  - 

Enter your email, password, and phone number. Complete any verification steps (e.g.,OTP via SMS).

  - 

For Enterprise Self-Developed accounts, upload your business license.

  - 

Provide a brief introduction (e.g., “Integration for Odoo ERP to sync orders, inventory, and fees with Lazada”).

- 

Submit for Approval: Submit your profile details. Approval typically takes a few hours to a couple of business days. Check your registered email for confirmation or requests for additional information.

- 

Check Approval Status: If rejected, review the reason in the notification email or on the* Lazada Open Platform Console*. Edit and resubmit as needed.

Tip

 Ensure accurate profile details to avoid delays. Common issues include incorrect account type selection or missing business license documents.

## Create an App on Lazada Open Platform[](#create-an-app-on-lazada-open-platform)

To obtain the App Key and App Secret for Odoo integration:

- 

Access App Management: Log in to the[ Lazada Open Platform Console](https://open.lazada.com/), navigate to App Console,App Management, and click Create App.

- 

Select App Category: Choose Seller In-house APP.

- 

Fill Application Form:

  - 

Provide your Odoo database URL and tester account credentials (name and password).

  - 

For APP IP Address Management, select IP address(es) unavailable and enter “The application is cloud-hosted.”

- 

Submit Application: App creation takes approximately 24 hours. Once approved, note the App Key and App Secret.

## Connect Lazada Seller Account to Odoo[](#connect-lazada-seller-account-to-odoo)

- 
  - 

To connect a Lazada Seller account in Odoo, navigate to App from your Database and search for Lazada Activate.

- 

Enable Lazada Sync: In Odoo, navigate to Sales ‣ Configuration

- 

 Connect a Lazada Account:

  - 

Go to Sales ‣ Configuration ‣ Lazada ‣ Shops and click Create New Shop.

  - 

Enter a name (e.g., “Lazada Malaysia”),App Key,App Secret, and select the marketplace (e.g., Lazada.com.my).

- 

Link Account:

  - 

click Create Shop & Authorize

  - 

 Click the button to redirect to the Lazada login or consent page. Log in with your Lazada Seller account credentials and grant Odoo access.

  - 

Upon successful authorization, Odoo lists available marketplaces under the Lazada Shops tab.

- 

Manage Marketplaces:

  - 

Newly added marketplaces are automatically synchronized. To disable synchronization for specific marketplaces, remove them from the list.

  - 

Avoid synchronizing the same shop multiple times to prevent duplicate orders.

Important

 To maintain data integrity, ensure each shop is synchronized only once. If synchronization fails, try manually fetching orders before reconfiguring.

## Configure Shop Before Go-Live[](#configure-shop-before-go-live)

- 

Set Up Warehouses:

  - 

Navigate to Sales ‣ Configuration ‣ Settings ‣ Connectors ‣ Lazada Sync ‣ Lazada Accounts.

  - 

Select the Lazada account and configure the FBM Warehouse field to limit stock fetching to specific warehouses.

  - 

By default, all accounts use the same Lazada stock location. To isolate stock for a specific marketplace, create a separate account registration and assign a unique stock location.

- 

Synchronize Product Catalog:

The product catalog will be matched automatically from the first synchronization. But in case you do the following:

- 

Use the Sync Product Catalogue button in Odoo to automatically fetch active Lazada products daily.

- 

For new Odoo databases, export the Lazada catalog from* Lazada Seller Center*(including SKUs). Import into Odoo via Inventory ‣ Products ‣ Import, mapping SKUs to the Internal Reference field.

- 

For existing Odoo products, export both Lazada and Odoo catalogs, map SKUs to Internal References in a spreadsheet, and import the updated mappings back into Odoo.

Tip

 Test catalog synchronization with a small product set to verify SKU mappings before full import.

See also

- 

[ Lazada Connector Features](features.html)

- 

[Lazada Order Management](manage.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/lazada_connector/setup.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](manage.html)|
- [previous](features.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Lazada Connector](../lazada_connector.html)»
- [Lazada Connector Configuration]()