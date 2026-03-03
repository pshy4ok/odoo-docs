> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/ecommerce_design/additional_features.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/ecommerce_design/additional_features.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/ecommerce_design/additional_features.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/ecommerce_design/additional_features.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../checkout.html)|
- [previous](catalog.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [eCommerce design](../ecommerce_design.html)»
- [Additional features]()

# Additional features[](#additional-features)

Odoo eCommerce provides additional features for online shops, including a[ product comparison](#ecommerce-products-additional-features-product-comparison)tool, a[ wishlist](#ecommerce-products-additional-features-wishlists), and[ product highlight options](#ecommerce-products-additional-features-product-highlight).

## Product comparison[](#product-comparison)

The**(Add to compare) button allows website visitors to compare products based on their[ attributes](../configuration/categories_variants.html#ecommerce-categories-variants-attributes). Customers can click this button to select the products they wish to compare, then click Compare in the pop-up window at the bottom of the page to see the comparison summary.

This button can be enabled independently in different sections of the website:

Go to a product page, open the website editor, go to the Style tab, navigate to the Products Details section, and toggle the** Compare button. Once done, it becomes available on each product page that has attributes.

To display the**(Compare) button on the[ shop page](catalog.html#ecommerce-catalog-product-listing), open the website editor, go to the Style tab, and click the**(paint brush) icon next to Product Design. In the Actions section, toggle the**(Compare) button, and choose between Inline and On Hover.

Note

 You can only compare a maximum of four products at a time.

Tip

 Define[ attribute categories](../configuration/categories_variants.html#ecommerce-categories-variants-attribute-categories)to group similar attributes under the same section when comparing products.

## Wishlist[](#wishlist)

The**(Add to wishlist) button allows customers to add products to their wishlist, i.e., save them for later. It is enabled by default and available on each product page.

This button can be enabled independently in different sections of the website:

Go to a product page, open the website editor, go to the Style tab, navigate to the Products Details section, and toggle the** Wishlist button. Once done, it becomes available on each product page.

To display the**(Wishlist) button on the[ shop page](catalog.html#ecommerce-catalog-product-listing), open the website editor, go to Style, and click the**(paint brush) icon next to Product Design. In the Actions section, toggle the**(Wishlist) button and choose between Fixed and Fixed - On Hover.

To display the**(Wishlist) icon in the header, open the website editor, click the header, navigate to the Show/Hide Elements section, and toggle the**(Wishlist) icon next to Show Empty. If it is not enabled, the wishlist icon only appears when an item has been added to the wishlist. The number of items in the wishlist is also displayed next to the icon.

### Wishlist page[](#wishlist-page)

It is possible to customize the layout of the My Wishlist page. To do so, open the website editor while on the wishlist page, and in the Style tab under the Wishlist Page section, choose a Products Design. Depending on the selected design, adapt the layout according to Desktop or Mobile devices. Click the**(paint brush) icon next to Products Design to access more customization options.

Tip

- 

 Customers can move products from their cart to their wishlist by clicking the Save for later button in the Order summary[ checkout step](../checkout.html#ecommerce-checkout-review-order).

- 

On the My Wishlist page, customers can move products from their wishlist to the cart.

## Product highlight[](#product-highlight)

The eCommerce app allows you to highlight products to increase their visibility. To do so, go to Website ‣ eCommerce ‣ Product Ribbons. You can either use one of the preconfigured ribbons (Sold out,Sale,Out of stock or New!) or create a New one. Add a ribbon name, and select the method to Assign it:

- 

Manually: assign the ribbon manually.

- 

On Sale: the ribbon is displayed when the product is on sale, e.g., when using a[ comparison price](../configuration/prices.html#ecommerce-prices-permanent-discounts).

- 

When New: the ribbon is displayed when a new product is added. Specify the number of days after publication it should be displayed.

- 

when out of stock: the ribbon is displayed when the product is currently no longer available.

Choose its Position, either Left or Right, and a Style, either Ribbon or Badge. Define the Text Color and the Background Color. Then Save. The ribbon is now available for all the e-commerce products.

Tip

- 

 There are other ways to create a new product ribbon:

  - 

Access the product form, and under the Sales tab, change or create the ribbon in the Ribbon field.

  - 

Edit/create ribbons from the[ website editor](../../website/web_design.html). To do so, go to the Style tab, and navigate to the Product Details section. Click the green**(Create) icon next to the Ribbon field or the**(Edit) icon next to the Ribbon label. The Assign feature is not available for configuration in the website editor.

- 

It is also possible to add ribbons for specific[ product variants](../configuration/categories_variants.html#ecommerce-categories-variants-product-variants). To do so, go to Website ‣ eCommerce ‣ Products and select a product. Click the Variants smart button, choose a variant, and add a ribbon in the Variant Ribbon field of the Sales section.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/ecommerce_design/additional_features.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../checkout.html)|
- [previous](catalog.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [eCommerce design](../ecommerce_design.html)»
- [Additional features]()