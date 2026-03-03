> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/configuration/categories_variants.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/configuration/categories_variants.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/configuration/categories_variants.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/configuration/categories_variants.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/configuration/categories_variants.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/configuration/categories_variants.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/configuration/categories_variants.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/configuration/categories_variants.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/configuration/categories_variants.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/configuration/categories_variants.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/configuration/categories_variants.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/configuration/categories_variants.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/configuration/categories_variants.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/configuration/categories_variants.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/configuration/categories_variants.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/configuration/categories_variants.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/configuration/categories_variants.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/configuration/categories_variants.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/configuration/categories_variants.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/configuration/categories_variants.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/configuration/categories_variants.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](prices.html)|
- [previous](products.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [Configuration](../configuration.html)»
- [Categories and variants]()

# Categories and variants[](#categories-and-variants)

Odoo eCommerce provides multiple ways to configure,[present](../ecommerce_design/catalog.html), and sell different product options to customers while organizing products by category for a better overview and smoother navigation.

## Product variants[](#product-variants)

[Product variants](../../../sales/sales/products_prices/products/variants.html)are different versions of the same product, created by combining[ attributes](../../../sales/sales/products_prices/products/variants.html#products-variants-attributes)like color, size, material, etc., which can lead to differences in price and/or availability.

To configure product variants for a product:

- 

Go to Website ‣ Configuration ‣ Settings.

- 

Scroll down to the eCommerce section and enable the Product Variants feature.

- 

Access the[ product form](products.html#ecommerce-products-product-form)and go to the Attributes & Variants tab.

- 

Click Add a line and select the relevant attribute and its values. Repeat this step for each additional attribute.

The product variants are created automatically (or not) based on the[ attribute’s configuration](../../../sales/sales/products_prices/products/variants.html#products-variants-attributes).

See also

[ Product variants](../../../sales/sales/products_prices/products/variants.html)

### Attributes[](#attributes)

Attributes refer to the characteristics of a product, such as its color or material. Each attribute includes a set of values.

Once your attributes are[ created](../../../sales/sales/products_prices/products/variants.html#products-variants-attributes), set the following options on the attribute form to control where and/or how they appear on the website:

- 

eCommerce Filter: Set the field to Visible to make the attribute available in the shop’s filter section.

- 

On Product Cards: Set the field to Visible or Hover to display attributes on the product card on the shop page. These options are only available when[ variants are created instantly for the attribute](../../../sales/sales/products_prices/products/variants.html#products-variants-attributes).

When the field is set to Visible, the Show Thumbnails option can be toggled to show a product variant image instead of the attribute values.

It is also possible to add a variant picture on the product card on the shop page. To do so, go to the product form, click the** Variants[ smart button](../../../sales/sales/products_prices/products/variants.html#products-variants-variants-smart-button), select a variant, and click the**(Edit)icon to add a picture for each variant. Make sure that the[ Show Thumbnails](#ecommerce-categories-variants-attributes)option is enabled on the attribute form.

#### Attribute categories[](#attribute-categories)

To group similar attributes under the same section when[ comparing products](../ecommerce_design/additional_features.html#ecommerce-products-additional-features-product-comparison), select the relevant eCommerce Category or create a new one. Click the**(internal link)icon next to the category name to:

- 

Rename the category.

- 

Change its Sequence.

- 

Reorder the Related Attributes to define the order in which they are displayed in the comparison summary.

- 

Add attributes to the category by clicking Add a line.

## E-commerce categories[](#e-commerce-categories)

E-commerce categories are used to organize products into groups, making it easier for customers to browse the online store.

To create e-commerce categories, go to Website ‣ eCommerce ‣ eCommerce Categories, and click New. On the category form, add a Name, optionally enter a Parent category, restrict it to a specific Website, and write a Description, if needed. You can also add a Cover Image for the category.

To use eCommerce categories, go to Website ‣ eCommerce ‣ Products, select the product you wish to modify, go to the Sales tab, navigate to the Ecommerce shop section, and select the Categories it belongs to.

Note

- 

 A single product can belong to multiple e-commerce categories.

- 

Define how to[ display categories](../ecommerce_design/catalog.html#ecommerce-catalog-categories)on the shop page.

- 

Categories that do not contain any products are not visible on the shop page.

See also

[ Products](products.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/configuration/categories_variants.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](prices.html)|
- [previous](products.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [Configuration](../configuration.html)»
- [Categories and variants]()