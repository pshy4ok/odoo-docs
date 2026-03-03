> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/iyzico.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/iyzico.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/iyzico.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/iyzico.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/iyzico.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/iyzico.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/iyzico.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/iyzico.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/iyzico.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/iyzico.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/iyzico.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/iyzico.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/iyzico.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/iyzico.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/iyzico.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/iyzico.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/iyzico.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/iyzico.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/iyzico.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/iyzico.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/iyzico.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](mercado_pago.html)|
- [previous](flutterwave.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Iyzico]()

# Iyzico[](#iyzico)

[Iyzico](https://www.iyzico.com/)is an online payment provider covering Turkey.

## Configuration on the Iyzico Dashboard[](#configuration-on-the-iyzico-dashboard)

- 

Log into the[ Iyzico Dashboard](https://merchant.iyzipay.com).

- 

Navigate to Settings ‣ Merchant Settings.

- 

Copy the values of the API Key and Secret Key fields and save them for the[ Odoo configuration](#payment-providers-iyzico-configure-odoo)step.

- 

On the same Merchant Settings page, enable Merchant Notifications.

- Enter your Odoo database URL followed by`/payment/iyzico/webhook` in the Merchant Notification Url field.
For example:`https://example.odoo.com/payment/iyzico/webhook`.

- 

Click Save.

## Odoo configuration[](#odoo-configuration)

- 

[Navigate to the payment provider Iyzico](../payment_providers.html#payment-providers-add-new).

- 

In the Credentials tab, fill the API Key and Secret Key fields with the values you saved at the step[ Configuration on the Iyzico Dashboard](#payment-providers-iyzico-configure-dashboard).

- 

Configure the remaining options as needed.

- 

Set the State field to Enabled.

See also

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/iyzico.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](mercado_pago.html)|
- [previous](flutterwave.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Iyzico]()