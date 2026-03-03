> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/paypal.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/paypal.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/paypal.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/paypal.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/paypal.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/paypal.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/paypal.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/paypal.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/paypal.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/paypal.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/paypal.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/paypal.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/paypal.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/paypal.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/paypal.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/paypal.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/paypal.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/paypal.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/paypal.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/paypal.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/paypal.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](razorpay.html)|
- [previous](paymob.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [PayPal]()

# PayPal[](#paypal)

[Paypal](https://www.paypal.com/)is an American online payment provider available worldwide and one of the few that does not charge a subscription fee.

Note

 While PayPal is available in[ over 200 countries/regions](https://www.paypal.com/webapps/mpp/country-worldwide), only[ a selection of currencies are supported](https://developer.paypal.com/docs/reports/reference/paypal-supported-currencies).

## Configuration in PayPal[](#configuration-in-paypal)

- 

[Log into your PayPal Developer Dashboard](https://developer.paypal.com/dashboard/).

- 

Click Apps & Credentials and click Create App.

- 

Enter an App Name and click Create App.

- 

Copy the Client ID and Secret and save them for[ later](#payment-providers-paypal-configuration-odoo).

Important

 If you use customer names or addresses that include accented or non-Latin characters, you** must** configure the encoding format of the payment request sent by Odoo to PayPal to avoid transaction failures without notice. To do so, access the[ PayPal button language encoding setting](https://www.paypal.com/cgi-bin/websrc?cmd=_profile-language-encoding), click More Options, and set the Encoding field to UTF-8.

If you are trying PayPal as a test, access your[ PayPal Sandbox account](#payment-providers-paypal-testing)and[ configure the encoding format for your sandbox account](https://sandbox.paypal.com/cgi-bin/customerprofileweb?cmd=_profile-language-encoding).

Tip

 For encrypted website payments & EWP_SETTINGS errors, please check the[ PayPal documentation](https://developer.paypal.com/docs/online/).

## Configuration in Odoo[](#configuration-in-odoo)

- 

[Navigate to the payment provider PayPal](../payment_providers.html#payment-providers-add-new).

- 

In the Credentials tab, enter the Email linked to your PayPal account, then fill in the Client ID and Client Secret fields with the values you saved at the step[ Configuration in PayPal](#payment-providers-paypal-configuration-paypal).

- 

Click Generate your webhook to create the Webhook ID.

- 

Set the State field to Enabled, and make sure the PayPal payment provider is Published.

- 

Configure the remaining options as desired.

## Testing[](#testing)

PayPal provides two sandbox accounts that you can use to simulate live transactions:

- 

A business account (to use as the merchant account, e.g.,`ab-1abc12345678@business.example.com`);

- 

A default personal account (to use as the shopper account, e.g.,`ba-9cba87654321@personal.example.com`).

To test the PayPal payment workflow in Odoo:

- 

Log into the[ Paypal Developer Site](https://developer.paypal.com/)using your PayPal credentials and go to Testing Tools ‣ Sandbox Accounts.

- 

Click the**(ellipsis) icon next to the sandbox business account and select View/Edit account.

- 

Copy the Email,Client ID, and Secret and save them for the next step.

- 

In Odoo,[configure the PayPal payment provider](#payment-providers-paypal-configuration-odoo)with the values saved at the previous step and set the State field to Test Mode.

You can then run a test transaction from Odoo using the sandbox personal account.

See also

- 

[ Test mode](../payment_providers.html#payment-providers-test-mode)

- 

[Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/paypal.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](razorpay.html)|
- [previous](paymob.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [PayPal]()