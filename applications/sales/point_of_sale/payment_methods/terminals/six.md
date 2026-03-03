> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals/six.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals/six.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals/six.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals/six.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](stripe.html)|
- [previous](razorpay.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [SIX]()

# SIX[](#six)

Connecting a SIX payment terminal allows you to offer a fluid payment flow to your customers and ease the work of your cashiers.

Warning

 Although Worldline has acquired SIX Payment Services and both entities utilize Yomani payment terminals, their firmware differs. Terminals supplied by Worldline are, therefore, incompatible with this integration.

## Configuration[](#configuration)

### Prerequisites[](#prerequisites)

- 

Install the POS IoT Six module:[Activate the POS IoT Six module module](../../../../general/apps_modules.html)to enable the payment terminal.

Note

 This module replaces the** POS Six** module.

- 

Connect an IoT system:[A Raspberry Pi or a virtual IoT system (for Windows OS only)](../../../../general/iot/connect.html)is required to connect a SIX payment terminal to Odoo.

### Configure the payment method[](#configure-the-payment-method)

- 

Enable the payment terminal[ in the application settings](../../use.html#pos-use-settings)and[ create a payment method for SIX terminals](../../payment_methods.html).

- 

Set the journal type as Bank.

- 

Fill in the Outstanding Account field.

- 

Select Terminal in the Integration field.

- 

Select SIX IOT in the Integrate with field.

- 

Click Setup Six Terminal.

In the modal window,

- 

Click the IoT Box field and select the IoT system from the dropdown menu.

- 

Enter the Six Terminal ID (TID)provided by SIX.

- 

Select the Terminal Device from dropdown menu.

- 

Finally, click Add Terminal.

Note

 Ensure the SIX terminal is online and connected to the same network as the IoT system.

### Link the payment method to a POS[](#link-the-payment-method-to-a-pos)

Once the payment method is created, it can be selected in the POS settings. To do so,

- 

Go to the[ POS’ settings](../../use.html#pos-use-settings).

- 

Add the payment method under the Payment methods field within the Payment section.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals/six.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](stripe.html)|
- [previous](razorpay.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [SIX]()