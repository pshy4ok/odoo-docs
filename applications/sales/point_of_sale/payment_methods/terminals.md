> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/payment_methods/terminals.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/payment_methods/terminals.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/payment_methods/terminals.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/payment_methods/terminals.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/payment_methods/terminals.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/payment_methods/terminals.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/payment_methods/terminals.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/payment_methods/terminals.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/payment_methods/terminals.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/payment_methods/terminals.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/payment_methods/terminals.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/payment_methods/terminals.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/payment_methods/terminals.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/payment_methods/terminals.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/payment_methods/terminals.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/payment_methods/terminals.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/payment_methods/terminals.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/payment_methods/terminals.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/payment_methods/terminals.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/payment_methods/terminals.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/payment_methods/terminals.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](terminals/adyen.html)|
- [previous](qr_code_payment.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Payment methods](../payment_methods.html)»
- [Payment terminals]()

# Payment terminals[](#payment-terminals)

Connect and integrate a payment terminal to a[ POS system](../use.html#pos-use-open-register)to accept multiple payment options, including credit and debit cards.

## Configuration[](#configuration)

To activate a payment terminal and allow processing payments with it, follow these steps:

- 

Go to Point of Sale ‣ Configuration ‣ Settings and scroll down to the Payment Terminals section.

- 

Enable the relevant terminal.

- 

Click Save.

- 

Go to Point of Sale ‣ Configuration ‣ Payment Methods and[ create the corresponding payment method](../payment_methods.html).

- 

Set the Integration field to Terminal, select the relevant terminal, and complete the terminal-specific configuration:

  - 

[Adyen](terminals/adyen.html)

  - 

[Dpopay](terminals/dpo.html)

  - 

[Ingenico](terminals/ingenico.html)

  - 

[Mercado Pago](terminals/mercado_pago.html)

  - 

[Pine Labs](terminals/pine_labs.html)

  - 

[QFPay](terminals/qfpay.html)

  - 

[Razorpay](terminals/razorpay.html)

  - 

[SIX](terminals/six.html)

  - 

[Stripe](terminals/stripe.html)

  - 

[Tyro](terminals/tyro.html)

  - 

[Viva.com](terminals/viva_com.html)

  - 

[Worldline](terminals/worldline.html)

- 

Save.

## Terminal use[](#terminal-use)

To process a[ payment](../use.html#pos-use-sell)with a[ configured terminal](#pos-terminals-configuration)for an order, select the terminal’s[ payment method](../payment_methods.html)on the Payment screen, then follow the instructions on the terminal device.

Once the transaction is successful, the payment is automatically validated in Point of Sale.

Note

- 

 Connection issues between Odoo and the payment terminal result in transaction cancellation.

- 

To cancel the payment request, click Cancel.

- [Adyen](terminals/adyen.html)
- [DPO Pay](terminals/dpo.html)
- [Ingenico](terminals/ingenico.html)
- [Mercado Pago](terminals/mercado_pago.html)
- [Pine Labs](terminals/pine_labs.html)
- [QFPay](terminals/qfpay.html)
- [Razorpay](terminals/razorpay.html)
- [SIX](terminals/six.html)
- [Stripe](terminals/stripe.html)
- [Tyro](terminals/tyro.html)
- [Viva.com](terminals/viva_com.html)
- [Worldline](terminals/worldline.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/payment_methods/terminals.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](terminals/adyen.html)|
- [previous](qr_code_payment.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Payment methods](../payment_methods.html)»
- [Payment terminals]()