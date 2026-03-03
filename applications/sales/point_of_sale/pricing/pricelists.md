> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/pricing/pricelists.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/pricing/pricelists.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/pricing/pricelists.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/pricing/pricelists.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/pricing/pricelists.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/pricing/pricelists.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/pricing/pricelists.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/pricing/pricelists.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/pricing/pricelists.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/pricing/pricelists.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/pricing/pricelists.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/pricing/pricelists.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/pricing/pricelists.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/pricing/pricelists.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/pricing/pricelists.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/pricing/pricelists.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/pricing/pricelists.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/pricing/pricelists.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/pricing/pricelists.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/pricing/pricelists.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/pricing/pricelists.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](fiscal_position.html)|
- [previous](loyalty.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Pricing features](../pricing.html)»
- [Pricelists]()

# Pricelists[](#pricelists)

Pricelists allow you to adjust product prices depending on various criteria automatically. For example, you can set POS-specific prices, create temporary discount periods, reward specific customers, or offer discounts when set quantities are ordered.

## Configuration[](#configuration)

Navigate to the[ general POS app settings](../use.html#pos-use-settings)and ensure Flexible Pricelists are enabled under the Pricing section.

[Multiple prices per product](#pricelists-simple)is the default pricelist option for setting simple fixed price rules per product. Select[ Advanced price rules (discounts, formulas)](#pricelists-advanced)to apply price rules to multiple products at once and to compute prices dynamically using percentage discounts or more complex formulas in addition to setting fixed prices.

Note

 The selected pricelist type applies to the entire database, including the[ Sales](../../sales/products_prices/prices/pricing.html)and[ eCommerce](../../../websites/ecommerce/configuration/prices.html#ecommerce-prices-pricelists)apps.

### Create pricelists[](#create-pricelists)

Go to Point of Sale ‣ Products ‣ Pricelists and click New or select an existing pricelist. The pricelist setup differs depending on the[ selected pricelist option](#pricelists-configuration).

#### Multiple prices per product[](#multiple-prices-per-product)

When pricelists are configured to use the Multiple prices per product option, it is possible to use multiple fixed prices for different products or their variants depending, if necessary, on one or several conditions. To add a new price rule to a pricelist:

- 

Click Add a line, and select a** product** and its** variant** if needed.

- 

Add the condition(s):

  - 

a product quantity to be reached by using the Min. Quantity column;

  - 

a determined period during which the pricelist is applied by using the Start Date and End Date columns.

- 

Add the Price to be applied when the conditions are met (if any).

#### Advanced price rules[](#advanced-price-rules)

When pricelists are configured to use the Advanced price rules (discounts, formulas)option, it is possible to use percentage discounts/mark-ups and formulas in addition to using fixed prices. To add a new price rule to a pricelist, click Add a line. In the pop-up windows:

- 

Select a Computation method:

  - 

Fixed Price to set a new fixed price (similarly to the Multiple prices per product option).

  - 

Discount to compute a percentage discount (e.g.,`10.00`%) or mark-up (e.g.,`-10.00`%).

  - 

Formula to compute the price according to a formula. It is required to define what the calculation is** based on**(Sales Price,Cost, or Other Pricelist). You can then:

    - 

Apply a percentage Discount or mark-up.

    - 

Add an Extra Fee(e.g., $`5.00`) or subtract a fixed amount (e.g., $`-5.00`).

    - 

Define a[ Rounding Method](cash_rounding.html)by forcing the price after Discount to be a multiple of the value set. The Extra Fee is applied afterward.

Example

 To have the final price end with`.99`, set the Rounding Method to` 1.00` and the Extra Fee to`-0.01`.

    - 

Specify the minimum (e.g., $`20.00`) and maximum (e.g., $`50.00`) profit Margins for computations based on Cost.

- 

Select on which product(s) the price rule should be** applied**:

  - 

All Products

  - 

 a Product Category

  - 

 a Product

  - 

 a Product Variant

- 

 Add conditions, such as a specific quantity to reach for the price to change by using the Min. Quantity field or a specific period during which the pricelist should be applied by using the Validity fields.

### Select pricelists[](#select-pricelists)

Go to the[ specific POS settings](../use.html#pos-use-settings)and add all the available pricelists in the Available field, and set its** default pricelist** in the Default field.

Then,[access the POS register](../use.html#pos-use-open-register), click the** pricelists** button, and select the desired pricelist from the list.

Note

- 

 Multiple pricelists must be selected for the** pricelist button** to be displayed.

- 

If a pricelist is selected on a POS order while its conditions are** not** met, the price will** not** be adjusted.

Tip

 You can also set a pricelist to be selected automatically once a specific[ customer is set](../use.html#pos-use-customers). To do so, go to the customer form and switch to the preferred pricelist in the Pricelist field of the Sales & Purchase tab.

See also

- 

[ Pricelists](../../sales/products_prices/prices/pricing.html)

- 

[How to use pricelists in an ecommerce environment](../../../websites/ecommerce/configuration/prices.html#ecommerce-prices-pricelists)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/pricing/pricelists.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](fiscal_position.html)|
- [previous](loyalty.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Pricing features](../pricing.html)»
- [Pricelists]()