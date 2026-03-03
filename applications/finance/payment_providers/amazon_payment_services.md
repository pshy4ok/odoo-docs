> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/amazon_payment_services.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/amazon_payment_services.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/amazon_payment_services.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/amazon_payment_services.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/amazon_payment_services.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/amazon_payment_services.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/amazon_payment_services.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/amazon_payment_services.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/amazon_payment_services.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/amazon_payment_services.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/amazon_payment_services.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/amazon_payment_services.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/amazon_payment_services.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/amazon_payment_services.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/amazon_payment_services.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/amazon_payment_services.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/amazon_payment_services.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/amazon_payment_services.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/amazon_payment_services.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/amazon_payment_services.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/amazon_payment_services.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](asiapay.html)|
- [previous](adyen.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Amazon Payment Services]()

# Amazon Payment Services[](#amazon-payment-services)

[Amazon Payment Services](https://paymentservices.amazon.com/)or APS is an online payment provider established in Dubai offering several online payment options.

## Configuration on APS Dashboard[](#configuration-on-aps-dashboard)

- 

Log into your[ Amazon Payment Services Dashboard](https://fort.payfort.com/)and go to Integration Settings ‣ Security Settings. Generate the Access Code if none has been generated yet. Copy the values of the Merchant Identifier,Access Code,SHA Request Phrase and SHA Response Phrase fields, and save them for later.

- 

Enter your Odoo database URL in the Origin URL, for example:`https://yourcompany.odoo.com/`. Then, click on Save Changes.

- 

Navigate to Integration Settings ‣ Technical Settings and click on Redirection. Make sure Status is set to` Active` and select your preferred payment methods underneath in Payment Options.

- Set Send Response Parameters to Yes and enter your database URL followed by`/payment/aps/return` in the Redirection URL.
For example` https://yourcompany.odoo.com/payment/aps/return`.
Enter your database URL followed by`/payment/aps/webhook` in the Direct Transaction Feedback and Notification URL fields.
For example` https://yourcompany.odoo.com/payment/aps/webhook`.
Click on Save Changes.

- 

Under Integration Settings ‣ Payment Page Template you can customize the look and feel of the Amazon Payment Services payment page (where customers fill out their credit card details during payment).

## Configuration on Odoo[](#configuration-on-odoo)

- 

[Navigate to the payment provider Amazon Payment Services](../payment_providers.html#payment-providers-add-new), change its state to Enabled, and make sure it is Published.

- 

In the Credentials tab, fill the Merchant Identifier,Access Code,SHA Request Phrase and SHA Response Phrase with the values you saved at the step[ Configuration on APS Dashboard](#payment-providers-aps-configure-dashboard).

- 

Configure the rest of the options to your liking.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/amazon_payment_services.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](asiapay.html)|
- [previous](adyen.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Amazon Payment Services]()