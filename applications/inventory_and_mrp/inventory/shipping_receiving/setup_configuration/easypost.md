> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](envia_shipping.html)|
- [previous](dhl_credentials.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [EasyPost integration]()

# EasyPost integration[](#easypost-integration)

Set up the EasyPost delivery connector in Odoo to manage EasyPost shipments to clients directly within Odoo.

EasyPost is a service that allows users to connect with multiple carriers, like UPS, USPS, FedEx, DHL, and more. Odoo can then connect to EasyPost to purchase labels from those carriers.

To configure it, complete these steps:

- 

[Create an EasyPost account](#inventory-shipping-receiving-easypost-account).

- 

[Integrate carrier accounts if the carrier is not enabled on the EasyPost account](#inventory-shipping-receiving-integrate-easypost-carrier).

- 

[Obtain Test and Production API keys](#inventory-shipping-receiving-easypost-api-keys).

- 

[Set up the delivery method in Odoo](#inventory-shipping-receiving-easypost-method).

Upon completion, it is possible to calculate shipping costs based on package size and weight, have the charges applied directly to an EasyPost business account, and automatically print EasyPost tracking labels in Odoo.

## Account setup[](#account-setup)

To begin, go to the[ EasyPost](https://www.easypost.com)website to create or log into the company’s EasyPost business account.

Follow the website’s steps to complete registration and sign up for shipping services. Some shipping services (like USPS and DHL Express) are automatically enabled.

### Integrating other carrier accounts[](#integrating-other-carrier-accounts)

To use a different carrier, it is possible to[ enable Wallet Carrier Accounts](https://support.easypost.com/hc/en-us/articles/21336276718605-Enabling-Wallet-Carriers-Using-the-EasyPost-Dashboard)to purchase labels from EasyPost. Alternatively, if a user has their own carrier account, they can[ enable it on EasyPost](https://support.easypost.com/hc/en-us/articles/25246240687373-Bring-Your-Own-Carrier-Account-to-EasyPost). Then, after these accounts are enabled, Odoo can integrate with the EasyPost account and manage labels.

### Obtain Test and Production API keys[](#obtain-test-and-production-api-keys)

After completing the setup, create Test and Production API keys. On the EasyPost website, click the Account Settings link, then open the API Keys page.

If these API keys have not yet been created, click Add Additional API Key. Select either Production or Test. The API key is automatically created. Follow the same process to create both keys.

## Delivery method configuration[](#delivery-method-configuration)

With those necessary credentials, configure the EasyPost delivery method in Odoo by going to Inventory app ‣ Configuration ‣ Delivery Methods.

On the* Delivery Methods* page, click New.

In the Provider field, select Easypost from the drop-down menu. Doing so reveals the* Easypost Configuration* tab at the bottom of the form, where the EasyPost API keys should be entered.

For details on configuring the other fields on the delivery method, such as Delivery Product, refer to the[ Add a new delivery method](new_delivery_method.html)documentation.

Note

 To generate EasyPost shipping labels through Odoo, ensure the Integration Level option is set to Get Rate and Create Shipment.

In the* Easypost Configuration* tab, complete the following fields:

- 

Test API Key: the Test API key in the EasyPost Account Settings.

- 

Production API Key: the Production API key in the EasyPost Account Settings.

- 

Label Format: Choose PNG,PDF,ZPL, or EPL2 from the drop-down menu.

- 

Generate Return Label: Select to automatically generate a return label when validating the delivery.

Save the delivery method by clicking the**(Save manually)icon.

Click the Load your Easypost carrier accounts link under the API keys.

The* Select a carrier* pop-up window opens. Select a shipping carrier from the drop-down menu, then click Select.

After the carrier type has been selected, complete the Default Package Type and Default Service Level fields.

## Turn on the Easypost integration[](#turn-on-the-easypost-integration)

After the EasyPost connection is set up, use the smart buttons at the top of the form to publish, turn on production mode, or activate debug logging.

- 

Unpublished/Published: determines if this delivery method is available on the user’s** eCommerce** website.

- 

Test Environment/Production Environment: determines whether label creation is for testing and cancelled immediately (Test) or generating a real shipping label that is charged to the EasyPost account (Production).

- 

No Debug/Debug Requests: determines whether API requests and responses are logged in Odoo (turn on** developer mode** and go to Settings app ‣ Technical ‣ Logging).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/easypost.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](envia_shipping.html)|
- [previous](dhl_credentials.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [EasyPost integration]()