> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/use/pos_invoices.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/use/pos_invoices.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/use/pos_invoices.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/use/pos_invoices.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/use/pos_invoices.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/use/pos_invoices.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/use/pos_invoices.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/use/pos_invoices.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/use/pos_invoices.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/use/pos_invoices.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/use/pos_invoices.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/use/pos_invoices.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/use/pos_invoices.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/use/pos_invoices.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/use/pos_invoices.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/use/pos_invoices.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/use/pos_invoices.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/use/pos_invoices.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/use/pos_invoices.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/use/pos_invoices.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/use/pos_invoices.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../products.html)|
- [previous](receipts.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Use](../use.html)»
- [Invoices]()

# Invoices[](#invoices)

Point of Sale allows you to issue and print invoices for[ registered customers](../use.html#pos-use-customers)upon payment and retrieve all past invoiced orders.

Note

 An invoice created in a POS creates an entry into the corresponding[ accounting journal](../../../finance/accounting/get_started/cheat_sheet.html#cheat-sheet-journals)[configured in the POS settings](#pos-invoices-invoice-configuration).

## Configuration[](#configuration)

To define the default journals for a specific POS, go to the[ POS’ settings](../use.html#pos-use-settings), scroll down to the Accounting section, and select the appropriate journals for Orders and Invoices under Default Journals.

Note

 Specific journals can also be defined for each[ payment method](../payment_methods.html).

## Invoice a customer[](#invoice-a-customer)

To invoice a customer, first make sure a[ customer is set](../use.html#pos-use-customers)for the order. Then, upon[ processing the payment](../use.html#pos-use-sell), click Invoice underneath the customer’s name to issue an invoice for that order.

Select the payment method and click Validate. The invoice is automatically issued and ready to be downloaded and/or printed.

## Retrieve invoices[](#retrieve-invoices)

To retrieve the invoice of a POS order, follow these steps:

- 

Go to Point of Sale ‣ Orders ‣ Orders.

- 

Click the relevant invoiced order in the list.

- 

On the order form, click the Invoice smart button.

Tip

- 

 Invoiced orders have the Fully Invoiced Invoice Status.

- 

You can filter the list of orders to only display invoiced orders in the list: click the search bar and select the Invoiced filter.

## QR codes to generate invoices[](#qr-codes-to-generate-invoices)

Customers can also request an invoice by scanning the QR code printed on their receipt. Upon scanning, they must fill in a form with their billing information and click Get my invoice. The invoice is then generated and available for download and the order’s status is updated to Fully invoiced.

To use this feature, enable QR codes on receipts by going to Point of Sale ‣ Configuration ‣ Settings. Then, select the POS in the Point of Sale field, scroll down to the Bills & Receipts section, and enable Use QR code on ticket.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/use/pos_invoices.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../products.html)|
- [previous](receipts.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Use](../use.html)»
- [Invoices]()