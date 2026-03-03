> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/sales_quotations/get_paid_to_validate.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/sales_quotations/get_paid_to_validate.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/sales_quotations/get_paid_to_validate.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/sales_quotations/get_paid_to_validate.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](deadline.html)|
- [previous](get_signature_to_validate.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Online payment order confirmation]()

# Online payment order confirmation[](#online-payment-order-confirmation)

The Odoo* Sales* application provides customers with the ability to confirm orders, via an online payment, directly on a sales order. Once the sales order is electronically paid for by the customer, the salesperson attached to the sales order is instantly notified that the order is confirmed.

## Activate online payments[](#activate-online-payments)

In order to have customers confirm orders with an online payment, the* Online Payment* setting** must** be activated.

To activate the* Online Payment* feature, go to Sales app ‣ Configuration ‣ Settings, scroll to the Quotations & Orders heading, check the box next to the Online Payment feature, and click Save.

Beneath the Online Payment option on the* Sales* Settings page, there’s a Default Quotation Validity field. In this field, there’s the option to add a specific number of days for quotations to remain valid by default.

To enable this feature on a standard quotation, click the checkbox for the Payment feature option, located in the Online confirmation field, on the Other Info tab.

To enable this feature on a quotation template, click the checkbox for the Payment feature option, located in the Online confirmation field of the quotation template form.

## Payment providers[](#payment-providers)

After activating the Online Payment feature, a link to configure Payment Providers appears beneath it.

Clicking that link reveals a separate Payment Providers page, in which a large variety of payment providers can be enabled, customized, and published.

See also

[ Online payments](../../../finance/payment_providers.html)

## Register a payment[](#register-a-payment)

After opening quotations in their customer portal, customers can click Accept & Pay to confirm their order with an online payment.

After clicking Accept & Pay, customers are presented with Validate Order pop-up window containing different options for them to make online payments, in the Pay with section.

Note

 Odoo will** only** offer payment options on the Validate Order pop-up window that have been published and configured on the Payment Providers page.

Once the customer selects their desired method of payment, they will click the Pay button on the pop-up window to confirm the order. Odoo instantly notifies the assigned salesperson upon order confirmation with an online payment.

See also

- 

[ Quotation templates](quote_template.html)

- 

[Online signatures for order confirmations](get_signature_to_validate.html)

- 

[Online payments](../../../finance/payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/sales_quotations/get_paid_to_validate.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](deadline.html)|
- [previous](get_signature_to_validate.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Online payment order confirmation]()