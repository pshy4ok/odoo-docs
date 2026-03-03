> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/invoicing/proforma.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/invoicing/proforma.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/invoicing/proforma.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/invoicing/proforma.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/invoicing/proforma.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/invoicing/proforma.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/invoicing/proforma.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/invoicing/proforma.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/invoicing/proforma.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/invoicing/proforma.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/invoicing/proforma.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/invoicing/proforma.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/invoicing/proforma.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/invoicing/proforma.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/invoicing/proforma.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/invoicing/proforma.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/invoicing/proforma.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/invoicing/proforma.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/invoicing/proforma.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/invoicing/proforma.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/invoicing/proforma.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](time_materials.html)|
- [previous](down_payment.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Invoicing Method](../invoicing.html)»
- [Pro-forma invoices]()

# Pro-forma invoices[](#pro-forma-invoices)

A* pro-forma invoice* is an abridged or estimated invoice sent in advance of a delivery of goods. It notes the kind and quantity of goods, their value, and other important information, such as weight and transportation charges.

Pro-forma invoices are commonly used as preliminary invoices with a quotation. They are also used during importation for customs purposes. They differ from a normal invoice, in that they are* not* a demand (or request) for payment.

## Configuration[](#configuration)

In order to utilize pro-forma invoices, the* Pro-Forma Invoice* feature** must** be activated.

To enable this feature, navigate to Sales app ‣ Configuration ‣ Settings, and in the Quotations & Orders section, click the checkbox next to Pro-Forma Invoice. Then, click Save to save all changes.

## Send pro-forma invoice[](#send-pro-forma-invoice)

With the Pro-Forma Invoice feature activated, the option to send a pro-forma invoice is now available on any quotation or sales order, via the Send Pro-Forma Invoice button.

Note

 Pro-forma invoices can** not** be sent for a sales order or quotation if an invoice for a down payment has already been sent, or for a recurring subscription.

In either case, the Send Pro-Froma Invoice button does** not** appear.

However, pro-forma invoices** can** be sent for services, event registrations, courses, and/or new subscriptions. Pro-forma invoices are not limited to physical, consumable, or storable goods.

When the Send Pro-Forma Invoice button is clicked, a pop-up window appears, from which an email can be sent.

In the pop-up window, the Recipients field is auto-populated with the customer from the sales order or quotation. The Subject field and the body of the email can be modified, if necessary.

The pro-forma invoice is automatically added as an attachment to the email.

When ready, click Send, and Odoo instantly sends the email, with the attached pro-forma invoice, to the customer.

Tip

 To preview what the pro-forma invoice looks like, click on the PDF at the bottom of the email pop-up window* before* clicking Send. When clicked, the pro-forma invoice is downloaded instantly. Open that PDF to view (and review) the pro-forma invoice.

See also

[ Invoicing policies](invoicing_policy.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/invoicing/proforma.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](time_materials.html)|
- [previous](down_payment.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Invoicing Method](../invoicing.html)»
- [Pro-forma invoices]()