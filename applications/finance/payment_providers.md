> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](payment_providers/adyen.html)|
- [previous](expenses/expenses_analysis.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Finance](../finance.html)»
- [Online payments]()

# Online payments[](#online-payments)

- [Adyen](payment_providers/adyen.html)
- [Amazon Payment Services](payment_providers/amazon_payment_services.html)
- [AsiaPay](payment_providers/asiapay.html)
- [Authorize.Net](payment_providers/authorize.html)
- [Buckaroo](payment_providers/buckaroo.html)
- [Demo](payment_providers/demo.html)
- [DPO Pay](payment_providers/dpo.html)
- [Flutterwave](payment_providers/flutterwave.html)
- [Iyzico](payment_providers/iyzico.html)
- [Mercado Pago](payment_providers/mercado_pago.html)
- [Mollie](payment_providers/mollie.html)
- [Nuvei](payment_providers/nuvei.html)
- [Paymob](payment_providers/paymob.html)
- [PayPal](payment_providers/paypal.html)
- [Razorpay](payment_providers/razorpay.html)
- [Redsys](payment_providers/redsys.html)
- [Stripe](payment_providers/stripe.html)
- [Worldline](payment_providers/worldline.html)
- [Xendit](payment_providers/xendit.html)
- [Bank payments](payment_providers/bank_payments.html)
- [In-person payments](payment_providers/inperson_payments.html)

Odoo embeds several** payment providers** that allow your customers to pay online, on their* customer portals*, or on your* eCommerce website*. They can pay sales orders, invoices, or subscriptions with recurring payments using their favorite payment methods, such as** credit cards**.

Each payment provider is linked to a list of supported[ payment methods](#payment-providers-payment-methods)that can be (de)activated based on your needs.

Note

 Odoo apps delegate the handling of sensitive information to the certified payment provider so that you don’t ever have to worry about PCI compliance. No sensitive information (such as credit card numbers) is stored on Odoo servers or Odoo databases hosted elsewhere. Instead, Odoo apps use a unique reference number for the data stored safely in the payment providers’ systems.

## Supported payment providers[](#supported-payment-providers)

To access the supported payment providers, go to Accounting ‣ Configuration ‣ Payment Providers,Website ‣ Configuration ‣ Payment Providers, or Sales ‣ Configuration ‣ Payment Providers. Click the relevant payment provider card to access and configure the related provider.

### Online payment providers[](#online-payment-providers)
 |  | 

Payment flow from
 | 

[ Tokenization](#payment-providers-tokenization)
 | 

[Manual capture](#payment-providers-manual-capture)
 | 

[Refunds](#payment-providers-refunds)
 | 

[Express checkout](#payment-providers-express-checkout)
 | 

[Adyen](payment_providers/adyen.html)
 | 

Odoo
 | 

✔
 | 

Full and partial
 | 

 Full and partial
 |  | 

[ Amazon Payment Services](payment_providers/amazon_payment_services.html)
 | 

The provider’s website
 |  |  |  |  | 

[ AsiaPay](payment_providers/asiapay.html)
 | 

The provider’s website
 |  |  |  |  | 

[ Authorize.Net](payment_providers/authorize.html)
 | 

Odoo
 | 

✔
 | 

Full only
 | 

 Full only
 |  | 

[ Buckaroo](payment_providers/buckaroo.html)
 | 

The provider’s website
 |  |  |  |  | 

[ DPO Pay](payment_providers/dpo.html)
 | 

The provider’s website
 |  |  |  |  | 

[ Flutterwave](payment_providers/flutterwave.html)
 | 

The provider’s website
 | 

✔
 |  |  |  | 

[Iyzico](payment_providers/iyzico.html)
 | 

The provider’s website
 |  |  |  |  | 

[ Mercado Pago](payment_providers/mercado_pago.html)
 | 

The provider’s website
 |  |  |  |  | 

[ Mollie](payment_providers/mollie.html)
 | 

The provider’s website
 |  |  |  |  | 

[ Nuvei](payment_providers/nuvei.html)
 | 

The provider’s website
 |  |  |  |  | 

[ Paymob](payment_providers/paymob.html)
 | 

The provider’s website
 |  |  |  |  | 

[ PayPal](payment_providers/paypal.html)
 | 

Odoo
 |  |  |  |  | 

[ Razorpay](payment_providers/razorpay.html)
 | 

Odoo
 | 

✔
 | 

Full only
 | 

 Full and partial
 |  | 

[ Redsys](payment_providers/redsys.html)
 | 

The provider’s website
 |  |  |  |  | 

[ Stripe](payment_providers/stripe.html)
 | 

Odoo
 | 

✔
 | 

Full only
 | 

 Full and partial
 | 

✔
 | 

[Worldline](payment_providers/worldline.html)
 | 

The provider’s website
 | 

✔
 |  |  |  | 

[Xendit](payment_providers/xendit.html)
 | 

Odoo or the provider’s website
 | 

✔ *
 |  |  | *

Refer to the[ Xendit documentation](payment_providers/xendit.html)for more information.

Note

- 

 Each provider has its own specific configuration flow, depending on which feature is available.

- 

Some of these online payment providers can also be added as[ bank accounts](accounting/bank.html), but this is** not** the same process as adding them as payment providers. Payment providers allow customers to pay online, and bank accounts are added and configured in the Accounting app to do a[ bank reconciliation](accounting/bank/reconciliation.html).

Tip

 In addition to the regular payment providers that integrate with an API, such as Stripe, PayPal, or Adyen, Odoo bundles the[ Demo payment provider](payment_providers/demo.html). This payment provider allows you to test business flows involving online payments. No credentials are required as the demo payments are dummy payments.

### Bank payments[](#bank-payments)

- [Wire Transfer](payment_providers/bank_payments.html#payment-providers-bank-payments-wire-transfer)
Odoo displays your payment information with a payment reference. You have to approve the payment manually once it has been received in your bank account.

- [SEPA Direct Debit](payment_providers/bank_payments.html#payment-providers-bank-payments-sdd)
Customers can make a bank transfer to register a SEPA Direct Debit mandate and allow their account to be charged directly for future payments.

### In-person payments[](#in-person-payments)

- [Pay on Site](payment_providers/inperson_payments.html#payment-providers-inperson-payments-pay-on-site)
Customers can reserve products online and pay when collecting their orders in store.

- [Cash on Delivery](payment_providers/inperson_payments.html#payment-providers-inperson-payments-cash-on-delivery)
Customers can pay for their orders upon delivery.

## Enabling a payment provider[](#enabling-a-payment-provider)

To add a new payment provider and make its related payment methods available to your customers, proceed as follows:

- 

Go to the payment provider’s website, create an account, and make sure you have the API credentials requested for third-party use. These are necessary for Odoo to communicate with the payment provider.

- 

In Odoo, navigate to the Payment providers by going to Accounting ‣ Configuration ‣ Payment Providers,Website ‣ Configuration ‣ Payment Providers, or Sales ‣ Configuration ‣ Payment Providers.

- 

Select the provider and configure the Credentials tab.

- 

Set the State field to Enabled.

Note

- 

 The fields available in the Credentials tab depend on the payment provider. Refer to the[ related documentation](#payment-providers-supported-providers)for more information.

- 

Once you have enabled the payment provider, it is automatically published on your website. If you wish to unpublish it, click the Published button. Customers cannot make payments through an unpublished provider, but they can still manage(delete and assign to a subscription)their existing tokens linked to such a provider.

### Test mode[](#test-mode)

Warning

 We recommend using the test mode on a** duplicate** or a** test** database to avoid potential issues with invoice numbering.

To try a payment provider without affecting live transactions, set the State field in the payment provider form to Test mode. Then, enter the** provider’s dedicated test or sandbox credentials** in the Credentials tab. Each payment provider has its own separate test account or environment for this purpose.

Note

 By default, the payment provider remains** unpublished** in test mode so that it’s not visible to visitors.

## Payment methods[](#payment-methods)

Each payment provider is related to a list of supported payment methods; the methods listed in the Payment methods field in the Configuration tab of the payment provider form are the ones that have been activated. To activate or deactivate a payment method for a provider, click Enable Payment Methods, then click the toggle button of the related method.

Tip

- 

 To view the complete list of supported payment methods, go to Accounting ‣ Configuration ‣ Payment Methods,Website ‣ Configuration ‣ Payment Methods, or Sales ‣ Configuration ‣ Payment Methods.

- 

Payment methods are displayed on the ecommerce website based on their sequence order. To reorder them, drag and drop the payment methods into the desired order in the Payment Methods list.

### Icons and brands[](#icons-and-brands)

The icons displayed next to the payment method on your website are either the icons of the brands activated for the payment method or, if there aren’t any, the icons of the payment methods themselves. To modify them,[access the list of payment methods](#payment-providers-payment-methods), then click the relevant one.

To modify a payment method’s icon, hover your mouse over the image in the upper-right corner of the payment method’s form and click the**(pencil) icon.

Select the Brands tab to view the brands that have been activated for the payment method. The brands and their related icons are displayed based on their sequence order; to reorder them, drag and drop them into the desired order. To modify a brand’s icon, select the brand, then, in the popup window that opens, hover the mouse over the image in the upper-right corner and click the**(pencil) icon.

### Advanced configuration[](#advanced-configuration)

To further configure payment methods, follow these steps:

- 

Activate the[ developer mode](../general/developer_mode.html#developer-mode).

- 

[Access the list of payment methods](#payment-providers-payment-methods)and click the relevant one.

- 

Go to the Configuration tab and adjust the features as needed.

Danger

- 

 Each payment method is preconfigured in a way that aligns with the payment providers’ behavior and their integration with Odoo. Any change to this configuration may result in errors and should be tested on a duplicate or test database first.

- 

Modifications to the payment method’s configuration only work to the extent of the method’s and provider’s capabilities. For example, adding[ countries](#payment-providers-currencies-countries)for a payment method only supported in one country or enabling[ tokenization](#payment-providers-tokenization)for a method linked to a provider that does not support it will not produce the intended results.

## Tokenization[](#tokenization)

[If the payment provider supports this feature](#payment-providers-online-providers), customers can save their payment method details for later. To enable this feature, go to the Configuration tab of the selected payment provider and enable Allow Saving Payment Methods.

In this case, a** payment token** is created in Odoo to be used as a payment method for subsequent payments without the customer having to enter their payment method details again. This is particularly useful for the eCommerce conversion rate and subscriptions that use recurring payments.

Tip

 To add or delete their saved payment method details, customers can click Manage payment methods in the[ customer portal](../general/users/user_portals/updating_portal_info.html#users-portal-payment-methods).

PCI DSS and Attestation of Compliance

 Odoo is not[ PCI](https://www.pcisecuritystandards.org)DSS-certified because it does not store cardholder data or process payments. Instead, it outsources tokenization and payment to[ external payment providers](#payment-providers-online-providers), which means that as an Odoo customer, you only need to complete the minimal Self-Assessment Questionnaire (SAQ) with the provider to obtain the Attestation of Compliance (AoC) and achieve PCI compliance. Odoo should not be mentioned as a payment processor or a third-party service provider in the SAQ.

## Manual capture[](#manual-capture)

[If the payment provider supports this feature](#payment-providers-online-providers), you can authorize and capture payments in two steps instead of one. To enable this feature, go to the Configuration tab of the selected payment provider and enable Capture Amount Manually.

When you authorize a payment, the funds are reserved on the customer’s payment method but not immediately charged. They are charged when you manually capture the payment later on. You can also void the authorization to cancel it and release the reserved funds. Capturing payments manually is helpful in many situations:

- 

Receive the payment confirmation and wait until the order is shipped to capture the payment.

- 

Review and verify that orders are legitimate before the payment is completed and the fulfillment process starts.

- 

Avoid potentially high refund fees for refunded payments: payment providers will not charge you for voiding an authorization.

- 

Hold a security deposit to return later, minus any deductions (e.g., in case of damages).

To capture the payment after it was authorized, go to the related sales order or invoice and click the Capture Transaction button. To release the funds, click the Void Transaction button.

Note

- 

 Some payment providers support capturing only part of the authorized amount. The remaining amount can then be either captured or voided. These providers have the value** Full and partial** in the[ table above](#payment-providers-online-providers). The providers that only support capturing or voiding the total amount have the value** Full only**.

- 

The funds are likely not reserved forever. After a certain time, they may be automatically released back to the customer’s payment method. Refer to your payment provider’s documentation for the exact reservation duration.

- 

[Adyen](payment_providers/adyen.html)and[ Stripe](payment_providers/stripe.html)allow to capture payments manually directly from their website interface.

## Refunds[](#refunds)

If your payment provider supports this feature, you can refund payments directly from Odoo. It does not need to be enabled first. To refund a customer payment, navigate to it and click the Refund button.

Note

- 

 Some payment providers support refunding only part of the amount. The remaining amount can then optionally be refunded, too. These providers have the value** Full and partial** in the[ table above](#payment-providers-online-providers). The providers that only support refunding the total amount have the value** Full only**.

- 

[Adyen](payment_providers/adyen.html)and[ Stripe](payment_providers/stripe.html)allow to refund payments directly from their website interface.

## Express checkout[](#express-checkout)

[If the payment provider supports this feature](#payment-providers-online-providers), you can allow customers to use the Google Pay and Apple Pay buttons and pay their eCommerce orders in one click. When they use one of these buttons, customers go straight from the cart to the confirmation page without filling out the contact form. They just have to validate the payment on Google’s or Apple’s payment form.

To enable this feature, go to the Configuration tab of the selected payment provider and enable Allow Express Checkout.

Note

 All prices shown on the express checkout payment form always include taxes.

## Availability[](#availability)

You can adapt the payment provider’s availability by specifying the Maximum amount allowed and modifying the Currencies and Countries in the Configuration tab.

Tip

 To display an availability report for payment providers and payment methods, and to help diagnose potential availability issues on the payment form, enable the[ Developer mode (debug mode)](../general/developer_mode.html#developer-mode), then click the**(bug) icon next to the Choose a payment method heading on the payment form. The report includes a list of enabled payment providers and payment methods, reasons for any payment providers or methods not being available, if applicable, and a list of supported providers for each payment method.

### Currencies and countries[](#currencies-and-countries)

All payment providers have a different list of available currencies and countries. They serve as a first filter during payment operations, i.e., the payment methods linked to the payment provider are not available for selection if the customer’s currency or country is not in the supported list. As there might be errors, updates, and unknowns in the lists of available currencies and countries, adding or removing a payment provider’s supported currencies or countries is possible.

Note

- 

[ Payment methods](#payment-providers-payment-methods)also have their own list of available currencies and countries that serves as another filter during payment operations.

- 

If the list of supported currencies or countries is empty, it means the list is too long to be displayed, or Odoo does not have information on that payment provider. The payment provider remains available, even though it is possible the payment will be refused at a later stage should the country or currency not be supported.

### Maximum amount[](#maximum-amount)

You can restrict the Maximum Amount that can be paid with the selected provider. Leave the field to` 0.00` to make the payment provider available regardless of the payment amount.

Important

 This feature is not intended to work on pages that allow the customer to update the payment amount, e.g., the** Donation** snippet and the** Checkout** page when paid[ shipping methods](../websites/ecommerce/shipping.html)are enabled.

## Payment journal[](#payment-journal)

A[ payment journal](accounting/bank.html)must be defined for the payment provider to record the payments on an** outstanding account**. By default, the Bank journal is added as the payment journal for all payment providers. To modify it, go to the Configuration tab of the selected payment provider and select another Payment journal.

Note

- 

 The payment journal must be a Bank journal.

- 

The same journal can be used for several payment providers.

- 

Payment journals must only be configured if the[ Invoicing or Accounting app](accounting.html)is installed.

### Accounting perspective[](#accounting-perspective)

From an accounting perspective, there are two types of online payment workflows: the payments that are directly deposited into your bank account and follow the usual[ reconciliation](accounting/bank/reconciliation.html)workflow, and those coming from third-party[ online payment providers](#payment-providers-online-providers)and require you to follow another accounting workflow. For these payments, you need to consider how you want to record your payments’ journal entries. We recommend you ask your accountant for advice.

By default, the Bank Account defined for the[ payment journal](#payment-providers-journal)is used, but you can also specify an[ outstanding account](accounting/get_started/journals.html#accounting-journals-outstanding-accounts)for each payment provider to separate the provider’s payments from other payments.

See also

- 

[ Adyen](payment_providers/adyen.html)

- 

[Authorize.Net](payment_providers/authorize.html)

- 

[AsiaPay](payment_providers/asiapay.html)

- 

[Buckaroo](payment_providers/buckaroo.html)

- 

[Demo](payment_providers/demo.html)

- 

[DPO Pay](payment_providers/dpo.html)

- 

[Mercado Pago](payment_providers/mercado_pago.html)

- 

[Mollie](payment_providers/mollie.html)

- 

[Nuvei](payment_providers/nuvei.html)

- 

[Paymob](payment_providers/paymob.html)

- 

[PayPal](payment_providers/paypal.html)

- 

[Razorpay](payment_providers/razorpay.html)

- 

[Redsys](payment_providers/redsys.html)

- 

[Stripe](payment_providers/stripe.html)

- 

[Worldline](payment_providers/worldline.html)

- 

[Xendit](payment_providers/xendit.html)

- 

[Bank payments](payment_providers/bank_payments.html)

- 

[In-person payments](payment_providers/inperson_payments.html)

- 

[Bank and cash accounts](accounting/bank.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](payment_providers/adyen.html)|
- [previous](expenses/expenses_analysis.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Finance](../finance.html)»
- [Online payments]()