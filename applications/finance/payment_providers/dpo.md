> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/dpo.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/dpo.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/dpo.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/dpo.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/dpo.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/dpo.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/dpo.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/dpo.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/dpo.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/dpo.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/dpo.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/dpo.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/dpo.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/dpo.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/dpo.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/dpo.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/dpo.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/dpo.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/dpo.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/dpo.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/dpo.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](flutterwave.html)|
- [previous](demo.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [DPO Pay]()

# DPO Pay[](#dpo-pay)

[DPO Pay](https://dpogroup.com/)is a payment provider based in Africa that operates across multiple countries on the continent.

## DPO Pay account creation[](#dpo-pay-account-creation)

- 

[Fill in the DPO Pay onboarding form](https://dpo-pay-network.odoo.com/form)and upload the required documents.

- 

Agree to the Terms and Conditions and click Submit.

- 

DPO Pay creates a test account based on the submitted information and sends you an email containing your login credentials for the[ DPO portal](https://portal.dpopay.com)and the[ test credentials](../payment_providers.html#payment-providers-test-mode)to enter in[ Odoo](#payment-providers-dpo-configure-odoo)if you want to try DPO Pay without affecting live transactions.

- 

Once DPO has verified the information and documents, they will transition your test account to a live account and send another email containing your live credentials to configure in[ Odoo](#payment-providers-dpo-configure-odoo).

## Configuration in Odoo[](#configuration-in-odoo)

- 

[Navigate to the payment provider DPO Pay](../payment_providers.html#payment-providers-add-new).

- 

Fill in the Service ID and Company Token fields with the[ information received from DPO Pay](#payment-providers-dpo-configure-dashboard).

- 

Configure the remaining options to your liking.

- 

Set the State field to Enabled(or Test Mode if you are trying DPO Pay as a[ test](../payment_providers.html#payment-providers-test-mode)).

Note

 All[ payment methods supported by DPO Pay](https://dpogroup.com/Payment-methods)are grouped under the Card / Mobile payment method. When they select this payment method, customers are redirected to a DPO Pay page where they can select their preferred payment method. To enable or disable specific payment options, contact[ DPO Pay support](https://dpogroup.com/contact-us/).

See also

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/dpo.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](flutterwave.html)|
- [previous](demo.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [DPO Pay]()