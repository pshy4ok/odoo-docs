> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/pricing/fiscal_position.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/pricing/fiscal_position.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/pricing/fiscal_position.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/pricing/fiscal_position.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](cash_rounding.html)|
- [previous](pricelists.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Pricing features](../pricing.html)»
- [Flexible taxes (fiscal positions)]()

# Flexible taxes (fiscal positions)[](#flexible-taxes-fiscal-positions)

When running a business, you may need to apply different taxes and record transactions on various accounts based on the location and type of business of your customers and providers.

The** fiscal positions** feature enables you to establish rules that automatically select the right taxes and accounts used for each transaction.

See also

- 

[ Fiscal positions (tax and account mapping)](../../../finance/accounting/taxes/fiscal_positions.html)

- 

[Taxes](../../../finance/accounting/taxes.html)

## Configuration[](#configuration)

To enable the feature, go to Point of Sale ‣ Configuration ‣ Settings, scroll down to the Accounting section, and enable Flexible Taxes.

Then, set a default fiscal position that should be applied to all sales in the selected POS in the Default field. You can also add more fiscal positions to choose from in the Allowed field.

According to the[ fiscal localization package](../../../finance/fiscal_localizations.html)activated, several fiscal positions are preconfigured and can be set and used in POS. However, you can also[ create new fiscal positions](../../../finance/accounting/taxes/fiscal_positions.html#fiscal-positions-configuration).

Note

 If you do not set a fiscal position, the tax remains as defined in the** customer taxes** field on the product form.

## Use fiscal positions[](#use-fiscal-positions)

Open the[ POS register](../use.html#pos-use-open-register)to use one of the allowed fiscal positions. Then, click the Tax button next to the** book-shaped** icon and select a fiscal position from the list. Doing so applies the defined rules automatically to all the products subject to the chosen fiscal position’s regulations.

Note

 If a default fiscal position is set, the tax button displays the name of the fiscal position.

See also

[ Fiscal positions (tax and account mapping)](../../../finance/accounting/taxes/fiscal_positions.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/pricing/fiscal_position.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](cash_rounding.html)|
- [previous](pricelists.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Pricing features](../pricing.html)»
- [Flexible taxes (fiscal positions)]()