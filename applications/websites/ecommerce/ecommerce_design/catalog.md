> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/ecommerce_design/catalog.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/ecommerce_design/catalog.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/ecommerce_design/catalog.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/ecommerce_design/catalog.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](additional_features.html)|
- [previous](product_page.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [eCommerce design](../ecommerce_design.html)»
- [Product catalog]()

# Product catalog[](#product-catalog)

The e-commerce catalog displays products for customers to browse. It is organized using[ product categories](../configuration/categories_variants.html#ecommerce-categories-variants-categories), available[ product variants](../configuration/categories_variants.html#ecommerce-categories-variants-product-variants), sorting options, and navigation paths. Essentially, the e-commerce catalog is the shop page of your website.

The product catalog features a[ toolbar and some filters](#ecommerce-catalog-toolbar-and-filters)in the sidebar (or slide-out menu), along with a dedicated[ product listing area](#ecommerce-catalog-product-listing). Additionally, the shop and category pages’[layout](#ecommerce-catalog-customize-layout), as well as the[ e-commerce footer](#ecommerce-catalog-footer), can be customized, and you can add[ building blocks](#ecommerce-catalog-catalog-blocks)as needed.

To customize the catalog, go to the shop page, click Edit in the upper-right corner, select the section you want to change, and navigate to the Style tab.

## Toolbar and filters[](#toolbar-and-filters)

The toolbar and sidebar (or slide-out menu) provide advanced filtering tools to help customers search and navigate the product catalog using[ categories](#ecommerce-catalog-categories)and[ attributes](#ecommerce-catalog-attributes).

Tip

 If you do not want to display a toolbar or sidebar, disable all related options in the website editor,[hide attributes](../configuration/categories_variants.html#ecommerce-categories-variants-attributes), and make sure to only assign one pricelist to the website.

### Categories[](#categories)

To create a[ category](../configuration/categories_variants.html#ecommerce-categories-variants-categories)quick access in the toolbar or general access in the sidebar, click the Top and/or Sidebar button next to Categories, and choose a Style for them. When the Sidebar is selected, the option Collapse Category Recursive appears, allowing you to collapse the category in the sidebar.

Note

 The category filters located in the sidebar are not affected by the Filters setting.

### Toolbar[](#toolbar)

It is possible to display a search bar or sort-by options in the toolbar of the shop page by clicking the Sort By and/or Search buttons next to the Toolbar label. Toggle the Floating switch on to always display the search bar, the[ pricelist selector](../configuration/prices.html#ecommerce-prices-pricelists)(if any), and sort-by options at the bottom of the window, even when scrolling, and select a Default Sort option.

Note

 The default sort applies to* all*[ categories](../configuration/categories_variants.html#ecommerce-categories-variants-categories).

### Filters[](#filters)

Set the Filters field to:

- 

Sidebar: to display filters in the side panel;

- 

Off-screen menu: to display filters in a slide-out menu that opens when clicking the** Filters button in the toolbar;

- 

Hide: to hide filters entirely.

By default, two Filters are enabled:

- 

Price: Use the switch to display a Price Range bar, which allows customers to filter products according to a specific price range by dragging adjustable handles.

- 

Tags: Toggle the switch to display product Tags on the shop page, and allow customers to filter products using those tags by going to the Tags section.

Tip

 To create product tags on your e-commerce, go to Website ‣ eCommerce ‣ Product Tags, and click New. Add a Tag name, toggle the Visible to customers switch, and select a Color. Optionally, add an image. Then go to the product form, and assign the relevant tags where needed.

For[ rental products](../../../sales/rental.html), you can also add a Rental Date option to display a date range calendar to check their availability over a specific period.

#### Attributes[](#attributes)

When you offer[ product variants](../configuration/categories_variants.html#ecommerce-categories-variants-product-variants)with different[ attributes](../configuration/categories_variants.html#ecommerce-categories-variants-attributes), those options appear in the sidebar or slide-out menu when filters are shown. The menu automatically adapts to the number of attribute sections:

- 

**Up to 4 attributes**: all the attribute values are displayed.

- 

**More than 4 attributes**: the sections are automatically collapsed.

Note

- 

 For Radio and Select[ display types](../../../sales/sales/products_prices/products/variants.html#products-variants-attributes), a View More button appears when there are more than** 8** values, and a search field when the number of values exceeds** 20**.

- 

At least two attribute values are required for the filter to be visible.

- 

The attribute filters located in the sidebar or slide-out menu are affected by the Filters setting.

See also

- 

[ Product variants](../../../sales/sales/products_prices/products/variants.html)

- 

[Categories and variants](../configuration/categories_variants.html)

## Product listing area[](#product-listing-area)

Define the number of products to display on your shop pages by configuring the Size displayed per page and line, and specify the number of columns for Mobile devices.

Note

 The number of products displayed on a page may affect performance and page loading speed.

In addition, you can manually change a product’s position on the shop page or product category page. To do so, click a specific product, change its Size, and Re-order it using the arrows in the Product section of the Style tab. The**(double left arrow) and**(double right arrow) buttons allow you to move the product to the extreme left or right, and the**(single left arrow) and**(single right arrow) buttons allow you to move it one row to the left or right. You can also choose or create a[ ribbon or badge](additional_features.html#ecommerce-products-additional-features-product-highlight)to highlight a specific product.

Tip

 It is also possible to change the products’ positions on the shop page by going to Website ‣ eCommerce ‣ Products, switching to the list view, and dragging and dropping the products within the list.

### Product card design[](#product-card-design)

To customize the product cards’ design, choose a Products Design, click the**(paint brush)icon next to it to:

- 

Choose a Preset layout;

- 

Adapt the General design;

- 

Customize the Text & content(e.g., show a Description, and Ratings);

- 

Customize the Images’ layout (e.g., enable Secondary Image to show a second image when hovering over the product image on the shop or category page);

- 

Enable some Actions(e.g.,**[Add to cart](../checkout.html#ecommerce-checkout-add-to-cart),**[Compare](additional_features.html#ecommerce-products-additional-features-product-comparison), or**[ Wishlist](additional_features.html#ecommerce-products-additional-features-wishlists)) and customize their placement.

Tip

 You can also add a[ variant picture](../configuration/categories_variants.html#ecommerce-categories-variants-attributes)on the product card.

## Shop and category page design[](#shop-and-category-page-design)

The design of the shop and individual category pages can be customized as follows:

- 

Choose whether the Content Width of the shop and category pages should be Regular or Full width.

- 

Define the headers: navigate to the relevant page, then change the header directly on the page if needed. Toggle the Show Title and/or the Center Content switches. For product category pages, toggle the Show Description switch to show the[ category description](../configuration/categories_variants.html#ecommerce-categories-variants-categories).

- 

Use[ building blocks](../../website/web_design/building_blocks.html)to add content in the top/bottom section of the page, either for the entire shop page or for a specific category. In the latter case, the block appears* only* when filtering by that category. To do so, move the block to the far top or bottom section to display it on the general shop page or to the area below the category’s name at the top or beneath the product list to display it only when filtering by that specific category.

Tip

  - 

 Adding content to an e-commerce category page helps improve the[ SEO](../../website/structure/seo.html)strategy. Using keywords linked to the products or the e-commerce categories can also increase organic traffic. Additionally, each category has its own specific URL that can be pointed to and is indexed by search engines.

  - 

E-commerce categories can also be added as[ mega menu items](../../website/structure/header_footer.html#website-header-footer-mega-menus)for quick access.

  - 

It is also possible to customize individual[ product pages](product_page.html).

## Catalog blocks[](#catalog-blocks)

The Catalog[ building blocks](../../website/web_design/building_blocks.html)can be used, for example, to create quick access to the shop page, showcase specific product categories, highlight a specific product selection, or add a banner with general information or promotions.

Depending on the selected template, you can[ customize](../../website/web_design/building_blocks.html#website-building-blocks-edit)the blocks in the Style tab.

Example

 For example, this specific Catalog block template displays a selection of products and can be customized to:

- 

Adapt the block’s design.

- 

Select a Cards Design, and[ configure](#ecommerce-catalog-products-design)it using the**(paint brush)icon.

- 

Define which items are shown in the block by selecting the relevant Filter option, e.g.,Newest Products to show the latest arrivals.

- 

Select a specific product category in the Category dropdown list.

- 

Filter products by toggling the Tags and/or Show variants options.

## E-commerce-specific website footer[](#e-commerce-specific-website-footer)

The[ website footer](../../website/structure/header_footer.html#website-header-footer-footer-design)can also be configured to use the e-commerce-specific template. Then, add the relevant[ links](../../website/web_design/elements.html#website-elements-links), and adapt the footer’s text and layout as needed in the website editor. The[ available payment methods](../../../finance/payment_providers.html)are also shown in this footer. To adapt their display, go to the Supported Payment Methods section in the website editor.

Note

 It is not possible to create a customized footer per category.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/ecommerce_design/catalog.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](additional_features.html)|
- [previous](product_page.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [eCommerce design](../ecommerce_design.html)»
- [Product catalog]()