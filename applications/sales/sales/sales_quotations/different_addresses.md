> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/sales_quotations/different_addresses.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/sales_quotations/different_addresses.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/sales_quotations/different_addresses.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/sales_quotations/different_addresses.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/sales_quotations/different_addresses.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/sales_quotations/different_addresses.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/sales_quotations/different_addresses.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/sales_quotations/different_addresses.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/sales_quotations/different_addresses.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/sales_quotations/different_addresses.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/sales_quotations/different_addresses.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/sales_quotations/different_addresses.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/sales_quotations/different_addresses.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/sales_quotations/different_addresses.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/sales_quotations/different_addresses.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/sales_quotations/different_addresses.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/sales_quotations/different_addresses.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/sales_quotations/different_addresses.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/sales_quotations/different_addresses.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/sales_quotations/different_addresses.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/sales_quotations/different_addresses.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](orders_and_variants.html)|
- [previous](deadline.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Deliveries and invoices to different addresses]()

# Deliveries and invoices to different addresses[](#deliveries-and-invoices-to-different-addresses)

People and businesses often use separate addresses for billing (invoicing) and shipping (delivery) purposes. With the Odoo** Sales** app, contacts can have different specified addresses for delivery and invoicing.

## Settings[](#settings)

To properly utilize multiple addresses in Odoo, go to the Accounting app ‣ Configuration ‣ Settings, and scroll down to the Customer Invoices heading. Then, tick the Customer Addresses checkbox.

## Contact form configuration[](#contact-form-configuration)

To add multiple addresses to a contact, go to the Sales app ‣ Orders ‣ Customers, and clear any default filters from the search bar. Then, click on the desired customer to open their contact form.

Tip

 Contact forms can be accessed in the** Contacts** application, as well.

From the contact form, click the Add Contact button, which is located under the Contacts tab. This brings up the Create Contact pop-up form, in which additional addresses can be configured.

On the Create Contact pop-up form, select any of the following options:

- 

Contact: Adds another contact, such as an employee at a company, to the contact form.

- 

Invoice: Adds a default invoice address to the contact form.

- 

Delivery: Adds a default delivery address to the contact form.

- 

Other Address: Adds an alternate address to the contact form.

Once the corresponding information has been entered, click Save & Close to save the address and close the Create Contact window. To save the address and input additional contact information, click Save & New instead.

## Quotations and autopopulated addresses[](#quotations-and-autopopulated-addresses)

When a customer with invoice and delivery addresses in their contact form is added to a quotation, the Invoice Address and Delivery Address fields autopopulate with the corresponding addresses.

The Invoice Address and Delivery Address can also be edited directly from the quotation by mousing over the address and clicking the**(Internal Link)icon.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/sales_quotations/different_addresses.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](orders_and_variants.html)|
- [previous](deadline.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Deliveries and invoices to different addresses]()