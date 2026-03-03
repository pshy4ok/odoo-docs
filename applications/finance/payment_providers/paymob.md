> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/paymob.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/paymob.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/paymob.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/paymob.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/paymob.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/paymob.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/paymob.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/paymob.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/paymob.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/paymob.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/paymob.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/paymob.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/paymob.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/paymob.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/paymob.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/paymob.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/paymob.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/paymob.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/paymob.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/paymob.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/paymob.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](paypal.html)|
- [previous](nuvei.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Paymob]()

# Paymob[](#paymob)

[Paymob](https://paymob.com/)is an Egypt-based payment service provider operating in Egypt, Oman, Pakistan, Saudi Arabia, and the United Arab Emirates. It allows businesses to accept online payments through credit and debit cards, as well as several local payment methods.

## Configuration on the Paymob dashboard[](#configuration-on-the-paymob-dashboard)

- 

Create a Paymob account if necessary and log into the Paymob dashboard:

  - 

[Paymob dashboard for Egypt](https://accept.paymob.com/portal2/en/login)

  - 

[Paymob dashboard for Oman](https://oman.paymob.com/portal2/en/login)

  - 

[Paymob dashboard for Pakistan](https://pakistan.paymob.com/portal2/en/login)

  - 

[Paymob dashboard for Saudi Arabia](https://ksa.paymob.com/portal2/en/login)

  - 

[Paymob dashboard for the United Arab Emirates](https://uae.paymob.com/portal2/en/login)

- 

Check the account mode in the top left corner of the page. Use the Test mode to try the integration without charging customers. Switch to Live mode once you are ready to accept payments.

- 

Navigate to Settings in the left menu.

- 

In the Account Info section, copy the value of the HMAC field and save it for[ later](#payment-providers-paymob-configure-odoo).

- 

Click View next to the API Key,Secret Key, and Public Key fields to reveal each value. Copy each key and save it for[ later](#payment-providers-paymob-configure-odoo).

- 

Navigate to Developers ‣ Payment Integrations in the left menu.

- 

Ensure that all required payment methods are listed in the payment integrations. If any payment method is missing, contact Paymob support.

## Configuration on Odoo[](#configuration-on-odoo)

- 

[Navigate to the payment provider Paymob](../payment_providers.html#payment-providers-add-new)and change its state to Enabled(or Test Mode if you are trying Paymob as a[ test](../payment_providers.html#payment-providers-test-mode)).

- 

In the Credentials tab, set the Account Country field to your company’s country.

- 

Fill in the HMAC Key,API key,Secret Key, and Public Key fields with the information saved at the step[ Configuration on the Paymob dashboard](#payment-providers-paymob-configure-dashboard).

- 

In the Configuration tab, click Enable Payment Methods, then[ activate the payment methods](../payment_providers.html#payment-providers-payment-methods)you want to offer.

- 

Return to the provider’s form and click Synchronize with Paymob.

Important

  - 

 For a payment method to be available to customers, it must be activated in Odoo** and** added to the[ list of payment integrations on the Paymob dashboard](#payment-providers-paymob-configure-dashboard).

  - 

If a payment method is added to the Paymob dashboard** after** synchronization, click Synchronize with Paymob again to make it available in Odoo.

- 

Configure the remaining options as needed.

See also

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/paymob.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](paypal.html)|
- [previous](nuvei.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Paymob]()