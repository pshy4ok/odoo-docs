> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](moves_history.html)|
- [previous](stock.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Reporting](../reporting.html)»
- [Locations report]()

# Locations report[](#locations-report)

The* Locations* report in the** Inventory** application provides an overview of on-hand storage locations for company products. Use this report to see where stock is stored, identify[ misplaced items](#inventory-warehouse-storage-stranded), or view past inventory to see product locations on specific dates.

To access the* Locations* report, the* Storage Locations* feature must be enabled. To do that, go to Inventory app ‣ Configuration ‣ Settings. In the Warehouse section, tick the checkbox for Storage Locations, and click Save. Then, access the main Locations report by navigating to Inventory app ‣ Reporting ‣ Locations.

Note

 The* Reporting* menu in** Inventory** is only accessible to users with[ admin access](../../../../general/users/access_rights.html).

## Navigate the report[](#navigate-the-report)

By default, the Locations report lists all on-hand products in stock (in the Product column), along with the following information:

- 

Location: current storage location. If a product is stored at` Shelf 1` and` Shelf 2`, the product is listed twice, showing quantities at each location.

- 

Package: the package that the product is stored in, if any.

- 

Lot/Serial Number: if the product has a lot or serial number, it is specified here.

- 

On Hand Quantity: current quantity of products. Click the**(edit)icon to[ modify the on-hand quantity](../inventory_management/count_products.html).

- 

Reserved Quantity: on-hand quantity reserved for operations, such as pickings, delivery orders, or manufacturings.

- 

Unit: the unit of measure of the product.

Click the buttons to the right of each row item to access additional information:

- 

**History: access the stock move history of the product, displaying information about the quantity and description of why the product was moved from one location to another.

Tip

 View what the product is reserved for, by clicking the** History button on the far-right of the product line.

On the Moves History page, remove the** Done filter from the search bar to reveal filter options, and select the To Do filter.

- 

**Replenishment: access the[ reordering rules](../replenishment/reordering_rules.html)page to replenish products at the specific location.

In the upper-left corner of the page, click the New button to make an[ inventory adjustment](../inventory_management/count_products.html)to record quantities of a certain product at a specific Location.

To view products, quantities, and their locations for a specified date, click the Inventory At Date button (also located in the upper-left corner of the page). Select a date and time in the Inventory at Date field, then click Confirm.

### View empty locations[](#view-empty-locations)

To view which locations are currently empty, navigate to Inventory ‣ Configuration ‣ Locations.

Empty locations are designated by the checkbox in the Is Empty column. To show only empty locations, click into the search bar and select the Empty Locations filter.

## Generate reports[](#generate-reports)

After learning how to[ navigate the locations report](#inventory-warehouses-storage-locations-report), it can be used to create and share different reports.

A few common reports that can be created using the Locations report are detailed below.

### Dead stock report[](#dead-stock-report)

To get list of expired items, also referred to as* dead stock*, follow these steps:

- 

Go to Inventory app ‣ Reporting ‣ Locations.

- 

Then, click into the search bar to reveal a drop-down list of Filters,Group By, and Favorite options.

- 

Enable the Internal Locations and Expiration Alerts option under the Filters section.

The report now displays a list of expired products.

Note

 This report can also be generated from the[ Lot and Serials Numbers](../../product_management/product_tracking/expiration_dates.html#inventory-product-management-expiration-alerts)page, accessed by going to Inventory app ‣ Products ‣ Lots/Serial Numbers.

### Stranded inventory report[](#stranded-inventory-report)

Businesses using multi-step flows in the** Inventory** or** Manufacturing** apps, may have* stranded* items, which are products not in their proper storage locations, due to human error. Use this report to periodically check transfer locations (e.g.*WH/Input*,*WH/Pre-Processing*) to ensure items are moved to their intended storage locations, and accurately recorded in the database.

To get a list of items that might be sitting idly in storage, follow these steps:

- 

Go to Inventory app ‣ Reporting ‣ Locations.

- 

In the search bar, begin typing the name of the location where products are intended to be moved to, such as` WH/Input`, or` WH/Packing`.

- 

Select the Search Location for:[location name] option from the resulting drop-down menu that appears beneath the search bar.

The report now displays a list of products at the transit location.

Example

 Searching` Input` in Location shows a list of products at a* WH/Input* location.

The list shows` 500` quantities of` Chicken`, which is alarming if not refrigerated soon after reception. The stranded inventory report helps identify items that have been idling in non-storage locations.

### Inventory discrepancy report[](#inventory-discrepancy-report)

To generate a report of items that have been moved since the last[ inventory audit](../inventory_management/cycle_counts.html), follow these steps:

- 

Go to Inventory app ‣ Reporting ‣ Locations.

- 

Then, click into the search bar to reveal a drop-down list of Filters,Group By, and Favorite options.

- 

Enable the Internal Locations and Conflicts option from the Filters section.

- 

The report now displays items whose quantities have changed since the last cycle count.

- 

Click the** History button to view inventory transfers, including receipts and deliveries, that have occurred since the inventory adjustment.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/locations.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](moves_history.html)|
- [previous](stock.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Reporting](../reporting.html)»
- [Locations report]()