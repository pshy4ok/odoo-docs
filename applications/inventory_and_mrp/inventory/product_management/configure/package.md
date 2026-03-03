> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/product_management/configure/package.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/product_management/configure/package.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/product_management/configure/package.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/product_management/configure/package.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](pack_in_pack.html)|
- [previous](uom.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Product management](../../product_management.html)»
- [Configure product](../configure.html)»
- [Packages]()

# Packages[](#packages)

A* package* is a physical container holding one or more products. Packages can also be used to store items in bulk.

Packages are commonly used for the following purposes:

- 

[Grouping products to move them in bulk](#inventory-warehouses-storage-pack).

- 

[Shipping to customers](#inventory-warehouses-storage-package-type): configure package types to align with shipping carriers’ size and weight requirements, streamlining the packing process, and ensuring compliance with carrier shipping specifications.

- 

Storing items in bulk.

Package Use is a field on the package form in Odoo that is only visible by enabling the Batch, Wave & Cluster Transfers and Packages features (Inventory app ‣ Configuration ‣ Settings).

By default, the Package Use field on a packages form is set to Disposable Box. Change this field to Reusable Box** only** when configuring packages for[ cluster pickings](#inventory-warehouses-storage-cluster-pack).

Package Type is an optional feature used for[ calculating shipping cost](../../shipping_receiving/setup_configuration.html), based on real shipping weight. Create package types to include the weight of the package itself (e.g. boxes, pallets, other shipping containers) in shipping cost calculations.

Note

 While packages are commonly used in the[ three-step delivery route](../../shipping_receiving/daily_operations/delivery_three_steps.html), they can be used in any workflow involving storable products.

## Configuration[](#configuration)

To use packages, first go to Inventory app ‣ Configuration ‣ Settings. Under the Operations heading, activate the Packages feature. Then, click Save.

When moving packages internally, the* Move Entire Packages* feature can be enabled on an operation type to update a package’s contained item’s location upon updating the package’s location.

To do that, go to Inventory app ‣ Configuration ‣ Operations Types and select the desired operation this feature will apply to (may have to set it for multiple).

Open the Barcode App tab, then select the Move Entire Packages checkbox.

## Pack items[](#pack-items)

Products can be added to packages in any transfer by:

- 

Clicking each[ Details](#inventory-warehouses-storage-detailed-operations)link on the product line.

- 

Using the[ Put in Pack](#inventory-warehouses-storage-put-in-pack)button to place everything in the transfer into a package.

### Details[](#details)

On any warehouse transfer (e.g. receipt, delivery order), add a product to a package by clicking the Details link in the Operations tab.

Doing so opens the Detailed Operations pop-up window for the Product.

To put the Product in a package, assign the product to a Destination Package. Split into multiple packages by clicking Add a line. Select an existing package, or create a new one by typing the name of the new package, then select Create.

20 units of` Acoustic Bloc Screen` are placed in` PACK0000001`.[](#id1)

Then, specify the quantity of items to go into the package in the Quantity column. Repeat the above steps to place the Product in different packages. Once finished, click Save to close the window.

See also

[ Ship one order in multiple packages](../../shipping_receiving/setup_configuration/multipack.html)

### Put in pack[](#put-in-pack)

Alternatively, click the Put in Pack button on** any** warehouse transfer to create a new package, and place all the items in the transfer in that newly-created package.

Important

 The Put in Pack button appears on receipts, delivery orders, and other transfer forms with the* Packages* feature enabled in Inventory app ‣ Configuration ‣ Settings.

In batch transfer` BATCH/00001`, the Put in Pack button was clicked to create a new package,`PACK0000002`, and assign all items to it in the Destination Package field.[](#id2)

## Create package types[](#create-package-types)

Create package types by navigating to Inventory app ‣ Configuration ‣ Package Types, in order to set custom dimensions and weight limits. This feature is mainly used to calculate package weights for shipping costs.

See also

- 

[ Shipping carriers](../../shipping_receiving/setup_configuration/third_party_shipper.html)

- 

[Delivery methods](../../shipping_receiving/setup_configuration.html)

On the Package Types list, clicking New opens a blank package type form. The fields of the form are as follows:

- 

Package Type(required): define the package type’s name.

- 

Size: define the dimensions of the package in millimeters (mm). The fields, from left to right, define the Length,Width, and Height.

- 

Weight: weight of an empty package (e.g. an empty box, pallet).

Note

 Odoo calculates the package’s weight by adding the weight of the empty package plus the weight of the item(s), which can be found in the Weight field, in the Inventory tab, of each product form.

- 

Max Weight: maximum shipping weight allowed in the package.

- 

Barcode: Define a barcode to identify the package type from a scan.

- 

Company: Specify a company to make the package type available** only** at the selected company. Leave the field blank if it is available at all companies.

- 

Carrier: Specify the intended shipping carrier for this package type.

- 

Carrier Code: Define a code that is linked to the package type.

## Cluster packages[](#cluster-packages)

To use* cluster packages*, first navigate to Inventory app ‣ Configuration ‣ Settings, and activate the Batch, Wave & Cluster Transfers feature, located in the Operations section. Doing so makes the* Package Use* field become visible on a package form.

Add new packages by going to Inventory app ‣ Products ‣ Packages. Then, click New, or select an existing package. Doing so opens the package form, which contains the following fields:

- 

Package Reference(required): name of the package.

- 

Package Type: used for[ configuring shipping boxes to ship to the customer](#inventory-warehouses-storage-package-type).

Note

 Package Type is unnecessary for configuring packages for cluster pickings.

- 

Shipping Weight: used to input the weight of the package after measuring it on a scale.

- 

Company: Specify a company to make the package available** only** at the selected company. Leave the field blank if the package is available at all companies.

- 

Location: current location of the package.

- 

Pack Date: the date the package was created.

- 

Package Use: Choose Reusable Box for packages used for moving products within the warehouse. Choose Disposable Box for packages used to ship products to customers.

See also

[ Using cluster packages](../../shipping_receiving/picking_methods/cluster.html)

## View packages[](#view-packages)

To view all packages, go to Inventory app ‣ Products ‣ Packages. By default, packages are shown in Kanban view.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/product_management/configure/package.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](pack_in_pack.html)|
- [previous](uom.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Product management](../../product_management.html)»
- [Configure product](../configure.html)»
- [Packages]()