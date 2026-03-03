> Source: https://www.odoo.com/documentation/19.0/applications/finance/payment_providers/nuvei.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/payment_providers/nuvei.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/payment_providers/nuvei.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/payment_providers/nuvei.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/payment_providers/nuvei.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/payment_providers/nuvei.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/payment_providers/nuvei.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/payment_providers/nuvei.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/payment_providers/nuvei.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/payment_providers/nuvei.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/payment_providers/nuvei.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/payment_providers/nuvei.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/payment_providers/nuvei.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/payment_providers/nuvei.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/payment_providers/nuvei.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/payment_providers/nuvei.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/payment_providers/nuvei.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/payment_providers/nuvei.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/payment_providers/nuvei.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/payment_providers/nuvei.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/payment_providers/nuvei.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](paymob.html)|
- [previous](mollie.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Nuvei]()

# Nuvei[](#nuvei)

[Nuvei](https://www.nuvei.com)is a Canadian-based payment solution provider that covers several Latin American countries, the US, and Canada. It allows businesses to accept credit cards and several local payment methods.

## Configuration on the Nuvei Dashboard[](#configuration-on-the-nuvei-dashboard)

- 

Create a Nuvei account, if necessary, via our[ referral page](https://pages.nuvei.com/odoo-referral-0).

- 

Nuvei uses two separate portals for Sandbox and Production environments. Utilize the[ Sandbox Dashboard](https://sandbox.nuvei.com/login)to test the integration without charging your customers. Once you are ready to accept payments, switch to the[ Production Dashboard](https://cpanel.nuvei.com/login).

- 

Go to Settings in the left sidebar, select My Integration Settings, then select your payment page in the Website dropdown menu.

- 

Copy the Merchant ID and Site ID values and save them for[ later](#payment-providers-nuvei-odoo).

- 

Click Reveal, then copy the Secret Key and save it for[ later](#payment-providers-nuvei-odoo).

Tip

 Nuvei supports additional functionality relating to error handling from the same page as above. For example, the following options are available for handling failed transactions: Enable User Trap to redirect users back to the payment page and allow them to attempt another deposit or Decline Recovery to display a popup suggesting alternative or similar payment methods.

## Configuration on Odoo[](#configuration-on-odoo)

- 

[Navigate to the payment provider Nuvei](../payment_providers.html#payment-providers-add-new)and fill in the Merchant Identifier,Site Identifier, and Secret Key fields with the information saved at the step[ Configuration on the Nuvei Dashboard](#payment-providers-nuvei-dashboard).

- 

To activate the provider, change its state to Enabled or Test Mode.

- 

Configure the rest of the options to your liking.

Tip

 You can also test Nuvei using the[ test mode](../payment_providers.html#payment-providers-test-mode)and your Sandbox Dashboard values.

## Payment methods[](#payment-methods)

Most Nuvei payment methods are** region specific**. The supported payment methods and brands for each country are listed below:
 | 

**Argentina**

- 

 Boleto

- 

 Card (AMEX, Mastercard, Visa)
 | 

**Ecuador**

- 

 Card (AMEX, Mastercard, Visa)

- 

AstroPay TEF (Banco Guayaquil, Banco Pichincha, Facilito)
 | 

**Brazil**

- 

 Boleto

- 

 Card (AMEX, Mastercard, Visa)

- 

Pix
 | 

** Mexico**

- 

 Card (AMEX, Mastercard, Visa)

- 

SPEI

- 

 Oxxo Pay
 | 

** Canada**

- 

 Card (AMEX, Mastercard, Visa)
 | 

**Peru**

- 

 Card (AMEX, Mastercard, Visa)

- 

Boleto
 | 

** Chile**

- 

 Card (AMEX, Mastercard, Visa)

- 

WebPay
 | 

** United States**

- 

 Card (AMEX, Mastercard, Visa)
 | 

**Colombia**

- 

 Card (AMEX, Mastercard, Visa)

- 

PSE
 | 

** Uruguay**

- 

 Card (AMEX, Mastercard, Visa)

- 

Local Payments (Abitab, RedPagos)

See also

[ Online payments](../payment_providers.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/payment_providers/nuvei.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](paymob.html)|
- [previous](mollie.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Online payments](../payment_providers.html)»
- [Nuvei]()