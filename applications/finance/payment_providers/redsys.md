> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/redsys.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/redsys.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/redsys.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/redsys.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/redsys.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/redsys.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/redsys.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/redsys.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/redsys.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/redsys.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/redsys.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/redsys.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/redsys.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/redsys.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/redsys.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/redsys.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/redsys.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/redsys.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/redsys.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/redsys.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/redsys.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](stripe.html)|
- [previous](razorpay.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Redsys]()

# Redsys[](#redsys)

[Redsys](https://redsys.es)is a Spain-based payment service provider that processes online and in-store payments for businesses across Europe. It allows merchants to accept major credit and debit cards, as well as other local payment methods supported by Spanish banks.

## Redsys account configuration[](#redsys-account-configuration)

- 

Contact your bank to request activation of an online payment terminal (TPV) with Redsys.

- 

[Log into your Redsys account](https://sis-t.redsys.es:25443/admincanales-web/index.jsp#/login)using the credentials provided by your bank.

- 

In the left-hand menu, navigate to Merchant Configuration.

- 

In the Merchant Information section, fill in the Name,Merchant URL, and Merchant Email fields.

- 

Set the fields in the Configuration data section as follows:

  - 

Online notification:With online notification: HTTP

  - 

 Synchronization:Synchronous

  - 

 Parameters in the URLs:Yes

- 

 Copy the merchant code and merchant terminal number displayed in the Merchant management section and save them for[ later](#payment-providers-redsys-configure-odoo).

- 

Click See key, enter your user identifier and password to display the key, and save it for[ later](#payment-providers-redsys-configure-odoo).

## Configuration in Odoo[](#configuration-in-odoo)

- 

[Navigate to the payment provider Redsys](../payment_providers.html#payment-providers-add-new).

- 

Fill in the Merchant Code,Merchant Terminal, and Secret Key fields with the information saved at the step[ Redsys account configuration](#payment-providers-redsys-configure-redsys).

- 

Configure the rest of the options to your liking.

- 

Set the State field to Enabled(or Test Mode if you want to[ test the integration without affecting live transactions](../payment_providers.html#payment-providers-test-mode)).

See also

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/redsys.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](stripe.html)|
- [previous](razorpay.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Redsys]()