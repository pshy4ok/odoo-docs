> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/customer_invoices/customer_addresses.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/customer_invoices/customer_addresses.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/customer_invoices/customer_addresses.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/customer_invoices/customer_addresses.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](payment_terms.html)|
- [previous](overview.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Delivery and invoice addresses]()

# Delivery and invoice addresses[](#delivery-and-invoice-addresses)

Companies often have multiple locations, and it is common that a customer invoice should be sent to one address and the delivery should be sent to another. Odoo’s** Customer Addresses** feature is designed to handle this scenario by making it easy to specify which address to use for each case.

See also

[ Invoicing processes](overview.html)

## Configuration[](#configuration)

To specify a sales order’s invoice and delivery addresses, first go to Accounting ‣ Configuration ‣ Settings. In the Customer Invoices section, enable Customer Addresses and click Save.

On quotations and sales orders, there are now fields for Invoice Address and Delivery Address. If the customer has an invoice or delivery address listed on their[ contact record](../../../sales/sales/sales_quotations/different_addresses.html#sales-send-quotations-contact-form-config), the corresponding field uses that address, by default, but any contact’s address can be used instead.

See also

 For more information, refer to the documentation on[ Contact Form Configuration](../../../sales/sales/sales_quotations/different_addresses.html#sales-send-quotations-contact-form-config).

## Invoice and deliver to different addresses[](#invoice-and-deliver-to-different-addresses)

Delivery orders and their delivery slip reports use the address set as the Delivery Address on the sales order. By default, invoice reports show both the shipping address and the invoice address to assure the customer that the delivery is going to the correct location.

Emails also go to different addresses. The quotation and sales order are sent to the main contact’s email, as usual, but the invoice is sent to the email of the address set as the Invoice Address on the sales order.

Note

- 

 Reports, such as the delivery slip and invoice report, can be[ customized using Studio](../../../studio/pdf_reports.html).

- 

If[ Send by Post](snailmail.html)is checked when you click Send & Print, the invoice will be mailed to the invoice address.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/customer_invoices/customer_addresses.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](payment_terms.html)|
- [previous](overview.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Delivery and invoice addresses]()