> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/flutterwave.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/flutterwave.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/flutterwave.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/flutterwave.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/flutterwave.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/flutterwave.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/flutterwave.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/flutterwave.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/flutterwave.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/flutterwave.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/flutterwave.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/flutterwave.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/flutterwave.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/flutterwave.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/flutterwave.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/flutterwave.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/flutterwave.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/flutterwave.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/flutterwave.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/flutterwave.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/flutterwave.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](iyzico.html)|
- [previous](dpo.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Flutterwave]()

# Flutterwave[](#flutterwave)

[Flutterwave](https://flutterwave.com/)is an online payments provider established in Nigeria and covering several African countries and payment methods.

## Configuration on Flutterwave Dashboard[](#configuration-on-flutterwave-dashboard)

- 

Log into[ Flutterwave Dashboard](https://dashboard.flutterwave.com/)and go to Settings ‣ API. Copy the values of the Public Key and Secret Key fields and save them for later.

- Go to Settings ‣ Webhooks and enter your Odoo database URL followed by`/payment/flutterwave/webhook` in the URL text field.
For example:`https://yourcompany.odoo.com/payment/flutterwave/webhook`.

- 

Fill the Secret hash with a password that you generate and save its value for later.

- 

Make sure* all* the remaining checkboxes are ticked.

- 

Click on** Save** to finalize the configuration.

## Configuration on Odoo[](#configuration-on-odoo)

- 

[Navigate to the payment provider Flutterwave](../payment_providers.html#payment-providers-add-new)and change its state to Enabled.

- 

In the Credentials tab, fill the Public Key,Secret Key, and Webhook Secret with the values you saved at the step[ Configuration on Flutterwave Dashboard](#payment-providers-flutterwave-configure-dashboard).

- 

Configure the rest of the options to your liking.

Important

 If you choose to allow saving payment methods, it is recommended to only enable card payments from Flutterwave dashboard, as only cards can be saved as payment tokens. To do so, go to your Flutterwave Dashboard and then to Settings ‣ Account Settings.

See also

- 

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/flutterwave.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](iyzico.html)|
- [previous](dpo.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Flutterwave]()