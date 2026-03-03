> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/configuration/products.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/configuration/products.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/configuration/products.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/configuration/products.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/configuration/products.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/configuration/products.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/configuration/products.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/configuration/products.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/configuration/products.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/configuration/products.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/configuration/products.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/configuration/products.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/configuration/products.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/configuration/products.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/configuration/products.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/configuration/products.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/configuration/products.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/configuration/products.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/configuration/products.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/configuration/products.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/configuration/products.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](categories_variants.html)|
- [previous](../configuration.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [Configuration](../configuration.html)»
- [Products]()

# Products[](#products)

Odoo eCommerce allows you to[ create products](#ecommerce-products-product-creation)and manage their[ visibility](#ecommerce-products-publish-products)on the website. Products can be[ configured](#ecommerce-products-product-configuration)in various ways, including adding[ product images and videos](#ecommerce-products-images), creating[ product combinations](#ecommerce-products-combos), implementing[ cross-selling and upselling strategies](#ecommerce-products-cross-upselling), attaching[ digital files](#ecommerce-products-digital-files),[translating](#ecommerce-products-translation)product information,[managing stock](#ecommerce-products-stock-management), and setting[ packaging options](#ecommerce-products-stock-management-packagings).

## Product creation[](#product-creation)

To create a product from the frontend, go to the Website app, click New** in the top-right corner, then select Product. Enter the Product Name, and other relevant details such as the Barcode,Sales Price, default Sales Taxes, and a[ Website Category](categories_variants.html#ecommerce-categories-variants-categories), then add an image. Once you click Save, you are redirected to the product page where you can[ customize it](../ecommerce_design/product_page.html#ecommerce-design-product-page-customization)using the[ website editor](../../website/web_design.html). Once you are finished, click Save. To configure additional advanced[ product details](#ecommerce-products-product-configuration), click Product in the top-right corner to access the backend product form.

Tip

 It is also possible to create a product from the backend by navigating to Website ‣ eCommerce ‣ Products. Then:

- 

Configure a new product by clicking New, or

- 

[ Import product data](../../../sales/sales/products_prices/products/import.html)using XLSX or CSV files by clicking the**(gear) icon next to Products, then[ Import records](../../../essentials/export_import_data.html#essentials-export-import-data-import-data).

See also

- 

[ Create new products using the Barcode Lookup database](../../../inventory_and_mrp/barcode/setup/barcodelookup.html).

- 

[Configure the Gelato connector in Odoo to synchronize the product catalog and automate order fulfillment with Gelato](../../../sales/sales/gelato.html).

## Product visibility[](#product-visibility)

To publish a product, access the product page on the website and switch the toggle from Unpublished to Published.

Tip

- 

 To access the product page from the product form in the backend, click the** Go to Website smart button.

- 

To publish products from the backend, navigate to the Sales tab of the[ product form](#ecommerce-products-product-form), then go to the Ecommerce shop section and toggle the Is Published switch on.

To publish multiple products at once, follow these steps:

- 

Go to Website ‣ eCommerce ‣ Products.

- 

Remove the Published filter and switch to the List view.

- 

Click the**(dropdown toggle) icon on the far right of the view and enable Is Published.

- 

Click the Is Published column to re-order it by* published* or* unpublished* products.

- 

Select the products to publish by ticking their box on the far left.

- 

In the Is Published column, tick the box for any of the selected products, then Update to publish them.

Note

 When managing multiple websites, the availability of a product on each website can be set from the[ product form](#ecommerce-products-product-form). Navigate to the Sales tab, then in the Ecommerce shop section, select the Website where the product should be available. Leave the field blank to make the product available on* all* websites. You can make a product available on either* one* website or* all* websites, but selecting only* some* websites is not possible. To sell the product on multiple specific websites without making it available on all of them,**duplicate** the product for each website and assign the corresponding website to each duplicate.

## Product configuration[](#product-configuration)

To add general information to a product, navigate to Website ‣ eCommerce ‣ Products and select the relevant product. You can configure various options, such as choosing a[ product type](../../../inventory_and_mrp/inventory/product_management/configure/type.html), adding[ variants and categories](categories_variants.html), or defining[ prices](prices.html).

Additionally, add an e-commerce-specific product description to be displayed below the product name on the frontend[ product page](../ecommerce_design/product_page.html). To do so, go to the Sales tab, scroll down to the Ecommerce description section, and write a description. Use Odoo’s[ rich-text editor](../../../essentials/html_editor.html)to customize the content.

Tip

- 

 Click the** Go to Website smart button to access the frontend product page and[ customize](../ecommerce_design/product_page.html)it using the[ website editor](../../website/web_design.html).

- 

Product descriptions can also be generated using[ AI](../../../productivity/ai.html). To do so, type`/`in the Ecommerce description section and select AI to open the[ AI agent](../../../productivity/ai/agents.html).

### Product images and videos[](#product-images-and-videos)

To add media items, such as images and videos, navigate to the[ product form](#ecommerce-products-product-form)and go to the Sales tab. In the Ecommerce Media section, click Add Media. In the Select a media pop-up window:

- 

To add an image, select an image, click Add URL or Upload an image in the Images tab.

- 

To add a video, navigate to the Videos tab, paste a video URL, or[ embed HTML code](../../website/web_design/building_blocks.html#website-building-blocks-embed-code). Then, enable the relevant[ video options](../../website/web_design/elements.html#website-elements-videos).

Once the media is selected, click Add.

Tip

[ Customize product images and videos](../ecommerce_design/product_page.html#ecommerce-product-page-image-customization)using the[ website editor](../../website/web_design.html)from the frontend.

### Product combos[](#product-combos)

[Product combinations](../../../sales/point_of_sale/products.html#pos-products-combos)allow users to configure a set of related products to buy as a bundle. To[ configure combos](../../../sales/point_of_sale/products.html#pos-products-combo-choices), go to Website ‣ eCommerce ‣ Combo Choices. Once finished and published, customers can choose the combo when adding the product to the cart. Depending on the configuration, certain items may incur an additional charge.

### Cross-selling & Upselling[](#cross-selling-upselling)

Cross-selling and upselling are sales techniques used to present customers with additional or higher-tier products and services from the[ catalog](../ecommerce_design/catalog.html). Cross-selling focuses on recommending accessory or[ optional products](../../../sales/sales/sales_quotations/optional_products.html)alongside the item being purchased during ordering and checkout. Upselling, on the other hand, encourages customers to choose a higher-priced or upgraded alternative product.

To configure these product suggestions, go to Website ‣ eCommerce ‣ Products, select the relevant product, go to the Sales tab, and add the desired products in the corresponding Optional products,Accessory Products, and/or Alternative products fields.

Optional products are suggested when the customer clicks the Add to cart button to buy a specific product.

Accessory products appear in the Suggested accessories section during the Order summary step, just prior to proceeding to checkout.

Note

 To hide this section, open the[ website editor](../../website/web_design.html), go to the Style tab, and toggle the Suggested Accessories switch off.

Alternative products are displayed at the bottom of the[ product page](../ecommerce_design/product_page.html)under the Alternative Products heading.

Tip

 To customize this block, open the[ website editor](../../website/web_design.html), click the block on the page, and[ adapt the heading and text](../../website/web_design/elements.html)if necessary. Go to the Style tab, scroll to the Alternative Products section, and modify the options as needed.

### Digital files[](#digital-files)

It is possible to link digital files, such as certificates, eBooks, or user manuals, to the products. To do so, go to the[ product form](#ecommerce-products-product-form)and click the** Documents smart button. Then, click Upload to upload a file directly, or for additional options, click New. Choose the Type of attachment:

- 

File:Upload your file.

- 

URL: Insert the link to the file or media item.

- 

Cloud Storage(if applicable): Insert a link to your cloud storage to store the file on the[ cloud storage](../../../general/integrations/cloud_storage.html)platform instead of the database’s server.

These documents can be made available:

- 

On the product page (before checkout): Set the Sales visibility field to Hidden and enable Publish on website.

- 

In the[ customer portal](../../../general/users/user_portals.html)on the confirmed sales order (after checkout): Set the Sales visibility field to On confirmed order and disable Publish on website.

Tip

 In[ Kanban](../../../studio/views.html#studio-views-multiple-records-kanban)view, click the**(dropdown menu) in the top-right corner of the document card to Edit,Delete, or Download the document.

### Translation[](#translation)

If a website is available in multiple languages, product information can be translated directly on the[ product form](#ecommerce-products-product-form). Fields that support multiple languages are identifiable by their language abbreviation (e.g.,`EN`) next to the field, such as the Product name,[Out-of-Stock Message](#ecommerce-products-stock-management), the[ E-Commerce Description](#ecommerce-products-description),[ribbon or badge](../ecommerce_design/additional_features.html#ecommerce-products-additional-features-product-highlight)names,[categories and variants](categories_variants.html)names, etc.

Note

 Having untranslated content on a web page may be detrimental to the user experience and[ SEO](../../website/structure/seo.html). To avoid this, use the[ Translate](../../website/configuration/translate.html#translate-translate)feature to translate any remaining untranslated content on the page.

See also

[ Website languages and translations](../../website/configuration/translate.html)

### Stock management[](#stock-management)

Important

 The[ Inventory app](../../../inventory_and_mrp/inventory.html)must be installed to handle stock-related settings and operations.

To configure stock-related e-commerce options, go to Website ‣ Configuration ‣ Settings, scroll down to the eCommerce section, then to the Inventory Defaults subsection. The following settings are available:

- 

If multiple[ warehouses](../../../inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)exist, select the relevant one from the Warehouse dropdown menu to set it as the default.

- 

Next to Out-of-Stock, enable Continue Selling to allow customers to place orders even when the product is out of stock. Keep this option disabled to prevent customers from ordering products that are out of stock.

- 

Enable the Show Available Quantity option to display the remaining available quantity on the product page when it drops below a defined threshold. The available quantity is calculated based on the On hand quantity minus the quantity already[ reserved](../../../inventory_and_mrp/inventory/shipping_receiving/reservation_methods.html)for outgoing transfers.

These settings apply to* all* products, but can be adapted for individual products if needed. To do so, go to the product form and make sure the[ Track inventory option](../../../inventory_and_mrp/inventory/product_management/configure/type.html#inventory-product-management-tracking-inventory)is enabled. Then, navigate to the Sales tab and, under the Ecommerce shop section, enable or disable the relevant Sell when Out-of-Stock and Show Available Qty options. You can also compose an Out-of-Stock Message or create an[ out-of-stock ribbon or badge](../ecommerce_design/additional_features.html#ecommerce-products-additional-features-product-highlight).

Note

- 

 Modifying the general Inventory Defaults settings does not automatically modify the related option(s) on the product form for existing products; it only affects products created after the feature is enabled/disabled.

- 

To display the stock level on the product page, the Product Type field on the[ product form](#ecommerce-products-product-form)must be set to Goods or Combo.

- 

A**(envelope)Get notified when back in stock button appears on the product page when an item is out of stock. Customers can click the link to enter their email address and receive a notification once the item is back in stock.

- 

If the[ Click & Collect](../shipping.html#ecommerce-shipping-instore-pickup)feature is enabled, the product availability is displayed on the product page based on the stock in the warehouse defined on the related[ delivery method](../../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)form.

Example

 Currently, the` Boko Chair` is not available in any warehouses. However, customers can click the**(envelope)Get notified when back in stock link to receive a notification as soon as the product becomes available again. An Out-of-Stock Message can also be added to inform customers that the item will be replenished.

Tip

 If a unique reference is needed for inventory management, install the[ Manufacturing app](../../../inventory_and_mrp/manufacturing.html)and create[ kit bills of materials](../../../inventory_and_mrp/manufacturing/advanced_configuration/kit_shipping.html). Each kit links its published “virtual” products to the main reference tracked in Inventory. This ensures that any item sold on the website is converted into the corresponding stocked item in the delivery order.

#### Packagings[](#packagings)

To offer different product pack sizes to customers on the e-commerce, configure product[ packagings](../../../inventory_and_mrp/inventory/product_management/configure/packaging.html). Then go to the[ product form](#ecommerce-products-product-form)and navigate to the Sales tab. Under Upsell & cross-sell, add as many package types as needed in the Packagings field. The available package types are displayed on the e-commerce[ product page](../ecommerce_design/product_page.html).

Tip

 It is also possible to add packagings to a specific[ product variant](categories_variants.html#ecommerce-categories-variants-product-variants). To do so, go to the product form, click the** Variants[ smart button](../../../sales/sales/products_prices/products/variants.html#products-variants-variants-smart-button), and select the relevant product variant. Under Sales, add as many package types as needed in the Packagings field.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/configuration/products.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](categories_variants.html)|
- [previous](../configuration.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Websites](../../../websites.html)»
- [eCommerce](../../ecommerce.html)»
- [Configuration](../configuration.html)»
- [Products]()