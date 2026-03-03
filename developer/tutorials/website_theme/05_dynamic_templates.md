> Source: https://www.odoo.com/documentation/19.0/developer/tutorials/website_theme/05_dynamic_templates.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/tutorials/website_theme/05_dynamic_templates.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/tutorials/website_theme/05_dynamic_templates.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/tutorials/website_theme/05_dynamic_templates.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/tutorials/website_theme/05_dynamic_templates.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/tutorials/website_theme/05_dynamic_templates.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/tutorials/website_theme/05_dynamic_templates.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/tutorials/website_theme/05_dynamic_templates.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/tutorials/website_theme/05_dynamic_templates.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/tutorials/website_theme/05_dynamic_templates.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/tutorials/website_theme/05_dynamic_templates.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/tutorials/website_theme/05_dynamic_templates.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/tutorials/website_theme/05_dynamic_templates.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/tutorials/website_theme/05_dynamic_templates.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/tutorials/website_theme/05_dynamic_templates.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/tutorials/website_theme/05_dynamic_templates.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/tutorials/website_theme/05_dynamic_templates.html)

- [Master](https://www.odoo.com/documentation/master/developer/tutorials/website_theme/05_dynamic_templates.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/tutorials/website_theme/05_dynamic_templates.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/tutorials/website_theme/05_dynamic_templates.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/tutorials/website_theme/05_dynamic_templates.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](06_going_live.html)|
- [previous](04_customisation_part2.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Build a website theme](../website_theme.html)»
- [Chapter 5 - Dynamic templates]()

# Chapter 5 - Dynamic templates[](#chapter-5-dynamic-templates)

## Adapt the shop template[](#adapt-the-shop-template)

Now, let’s adapt the dynamic sections of the website. As you may know, some pages such as those for eCommerce are automatically generated. Pages like the shop, product, and checkout are automatically generated when the` website_sale` application is installed. These template pages pull their displayed information from the backend.

To modify these pages, we need to edit the standard Odoo template. This can be done using SCSS, presets, and especially XPath. Locate the standard Odoo template you want to modify and extend it using` XPath`. Following the Airproof design, let’s begin by modifying the shop view.

- 

First, locate the standard template in Odoo :website_sale ‣ templates.xml ‣ id=”products”.

- 

Apply all changes in your` website_sale_templates.xml` file. Start by:

  - 

Add a banner.

  - 

Adapt the filtering on the left.

  - 

Remove the search bar (you can remove it from both the shop and the product pages at the same time).

  - 

Move the breadcrumb.

  - 

Hide the list or grid view option.

  - 

Display only 3 products per row.

  - 

Create the appropriate design and information for the product cards.

Tip

- 

 Apply your modifications using presets, XPath and SCSS.

- 

To enable attribute/variant filtering, activate the[ Product variants](../../../applications/sales/sales/products_prices/products/variants.html)option in the website backend settings and[ configure attributes and variants](../../../applications/websites/ecommerce/configuration/categories_variants.html#ecommerce-categories-variants-product-variants)for the products.

Find the solution in our Airproof example on[ presets.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/data/presets.xml),[website.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/data/website.xml),[website_sale_templates.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/views/website_sale_templates.xml)part* shop page*, and[ shop.scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/pages/shop.scss).

## Adapt the product page template[](#adapt-the-product-page-template)

The client is thrilled with the shop modifications. Next, let’s apply our design to the product pages. Based on the Airproof design below, adapt a few elements including:

- 

Remove the search bar (if not done with the previous exercise).

- 

Move the breadcrumb.

- 

Remove the quantity selector, Terms and Conditions, and share icons.

- 

Update the Add to cart button icon.

- 

Enable the accordion “*More information*”.

- 

Insert the product specifications (section that only appears when the product has just one variant per attribute) into the accordion containing the “*more information*” section.

- 

Design the appropriate layout for the product images carousel.

- 

Add a title and apply the previously created product template to the` Alternative products` section (ensure alternative products are assigned on the product in the backend for this section to appear).

- 

Implement a new drop zone below product details, visible on all products. As a use case, add an` Text-Image` building block using the Website Builder (e.g.: See Airproof product page screenshot with “*Six reasons to buy…*”).

See also

 See reference documentation on how to create a[ Drop zone](../../howtos/website_themes/layout.html#website-themes-layout-dropzone).

Tip

- 

 Make your modifications using presets, XPath, and SCSS. Be sure to comment your code properly so you can find your way around.

- 

The drop zone will be visible on all products. To create a specific dropzone per product, you need to add a new field to the product model.

Find the solution in our Airproof example on[ presets.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/data/presets.xml),[website_sale_templates.xml](https://github.com/odoo/tutorials/blob/19.0/website_airproof/views/website_sale_templates.xml)part* product page*, and[ product_page.scss](https://github.com/odoo/tutorials/blob/19.0/website_airproof/static/src/scss/pages/product_page.scss).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/tutorials/website_theme/05_dynamic_templates.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](06_going_live.html)|
- [previous](04_customisation_part2.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Build a website theme](../website_theme.html)»
- [Chapter 5 - Dynamic templates]()