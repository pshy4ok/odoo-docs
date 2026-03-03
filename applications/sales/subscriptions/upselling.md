> Source: https://www.odoo.com/documentation/19.0/applications/sales/subscriptions/upselling.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/subscriptions/upselling.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/subscriptions/upselling.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/subscriptions/upselling.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/subscriptions/upselling.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/subscriptions/upselling.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/subscriptions/upselling.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/subscriptions/upselling.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/subscriptions/upselling.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/subscriptions/upselling.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/subscriptions/upselling.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/subscriptions/upselling.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/subscriptions/upselling.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/subscriptions/upselling.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/subscriptions/upselling.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/subscriptions/upselling.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/subscriptions/upselling.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/subscriptions/upselling.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/subscriptions/upselling.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/subscriptions/upselling.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/subscriptions/upselling.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](renewals.html)|
- [previous](ecommerce.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Subscriptions](../subscriptions.html)»
- [Upsell subscriptions]()

# Upsell subscriptions[](#upsell-subscriptions)

Subscriptions are recurrent, and go on indefinitely. As time passes, customers may want to modify them. With that in mind, it’s imperative to have the ability to adapt prices, or change quantities, to accommodate any need. That’s where the opportunity to upsell a subscription can come into play.

Upselling may prove beneficial to the following customer types:

- *Loyal Customers*
 These are customers who already trust the company/brand, and because they have established a pattern of paying for products/services, there’s more confidence behind the attempt to sell them a more expensive product/service.

- *New Customers*
 For brand new customers unfamiliar with the company/brand, a new, attractive tactic must be employed to entice them to purchase a more expensive product/service.

In these instances, discounts can be useful. Typically, subscriptions end after a certain period of time.

So, if these more expensive products/services are offered to new customers at a discount, it can result in a sale, while establishing a strong sense of trust between the customer and the company/brand. In turn, this can increase customer retention, as they’ll grow more comfortable and trustworthy over time.

## Discount configuration[](#discount-configuration)

In order to have the ability to upsell a subscription to a new customer, with the aid of a discount, the* Discounts* feature** must** be activated.

To activate the* Discounts* feature, navigate to Sales app ‣ Configuration ‣ Settings, scroll to the Pricing section, and tick the checkbox beside Discounts. Then, click Save.

With that feature activated, the ability to grant discounts on sales order lines.

### Upsell subscriptions[](#id1)

Before upselling a subscription, check out our documentation on how to[ Create a quotation](../subscriptions.html)using subscription products.

When a quotation with a subscription is confirmed, it officially becomes a sales order, and a new subscription is created in the Odoo* Subscriptions* application.

Note

 The subscription sales order** must** be invoiced* before* an upsell can occur.

When the subscription sales order is opened, either in the* Sales* or* Subscriptions* application, the ability to upsell that subscription is available, via the Upsell button at the top of the sales order.

When the Upsell button is clicked, a new quotation form appears, with an Upsell status banner in the upper-right corner. The initial subscription product is already in the Order Lines tab.

There is also a warning reminding the user that the recurring products are discounted, according to the prorated period of time, located beneath the initial subscription product in the Order Lines tab.

Important

 The prorated amount is** only** applied to* Service* product types. It is** not** applied to* Consumable* or* Storable* product types, even if the message appears.

From this new upsell quotation form, add new subscription products in the Order Lines tab, by clicking Add a product, and selecting the desired subscription product.

Once the desired upsell subscription product(s) have been added, it can be sent to the customer for approval by clicking the Send by Email button.

Important

 When the quotation is confirmed by the customer, the upsell products are added to the initial subscription. Quotation prices are then prorated to the remaining time of the current invoicing period.

Note

 Before sending the new quotation to the customer, the unit price, taxes, and even discount can be applied.

Once the customer approves, click the Confirm button on the quotation, making it a sales order. When that’s clicked, a Sales History smart button appears, displaying how many sales orders are attached to this initial subscription order.

When the Sales History smart button is clicked, Odoo reveals a separate page containing a list of the related sales orders, clearly showcasing their individual Subscription Status.

See also

- 

[ Subscriptions](../subscriptions.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/subscriptions/upselling.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](renewals.html)|
- [previous](ecommerce.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Subscriptions](../subscriptions.html)»
- [Upsell subscriptions]()