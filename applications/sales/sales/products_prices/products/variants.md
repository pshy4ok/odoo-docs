> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/products_prices/products/variants.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/products_prices/products/variants.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/products_prices/products/variants.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/products_prices/products/variants.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/products_prices/products/variants.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/products_prices/products/variants.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/products_prices/products/variants.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/products_prices/products/variants.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/products_prices/products/variants.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/products_prices/products/variants.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/products_prices/products/variants.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/products_prices/products/variants.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/products_prices/products/variants.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/products_prices/products/variants.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/products_prices/products/variants.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/products_prices/products/variants.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/products_prices/products/variants.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/products_prices/products/variants.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/products_prices/products/variants.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/products_prices/products/variants.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/products_prices/products/variants.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](product_images.html)|
- [previous](import.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Sales](../../../sales.html)»
- [Products & Prices](../../products_prices.html)»
- [Manage your products](../products.html)»
- [Product variants]()

# Product variants[](#product-variants)

Product variants are used to give single products a variety of different characteristics and options for customers to choose from, such as size, style, or color, just to name a few.

Product variants can be managed via their individual product template, or by navigating to either the Product Variants or Attributes page. All of these options are located within the Odoo* Sales* application.

Example

 An apparel company has the following variant breakdown for one of its best-selling t-shirts:

- 

Unisex Classic Tee

  - 

 Color: Blue, Red, White, Black

  - 

 Size: S, M, L, XL, XXL

 Here, the** T-shirt** is the product template, and** T-shirt: Blue, S** is a specific product variant.

**Color** and** Size** are* attributes*, and the corresponding options (like** Blue** and** S**) are* values*.

In this instance, there is a total of twenty different product variants: four** Color** options multiplied by five** Size** options. Each variant has its own inventory count, sales totals, and other similar records in Odoo.

See also

[ Product variants in the eCommerce](../../../../websites/ecommerce/configuration/categories_variants.html#ecommerce-categories-variants-product-variants)

## Configuration[](#configuration)

To use product variants, go to Sales ‣ Configuration ‣ Settings, then enable the Variants feature in the Product Catalog section, and click Save at the top of the Settings page.

## Attributes[](#attributes)

Before product variants can be set up, attributes** must** be created. To create, manage, and modify attributes, navigate to Sales app ‣ Configuration ‣ Attributes.

Note

 The order of attributes on the Attributes page dictates how they appear on the* Product Configurator*,*Point of Sale* dashboard, and* eCommerce* pages.

To create a new attribute from the Attributes page, click New. Doing so reveals a blank attributes form that can be customized and configured in a number of ways.

First, create an Attribute Name, such as` Color` or` Size`.

Next, select one of the options from the Display Type field. The Display Type determines how this product is shown on the online store,*Point of Sale* dashboard, and* Product Configurator*.

The following Display Type options are available:

Options appear as selectable buttons.

Options appear as small, colored circles; the colors can be defined using any HTML color code.

Options appear as radio buttons.

Options appear in a drop-down menu.

Options appear as images.

Options appear as selectable checkboxes. This allows customers to choose multiple options, e.g., to add extras to food orders or highly customizable products.

The Variant Creation field determines if/when a new variant is automatically created once an attribute is added to a product.

Important

 If the attribute’s Display Type is Multi-checkbox, you** must** set the Variant Creation field to Never.

- 

Instantly: Creates all possible variants as soon as attributes and values are added to a product template.

- 

Dynamically: Creates variants** only** when corresponding attributes and values are added to a sales order.

- 

Never: Prevents the automatic creation of purchaseable variants with this tag. Instead, this tag is treated as being informational. If more than one value is assigned to an attribute with this tag, all values are loaded when the product displays, since the creation of discrete variants is prevented.

Warning

 Once added to a product, an attribute’s Variants Creation mode cannot be edited.

The eCommerce Filter Visibility field determines whether or not these attribute options are visible to the customer on the front-end, as they shop on the online store.

- 

Visible: the attribute values are visible to customers on the front-end.

- 

Hidden: the attribute values are hidden from customers on the front-end.

Lastly, in the optional eCommerce Category field, select a category from a drop-down menu to group similar attributes under the same section for added specificity and organization.

Note

 To view the details related to the attribute category selected, click the internal link**(right arrow)icon to the far-right of the eCommerce Category field, once an option has been selected. Doing so reveals that attribute category’s detail form.

Here, the Category Name and Sequence are displayed at the top. Followed by Related Attributes associated with the category. These attributes can be dragged and dropped into a desired priority order.

Attributes can be directly added to the category, as well, by clicking Add a line.

Tip

 To create an attribute category directly from this field, start typing the name of the new category, then select either Create or Create and edit…from the drop-down menu that appears.

Clicking Create creates the category, which can be modified later. Clicking Create and edit…creates the category and reveals a Create Category pop-up window, in which the new attribute category can be configured and customized.

### Attribute values[](#attribute-values)

Attribute values should be added to the Attribute Values tab. Values can be added to an attribute at any time, if needed.

To add a value, click Add a line in the Attribute Values tab.

Then, enter the name of the value in the Value column. Next, check the box in the Is custom value column if the value is custom (i.e., the customer gets to provide unique specifications that are specific to this particular value).

#### Colors[](#colors)

Next to Display Type, select the Color option. Go to the Attribute Values tab to modify the value settings.

To choose a color, click the blank circle in the Color column, which reveals an HTML color selector pop-up window.

In this pop-up window, select a specific color by dragging the color slider to a particular hue and clicking on the color portion directly on the color gradient window.

Or, choose a specific color by clicking the* dropper* icon and selecting a desired color that’s currently clickable on the screen.

If you sell products with specific patterns, you can also add an image to display the pattern of the product. To do so, click the**(camera)icon, then click the**(pencil)icon and select an image from your local drive. This pattern will appear as a color option on the eCommerce product page.

Tip

 Attributes can also be created directly from the product template by adding a new line and typing the name into the Variants tab.

Once an attribute is added to a product, that product is listed and accessible via the attribute’s Related Products smart button. That button lists every product in the database currently using that attribute.

## Product variants[](#id1)

Once an attribute is created, use the attribute (and its values) to create a product variant. To do that, go to Sales app ‣ Products ‣ Products, and select an existing product to view that desired product’s form. Or, click Create to create a new product, to which a product variant can be added.

On the product form, click the Attributes & Variants tab to view, manage, and modify attributes and values for the product.

To add an attribute to a product and subsequent attribute values, click Add a line in the Attributes & Variants tab. Then, choose the desired attribute from the drop-down menu that appears.

Tip

 Attributes can be created directly from the Attributes & Variants tab of a product form. To do that, start typing the name of the new attribute in the blank field, and select either Create or Create and edit…from the mini drop-down menu that appears.

Clicking Create creates the attribute, which can be customized later. Clicking Create and edit…creates the attribute, and a Create Attribute pop-up form appears. In the pop-up form, proceed to modify the attribute in a number of ways.

Once an attribute is selected in the Attribute column, proceed to select the specific attribute values to apply to the product, via the drop-down menu available in the Values column.

Note

 There is no limit to how many values can be added.

Tip

 Similar product variant creation processes are accessible through the Purchase, Inventory, and eCommerce applications.

### Configure variants[](#configure-variants)

To the far-right of the attribute line is a Configure button. When clicked, Odoo reveals a separate page showcasing those specific Product Variant Values.

Here, the specific Value name,HTML Color Index(if applicable), and Value Price Extra are viewable.

Note

 The Value Price Extra represents the increase in the sales price if the attribute is selected.

When a value is clicked on the Product Variant Values page, Odoo reveals a separate page, detailing that value’s related details.

On the specific product variant detail page, the Value and Value Price Extra fields can be found, along with an Exclude for field.

In the Exclude for field, different Product Templates and specific Attribute Values can be added. When added, this specific attribute value will be excluded from those specific products.

### Variants smart button[](#variants-smart-button)

When a product has attributes and variants configured in its Attributes & Variants tab, a Variants smart button appears at the top of the product form. The Variants smart button indicates how many variants are currently configured for that specific product.

When the Variants smart button is clicked, Odoo reveals a separate page showcasing all the specific product variant combinations configured for that specific product.

## Impact of variants[](#impact-of-variants)

In addition to offering more detailed product options to customers, product variants have their own impacts that can be taken advantage of throughout the Odoo database.

- 

Barcode: barcodes are associated with each variant, instead of the product template. Each individual variant can have its own unique barcode/SKU.

- 

Price: every product variant has its own public price, which is the sum of the product template price* and* any extra charges for particular attributes.

Example

 A red shirt’s sales price is $23 – because the shirt’s template price is $20, plus an additional $3 for the red color variant. Pricelist rules can be configured to apply to the product template or to the variant.

- 

Inventory: Inventory is counted for each individual product variant. On the product template form, the inventory reflects the sum of all variants, but the actual inventory is computed by individual variants.

- Manufacturing: a single BoM can be used for multiple variants of the same product.

Refer to[ Managing BoMs for product variants](../../../../inventory_and_mrp/manufacturing/advanced_configuration/product_variants.html)documentation for more information.

- 

Picture: each product variant can have its own specific picture.

Note

 Changes to the product template automatically apply to every variant of that product.

## Adding and deleting attributes from product variants[](#adding-and-deleting-attributes-from-product-variants)

When attributes are added or deleted from products, variants that have already been created are affected. Depending on whether or not these variants have been used in orders, they are archived or deleted and recreated.

- 

Variants that have not been used in an order are deleted and recreated with the new attributes. This may result in the deletion of additional customizations, depending on how the variants were configured.

- 

Variants that have been previously used in one or more orders are archived and removed from the product catalog instead of being deleted.

Example

 A business offers leather motorcycle jackets with the following attributes and values for a total of 27 product variants:

- 

Size: Small, Medium, Large

- 

 Color: Black, Brown, Natural

- 

 Material: Leather, Vegan Leather, Premium Leather

 Due to rising costs, the business makes the decision to stop offering different leathers and removes the “Material” attribute from the product form. This has the following effects:

- 

Any leather jacket variants that have been sold will be archived

- 

 Any leather jacket variants that have not been sold will be deleted

- 

 A new set of variants using just Size and Color attributes will be created, for a total of 9 product variants

 The business owner can find archived product variants by navigating to Sales app ‣ Products ‣ Product Variants, clicking the drop-down in the search bar, and finally clicking the Archived filter. Any deleted variants and their customizations will be lost.

See also

[ Import products](import.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/products_prices/products/variants.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](product_images.html)|
- [previous](import.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Sales](../../../../sales.html)»
- [Sales](../../../sales.html)»
- [Products & Prices](../../products_prices.html)»
- [Manage your products](../products.html)»
- [Product variants]()