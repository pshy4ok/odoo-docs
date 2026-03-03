> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/sales_quotations/get_signature_to_validate.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/sales_quotations/get_signature_to_validate.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/sales_quotations/get_signature_to_validate.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/sales_quotations/get_signature_to_validate.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](get_paid_to_validate.html)|
- [previous](optional_products.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Online signatures for order confirmations]()

# Online signatures for order confirmations[](#online-signatures-for-order-confirmations)

The Odoo** Sales** application provides customers with the ability to confirm orders, via an online signature, directly on the sales order. Once the sales order is electronically signed by the customer, the salesperson attached to the sales order is instantly notified that the order is confirmed.

## Activate online signatures[](#activate-online-signatures)

In order to have customers confirm orders with an online signature, the* Online Signature* feature** must** be activated.

To activate the* Online Signature* feature, go to Sales app ‣ Configuration ‣ Settings, scroll to the Quotations & Orders heading, and activate the Online Signature feature by checking the box beside it.

Then, click the Save button in the top-left corner.

Note

 When making a quotation template, the online signature feature is the Signature option, located in the Online confirmation field of the quotation template form.

On standard quotations, the online signature feature is the Signature option, located under the Other Info tab of the quotation form.

## Order confirmations with online signatures[](#order-confirmations-with-online-signatures)

When clients access quotations online through their customer portal, there’s a Sign & Pay button directly on the quotation.

When clicked, a Validate Order pop-up window appears. In this pop-up window, the Full Name field is auto-populated, based on the contact information in the database.

Then, customers have the option to enter an online signature with any of the following options:Auto,Draw, or Load.

Auto lets Odoo automatically generate an online signature based on the information in the Full Name field.Draw lets the customer use the cursor to create a custom signature directly on the pop-up window. And Load lets the customer upload a previously-created signature file from their computer.

After the customer has chosen any of the three previously mentioned signature options (Auto,Draw, or Load), they will click the Accept & Sign button.

When Accept & Sign is clicked, the various payment method options become available for them to choose from (if the* online payment* option applies to this quotation).

Then, when the quotation is paid and confirmed, a delivery order is automatically created (if the Odoo** Inventory** app is installed).

### View online signatures in Developer Mode[](#view-online-signatures-in-developer-mode)

Clients can view the online signature in[ developer mode](../../../general/developer_mode.html#developer-mode).

To view a online signature from a paid invoice, go to Sales app ‣ Orders ‣ Orders and select the desired sales order. A new tab,Customer Signature, is available. Click the tab to view the electronic signature as well as the Signed By and Signed On information.

See also

- 

[ Quotation templates](quote_template.html)

- 

[Online payment order confirmation](get_paid_to_validate.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/sales_quotations/get_signature_to_validate.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](get_paid_to_validate.html)|
- [previous](optional_products.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Online signatures for order confirmations]()