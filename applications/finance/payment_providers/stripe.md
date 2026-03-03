> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/stripe.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/stripe.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/stripe.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/stripe.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/stripe.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/stripe.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/stripe.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/stripe.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/stripe.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/stripe.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/stripe.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/stripe.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/stripe.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/stripe.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/stripe.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/stripe.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/stripe.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/stripe.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/stripe.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/stripe.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/stripe.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](worldline.html)|
- [previous](redsys.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Stripe]()

# Stripe[](#stripe)

[Stripe](https://stripe.com/)is a United States-based online payment solution provider allowing businesses to accept** credit cards** and other payment methods.

See also

- 

[ List of countries supported by Stripe](https://stripe.com/global)

- 

[List of payment methods supported by Stripe](https://stripe.com/payments/payment-methods)

- 

[Online payments](../payment_providers.html)

- 

[Use Stripe as a payment terminal in Point of Sale](../../sales/point_of_sale/payment_methods/terminals/stripe.html)

## Create your Stripe account with Odoo[](#create-your-stripe-account-with-odoo)

To create a new Stripe account and link it to your Odoo database, make sure the company’s Email is configured in the[ company’s settings](../../general/companies.html#general-companies-company), then follow the steps below according to your hosting type:

- 

[Navigate to the payment provider Stripe](../payment_providers.html#payment-providers-supported-providers)and click Connect Stripe.

- 

Go through the setup process and confirm your email address when Stripe sends you a confirmation email.

- 

At the end of the process, click Agree and submit. If all requested information has been submitted, you are then redirected to Odoo, and your payment provider is enabled.

- 

[Navigate to the payment provider Stripe](../payment_providers.html#payment-providers-supported-providers)and click Connect Stripe.

- 

Go through the setup process and confirm your email address when Stripe sends you a confirmation email.

- 

At the end of the process, click Agree and submit; you are then redirected to the payment provider** Stripe** in Odoo.

- 

[Fill in your credentials](#payment-providers-stripe-manual-input).

- 

Set the State field to Enabled.

Tip

 If you have created an account instead of[ linking an existing one](#payment-providers-stripe-manual-input),[enable the developer mode](../../general/developer_mode.html#developer-mode), then click Reset your Stripe Account on the Stripe payment provider form, then[ fill in your Stripe account’s credentials](#payment-providers-stripe-manual-input).

## Manual credential input[](#manual-credential-input)

Manual credential input is needed, for example, when linking an existing Stripe account to your Odoo database, when using an account[ created on Odoo.sh or On-premise](#payment-providers-stripe-create-account), or when[ testing Stripe without affecting live transactions](../payment_providers.html#payment-providers-test-mode).

### Stripe configuration[](#stripe-configuration)

- 

Go to[ the API keys page on Stripe](https://dashboard.stripe.com/account/apikeys), or log into your Stripe dashboard and go to Developers ‣ API Keys.

- 

In the Standard keys section, copy the Publishable key and the Secret key and save them for the[ Odoo configuration](#payment-providers-stripe-odoo-configuration)step.

### Odoo configuration[](#odoo-configuration)

- 

[Enable the developer mode](../../general/developer_mode.html#developer-mode).

- 

[Navigate to the Stripe payment provider](../payment_providers.html#payment-providers-supported-providers).

- 

In the Credentials tab, fill in the Publishable Key and Secret Key fields with the values you[ previously saved](#payment-providers-stripe-stripe-configuration).

- 

Click Generate your webhook.

- 

Configure the remaining options as needed.

- 

Set the State field to Enabled.

Tip

- 

 You can also test Stripe without affecting live transactions using the[ test mode](../payment_providers.html#payment-providers-test-mode)and the[ API keys](#payment-providers-stripe-stripe-configuration)of your[ Stripe account’s Test Mode or a sandbox environment](https://docs.stripe.com/testing-use-cases).

- 

To link the same Stripe account to[ multiple companies](../../general/companies/multi_company.html)in a database,[create an account](#payment-providers-stripe-create-account)and[ fill in the credentials](#payment-providers-stripe-manual-input)for one company, then reuse the same credentials and webhook for the others. To view the webhook, go to the[ Webhooks page on Stripe](https://dashboard.stripe.com/webhooks), or log into your Stripe dashboard and go to Developers ‣ Webhooks. Click the destination in the list, then click the**(Reveal secret) icon next to the Signing secret field and copy the value.

## Enable Apple Pay[](#enable-apple-pay)

To allow customers to use the Apple Pay button to pay for their eCommerce orders,[navigate to the Stripe payment provider](../payment_providers.html#payment-providers-supported-providers), then go to the Configuration tab, enable Allow Express Checkout, and click Enable Apple Pay.

See also

[ Express checkout and Google Pay](../payment_providers.html#payment-providers-express-checkout)

Tip

 Stripe allows to[ manually capture](../payment_providers.html#payment-providers-manual-capture)and[ refund](../payment_providers.html#payment-providers-refunds)payments either from Odoo or directly from the Stripe dashboard.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/stripe.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](worldline.html)|
- [previous](redsys.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Stripe]()