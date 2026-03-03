> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/asiapay.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/asiapay.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/asiapay.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/asiapay.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/asiapay.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/asiapay.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/asiapay.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/asiapay.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/asiapay.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/asiapay.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/asiapay.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/asiapay.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/asiapay.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/asiapay.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/asiapay.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/asiapay.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/asiapay.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/asiapay.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/asiapay.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/asiapay.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/asiapay.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](authorize.html)|
- [previous](amazon_payment_services.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [AsiaPay]()

# AsiaPay[](#asiapay)

[AsiaPay](https://www.asiapay.com/)is an online payments provider established in Hong Kong and covering several Asian countries and payment methods.

## Configuration on AsiaPay Dashboard[](#configuration-on-asiapay-dashboard)

- 

Log into AsiaPay Dashboard according to the account provided by AsiaPay.

  - 

[PayDollar](https://www.paydollar.com/b2c2/eng/merchant/index.jsp): For markets in HK, CN, MO, TW, SG, MY, IN, VN, NZ and AU

  - 

[ PesoPay](https://www.pesopay.com/b2c2/eng/merchant/index.jsp): For market in PH

  - 

[ SiamPay](https://www.siampay.com/b2c2/eng/merchant/index.jsp): For market in TH

  - 

[ BimoPay](https://www.bimopay.com/b2c2/eng/merchant/index.jsp): For market in ID

- 

 Go to Profile ‣ Account Information. Copy the values of the Currency and Secure Hash fields and save them for later.

- Go to Profile ‣ Payment Account Settings and enable the option Return Value Link (Datefeed);
Enter your Odoo database URL followed by`/payment/asiapay/webhook` in the Return Value Link (Datefeed)text field. For example:`https://yourcompany.odoo.com/payment/asiapay/webhook`;
Click on Test to check if the webhook is working correctly.

- 

Click on Update to finalize the configuration.

## Configuration on Odoo[](#configuration-on-odoo)

- 

[Navigate to the payment provider AsiaPay](../payment_providers.html#payment-providers-add-new)and change its state to Enabled.

- In the Credentials tab, choose the Brand of your Asiapay account. Then fill in the Merchant ID and Secure Hash Secret, and the Currency in the Configuration tab with the values you saved at the step[ Configuration on AsiaPay Dashboard](#payment-providers-asiapay-configure-dashboard);
By default, the payment provider AsiaPay is configured to verify the secret hash with the hash function` SHA1`. If a different function is[ set on your account](#payment-providers-asiapay-configure-dashboard), activate the[ developer mode](../../general/developer_mode.html#developer-mode)and set the same value to the field Secure Hash Function in the Credentials tab.

- 

Configure the rest of the options to your liking.

See also

- 

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/asiapay.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](authorize.html)|
- [previous](amazon_payment_services.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [AsiaPay]()