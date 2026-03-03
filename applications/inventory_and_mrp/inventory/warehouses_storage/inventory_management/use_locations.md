> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](count_products.html)|
- [previous](warehouses.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Inventory management](../inventory_management.html)»
- [Locations]()

# Locations[](#locations)

A* location* is a specific space within a warehouse. This can be a shelf, room, aisle, etc.

## Configuration[](#configuration)

To create specific storage locations, enable the* Storage Locations* feature by going to Inventory app ‣ Configuration ‣ Settings. In the Warehouses section, tick the Storage Locations checkbox. Then, click Save.

Note

 Typically, the Storage Locations feature is used with[ Multi-Step Routes](../../shipping_receiving/daily_operations/use_routes.html), which controls how products move between locations.

## Create new location[](#create-new-location)

After enabling* Storage Locations*, go to Inventory app ‣ Configuration ‣ Locations.

On this page, click New. The new location form can then be configured as follows:

- 

Location Name: recognizable name of the location.

- 

Parent Location: the location within which the new location exists. After the location is created, it is listed on the Locations page using a* location hierarchy*, to describe how a specific location fits within larger areas of the warehouse.

Example

 In` WH/Stock/Zone A/Refrigerator 1`,`Refrigerator 1` is the location name,`Zone A` is the parent location, and everything before it is the path showing where this spot is within the warehouse.

### Additional Information section[](#additional-information-section)

In addition to the required fields above, configure the following location fields to ensure the location serves its intended purpose in the database:

- 

Location Type: from the drop-down menu, choose Vendor,Virtual,Internal,Customer,Inventory Loss,Production, or Transit to categorize the location. For details on each location type, refer to the[ Location Types section](../inventory_management.html#inventory-warehouses-storage-location-type).

- 

Storage Category: only available with the[ Storage Categories](../../shipping_receiving/daily_operations/storage_category.html)feature enabled in Inventory app ‣ Configuration ‣ Settings.

- 

Company: the company the location belongs to.

- 

Barcode: used with the* Barcode* app, enter the barcode to[ identify actions](../../../barcode/setup/software.html#barcode-setup-location)at this location when scanned.

- 

Replenishments: used for[ configuring routes](../../shipping_receiving/daily_operations/use_routes.html), tick this checkbox to set the location as a destination for receiving products from* Buy*,*Manufacture*, or other procurement routes, ensuring products are correctly supplied to the warehouse.

In the Cyclic Counting section, change the value in the Inventory Frequency field from the default` 0`, if necessary.

When different than` 0`, the inventory count dates for products stored at this location are automatically set at the defined frequency.

In the Logistics section, in the Removal Strategy field, click the drop-down menu and select the[ removal strategy](../../shipping_receiving/removal_strategies.html)for how items should be removed from this location.

### Cyclic Counting section[](#cyclic-counting-section)

To schedule regular inventory counts at this location, set the Inventory Frequency field to the desired interval. By default, it is set to` 0`(no scheduled counts).

For example, setting this field to` 30` schedules a count every thirty days. For more specifics on setting up and using this feature, refer to the[ Cycle Counts documentation](cycle_counts.html).

The Last Inventory field displays the date the last inventory count at this location occurred. When scheduled inventory counts are enabled, the Next Expected field displays the date of the next inventory count.

Example

 With inventory counts scheduled to occur every` 30` days, and the Last Inventory count occurring on November 13, the Next Expected is December 13.

### Logistics section[](#logistics-section)

In the Logistics section of the locations form, optionally select a Removal Strategy to determine the order and priority of how products are picked from inventory. The options are:First In First Out (FIFO),Last In First Out (LIFO),Closest Location,Least Packages, and First Expiry First Out (FEFO).

See also

[ Removal strategies](../../shipping_receiving/removal_strategies.html)

## Current stock at location[](#current-stock-at-location)

To view the current stock at a single location, go to Inventory app ‣ Configuration ‣ Locations, and select the desired location.

Next, click the Products smart button to get a list of all products at the location.

Example

 A list of current stock at` Shelf 2` consists of` 90` cable management boxes.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/use_locations.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](count_products.html)|
- [previous](warehouses.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Inventory management](../inventory_management.html)»
- [Locations]()