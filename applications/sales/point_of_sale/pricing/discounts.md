> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/pricing/discounts.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/pricing/discounts.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/pricing/discounts.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/pricing/discounts.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/pricing/discounts.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/pricing/discounts.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/pricing/discounts.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/pricing/discounts.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/pricing/discounts.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/pricing/discounts.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/pricing/discounts.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/pricing/discounts.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/pricing/discounts.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/pricing/discounts.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/pricing/discounts.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/pricing/discounts.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/pricing/discounts.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/pricing/discounts.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/pricing/discounts.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/pricing/discounts.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/pricing/discounts.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](discount_tags.html)|
- [previous](../pricing.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Pricing features](../pricing.html)»
- [Discounts]()

# Discounts[](#discounts)

By offering discounts, you can entice your customers and drastically increase your revenue. It is vital to offer discounts, whether they are time-limited, seasonal or manually given.

To manage discounts, Odoo has powerful features that help set up a pricing strategy tailored to every business.

## Apply manual discounts[](#apply-manual-discounts)

If you seldom use discounts, applying manual ones might be the easiest solution for your point of sale.

You can either apply a discount on the whole order or on specific products inside an order.

### Apply a discount on a product[](#apply-a-discount-on-a-product)

From the POS register, use the* Disc* button.

Then, you can input a discount over the product that is currently selected.

### Apply a global discount[](#apply-a-global-discount)

To apply a discount on the whole order, go to Point of Sale ‣ Configuration ‣ Point of Sale and select your PoS.

Once on your PoS form, select* Global Discounts*, under the* Pricing* category.

Now, you have a new* Discount* button appearing on your PoS interface.

Click on it and enter the wanted discount.

Note

 On this example, there is a global discount of 50% as well as a specific 50% discount on oranges.

## Apply time-limited discounts[](#apply-time-limited-discounts)

To activate time-limited discounts, you must activate the* Pricelists* feature. To do so, go to Point of Sale ‣ Configuration ‣ Point of Sale and open your PoS. Then, enable the pricelist feature.

Once activated, you must choose the pricelists you want to make available in the PoS and define a default one.

### Create a pricelist[](#create-a-pricelist)

By default, Odoo has a* Public Pricelist* configured. To create more, go to Point of Sale ‣ Products ‣ Pricelists. Then click on create.

When creating a pricelist, you can set several criteria to use a specific price: period, min. quantity, etc. You can also decide to apply that pricelist on specific products or on the whole range.

### Using a pricelist with the PoS interface[](#using-a-pricelist-with-the-pos-interface)

On the PoS interface, a new button appears. Use it to select a pricelist.

Click on it to instantly update the prices with the selected pricelist. Then, you can finalize the order.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/pricing/discounts.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](discount_tags.html)|
- [previous](../pricing.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Pricing features](../pricing.html)»
- [Discounts]()