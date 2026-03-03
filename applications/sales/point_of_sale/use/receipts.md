> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/use/receipts.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/use/receipts.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/use/receipts.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/use/receipts.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/use/receipts.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/use/receipts.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/use/receipts.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/use/receipts.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/use/receipts.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/use/receipts.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/use/receipts.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/use/receipts.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/use/receipts.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/use/receipts.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/use/receipts.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/use/receipts.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/use/receipts.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/use/receipts.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/use/receipts.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/use/receipts.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/use/receipts.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](pos_invoices.html)|
- [previous](../use.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Use](../use.html)»
- [Receipts]()

# Receipts[](#receipts)
 | 

POS receipts display the following elements:

- 

The company logo

- 

 The receipt and order number

- 

 The customizable header and footer

- 

 The name of the cashier and the customer (provided a customer was[ set for the order](../use.html#pos-use-customers))

- 

The complete order, discounts, prices, and used payment methods

- 

 Optionally, a QR code or URL link for customers to generate[ invoices](pos_invoices.html)
 | 

To set up POS receipts, navigate to the[ POS settings](../use.html#pos-use-settings)and scroll down to the Bills & Receipts section.

- 

To customize the header and footer, activate the Header & Footer setting and fill in both fields with the information to be printed on the receipts.

- 

To print receipts automatically once a payment is registered, enable the Automatic Receipt Printing setting.

- 

To print receipts that don’t display product prices, enable the Basic Receipt setting.

- 

Receipts can be sent by email by default, but also by SMS or through WhatsApp. To do so, activate the SMS Enabled or WhatsApp Enabled option(s).

Note

 The WhatsApp Enabled setting is only available if the WhatsApp Messaging module is[ installed](../../../general/apps_modules.html#general-install).

See also

- 

[ Bills and payment](../restaurant.html#pos-restaurant-bills)

- 

[Invoices](pos_invoices.html)

- 

[ePOS printers](../configuration/epos_printers.html)

## Reprint a receipt[](#reprint-a-receipt)

To reprint a receipt, navigate to the[ POS interface](../use.html#pos-use-open-register), click Orders, open the dropdown selection menu next to the search bar, and change the default All active orders filter to Paid. Then, select the order and click Print Receipt.

Tip

 Filter the list of orders using the search bar: type in your reference and select Receipt Number,Date, or Customer.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/use/receipts.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](pos_invoices.html)|
- [previous](../use.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Use](../use.html)»
- [Receipts]()