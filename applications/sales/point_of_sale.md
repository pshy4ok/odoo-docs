> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](point_of_sale/use.html)|
- [previous](sales/gelato.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Sales](../sales.html)»
- [Point of Sale]()

# Point of Sale[](#point-of-sale)

Odoo** Point of Sale** is designed for managing shops and restaurants. It is web-browser-based, allowing it to run on any device, and is built to maintain functionality even during temporary network outages.

Beyond traditional[ store](point_of_sale/shop.html)and[ restaurant](point_of_sale/restaurant.html)settings, Odoo POS also supports a[ self-ordering](point_of_sale/self_order.html)feature, enabling customers to place orders and make payments using a dedicated kiosk or their own mobile device.

Odoo POS integrates with all essential point-of-sale hardware, including:

- 

[Payment terminals](point_of_sale/payment_methods/terminals.html);

- 

Cash drawers;

- 

[Cash machines](point_of_sale/payment_methods/cash_machines.html);

- 

[Scales](point_of_sale/pos_hardware.html#pos-hardware-scale);

- 

[Barcode scanners](point_of_sale/shop/barcode.html);

- 

[Customer displays](point_of_sale/pos_hardware.html#pos-hardware-display);

- 

[Preparation displays](point_of_sale/preparation.html);

- 

[Electronic shelf labels](point_of_sale/pricing/electronic_labels.html).

This hardware can be connected directly or through an[ IoT system](../general/iot.html).

See also

[ Odoo Tutorials: Point of Sale tutorials](https://www.odoo.com/slides/point-of-sale-28)

- [Use](point_of_sale/use.html)
  - [Receipts](point_of_sale/use/receipts.html)
  - [Invoices](point_of_sale/use/pos_invoices.html)
- [Products](point_of_sale/products.html)
- [Configuration](#)
  - [Local Network Access](point_of_sale/configuration/pos_lna.html)
  - [ePOS printers](point_of_sale/configuration/epos_printers.html)
  - [Self-signed certificate for ePOS printers](point_of_sale/configuration/epos_ssc.html)
  - [IoT system connection](point_of_sale/configuration/pos_iot.html)
- [Hardware](point_of_sale/pos_hardware.html)
- [Multi-employee management](point_of_sale/employee_login.html)
- [Preparation display](point_of_sale/preparation.html)
- [Self-ordering](point_of_sale/self_order.html)
- [Shop features](#)
  - [Sales orders](point_of_sale/shop/sales_order.html)
  - [Barcodes](point_of_sale/shop/barcode.html)
  - [Serial numbers and lots](point_of_sale/shop/serial_numbers.html)
  - [Ship later](point_of_sale/shop/ship_later.html)
- [Restaurant features](point_of_sale/restaurant.html)
- [Pricing features](#)
  - [Discounts](point_of_sale/pricing/discounts.html)
  - [Discount tags (barcode scanner)](point_of_sale/pricing/discount_tags.html)
  - [Loyalty programs](point_of_sale/pricing/loyalty.html)
  - [Pricelists](point_of_sale/pricing/pricelists.html)
  - [Flexible taxes (fiscal positions)](point_of_sale/pricing/fiscal_position.html)
  - [Cash rounding](point_of_sale/pricing/cash_rounding.html)
  - [Electronic shelf labels](point_of_sale/pricing/electronic_labels.html)
- [Payment methods](point_of_sale/payment_methods.html)
  - [Cash machines](point_of_sale/payment_methods/cash_machines.html)
    - [Glory](point_of_sale/payment_methods/cash_machines/glory.html)
  - [Customer account](point_of_sale/payment_methods/customer_credit.html)
  - [QR code payments](point_of_sale/payment_methods/qr_code_payment.html)
  - [Payment terminals](point_of_sale/payment_methods/terminals.html)
    - [Adyen](point_of_sale/payment_methods/terminals/adyen.html)
    - [DPO Pay](point_of_sale/payment_methods/terminals/dpo.html)
    - [Ingenico](point_of_sale/payment_methods/terminals/ingenico.html)
    - [Mercado Pago](point_of_sale/payment_methods/terminals/mercado_pago.html)
    - [Pine Labs](point_of_sale/payment_methods/terminals/pine_labs.html)
    - [QFPay](point_of_sale/payment_methods/terminals/qfpay.html)
    - [Razorpay](point_of_sale/payment_methods/terminals/razorpay.html)
    - [SIX](point_of_sale/payment_methods/terminals/six.html)
    - [Stripe](point_of_sale/payment_methods/terminals/stripe.html)
    - [Tyro](point_of_sale/payment_methods/terminals/tyro.html)
    - [Viva.com](point_of_sale/payment_methods/terminals/viva_com.html)
    - [Worldline](point_of_sale/payment_methods/terminals/worldline.html)
- [Online food delivery](point_of_sale/online_food_delivery.html)
- [Reporting](point_of_sale/reporting.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](point_of_sale/use.html)|
- [previous](sales/gelato.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Sales](../sales.html)»
- [Point of Sale]()