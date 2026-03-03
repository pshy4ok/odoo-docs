> Source: https://www.odoo.com/documentation/19.0/applications/sales/subscriptions/automatic_payments.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/subscriptions/automatic_payments.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/subscriptions/automatic_payments.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/subscriptions/automatic_payments.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/subscriptions/automatic_payments.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/subscriptions/automatic_payments.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/subscriptions/automatic_payments.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/subscriptions/automatic_payments.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/subscriptions/automatic_payments.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/subscriptions/automatic_payments.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/subscriptions/automatic_payments.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/subscriptions/automatic_payments.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/subscriptions/automatic_payments.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/subscriptions/automatic_payments.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/subscriptions/automatic_payments.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/subscriptions/automatic_payments.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/subscriptions/automatic_payments.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/subscriptions/automatic_payments.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/subscriptions/automatic_payments.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/subscriptions/automatic_payments.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/subscriptions/automatic_payments.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](subscriptions_deliveries.html)|
- [previous](reports.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Subscriptions](../subscriptions.html)»
- [Subscriptions and automatic payments]()

# Subscriptions and automatic payments[](#subscriptions-and-automatic-payments)

By default, the** Subscriptions** app will automatically generate quotations and invoices for customers, but it can also support automatic payments. Setting up automatic payments requires additional configuration, including choosing an automatic payment provider and either setting up a customer portal or an** eCommerce** website. Here’s an overview of how to get started.

## Setting up a payment processor that supports automatic payments[](#setting-up-a-payment-processor-that-supports-automatic-payments)

Setting up automatic recurring payments requires using a payment provider that supports tokenization. Tokenization lets customers save their payment details, such as credit card or banking account information, for automatic billing. The following payment providers support tokenization:

- 

[Adyen](../../finance/payment_providers/adyen.html)

- 

[Authorize.net](../../finance/payment_providers/authorize.html)

- 

[Flutterwave](../../finance/payment_providers/flutterwave.html)

- 

[Razorpay](../../finance/payment_providers/razorpay.html)

- 

[Stripe](../../finance/payment_providers/stripe.html)

- 

[Xendit](../../finance/payment_providers/xendit.html)

Here are the steps to setting up automatic payments.

- 

Choose a payment provider that supports tokenization.

- 

Follow the provider’s own setup guide to create an account and begin configuring their API credentials in Odoo.

- 

[Enable](../../finance/payment_providers.html#payment-providers-add-new)the payment provider.

- 

[Configure the payment methods](../../finance/payment_providers.html#payment-providers-payment-methods)for the chosen payment provider.

- 

[Configure the tokenization](../../finance/payment_providers.html#payment-providers-tokenization)for the chosen payment provider.

## How customers can set up automatic payments[](#how-customers-can-set-up-automatic-payments)

Once these steps are complete, payment providers will be able to create tokens with customers’ saved payment details during the checkout process. Saved payment details can then be used for future online or recurring subscription charges. Customers can also log into their[ customer portal](../../general/users/user_portals.html)and enter their payment information there.

Some payment providers will automatically save customers’ payment information as part of the checkout process. Others will give them the option to save their information for future payments. If customers choose not to save their payment information, they will not be able to make automatic payments.

Important

 Building an** eCommerce** website requires the[ Website](../../websites/website.html)app.

## What happens if an automatic payment fails?[](#what-happens-if-an-automatic-payment-fails)

When an automatic payment fails, the sales order is updated with:

- 

a Payment Failure tag

- 

 the Contract in exception checkbox ticked (in the Subscription section of the Other Info tab).

Being marked Contract in exception prevents scheduled actions from running, which keeps the system from accidentally double-charging the customer if the automatic payment actually went through. Because the status of the payment failed to register with the system, users must manually check if the payment has been made before automatic payments and other scheduled actions can resume.

To do this, navigate to Subscriptions app ‣ Subscriptions ‣ Quotations. Click into the desired subscription, then check the Chatter to see if the payment was made.

If the payment* was not* made, first enter[ developer mode](../../general/developer_mode.html). Then, click the Other Info tab, and untick the checkbox next to Contract in exception. Reload the sales order and confirm that the Payment Failure tag is gone.

If the payment* was* made, a new invoice must be made and posted manually. This automatically updates the next invoice date of the subscription. Once the invoice is created, enter[ developer mode](../../general/developer_mode.html)and navigate to the new sales order. Click the Other Info tab, and untick the checkbox next to Contract in exception. Reload the sales order and confirm that the Payment Failure tag is gone.

The Contract in exception option selected with the Payment Failure tag shown.

In both cases, once the Contract in exception checkbox is no longer ticked, Odoo handles renewals automatically again. If the subscription remains in Payment Failure, it is ignored by Odoo until the sales order is closed.

See also

- 

[ Online payments](../../finance/payment_providers.html)

- 

[User portals](../../general/users/user_portals.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/subscriptions/automatic_payments.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](subscriptions_deliveries.html)|
- [previous](reports.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Subscriptions](../subscriptions.html)»
- [Subscriptions and automatic payments]()