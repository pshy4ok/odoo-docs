> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals/qfpay.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](razorpay.html)|
- [previous](pine_labs.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [QFPay]()

# QFPay[](#qfpay)

QFPay is a payment service that offers payment solutions through the[ HaoJin App](https://qfpay.global/products/merchant-app/)for customer transactions with a physical terminal.

Important

- 

 QFPay payment terminals do not require an[ IoT Box](../../../../general/iot.html)to operate.

- 

QFPay terminals are exclusively for Hong Kong.

## QFPay configuration[](#qfpay-configuration)

To configure a QFPay payment terminal, follow these steps:

- 

Create a QFPay account on the[ QFPay website](https://qfpay.global/products/qfpay-pos-api/).

- 

Request the activation of[ Asynchronous Notifications](https://sdk.qfapi.com/docs/common-api/asynchronous-notification/)from QFPay.

- 

Provide the Odoo server address to QFPay, followed by`/qfpay/notify`, and copy the notification key provided by QFPay.

- 

Set up the QFPay terminal by connecting the HaoJin App to the QFPay account as instructed by QFPay, then copy the terminal’s IP address.

- 

Request a self-signed certificate from QFPay linked to the terminal’s IP address, and import it into the POS machine.

- 

Generate a POS-KEY from the HaoJin App: go to Haojin App ‣ My ‣ Settings ‣ Pos Call Up Key ‣ Reset Key. Then, copy the generated POS-KEY.

Note

- 

 The** Asynchronous Notifications** are automated messages confirming successful payments or refunds by QFPay.

- 

Write the server address as follows:`https://yourdomain.odoo.com/qfpay/notify`.

- 

If the terminal’s IP address changes, update it in the[ Odoo POS settings](../../use.html#pos-use-settings)and request a new self-signed certificate from QFPay.

- 

If a QFPay account already exists, contact` technical.support@qfpay.com` with the merchant information and server address.

Tip

 Alternatively, retrieve the POS-KEY from the[ MMS (Merchant Management System) portal](https://merchant.qfpay.global/): go to MMS portal ‣ Settings ‣ Device Settings.

## Odoo POS configuration[](#odoo-pos-configuration)

To connect the QFPay terminal with Odoo Point of Sale, follow these steps:

- 

Go to Point of Sale ‣ Configuration ‣ Settings, scroll down to the Payment Terminals section, enable the QFPay terminal, and click Save.

- 

Go to Point of Sale ‣ Configuration ‣ Payment Methods and[ create a payment method](../../payment_methods.html).

- 

Set the Journal field to Bank.

- 

Select the desired point of sale in the Point of Sale field.

- 

Set the Integration field to Terminal.

- 

Set the Integrate with field to QFPay.

- 

Paste the copied information from[ QFPay](#pos-qfpay-configuration)into the corresponding fields:

  - 

Terminal IP

  - 

 POS Key

  - 

 Notification Key
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals/qfpay.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](razorpay.html)|
- [previous](pine_labs.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [QFPay]()