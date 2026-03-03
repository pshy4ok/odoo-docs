> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals/adyen.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals/adyen.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](dpo.html)|
- [previous](../terminals.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Adyen]()

# Adyen[](#adyen)

Connecting an** Adyen payment terminal** allows you to offer a fluid payment flow to your customers and ease the work of your cashiers.

Important

- 

 Adyen payment terminals do not require an[ IoT Box](../../../../general/iot.html).

- 

Adyen terminals can be used in many countries, but not worldwide. Check the[ List of countries supported by Adyen](https://docs.adyen.com/point-of-sale/what-we-support/supported-languages/).

- 

Adyen works only with businesses processing more than**$10 million annually** or invoicing a minimum of** 1,000 transactions per month**.

See also

- 

[ List of payment methods supported by Adyen](https://docs.adyen.com/point-of-sale/what-we-support/payment-methods/)

- 

[List of Adyen terminals](https://docs.adyen.com/point-of-sale/what-we-support/select-your-terminals/)

## Configuration[](#configuration)

Start by creating your Adyen account on[ Adyen’s website](https://www.adyen.com/). Then, board your terminal following the steps described on your terminal’s screen.

See also

[ Adyen Docs - Payment terminal quickstart guides](https://docs.adyen.com/point-of-sale/user-manuals)

### Generate an Adyen API key[](#generate-an-adyen-api-key)

The** Adyen API key** is used to authenticate requests from your Adyen terminal. To generate an API key, go to your Adyen account ‣ Developers ‣ API credentials, and** create** new credentials or select** existing** ones. Click Generate an API key and save the key to paste it into the Odoo Adyen API key field at[ the payment method creation](#adyen-method-creation).

See also

- 

[ Adyen Docs - API credentials](https://docs.adyen.com/development-resources/api-credentials#generate-api-key).

### Locate the Adyen terminal identifier[](#locate-the-adyen-terminal-identifier)

The** Adyen Terminal Identifier** is the terminal’s serial number, which is used to identify the hardware.

To find this number, go to your Adyen account ‣ Point of Sale ‣ Terminals, select the terminal to link with, and save its serial number to paste it into the Odoo Adyen Terminal Identifier field at[ the payment method creation](#adyen-method-creation).

### Set the Event URLs[](#set-the-event-urls)

For Odoo to know when a payment is made, you must configure the terminal** Event URLs**. To do so,

- 

Log in to[ Adyen’s website](https://www.adyen.com/);

- 

Go to Adyen’s dashboard ‣ Point of Sale ‣ Terminals and select the connected terminal;

- 

From the terminal settings, click Integrations;

- 

Set the Switch to decrypted mode to edit this setting field as Decrypted;

- 

Click the** pencil icon** button and enter your server address, followed by`/pos_adyen/notification` in the Event URLs field;

- 

Click Save at the bottom of the screen to save changes.

### Configure the payment method[](#configure-the-payment-method)

Enable the payment terminal[ in the application settings](../../use.html#pos-use-settings)and[ create the related payment method](../../payment_methods.html). Set the journal type as Bank and select Adyen in the Use a Payment Terminal field.

Finally, fill in the mandatory fields with your[ Adyen API key](#adyen-api),[Adyen Terminal Identifier](#adyen-identifier), and Adyen Merchant Account.

Once the payment method is created, you can select it in your POS settings. To do so, go to the[ POS’ settings](../../use.html#pos-use-settings), click Edit, and add the payment method under the Payments section.

## Tips[](#tips)

Odoo Point of Sale allows tipping with an Adyen terminal. To configure this option, go to the[ POS settings](../../use.html#pos-use-settings), enable the[ Tips](../../restaurant.html#pos-restaurant-tips)and the Add tip through payment terminal (Adyen)settings, then click Save.

To process tips with an Adyen terminal, follow these steps:

- 

Go to the relevant POS and[ process an order](../../restaurant.html#pos-restaurant-orders).

- 

Click[ Payment](../../restaurant.html#pos-restaurant-bills-payment)and select the[ relevant payment method](#adyen-method-creation). The Adyen terminal displays the transaction and suggests adding tips.

- 

Add a tip amount on the terminal and validate.

- 

In Odoo POS, click** Tip, enter the tip amount, and click Ok.

- 

Click Close Tab to validate the payment and the tip.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals/adyen.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](dpo.html)|
- [previous](../terminals.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Adyen]()