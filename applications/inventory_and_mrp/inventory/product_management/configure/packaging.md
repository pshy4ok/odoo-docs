> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/product_management/configure/packaging.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../product_tracking.html)|
- [previous](pack_in_pack.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Product management](../../product_management.html)»
- [Configure product](../configure.html)»
- [Packaging]()

# Packaging[](#packaging)

In Odoo* Inventory*,*packaging* refers to disposable containers holding multiple units of a specific product.

For example, different packages for cans of soda, such as a 6-pack, a 12-pack, or a case of 36,**must** be configured on the individual product form. This is because packagings are product specific, not generic.

Tip

 Packaging can be used in conjunction with Odoo[ Barcode](../../../barcode/setup/software.html). When receiving products from suppliers, scanning the packaging barcode automatically adds the number of units in the packaging to the internal count of the product.

## Configuration[](#configuration)

To use packagings, navigate to Inventory app ‣ Configuration ‣ Settings. Then, under the Products heading, enable the Units of Measure & Packagings feature, and click Save.

## Create packaging[](#create-packaging)

Packagings can be created directly on the product form, or from the Units & Packagings page.

### From product form[](#from-product-form)

Create packagings on a product form by going to Inventory app ‣ Products ‣ Products, and select the desired product.

To specify a sales packaging, open the Sales tab, then specify Packagings in the Upsell & Cross-Sell section. Specify existing packagings or create new ones by clicking Create and edit. When Create and edit is clicked, a Create Packagings box opens, where information about the packaging can be specified:

- 

Unit Name(required): name of packaging that appears on sales/purchase orders as a packaging option for the product.

- 

Quantity(required): amount of product in the packaging.

- 

Reference Unit(required): measurement unit for quantifying the product.

- 

Package Type: package type used to set custom dimensions and limits. See[ package type](package.html#inventory-warehouses-storage-package-type)to learn more.

- 

Barcodes: identifier for tracing packaging in stock moves or pickings, using the[ Barcode app](../../../barcode/operations/receipts_deliveries.html#barcode-operations-intro). Leave blank if not in use.

To specify a purchase packaging for a vendor, open the Purchase tab, then add a vendor. Update the Unit field to specify a purchase packaging for that vendor. Specify existing packagings here, or create new ones by clicking Create and edit. When Create and edit is clicked, the Create Unit box opens. The fields in this box are the same as for the Create Packagings box above.

Example

 To create a purchase packaging type for six units of the product,`Grape Soda`, begin by clicking Add a line in the Purchase tab. Specify a Vendor. Specify` 6-pack` in the Unit field, then click Create and edit. In the Create Unit box, specify a quantity and reference unit (in this case,`6`` Units`), then click Save. Repeat this process for additional packagings.

### From units & packagings page[](#from-units-packagings-page)

To view all packagings that have been created, go to Inventory app ‣ Configuration ‣ Units & Packagings. Doing so reveals the Units & Packagings page with a complete list of all packagings that have been created for all products. Create new packagings by clicking New.

Example

 Two soda products,`Grape Soda` and` Diet Coke`, have three types of packagings configured. On the Units & Packagings page, each product can be sold as a` 6-Pack` that contains 6 products, as a` 12-Pack` of 12 products, or as a` Case` of 32 products.

### Partial reservation[](#partial-reservation)

After[ completing the packaging setup](#inventory-product-management-packaging-setup), packagings can be reserved in full or partial quantities for outgoing shipments. Partial packaging flexibility expedites order fulfillment by allowing the immediate shipment of available items, while awaiting the rest.

To configure packaging reservation methods, go to Inventory app ‣ Configuration ‣ Products ‣ Categories. Then, click New, or select the desired product category.

On the product category’s form, in the Logistics section,Reserve Packagings can be set to Reserve Only Full Packagings or Reserve Partial Packagings.

Important

 To see the Reserve Packaging field, the Product Packaging feature** must** be enabled. To enable this feature, go to Inventory app ‣ Configuration ‣ Settings, scroll to the Products section, tick the Product Packagings checkbox, and click Save.

Example

 To better evaluate the options based on business needs, consider the following example:

- 

a product is sold in twelve units per packaging.

- 

an order demands two packagings.

- 

there are only twenty-two units in stock.

When Reserve Only Full Packagings is selected, only twelve units are reserved for the order.

Conversely, when Reserve Partial Packagings is selected, twenty-two units are reserved for the order.

## Apply packagings[](#apply-packagings)

When creating a sales order in the Sales app, specify the packagings that should be used for the product. The chosen packaging is displayed on the SO under the Units field.

Example

 18 cans of the product,`Grape Soda`, is packed using three 6-pack packagings.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/product_management/configure/packaging.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../product_tracking.html)|
- [previous](pack_in_pack.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Product management](../../product_management.html)»
- [Configure product](../configure.html)»
- [Packaging]()