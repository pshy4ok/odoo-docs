> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](payment_methods/cash_machines.html)|
- [previous](pricing/electronic_labels.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Payment methods]()

# Payment methods[](#payment-methods)

Configure a payment method with Odoo Point of Sale to provide customers with various payment options, including cash, card payments through a[ configured payment terminal](payment_methods/terminals.html#pos-terminals-configuration),[online payments](../../finance/payment_providers.html), or[ customer accounts](payment_methods/customer_credit.html).

To create a payment method, go to Point of Sale ‣ Configuration ‣ Payment Methods, click New, and follow the next steps:

- 

Enter a name for the payment method.

- 

Enable the following options if needed:

  - 

Online Payment: To link the payment method to a[ payment provider](../../finance/payment_providers.html)and enable online payments, select a provider in the Allowed Providers field or click** Payment Providers to install one.

  - 

Identify Customer: Force the selection of a customer during the payment.

- 

Select the preferred[ Journal](../../finance/accounting/get_started/journals.html)to record all transactions.

- 

Select the appropriate Point of Sale to enable the payment method.

- 

Set the Integration field to one of the following options:

  - 

None required: For cash payments.

  - 

Terminal:[Set up a terminal](payment_methods/terminals.html#pos-terminals-configuration)and allow card payments.

  - 

Bank App (QR Code): Add at least one[ bank account](../../finance/accounting/get_started/journals.html#accounting-journals-bank)to the journal to enable[ QR code payments](payment_methods/qr_code_payment.html)with a bank app. Select a QR Code Format in the form.

  - 

Cash Machine (Glory): Connect a[ Glory](payment_methods/cash_machines/glory.html)[cash machine](payment_methods/cash_machines.html)to automate the point of sale’s cash transactions.

- 

Save.

Note

- 

 The Delivery Payment option links a payment method to online orders placed through[ Urban Piper](online_food_delivery.html). Select the appropriate Delivery Provider to associate with the payment method.

- 

If the Accounting app is installed, use the Intermediary Account field, if needed, to record transactions for this payment method in a specific receivable account for better traceability. Leave the field empty to use the company’s default[ receivable account](../../finance/accounting.html#accounting-accounts-receivable-payable). When a[ journal](../../finance/accounting/get_started/journals.html#accounting-journals-bank)is selected, an[ Outstanding Account](../../finance/accounting/get_started/journals.html#accounting-journals-outstanding-accounts)can also be set if required.

Tip

- 

 Use a dedicated[ cash journal](../../finance/accounting/get_started/journals.html#accounting-journals-cash)to record cash payments.

- 

Always set the Journal to Bank when[ configuring a payment terminal](payment_methods/terminals.html#pos-terminals-configuration).

See also

- 

[ Payment methods (video tutorial)](https://www.youtube.com/watch?v=eHr4tS8Wmss)

- 

[Payment terminals](payment_methods/terminals.html)

- 

[Cash machines](payment_methods/cash_machines.html)

- [Cash machines](payment_methods/cash_machines.html)
  - [Glory](payment_methods/cash_machines/glory.html)
- [Customer account](payment_methods/customer_credit.html)
- [QR code payments](payment_methods/qr_code_payment.html)
- [Payment terminals](payment_methods/terminals.html)
  - [Adyen](payment_methods/terminals/adyen.html)
  - [DPO Pay](payment_methods/terminals/dpo.html)
  - [Ingenico](payment_methods/terminals/ingenico.html)
  - [Mercado Pago](payment_methods/terminals/mercado_pago.html)
  - [Pine Labs](payment_methods/terminals/pine_labs.html)
  - [QFPay](payment_methods/terminals/qfpay.html)
  - [Razorpay](payment_methods/terminals/razorpay.html)
  - [SIX](payment_methods/terminals/six.html)
  - [Stripe](payment_methods/terminals/stripe.html)
  - [Tyro](payment_methods/terminals/tyro.html)
  - [Viva.com](payment_methods/terminals/viva_com.html)
  - [Worldline](payment_methods/terminals/worldline.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](payment_methods/cash_machines.html)|
- [previous](pricing/electronic_labels.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Payment methods]()