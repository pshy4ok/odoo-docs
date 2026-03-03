> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](inventory_management/warehouses.html)|
- [previous](../warehouses_storage.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Warehouses and storage](../warehouses_storage.html)»
- [Inventory management]()

# Inventory management[](#inventory-management)

In the Odoo* Inventory* app,[warehouses](inventory_management/warehouses.html)handle the broader organization and distribution of stock across different physical sites, while[ locations](inventory_management/use_locations.html)provide a more detailed breakdown within each warehouse for efficient item management.

This document serves as an introduction to the terminology and concepts necessary to master* Inventory*. For specific instructions and examples of how things work, refer to individual documentation pages.

See also

[ Odoo Tutorials: Warehouses & Locations](https://www.youtube.com/watch?v=zMvudZVLuUo)

## Warehouses[](#warehouses)

[Warehouses](inventory_management/warehouses.html)represent a physical place, with a physical address, where a company’s items are stored.

Configure[ routes](../shipping_receiving/daily_operations/use_routes.html)in a warehouse to control how products move to customers, from vendors, within the warehouse, or[ between warehouses](replenishment/resupply_warehouses.html).

## Locations[](#locations)

[Locations](inventory_management/use_locations.html)refer to specific areas within a warehouse, such as shelves, floors, or aisles. These are sub-divisions within a warehouse, and are unique to that warehouse. Users can create and manage numerous locations within a single warehouse to organize inventory more precisely.

See also

- 

[ Locations](inventory_management/use_locations.html)

- 

[Inventory adjustments](inventory_management/count_products.html)

- 

[Cycle counts](inventory_management/cycle_counts.html)

- 

[Scrap inventory](inventory_management/scrap_inventory.html)

### Location types[](#location-types)

*Location types* in Odoo help categorize and manage where products are, and what actions need to be taken with them. By default, on the Inventory app ‣ Configuration ‣ Locations page, only internal locations are displayed.

To view the seven location types in Odoo, select any location, and in the Location Type field, there are:

- 

Vendor: defines an area where products purchased from vendors originate. Items here are** not** in stock.

- 

Virtual: used to organize and structure the warehouse hierarchy. For example, the virtual location` WH`(short for warehouse) groups all internal locations, such as` Stock`, receiving docks, quality checkpoints, and packing areas to show they all belong to the same warehouse.

Important

 Virtual locations should** not** contain products, but it is possible to move them there.

- 

Internal: storage locations within the warehouse. Items stored in these locations are accounted for in[ inventory valuation](../inventory_valuation/cheat_sheet.html).

- 

Customer: where sold products are tracked; items here are no longer in stock.

- 

Inventory Loss: counterpart location to consume missing items or create stock, accounting for discrepancies.

In Odoo, examples of inventory loss locations are* Inventory adjustment*, used to account for discrepancies during an inventory count, and* Scrap*, which is where damaged goods are sent to account for inventory losses.

Example

` Inventory adjustment` is a location with the Inventory Loss type. The database shows` 8` units in` WH/Stock`, but an inventory check reveals` 4`. To correct the quantity, four units are moved from` WH/Stock` to` Inventory adjustment`.

- 

Production: where raw materials are consumed, and[ manufactured products](../../manufacturing.html)are created.

- 

Transit: used for inter-company or inter-warehouse operations to track products shipped between different addresses, such as[ Physical Locations/Inter-warehouse transit](#inventory-warehouses-storage-interwarehouse-transit).

Note
 In Odoo, location types are color-coded:
- 

**Blue**: virtual locations

- 

** Black**: internal and external locations (including inventory loss, vendor, and customer locations).

### View locations in Odoo[](#view-locations-in-odoo)

Odoo databases include preconfigured virtual locations to organize the hierarchy of locations. These provide helpful context, and distinguish between internal and external locations.

- 

*Physical locations* group internal locations—such as secondary warehouses and subcontractor sites. Because[ inventory valuation](../inventory_valuation/cheat_sheet.html)changes only when goods move from internal to external locations, Odoo uses physical locations to track stock that is off-site or in transit without affecting valuation.

Example

 When moving products in warehouses` WH` and` WH2`, the items are not in either warehouse, but still belong to the company. While in transit, they are placed in the` Inter-warehouse transit` location, a Transit type.

This location is under the view location,`Physical Locations`, indicating that` Inter-warehouse transit` is outside of a warehouse, but still part of the company. Doing so does not affect the inventory valuation of the products.

- 

*Partner locations* group customer and vendor locations (external locations) together. Transfers to these locations affect inventory valuation.

- 

*Virtual locations* are locations that do** not** exist physically, but it is where items that are not in inventory can be placed. These can be items that are no longer in inventory due to loss, or other factors.

- [Warehouses](inventory_management/warehouses.html)
- [Locations](inventory_management/use_locations.html)
- [Inventory adjustments](inventory_management/count_products.html)
- [Cycle counts](inventory_management/cycle_counts.html)
- [Scrap inventory](inventory_management/scrap_inventory.html)
- [Product catalog](inventory_management/product_catalog.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](inventory_management/warehouses.html)|
- [previous](../warehouses_storage.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Warehouses and storage](../warehouses_storage.html)»
- [Inventory management]()