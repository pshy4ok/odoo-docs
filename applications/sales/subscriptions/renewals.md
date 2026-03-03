> Source: https://www.odoo.com/documentation/19.0/applications/sales/subscriptions/renewals.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/subscriptions/renewals.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/subscriptions/renewals.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/subscriptions/renewals.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/subscriptions/renewals.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/subscriptions/renewals.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/subscriptions/renewals.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/subscriptions/renewals.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/subscriptions/renewals.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/subscriptions/renewals.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/subscriptions/renewals.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/subscriptions/renewals.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/subscriptions/renewals.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/subscriptions/renewals.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/subscriptions/renewals.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/subscriptions/renewals.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/subscriptions/renewals.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/subscriptions/renewals.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/subscriptions/renewals.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/subscriptions/renewals.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/subscriptions/renewals.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](closing.html)|
- [previous](upselling.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Subscriptions](../subscriptions.html)»
- [Renew subscriptions]()

# Renew subscriptions[](#renew-subscriptions)

Subscription renewal is the process customers follow when they willingly choose to continue a subscription product or service. Subscribers go through the renewal process at different intervals – weekly, monthly, annually, etc. – depending on the duration of the agreed-upon contract. Most companies that offer subscriptions prefer to automate the renewal process for customers. However, manual subscription renewals are still used in some cases.

With the Odoo** Subscriptions** application, a company can manage all of its subscriptions in one place. Renewals can be processed automatically or manually, include additional products or upsells per renewal order, and be filtered in batch views to locate customers who need to renew their subscriptions.

## Create a renewal manually[](#create-a-renewal-manually)

In order to create a renewal quotation, there are certain prerequisites that a subscription must meet.

- 

A quotation with a subscription product must be confirmed.

- 

A configured* recurring plan* must be selected.

- 

Payment from the customer for the initial subscription must be invoiced and registered.

To check if an existing subscription quotation meets the prerequisites, navigate to Subscriptions app ‣ Subscriptions ‣ Quotations and select the desired quotation from the list. Properly configured subscriptions show as being in the Sales Order stage, have an In Progress tag, and have the Renew button in the row of buttons directly above the order form.

When the Renew button is clicked, Odoo instantly presents a new renewal quotation, complete with a Renewal Quotation tag. Important reference information like the start date and next invoice date are automatically added to the renewal quotation’s chatter.

From here, follow the standard sales flow to[ confirm the quotation](../sales/sales_quotations/create_quotations.html#sales-sales-quotations-send-and-confirm),[invoice the order](../sales/invoicing/invoicing_policy.html), and[ register payment](../../finance/accounting/payments.html#finance-accounting-register-payment-invoice-bill).

Once the renewal quotation is confirmed, it becomes a sales order and a** Sales History smart button appears at the top of the page. When the** Sales History smart button is clicked, Odoo loads a new page showcasing the different sales orders attached to this subscription, along with their individual Subscription Status.

See also

- 

[ Subscriptions](../subscriptions.html)

- 

[Create quotations](../sales/sales_quotations/create_quotations.html)

- 

[Online payment order confirmation](../sales/sales_quotations/get_paid_to_validate.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/subscriptions/renewals.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](closing.html)|
- [previous](upselling.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Subscriptions](../subscriptions.html)»
- [Renew subscriptions]()