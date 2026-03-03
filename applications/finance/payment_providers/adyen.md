> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/adyen.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/adyen.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/adyen.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/adyen.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/adyen.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/adyen.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/adyen.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/adyen.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/adyen.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/adyen.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/adyen.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/adyen.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/adyen.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/adyen.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/adyen.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/adyen.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/adyen.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/adyen.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/adyen.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/adyen.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/adyen.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](amazon_payment_services.html)|
- [previous](../payment_providers.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Adyen]()

# Adyen[](#adyen)

[Adyen](https://www.adyen.com/)is a Dutch company that offers several online payment possibilities.

Note

 Adyen only works with customers processing** more than 10 million annually** or invoicing a** minimum of 1000 transactions per month**.

## Adyen configuration[](#adyen-configuration)

- 

Create an Adyen account if necessary and log into your Adyen Customer Area.

Tip

 Log into your** Test account** to try the integration without charging customers. Switch to your** Live account** once you are ready to accept payments.

- 

[Contact the Adyen support team](https://docs.adyen.com/platforms/quickstart-guide/support#contact-adyen-support)to enable the** Multiple partial capture** feature.

- 

In the Adyen Customer Area, go to Developers ‣ API credentials and click the relevant API credential user name in the list or click Create new credential to create a new one.

- 

In the Server settings section, click Generate API key, then click the**(Copy API key) icon and save the value for the[ Odoo configuration](#payment-providers-adyen-configure-odoo)step.

- 

In the Client settings section, click Generate client key, then click the**(Copy API key) icon and save the value for the[ Odoo configuration](#payment-providers-adyen-configure-odoo)step.

- 

Enter your Odoo website URL in the Add allowed origins field, then click Add.

- 

Click Save changes at the bottom of the page.

- 

Go to Developers ‣ Webhooks in the left menu and click Create new webhook.

- 

In the Create new webhook popup, click Add on to the Standard webhook line.

- 

On the Webhook generation form, in the Server configuration section, enter your Odoo database URL followed by`/payment/adyen/notification`.

- 

In the Security section, click Generate under HMAC, then click the**(Copy HMAC to the clipboard) icon and save the value for the[ Odoo configuration](#payment-providers-adyen-configure-odoo)step.

- 

Click Save configuration at the bottom of the page.

- 

Go to Developers ‣ API URLs, then copy the Prefix and save it for the[ Odoo configuration](#payment-providers-adyen-configure-odoo)step.

## Odoo configuration[](#odoo-configuration)

- 

[Navigate to the Adyen payment provider](../payment_providers.html#payment-providers-add-new).

- 

Fill in the Merchant account,API Key,Client Key,HMAC Key, and API URL Prefix fields with the values saved at the[ Adyen configuration step](#payment-providers-adyen-configure-dashboard).

- 

Configure the remaining options as needed.

- 

Set the State field to Enabled.

Tip

 If you want to[ test Adyen without affecting live transactions](../payment_providers.html#payment-providers-test-mode), use your** Test account** credentials, enter` https://checkout-test.adyen.com` in the API URL Prefix field, and set the State field to Test Mode.

## Manual capture[](#manual-capture)

To enable[ manual capture](../payment_providers.html#payment-providers-manual-capture)for Adyen payments, follow these steps:

- 

[Navigate to the Adyen payment provider](../payment_providers.html#payment-providers-add-new).

- 

Go to the Configuration tab and enable Capture Amount Manually.

- 

Log in to your Adyen Customer Area, then go to Settings and click Company in the Account management section.

- 

In the General section, click the**(Edit property) icon next to the Capture Delay field.

- 

In the popup, set the Capture delay field to Manual and click Save.

Note

- 

 If the transaction is not captured within 7 days, the customer is entitled to revoke it.

- 

You can[ manually capture](../payment_providers.html#payment-providers-manual-capture)and[ refund](../payment_providers.html#payment-providers-refunds)payments directly from your Adyen Customer Area.

See also

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/adyen.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](amazon_payment_services.html)|
- [previous](../payment_providers.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Adyen]()