> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals/viva_com.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](worldline.html)|
- [previous](tyro.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Viva.com]()

# Viva.com[](#viva-com)

**Viva.com** is a payment service that offers payment solutions through the** viva.com Terminal** app for[ physical](../terminals.html)and virtual terminals.

Note

- 

 Viva.com payment terminals do not require an[ IoT Box](../../../../general/iot.html)to operate.

- 

[Many European countries](https://developer.viva.com/about-viva/)support the use of Viva.com payment terminals.

- 

The viva.com Terminal app turns a smartphone with an NFC chip into a[ payment terminal](https://www.viva.com/en-gb/blog/tap-on-phone-turn-your-phone-into-a-mobile-card-reader).

Important

 Odoo only supports the Euro currency with viva.com.

See also

- 

[ List of supported terminals](https://www.vivawallet.com/shop/terminals/terminals-4)

- 

[List of supported payment methods](https://developer.viva.com/payment-methods/)

## Viva.com configuration[](#viva-com-configuration)

To configure a viva.com terminal, go to the[ Viva.com website](https://www.viva.com), create an account, and then follow these steps:

- 

On the viva.com dashboard, go to Settings ‣ API Access ‣ General.

- 

Copy the[ Merchant ID and API key](https://developer.viva.com/getting-started/find-your-account-credentials/merchant-id-and-api-key/).

- 

Copy the[ Client ID and the generated Client secret (POS API credentials)](https://developer.viva.com/getting-started/find-your-account-credentials/pos-apis-credentials/).

- 

Download the viva.com Terminal app on a device, then generate and copy the[ activation code](https://euhelp.viva.com/en/articles/5316775-how-do-i-activate-the-viva-com-terminal).

- 

On the viva.com dashboard, go to Sales ‣ Sales Transactions ‣ Physical Payments ‣ Card Terminals.

- 

Create a new[ card terminal and paste the activation code](https://euhelp.viva.com/en/articles/5316775-how-do-i-activate-the-viva-com-terminal).

- 

Copy the Terminal ID generated by the terminal activation.

Warning

 The POS API credentials are only displayed once. Make sure to keep a copy to secure them.

Note

- 

 The POS API credentials are for APIs that use Basic Authentication, including those for Android and iOS POS activation and the[ Cloud Terminal API](https://developer.viva.com/apis-for-point-of-sale/card-terminals-devices/rest-api/).

## Odoo POS configuration[](#odoo-pos-configuration)

To connect the viva.com terminal with Odoo Point of Sale, follow these steps:

- 

Go to Point of Sale ‣ Configuration ‣ Settings, scroll down to the Payment Terminals section, enable the Viva.com terminal, and click Save.

- 

Go to Point of Sale ‣ Configuration ‣ Payment Methods and[ create a payment method](../../payment_methods.html).

- 

Set the Journal field to Bank.

- 

Select the desired point of sale in the Point of Sale field.

- 

Set the Integration field to Terminal.

- 

Set the Integrate with field to Viva.com.

- 

Paste the copied information from[ viva.com](#viva-configuration)into the corresponding fields:

  - 

Merchant ID

  - 

 API Key

  - 

 Client ID

  - 

 Client secret

  - 

 Terminal ID

- 

 Save the form and copy the generated webhook URL from the Viva Com Webhook Endpoint field.

- 

Go to the[ viva.com](#viva-configuration)account and paste the webhook URL into the[ corresponding field](https://developer.viva.com/webhooks-for-payments/transaction-payment-created/).

- 

Click Save.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals/viva_com.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](worldline.html)|
- [previous](tyro.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Viva.com]()