> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/qr_code_payment.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/qr_code_payment.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](terminals.html)|
- [previous](customer_credit.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Payment methods](../payment_methods.html)»
- [QR code payments]()

# QR code payments[](#qr-code-payments)

QR code payments allow users to generate a code that customers can scan with their mobile banking app to initiate a bank transfer or pay instantly.

## Configuration[](#configuration)

### Activate and set up QR code payments[](#activate-and-set-up-qr-code-payments)

Go to Accounting ‣ Configuration ‣ Settings, and

- 

 Activate or upgrade your country’s fiscal localization package under the Fiscal Localization section to access all country-specific accounting features.

- 

Activate QR codes under the Customer Payments section.

Then, as the QR code type differs depending on your country, follow the corresponding documentation page from the following table to set them up.
 | 

QR code types
 | 

 Module name
 | 

 Technical name
 | 

 Description
 | 

 Pix
 | 

[ Brazilian - Accounting](../../../finance/fiscal_localizations/brazil.html)
 | 

`l10n_br`
 | 

 The base module to manage the accounting chart and localization for Brazil.
 | 

FPS
 | 

[ Hong Kong - Accounting](../../../finance/fiscal_localizations/hong_kong.html)
 | 

`l10n_hk`
 | 

 The base module to manage the accounting chart and localization for Hong Kong.
 | 

QRIS
 | 

[ Indonesian - Accounting](../../../finance/fiscal_localizations/indonesia.html)
 | 

`l10n_id`
 | 

 The base module to manage the accounting chart and localization for Indonesia.
 | 

PayNow
 | 

[ Singapore - Accounting](../../../finance/fiscal_localizations/singapore.html)
 | 

`l10n_sg`
 | 

 The base module to manage the accounting chart and localization for Singapore.
 | 

QR-bill
 | 

[ Switzerland - Accounting](../../../finance/fiscal_localizations/switzerland.html)
 | 

`l10n_ch`
 | 

 The base module to manage the accounting chart and localization for Switzerland.
 | 

PromptPay
 | 

[ Thailand - Accounting](../../../finance/fiscal_localizations/thailand.html)
 | 

`l10n_th`
 | 

 The base module to manage the accounting chart and localization for Thailand.
 | 

VietQR
 | 

[ Vietnam - Accounting](../../../finance/fiscal_localizations/vietnam.html)
 | 

`l10n_vn`
 | 

 The base module to manage the accounting chart and localization for Vietnam.
 | 

EPC
 | 

[ Account SEPA QR Code](../../../finance/accounting/customer_invoices/epc_qr_code.html)
 | 

`account_qr_code_sepa`
 | 

 This module adds support for SEPA Credit Transfer QR-code generation.

### Create the payment method[](#create-the-payment-method)

- 

Open the Point of Sale application.

- 

Go to Configuration ‣ Payment Methods and create a payment method.

- 

Set a bank-type journal.

- 

Select Bank App (QR Code)under the Integration section.

- 

Select the QR Code Format from the dropdown menu.

  - 

Select SEPA Credit Transfer QR if you are part of the Single Euro Payments Area (SEPA).

  - 

Select EMV Merchant-Presented QR-code for other QR code types.

Important

 At least one bank account must be defined in the journal to allow QR code payments to be registered with bank apps.

Once the payment method is created, go to the[ POS’ settings](../use.html#pos-use-settings)and add the payment method to your POS under the Payment section.

## Register payments using QR codes[](#register-payments-using-qr-codes)

When processing a payment, select the payment method for QR code payments. A QR code is generated and displayed on the screen for the customer to scan and pay with their mobile banking app.

Hit Confirm Payment to validate the transaction.

Important

 Odoo does** not** check the bank payment. It is recommended that users verify payments for validity before confirming them on the POS register.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/qr_code_payment.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](terminals.html)|
- [previous](customer_credit.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Payment methods](../payment_methods.html)»
- [QR code payments]()