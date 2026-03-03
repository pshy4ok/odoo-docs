> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/buckaroo.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/buckaroo.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/buckaroo.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/buckaroo.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/buckaroo.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/buckaroo.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/buckaroo.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/buckaroo.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/buckaroo.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/buckaroo.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/buckaroo.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/buckaroo.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/buckaroo.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/buckaroo.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/buckaroo.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/buckaroo.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/buckaroo.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/buckaroo.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/buckaroo.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/buckaroo.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/buckaroo.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](demo.html)|
- [previous](authorize.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Buckaroo]()

# Buckaroo[](#buckaroo)

[Buckaroo](https://www.buckaroo.eu/)is a Dutch-based company that offers several online payment possibilities.

## Configuration on Buckaroo Plaza[](#configuration-on-buckaroo-plaza)

- 

Log into[ Buckaroo Plaza](https://plaza.buckaroo.nl), go to My Buckaroo ‣ Websites and select the Push settings tab.

- 

Tick the Enable Push Response check box in the Delayed and Push responses section.

- 

Enter the URL of your Odoo database, followed by`/payment/buckaroo/webhook` in both the Push URI Success/Pending and Push URI Failure text fields. For example:`https://yourcompany.odoo.com/payment/buckaroo/webhook`.

- 

Leave the other fields as they are and click Save.

- 

In the General tab, copy the website Key(i.e., the key used to uniquely identify your website with Buckaroo) and save it for later.

- 

Go to Configuration ‣ Security ‣ Secret key, enter or Generate a Secret key and click Save. Save the key for later.

## Configuration on Odoo[](#configuration-on-odoo)

- 

[Navigate to the payment provider Buckaroo](../payment_providers.html#payment-providers-add-new)and change its state to Enabled.

- 

In the Credentials tab, fill the Website Key and Secret Key fields with the values you saved at the step[ Configuration on Buckaroo Plaza](#payment-providers-buckaroo-configure-dashboard).

- 

Configure the options in the other tabs to your liking.

See also

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/buckaroo.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](demo.html)|
- [previous](authorize.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Buckaroo]()