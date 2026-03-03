> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/razorpay.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/razorpay.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/razorpay.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/razorpay.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/razorpay.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/razorpay.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/razorpay.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/razorpay.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/razorpay.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/razorpay.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/razorpay.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/razorpay.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/razorpay.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/razorpay.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/razorpay.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/razorpay.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/razorpay.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/razorpay.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/razorpay.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/razorpay.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/razorpay.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](redsys.html)|
- [previous](paypal.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Razorpay]()

# Razorpay[](#razorpay)

[Razorpay](https://razorpay.com/)is an online payments provider established in India that supports more than 100 payment methods.

## Create a Razorpay account with Odoo (Indian companies only)[](#create-a-razorpay-account-with-odoo-indian-companies-only)

Note

- 

 This method is only available for Indian companies.

- 

This flow does not support the[ test mode](../payment_providers.html#payment-providers-test-mode).

- 

[Navigate to the Razorpay payment provider](../payment_providers.html#payment-providers-supported-providers)and click Connect.

- 

Go through the account creation process and enter the verification codes when prompted.

Tip

 If you already have a Razorpay account, enter your Razorpay credentials, select the account you want to link to your Odoo database (if applicable), then click Continue.

- 

At the end of the process, click Authorize. If all required information has been submitted, you are then redirected to Odoo, and the payment provider is Enabled.

## Manual credentials and webhook input[](#manual-credentials-and-webhook-input)

### Razorpay configuration[](#razorpay-configuration)

- 

[Create a Razorpay account](https://accounts.razorpay.com/)if necessary and log into the[ Razorpay Dashboard](https://dashboard.razorpay.com/).

- 

Go to the Payments tab at the top of the page.

- 

Toggle the Test Mode switch in the left menu to try the integration without charging customers. Toggle it off once you are ready to accept real payments.

- 

Click Account & Settings in the left menu, then, under Website and app settings, select[ API Keys](https://dashboard.razorpay.com/app/website-app-settings/api-keys).

- 

Copy the values of the Key Id and Secret Key fields and save them for later.

- 

Click Account & Settings in the left menu, then, under Website and app settings, select[ Webhooks](https://dashboard.razorpay.com/app/website-app-settings/webhooks).

- Click Add New Webhook, then enter your Odoo database URL followed by`/payment/razorpay/webhook` in the Webhook URL field.
For example:`https://example.odoo.com/payment/razorpay/webhook`.

- 

Fill the Secret field with a password of your choice and save it for later.

- 

Enable the following events:payment.authorized,payment.captured,payment.failed,refund.failed, and refund.processed.

- 

Click Create Webhook to finalize the configuration.

Important

 The[ Recurring payments](https://razorpay.com/docs/payments/recurring-payments/)feature must be activated to accept recurring payments. To enable this feature, submit a request to the[ Razorpay Support team](https://razorpay.com/support/#request).

### Odoo configuration[](#odoo-configuration)

- 

Activate[ developer mode](../../general/developer_mode.html#developer-mode).

- 

[Navigate to the Razorpay payment provider](../payment_providers.html#payment-providers-add-new).

- 

In the Credentials tab, fill the Key Id,Key Secret, and Webhook Secret with the values you saved during[ Razorpay configuration](#payment-providers-razorpay-configure-dashboard).

- 

Configure the remaining options as needed.

- 

Set the State field to Enabled(or Test Mode if you are trying Razorpay as a[ test](../payment_providers.html#payment-providers-test-mode)).

Important

 If you configure Odoo to[ capture amounts manually](../payment_providers.html#payment-providers-manual-capture):

- 

**Manual voiding** of a transaction is not supported by Razorpay.

- 

Transactions that remain uncaptured for more than** five days** are automatically** voided**.

See also

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/razorpay.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](redsys.html)|
- [previous](paypal.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Razorpay]()