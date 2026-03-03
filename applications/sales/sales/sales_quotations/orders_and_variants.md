> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/sales_quotations/orders_and_variants.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/sales_quotations/orders_and_variants.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/sales_quotations/orders_and_variants.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/sales_quotations/orders_and_variants.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](pdf_quote_builder.html)|
- [previous](different_addresses.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Product variants on quotations and sales orders]()

# Product variants on quotations and sales orders[](#product-variants-on-quotations-and-sales-orders)

Before getting into detail about how to use product variants on quotations and sales orders, it’s recommended to learn about[ Product variants](../products_prices/products/variants.html)in Odoo.

Once familiarized with the basics surrounding product variants, the following covers how product variants can be added to quotations and sales orders using the* product configurator* or* order grid entry*.

Note

 It should be noted that the setting is titled,*Variant Grid Entry* on the* Sales* app settings page, and titled,*Order Grid Entry* on product forms. So, be sure to keep that in mind.

## Settings[](#settings)

When working with product variants, Odoo uses the product configurator, by default. To add the variant grid entry option, that feature** must** be enabled in the Odoo* Sales* application. The variant grid entry option provides a pop-up window on the quotation/sales order to simplify the variant selection process.

To enable that setting, go to Sales app ‣ Configuration ‣ Settings, and scroll to the Product Catalog section. Then, check the box next to the Variant Grid Entry option, and click Save.

Note

 Of course, the Variants feature** must** also be activated, in order to use product variants on quotations and sales orders.

## Product configuration[](#product-configuration)

Once the Variant Grid Entry setting is enabled, both options (*Product Configurator* and* Order Grid Entry*) become available on every product form.

To configure a product form to use either a product configurator or variant grid entry, start by navigating to Sales app ‣ Products ‣ Products to view all the products in the database.

Then, select the desired product to configure, or click New, to create a new product from scratch. Once on the product form, click into the Attributes & Variants tab, where product variants can be viewed, modified, and added.

At the bottom of the Attributes & Variants tab, there is a Sales Variant Selection section with two options:Product Configurator and Order Grid Entry.

Note

 It should be noted that these options** only** appear if at least two values of an attribute have been added to the record.

These options determine which method is used when adding product variants to quotations or sales orders.

The Product Configurator provides a pop-up window that neatly displays all the available product variants for that particular product when it’s added to a quotation. However, only one variant can be selected/added at a time.

The Order Grid Entry provides the same information as the Product Configurator in a table layout, allowing the user to select larger numbers of unique product variants, and add them to a quotation/sales order, in a single view.

## Product configurator[](#product-configurator)

The product configurator feature appears as a Configure pop-up window, as soon as a product with (at least two) variants is added to a quotation or sales order, but** only** if the Product Configurator option is selected on its product form.

Note

 This Configure pop-up window also appears if the Order Grid Entry setting is** not** activated, as it is the default option Odoo uses when dealing with product variants on quotations and/or sales orders.

The Product Configurator option lets salespeople choose exactly which product variant to add to the quotation or sales order using a format similar to online shopping.

## Order grid entry[](#order-grid-entry)

The order grid entry feature appears as a Choose Product Variants pop-up window, as soon as a product with (at least two) variants is added to a quotation or sales order, but** only** if the Order Grid Entry option is selected on its product form.

The Choose Product Variants pop-up window features all the variant options for that particular product. From this pop-up window, the salesperson can designate how many of each variant they’d like to add to the quotation/sales order at once.

When all the desired quantities and variants have been selected, the salesperson simply clicks Confirm, and those orders are instantly added to the quotation/sales order in the Order Lines tab.

See also

[ Product variants](../products_prices/products/variants.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/sales_quotations/orders_and_variants.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](pdf_quote_builder.html)|
- [previous](different_addresses.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Sales quotations](../sales_quotations.html)»
- [Product variants on quotations and sales orders]()