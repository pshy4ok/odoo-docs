> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/sales_quotations/margin.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/sales_quotations/margin.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/sales_quotations/margin.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/sales_quotations/margin.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/sales_quotations/margin.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/sales_quotations/margin.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/sales_quotations/margin.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/sales_quotations/margin.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/sales_quotations/margin.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/sales_quotations/margin.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/sales_quotations/margin.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/sales_quotations/margin.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/sales_quotations/margin.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/sales_quotations/margin.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/sales_quotations/margin.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/sales_quotations/margin.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/sales_quotations/margin.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/sales_quotations/margin.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/sales_quotations/margin.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/sales_quotations/margin.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/sales_quotations/margin.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](optional_products.html)|
- [previous](quote_template.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Margins]()

# Margins[](#margins)

The sales margin is the profit gained from the sale of a product or service after all the costs related to it have been accounted for.

In the Odoo** Sales** application, it is possible to show sales margins on quotations and sales orders. Salespeople can use the feature for better management and monitoring of profitability.

## Configuration[](#configuration)

To activate the* Margins* feature, go to the Sales app ‣ Configuration ‣ Settings. In the Pricing section, tick the Margins checkbox. Then click Save.

### Configure price and cost[](#configure-price-and-cost)

To automatically calculate the sales margin for each quotation or sales order line item, go to Sales app ‣ Products ‣ Products. Fill out the Sales Price and Cost fields in the General Information tab for every product.

Odoo calculates the margin by:
\[Sales~Margin = Sales~Price - Cost\]

The margin percentage is calculated by:
\[\frac{Sales~Price - Cost~Price}{Sales~Price} \times 100\]

## Compute margins on sales orders[](#compute-margins-on-sales-orders)

Go to Sales app ‣ Orders ‣ Quotations and click the New button to begin a new quotation. Fill out the quotation with the necessary information. While adding products to the quotation, a new field,Margin, automatically appears at the bottom of the document. This field displays the order’s total margin in the configured currency as well as the percentage.

To display a product’s margin and the margin percentage per line item, click the**(settings adjust)icon in the Order Lines tab.

Then, tick the checkboxes for Margin and Margin(%). The Margin column shows the profit to earn from the sale after accounting for all associated costs. It displays in the configured currency value. The Margin(%)shows the margin value as a percentage. The margin for one unit is multiplied by the quantity to determine the margin for the entire line.

The Margin and Margin(%)columns are not displayed by default, but once enabled, the columns appear on all new and existing quotations and SOs.

Note

 The Margin and Margin (%)columns are not editable since they are automatic calculations. To change the calculation, refer to[ Configure price and cost](#sales-quotations-margin-configure-price-and-cost)section for more information.

## Margin calculation with a pricelist[](#margin-calculation-with-a-pricelist)

To calculate the margin with an applied pricelist, begin with configuring a pricelist for the product. Follow these steps:

- 

Go to Sales app ‣ Products ‣ Pricelists and click the New button.

- 

Enter the name of the pricelist and click Add a line to create a new pricelist rule.

- 

Configure the pricelist and click Save & Close button.

- 

Go to Sales app ‣ Orders ‣ Quotations and create a quotation.

- 

In the Pricelist field, select the newly made pricelist.

- 

Click on Update Prices to refresh the product price and margin.

Example

 To apply a seasonal 5% discount on blue denim jeans that requires a minumim of two pairs of jeans in an order and is valid only from October to the end of December, the pricelist rule should look like this:

After saving the pricelist, go to the desired SO and select the newly created pricelist, and adjust the quantity according to the pricelist’s rule.

After the changes are made, click** Update Prices to update the Margin,Margin (%), and Amount. The margin is recalculated based on the pricelist-adjusted product’s sales price and cost.

Tip

 Another way to visualize the impact of margins on sales orders is to go to Sales app ‣ Orders ‣ Quotations, select the**(area chart)icon or**(pivot)icon, click Measures drop-down button and change it to Margin to see margin contributions across the customer base.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/sales_quotations/margin.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](optional_products.html)|
- [previous](quote_template.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Margins]()