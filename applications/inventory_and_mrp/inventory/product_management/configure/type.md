> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/product_management/configure/type.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/product_management/configure/type.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/product_management/configure/type.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/product_management/configure/type.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](uom.html)|
- [previous](../configure.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Product management](../../product_management.html)»
- [Configure product](../configure.html)»
- [Product type]()

# Product type[](#product-type)

In Odoo, goods and services are both set up as* products*. When setting up a new product, several fields should be carefully selected, as they determine how to invoice and track a business’s goods or services.

To configure an existing product, go to Inventory app ‣ Products ‣ Products, and select the desired product from the list. Alternatively, from the Products page, click New to create a new product.

## For sale vs. purchase[](#for-sale-vs-purchase)

Goods and services can be designated as those that can be bought, sold, or both. On the product form, select the Sales checkbox if the product can be* sold* to customers (e.g., finished goods). Select Purchase if the product can be* purchased*(e.g., raw materials).

Example

 If a resale clothing shop buys discounted denim jackets and sells them at a higher cost to the end consumer, the` Jacket` product form should have* both* the Sales and Purchase checkboxes selected.

On the other hand, imagine the store occasionally sews new jackets from denim and thread. In the` Denim` and` Thread` product forms, only Purchase should be selected, whereas in the` Handmade Jacket` product form, only Sales should be selected.

## Goods vs. services[](#goods-vs-services)

When configuring a product, a Product Type must be selected on the* General Information* tab of a product form. Each product type impacts different operations in other Odoo applications, such as** Sales** and** Purchase**, and should be chosen carefully.

- 

Goods: tangible, material objects (e.g., anything from a hamburger to a house)

- 

Service: intangible, immaterial offerings (e.g., a repair, a haircut, call center assistance)

- 

Combo: any mix of goods and services (e.g., a new car (*good*) with an oil change included (*service*))

Note

 Due to their immaterial nature, services are not trackable in Odoo’s** Inventory** application.

## Configure goods[](#configure-goods)

Selecting Goods as the Product Type enables a few fields and tabs in the product form:

- 

[Invoicing Policy](#inventory-product-management-invoicing-policy)field: This field determines at what point in the sales process a customer is invoiced.

Important

 The Invoicing Policy field** only** appears if the** Sales** app is installed.

- 

[Track Inventory](#inventory-product-management-tracking-inventory)field: This checkbox determines whether Odoo tracks inventory for this product.

- 

*Inventory* tab: From here,[purchasing and manufacturing routes](../../shipping_receiving/daily_operations/use_routes.html), as well as product logistics such as product weight and customer lead time, can be specified.

- 

Smart buttons: Some smart buttons appear above the form when Goods is selected; others appear when Track Inventory is selected. For example, the Forecasted Report button displays when Track Inventory is selected. In general, most smart buttons on a product form link to[ inventory operations](#inventory-product-management-inventory-ops-by-product-type).

### Invoicing policy[](#invoicing-policy)

The Invoicing Policy field appears on the product form only when a product is for sale (i.e., when Sales is selected, and the** Sales** app is installed).

When configuring a product for sale, it is necessary to choose an[ invoicing policy](../../../../sales/sales/invoicing/invoicing_policy.html):

- 

Ordered quantities: Customers are invoiced when the sales order is confirmed.

- 

Delivered quantities: Customers are invoiced when the delivery is completed.

### Tracked vs. untracked goods[](#tracked-vs-untracked-goods)

The Track Inventory field on the product form drives many of Odoo’s** Inventory** operations.

*Tracked* products are those for which stock and inventory are maintained. Examples include finished goods and, often, the raw materials or components needed to make them.

When Track Inventory is selected, a drop-down menu appears, offering three ways to track inventory:By Unique Serial Number,By Lots, or By Quantity.

*Untracked* products (sometimes referred to as* non-inventory* products) are typically consumed quickly, so stock (or inventory) does* not* need to be maintained. Non-inventory products are often essential, but exact counts are unnecessary. Examples include: office supplies, packaging materials, or items used in production that do not need to be individually tracked.

Tip

 Select the Track Inventory checkbox if it is necessary to track a product’s stock at various locations, for inventory valuation, with lots or serial numbers, or when using reordering rules.

See also

[ Tracking storable products using lot and serial numbers](../product_tracking.html)

### Inventory operations by product type[](#inventory-operations-by-product-type)

[Whether a good is tracked or untracked](#inventory-product-management-tracking-inventory)affects common** Inventory** operations, like transfers and reordering rules.

The table below summarizes which operations (and smart buttons) are enabled for tracked vs. untracked goods. Click highlighted chart items to navigate to detailed sections and related documents.
 | 

Inventory operation
 | 

 Tracked
 | 

 Untracked
 | 

[ Show on-hand quantity](#inventory-product-management-on-hand)
 | 

Yes
 | 

 No
 | 

[ Show forecasted quantity](#inventory-product-management-on-hand)
 | 

Yes
 | 

 No
 | 

[ Use reordering rules](#inventory-product-management-replenishment)
 | 

Yes
 | 

 No
 | 

[ Can be included in a purchase order](#inventory-product-management-po)
 | 

Yes
 | 

 Yes
 | 

[ Use putaway rules](#inventory-product-management-putaway)
 | 

Yes
 | 

 Yes
 | 

[ Can be manufactured, subcontracted, or used in another good’s BoM](#inventory-product-management-manufacturing)
 | 

Yes
 | 

 Yes
 | 

[ Use inventory adjustments](../../warehouses_storage/inventory_management/count_products.html)
 | 

Yes
 | 

 No
 | 

[ Use inventory valuation](../../inventory_valuation/cheat_sheet.html)
 | 

Yes
 | 

 No
 | 

[ Create transfer](#inventory-product-management-transfer-store)
 | 

Yes
 | 

 Yes
 | 

[ Use lot/serial number tracking](../product_tracking.html)
 | 

Yes
 | 

 No
 | 

[ Can be placed in a kit](../../../manufacturing/advanced_configuration/kit_shipping.html)
 | 

Yes
 | 

 Yes
 | 

[ Can be placed in a package](#inventory-product-management-package)
 | 

Yes
 | 

 Yes
 | 

[ Appears on inventory reports](#inventory-product-management-report)
 | 

Yes
 | 

 No

####  Inventory[](#inventory)

##### On-hand and forecasted quantities[](#on-hand-and-forecasted-quantities)

A tracked product’s on-hand and forecasted quantities, based on incoming and outgoing orders, are reflected on the product form with the** Forecasted Report button:

- 

On-Hand Quantity: This represents the number of units currently available in inventory. It appears in purple on the top line of the smart button.

- 

Forecasted: This represents the number of units* expected* to be available in inventory after all orders are taken into account. In other words,\(\text{forecasted} = \text{on hand quantity} + \text{incoming shipments} - \text{outgoing shipments}\). The forecasted quantity appears in blue on the second line of the smart button.

Click the button to view the* Forecasted Report*. This report is also where the Replenish button can be found, allowing goods to be restocked directly from the* Forecasted Report*.

See also

- 

[ Replenishment](../../warehouses_storage/replenishment.html)

- 

[Odoo Tutorials: Replenishment Methods for Manufacturing](https://www.youtube.com/watch?v=vtjeMGcG8aM)

On the other hand, untracked products are regarded as* always* available. Consequently,On-Hand Quantity is not tracked, and there is no Forecasted quantity available.

##### Putaway rules and storage[](#putaway-rules-and-storage)

Both tracked and untracked goods can optimize storage using:

- 

**[Putaway Rules](../../shipping_receiving/daily_operations/putaway.html): This represents putaway rules that apply to a good, such as where to store it when a new shipment arrives.

- 

**[Storage Capacities](../../shipping_receiving/daily_operations/storage_category.html): This represents any storage capacity limitations specified for this good. For example, a warehouse may require that only 10 (or fewer) sofas be stored there at any given time, due to their large size.

##### Replenishment[](#replenishment)

###### Reordering rules[](#reordering-rules)

Only tracked products can trigger[ reordering rules](../../warehouses_storage/replenishment/reordering_rules.html)to generate purchase orders. Untracked goods* cannot* be managed using reordering rules.

Reordering rules can be configured directly on the product form via the**(refresh)icon.

Note

 If reordering rules already exist on a product, Odoo re-labels this button to Min / Max to show the minimum and maximum number of units that must be in stock.

###### Create purchase orders[](#create-purchase-orders)

Both tracked and untracked products can be included in a request for quotation in the** Purchase** app. However, when receiving untracked products, their on-hand quantity does not change upon validating the receipt (`WH/IN`).

#### Manufacturing[](#manufacturing)

Both tracked and untracked products can be manufactured,[subcontracted](../../../manufacturing/subcontracting.html), or included in another product’s[ bill of materials (BOM)](../../../manufacturing/basic_setup/bill_configuration.html).

On the product form for a tracked or untracked good, there are several smart buttons that may appear for manufacturing operations:

- 

**Bill of Materials: This shows the BOMs used to make this product.

- 

**Used In: This shows other goods that include this product in their BOM.

#### Transfer goods[](#transfer-goods)

*Transfers* are warehouse operations that involve moving goods. Examples of transfers include[ deliveries and receipts](../../shipping_receiving/daily_operations/receipts_delivery_one_step.html), as well as[ internal transfers](../../warehouses_storage/replenishment/resupply_warehouses.html)between warehouses.

When creating a transfer for tracked products in the** Inventory** app, transfers modify the on-hand quantity at each location. For example, transferring five units from the internal location` WH/Stock` to` WH/Packing Zone` decreases the recorded quantity at` WH/Stock` and increases it at` WH/Packing Zone`.

For untracked products, transfers can be created, but exact quantities at each storage location are not tracked.

#### Packages[](#packages)

Both tracked and untracked (non-inventory) products can be placed in[ packages](package.html).

However, for non-inventory products, the quantity is not tracked, and the product is not listed in the package’s Contents(which can be accessed by going to Inventory app ‣ Products ‣ Packages, and selecting the desired package).

An untracked product was placed in the package, but the** Content** section does not list it.[](#id1)

Additionally, if the* Move Entire Packages* feature is enabled, moving a package updates the location of the contained tracked products but not the contained untracked products. To enable this feature, navigate to Inventory app ‣ Configuration ‣ Operations Types, and select any operation. On the* Operation Type* form, in the* Barcode App* tab, select the Move Entire Packages checkbox.

#### Inventory reports[](#inventory-reports)

**Only** tracked products appear on the following reports.

Important

 These reports are only available to users with[ administrator access](../../../../general/users/access_rights.html).

- 

[Stock report](../../warehouses_storage/reporting/stock.html): This report provides a comprehensive list of all on-hand, unreserved, incoming, and outgoing tracked inventory. This includes a detailed record of the monetary value of all tracked inventory. To access the report, go to Inventory app ‣ Reporting ‣ Stock.

- 

[Locations report](../../warehouses_storage/reporting/locations.html): This report shows a breakdown of which tracked products are held at each location. The report is only available with the* Storage Locations* feature activated (Inventory app ‣ Configuration ‣ Settings). To access it, go to Inventory app ‣ Reporting ‣ Locations.

- 

[Moves History report](../../warehouses_storage/reporting/moves_history.html): This report summarizes where and when goods have moved in or out of stock. To access the report, go to Inventory app ‣ Reporting ‣ Moves History. Alternatively, click the** In / Out smart button on a product form to filter the report on that product’s specific move history.

- 

Moves Analysis: This report provides a pivot table view of inventory transfers by operation type.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/product_management/configure/type.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](uom.html)|
- [previous](../configure.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Product management](../../product_management.html)»
- [Configure product](../configure.html)»
- [Product type]()