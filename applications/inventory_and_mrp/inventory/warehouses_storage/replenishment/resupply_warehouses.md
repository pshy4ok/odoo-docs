> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../reporting.html)|
- [previous](lead_times.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Replenishment](../replenishment.html)»
- [Inter-warehouse replenishment]()

# Inter-warehouse replenishment[](#inter-warehouse-replenishment)

When a business operates multiple locations, such as warehouses, retail shops, or manufacturing facilities, resupplying stock from a central warehouse is sometimes necessary. Odoo uses a* Route* configuration that enables locations to replenish from a central distribution center, automatically generating* inter-warehouse transfers*. Odoo Inventory manages these transfers to keep stores in stock.

This guide explains how to conduct inter-warehouse transfers using two replenishment strategies:

- 

[Make to order (MTO)](#inventory-warehouses-storage-mto)

- 

[Reordering rule](#inventory-warehouses-storage-reordering-rule)

See also

[ Difference between MTO and reordering rules](../replenishment.html)

## Configuration[](#configuration)

The initial configuration for both replenishment strategies is the same. First go to Inventory app ‣ Configuration ‣ Settings. In the Warehouse section, activate Storage Locations. Then, click Save to apply the setting.

### Warehouses[](#warehouses)

Configure the settings for the central warehouse and connecting storage locations by going to Inventory app ‣ Configuration ‣ Warehouses.

Important

 Each central warehouse and other locations* must* have its own warehouse. For example, each shop is considered a local warehouse.

Select an existing warehouse, or create a new one to be resupplied from the central warehouse, by clicking New. Then, give the warehouse a name and a Short Name, which will appear on that warehouse’s transfers.

In the Warehouse Configuration tab, locate the Resupply From field. Check the box next to the central warehouse’s name. If the warehouse can be resupplied by more than one warehouse, make sure to check those warehouses’ boxes too. Now, Odoo knows which warehouses can resupply this warehouse.

Example

 The central warehouse that will supply the shops is called` Central warehouse`. The Resupply From field is set to this warehouse on the shop’s warehouse configuration page.

See also

[ Warehouses](../inventory_management/warehouses.html)

### Set route on a product[](#set-route-on-a-product)

Products must also be configured properly in order for them to be transferred between warehouses.

Go to Inventory app ‣ Products ‣ Products and select the desired product.

In the Inventory tab, the new route appears as X: Supply Product from Y in the Routes section, where ‘X’ is the store’s warehouse that receives products, and ‘Y’ is the warehouse that sends products.

Tick the X: Supply Product from Y checkbox, which is intended to be used with the MTO route or a reordering rule to replenish stock by moving the product from one warehouse to another. Proceed to the dedicated sections below to continue the process.

#### MTO[](#mto)

To replenish products using the make-to-order method, go to the product form and ensure the[ MTO route is unarchived](mto.html#inventory-warehouses-storage-unarchive-mto), so it appears in the Routes section of the Inventory tab.

With the resupply and MTO routes ticked, jump to the section titled:[Replenish from another warehouse](#inventory-warehouses-storage-resupply-workflow).

Example

 The product, sold at the warehouse,`Store`, is resupplied from the central warehouse, named` YourCompany`. To replenish the product using MTO, the following routes are selected:

- 

Store: Supply Product from YourCompany

- 

 Replenish on Order (MTO)

#### Reordering rule[](#reordering-rule)

To replenish products using reordering rules, first ensure the X: Supply Product from Y route is selected in the Inventory tab of the product form.

Then, create a reordering rule to automate replenishment by clicking the Reordering Rules smart button.

Click New, and set:

- 

Location: the stock location of the retail store. For example,`SHOP/Stock`.

- 

Route:X: Supply Product from Y.

- 

Min Quantity and Max Quantity to trigger automatic stock transfers when inventory falls below the set threshold.

See also

[ Reordering rules](reordering_rules.html)

Example

 A[ 0/0 reordering rule](reordering_rules.html#inventory-warehouses-storage-zero-zero)to replenish the shop’s warehouse is created, with the Location set to` SHOP/Stock`, and the Route set to Store: Resupply from YourCompany.

## Replenish one warehouse from another[](#replenish-one-warehouse-from-another)

After completing the setup, trigger replenishment using one of several methods, such as:

- 

Navigate to the product form of the product that is resupplied from another warehouse.

Click the Replenish button on the top-left of the product page. In the pop-up window, set the warehouse to the retail shop, (e.g.`Store`), and click Confirm.

- 

Create a quotation, and in the Other Info tab, set the Warehouse to the retail shop (e.g.`Store`), when selling the product makes the on-hand quantity of the product go below the minimum set on the reordering rule.

Once triggered, Odoo creates two transfers: One is a* delivery order* from the central, supplying warehouse, which contains all the necessary products to the store, and the second is a* receipt* at the shop, from the main warehouse.

While in transit, the product is located at` Physical Locations/Inter-warehouse transit`.

Example

 A sales order for the product at the shop is created. To replenish the product at the shop and ship it from there, Odoo generates a delivery order from the central warehouse’s stock,`WH/Stock` to the shop’s warehouse` SHOP/Stock`. While the products are traveling between warehouses, they are in` Physical Locations/Inter-warehouse transit`.

The final delivery order is from the shop to the customer’s delivery address, and is not pertinent to the workflow in this guide.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../reporting.html)|
- [previous](lead_times.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Replenishment](../replenishment.html)»
- [Inter-warehouse replenishment]()