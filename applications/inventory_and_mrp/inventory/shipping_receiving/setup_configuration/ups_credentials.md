> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](zebra.html)|
- [previous](starshipit_shipping.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [UPS integration]()

# UPS integration[](#ups-integration)

UPS is a shipping carrier service that integrates with Odoo to coordinate shipping to all regions. Once integrated, users can create shipping methods that estimate shipping costs and[ generate labels](labels.html).

See also

[ Third-party shipping carriers](third_party_shipper.html)

To set up the UPS shipping connector in Odoo, complete these steps:

- 

Create a UPS account to get[ account number](#inventory-shipping-receiving-ups-account-number)

- 

Create UPS developer account to get[ client credentials](#inventory-shipping-receiving-ups-client-id)

- 

Set up shipping method in Odoo

 Warning

 When configuring a shipping method to use UPS, make sure the Provider is set to UPS,**NOT** UPS Legacy.

If shipping methods currently exist with the Provider set to UPS Legacy, archive them, and create new shipping methods using UPS, instead.

## UPS account setup[](#ups-account-setup)

To get started, go to the[ UPS website](https://www.ups.com)and click the Log In button in the top-right corner to log in or create a UPS account.

After logging in, click the profile icon in the top-right corner, and select Accounts and Payment from the drop-down menu.

On the Accounts and Payment Options page, two accounts must be configured: an Odoo shipment account and a payment card.

### Shipping account[](#shipping-account)

To add an Odoo shipment account, select Add New Account from the Add a Payment Method drop-down menu, and click Add.

On the next screen, labeled Open a Shipping Account, complete the forms to configure the shipping account type (e.g.Business) and if any regulated items will be shipped. Then finish the remaining three steps in the wizard to Add Addresses,Verify Identity, and Explore Discounts, with the last option being optional.

When complete, submit the application on the last page of the wizard to finish setting up the shipping account.

### Get account number[](#get-account-number)

With the shipping account set up, the UPS Account Number becomes available. To access it, navigate to Profile ‣ Accounts and Payment and refer to the shipping account’s Number field.

### Payment card[](#payment-card)

Navigate back to the Accounts and Payments page and select the Add Payment Card option from the Add a Payment Method drop-down menu. Then, complete the form to add the credit card information.

## UPS developer account setup[](#ups-developer-account-setup)

Next, log into the[ UPS developer account](http://developer.ups.com/)to generate the developer key. To begin, click the profile icon in the top-right corner, and choose the Apps option from the drop-down menu.

### Add app[](#add-app)

Then, click the Add Apps button to begin filling out the form. In the I need API credentials because *field, select I want to integrate UPS technology into my business.

Under the next label,Choose an account to associate with these credentials. *, select Add existing account from the drop-down menu in the corresponding field, and then select the[ account number](#inventory-shipping-receiving-ups-account-number)linked to the UPS account created in the previous step.

Click Next, and proceed to the Add App form, and fill out the fields:

- 

App Name: Type the name to identify the app by.

- 

Callback URL: Type the URL of the Odoo database, in the format:`https://databaseName.odoo.com`. Do** not** include` www` in the URL.

In the Add Products section on the right, search for and click the+ (plus)icon to add the following products to the app:

- 

Authorization (O Auth): Used to generate the authorization token to request information from the UPS API.

- 

Address Validation: Validates addresses at the street level in the United States and Puerto Rico.

- 

Locator: Enables search for UPS shipping locations based on type and available services.

- 

Paperless Documents: Enables the upload of document images to link to shipments.

- 

Shipping: Enables UPS shipping services, such as preparing packages for shipment, managing returns, and cancelling scheduled shipments.

- 

Rating: Compare delivery services and shipping rates.

Finally, click Save and accept UPS’s terms and conditions.

See also

[ UPS API Catalog](https://developer.ups.com/catalog?loc=en_US)

### Client ID and Client Secret[](#client-id-and-client-secret)

With the new app created, in the Profile ‣ My Apps ‣ App page, select the app from the Credentials section to view the UPS credentials.

In the Credentials section, copy the Client ID and Client Secret key.

## Setup in Odoo[](#setup-in-odoo)

With the credentials obtained, configure the UPS shipping method in Odoo by going to Inventory app ‣ Configuration ‣ Shipping Methods.

On the Shipping Methods page, click the New button.

Note

 For existing UPS shipping methods whose Provider is UPS Legacy, archive it and create a new shipping method using UPS.

In the Provider field, select UPS. Doing so reveals the UPS Configuration tab, where various fields must be entered. For details instructions on configuring the other fields on the shipping method, refer to the[ Configure third-party carrier](third_party_shipper.html)documentation.

In the UPS Configuration tab, complete the following fields:

- 

UPS Account Number: (*required*) Get the[ account number](#inventory-shipping-receiving-ups-account-number)from the UPS portal.

- 

UPS Client ID: (*required*) Get the[ Client ID](#inventory-shipping-receiving-ups-client-id)from the UPS developer website.

- 

UPS Client Secret: (*required*) Get the[ Client Secret](#inventory-shipping-receiving-ups-client-id)key from the UPS developer website.

- 

UPS Service Type: Select from the drop-down menu the type of shipping service.

- 

UPS Package Type: (*required*) Select from the drop-down menu the[ package type](../../product_management/configure/package.html)that is supported for the shipping service.

- 

Package Weight Unit: The unit of measure for the package weight.

- 

Package Size Unit: The unit of measure for the package dimensions.

- 

Label Format: Choose the label format shipping labels:PDF,ZPL,EPL, or SPL.

In the Options section, the following features are available:

- 

Bill My Account: Charge the user’s UPS account for shipping in the* eCommerce* app.

- 

Collect on Delivery: Collect payment from customers for shipping after the shipment is delivered.

- 

Generate Return Label: Print the return label for the order after the delivery order is validated.

- 

Duties paid by: Select whether duties or other fees are charged to the Sender or Recipient of the order.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/ups_credentials.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](zebra.html)|
- [previous](starshipit_shipping.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [UPS integration]()