> Source: https://www.odoo.com/documentation/19.0/applications/sales/subscriptions/closing.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/subscriptions/closing.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/subscriptions/closing.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/subscriptions/closing.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/subscriptions/closing.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/subscriptions/closing.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/subscriptions/closing.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/subscriptions/closing.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/subscriptions/closing.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/subscriptions/closing.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/subscriptions/closing.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/subscriptions/closing.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/subscriptions/closing.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/subscriptions/closing.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/subscriptions/closing.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/subscriptions/closing.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/subscriptions/closing.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/subscriptions/closing.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/subscriptions/closing.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/subscriptions/closing.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/subscriptions/closing.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](scheduled_actions.html)|
- [previous](renewals.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Subscriptions](../subscriptions.html)»
- [Close subscriptions]()

# Close subscriptions[](#close-subscriptions)

Odoo* Subscriptions* provides flexibility for businesses to decide whether customers can self-manage their subscriptions, or restrict that ability entirely.

## Configuration[](#configuration)

Start by navigating to Subscriptions app ‣ Configuration ‣ Recurring Plans. From there, either create a new plan by clicking New or select an existing one to modify it.

Once on the Recurring Plans form, enable the Closable option, in the Self-Service section, to allow customers to close their own subscriptions using the customer portal.

## Close a subscription[](#close-a-subscription)

### Administrator view[](#administrator-view)

After a quotation for a subscription product has been confirmed, it becomes a sales order, and the subscription status changes to In Progress.

At that point, the ability to close the subscription becomes available, via the Close button at the top of the subscription order, near the row that contains In Progress and other stages. This option is also available after the order has been invoiced and the payment has been registered.

Clicking the Close button prompts a Close Reason pop-up window to appear, allowing administrators to input the reason for closing the subscription, or choose from the drop-down menu of options in the Reason field.

When the desired Reason is entered, click the Submit button.

Clicking Submit on the Close Reason pop-up window updates the subscription sales order to show Churned status tag, along with the specified Close Reason.

That same close reason can be found in the* Chatter* of the sales order, as well.

### Customer view[](#customer-view)

Note

 As an administrator, the ability to visualize what customers see when managing their subscriptions is accessible via the Preview button, located at the top of the subscription sales order.

From the customer’s point of view, in the customer portal, the Close Subscription button is located on the left side of the sales order.

When the customer clicks the Close Subscription button, a Close Subscription pop-up window appears, in which the customer has to choose from a select list of reasons why they are choosing to close the subscription.

Note

 Customers can* only* chose a pre-configured reason why the subscription is being closed. They can* not* enter a custom reason from the customer portal. These selections can be adjusted by navigating to Subscriptions ‣ Configuration ‣ Close Reasons.

Once the customer has chosen a close reason, they would click the Submit button on the pop-up window.

Upon closure, the subscription order in the customer portal is tagged as Closed.

In addition, the specified Close Reason appears on the subscription order in the* Subscriptions* app in the backend (Administrator’s view).

See also

- 

[ Subscriptions](../subscriptions.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/subscriptions/closing.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](scheduled_actions.html)|
- [previous](renewals.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Subscriptions](../subscriptions.html)»
- [Close subscriptions]()