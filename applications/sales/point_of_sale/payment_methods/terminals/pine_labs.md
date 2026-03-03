> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](qfpay.html)|
- [previous](mercado_pago.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Pine Labs]()

# Pine Labs[](#pine-labs)

[Pine Labs](https://www.pinelabs.com/instore-pos-machine)offers in-store payment solutions for customer transactions through several[ physical terminals](https://www.pinelabs.com/contact-sales?tab=new&form=instorepayments).

Important

- 

 The Odoo Pine Labs module is only available for Indian companies.

- 

Pine Labs terminals accept credit/debit cards (Visa, MasterCard, and RuPay) and UPI QR codes by swiping, scanning, or tapping.

- 

When an Odoo database is hosted outside India, Pine Labs requires a proxy to operate, as its services only accept traffic from Indian IP addresses. A proxy ensures the connection is routed through India for better integration. To activate a proxy on an Odoo Online or Odoo.sh database,[reach out to Odoo support](https://www.odoo.com/help).

## Pine Labs credentials[](#pine-labs-credentials)

[Create a Pine Labs account and order at least one terminal](https://www.pinelabs.com/contact-sales?tab=new). The system then sends an email with the following credentials:

- 

Merchant ID

- 

 Store ID

- 

 Client ID

- 

 Security Token

##  Odoo configuration[](#odoo-configuration)

To enable Pine Labs in Odoo, first[ install the POS Pine Labs module](../../../../general/apps_modules.html#general-install)to make it visible in the list of payment terminals. Then, follow these steps to connect the Pine Labs terminal with Odoo Point of Sale:

- 

Go to Point of Sale ‣ Configuration ‣ Settings, scroll down to the Payment Terminals section, enable the relevant[ payment terminal](../terminals.html#pos-terminals-configuration), and click Save.

- 

Go to Point of Sale ‣ Configuration ‣ Payment Methods and[ create a payment method](../../payment_methods.html).

- 

Set the Journal field to Bank.

- 

Set the Integration field to Terminal.

- 

Set the Integrate with field to Pine Labs.

- 

Paste the copied[ credentials](#pos-pine-labs-credentials)in their corresponding fields.

- 

Select the preferred payment mode in the Pine Labs Allowed Payment Modes field and save.

- 

Go to Point of Sale ‣ Configuration ‣ Settings and add the created payment method to the Payment Methods list to use it in a POS.

- 

Click Save.

Tip

 Enable the Pine Labs Test Mode to test transaction processes with a device.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals/pine_labs.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](qfpay.html)|
- [previous](mercado_pago.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Point of Sale](../../../point_of_sale.html)»
- [Payment methods](../../payment_methods.html)»
- [Payment terminals](../terminals.html)»
- [Pine Labs]()