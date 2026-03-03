> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/pricing/cash_rounding.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/pricing/cash_rounding.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/pricing/cash_rounding.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/pricing/cash_rounding.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](electronic_labels.html)|
- [previous](fiscal_position.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Pricing features](../pricing.html)»
- [Cash rounding]()

# Cash rounding[](#cash-rounding)

**Cash rounding** is required when the lowest physical denomination of currency, or the smallest coin, is higher than the minimum unit of account.

For example, some countries require their companies to round up or down the total amount of an invoice to the nearest five cents, when the payment is made in cash.

Each point of sale in Odoo can be configured to apply cash rounding to the totals of its bills or receipts.

## Configuration[](#configuration)

Go to Point of Sale ‣ Configuration ‣ Settings and enable* Cash Rounding*, then click on* Save*.

Go to Point of Sale ‣ Configuration ‣ Point of Sale, open the point of sale you want to configure, and enable the* Cash Rounding* option.

To define the** Rounding Method**, open the drop-down list and click on* Create and Edit…*.

Define here your* Rounding Precision*,*Profit Account*, and* Loss Account*, then save both the Rounding Method and your Point of Sale settings.

All total amounts of this point of sale now add a line to apply the rounding according to your settings.

Note

 Odoo Point of Sale only supports the Add a rounding line rounding strategy.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/pricing/cash_rounding.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](electronic_labels.html)|
- [previous](fiscal_position.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Pricing features](../pricing.html)»
- [Cash rounding]()