> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/xendit.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/xendit.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/xendit.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/xendit.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/xendit.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/xendit.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/xendit.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/xendit.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/xendit.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/xendit.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/xendit.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/xendit.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/xendit.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/xendit.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/xendit.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/xendit.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/xendit.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/xendit.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/xendit.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/xendit.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/xendit.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](bank_payments.html)|
- [previous](worldline.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Xendit]()

# Xendit[](#xendit)

[Xendit](https://www.xendit.co)is an Indonesian-based payment solution provider that covers several Southeast Asian countries. It allows businesses to accept credit cards as well as several local payment methods.

Note

- 

 Credit card payments are processed through Odoo, while all other payment methods are handled via Xendit’s website.

- 

Xendit supports card payment tokenization, provided the customer has requested Merchant Initiated Transaction (MIT) from[ Xendit Support](https://www.xendit.co/en/contact/).

## Configuration on the Xendit Dashboard[](#configuration-on-the-xendit-dashboard)

- 

[Create a Xendit account](https://dashboard.xendit.co/register/1?referral_code=odooid&countr_code=ID)if necessary and log in to the[ Xendit Dashboard](https://dashboard.xendit.co).

- 

Check your account mode in the top left corner of the page. Use the Test Mode to try the integration without charging your customers. Switch to Live Mode once you are ready to accept payments.

- 

Navigate to Configuration: Settings in the left part of the application page. In the Developers section, click[ API Keys](https://dashboard.xendit.co/settings/developers#api-keys).

- 

Click Generate Secret Key. In the popup box, enter any API key name, select Write for the Money-in Products permission and None for all other permissions then click Generate key.

- 

Confirm your password to display your API key. Copy or download the key and** save this information securely for later**. This is the only time the API key can be viewed or downloaded.

- 

Once completed, scroll down the page to the[ Webhooks](https://dashboard.xendit.co/settings/developers#webhooks)section to generate the webhook token.

- 

Under Webhook verification token, click View Webhook Verification Token, then confirm your password to display the token. Save it for later.

- 

In the Webhook URL section, enter your Odoo database’s URL, followed by`/payment/xendit/webhook`(e.g.,`https://example.odoo.com/payment/xendit/webhook`) in the field Invoices paid and click the Test and save button next to it.

- 

To allow recurring payments for credit cards, go to Configuration: Payment Channels in the left part of the application page. Then, hover your mouse over the Visa, Mastercard, JCB, Amex channel, click View Details, and enable Recurring Payments by toggling the related switch.

## Configuration on Odoo[](#configuration-on-odoo)

- 

[Navigate to the payment provider Xendit](../payment_providers.html#payment-providers-add-new)and change its state to Enabled.

- 

Fill in the Secret Key and Webhook Token fields with the information saved at the step[ Configuration on the Xendit Dashboard](#payment-providers-xendit-configure-dashboard).

- 

Configure the rest of the options to your liking.

See also

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/xendit.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](bank_payments.html)|
- [previous](worldline.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Xendit]()