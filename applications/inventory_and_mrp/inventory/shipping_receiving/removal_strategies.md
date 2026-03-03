> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](removal_strategies/fifo.html)|
- [previous](picking_methods/wave.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Shipping and receiving](../shipping_receiving.html)»
- [Removal strategies]()

# Removal strategies[](#removal-strategies)

For companies with warehouses,*removal strategies* determine** which** products are taken from the warehouse, and** when**. For example, for perishable products, prioritizing the picking of goods with the nearest expiration date helps minimize food spoilage.

The following columns in the table below list the removal strategies available in Odoo, and detail how pickings are determined and the picking order. Leverage these removal strategies to have Odoo automatically select how products are selected for orders:
 |  | 

[FIFO](removal_strategies/fifo.html)
 | 

[LIFO](removal_strategies/lifo.html)
 | 

[FEFO](removal_strategies/fefo.html)
 | 

[Closest Location](removal_strategies/closest_location.html)
 | 

[Least Packages](removal_strategies/least_packages.html)
 | 

Based on
 | 

[ Incoming date](removal_strategies/fifo.html#inventory-warehouses-storage-arrival-date)
 | 

[Incoming date](removal_strategies/fifo.html#inventory-warehouses-storage-arrival-date)
 | 

[Removal date](removal_strategies/fefo.html#inventory-warehouses-storage-removal-date)
 | 

[Location sequence](removal_strategies/closest_location.html#inventory-warehouses-storage-sequence)
 | 

[Package quantity](removal_strategies/least_packages.html#inventory-warehouses-storage-pkg-qty)
 | 

Selection order
 | 

 First in
 | 

 Last in
 | 

[ First to expire](removal_strategies/fefo.html#inventory-warehouses-storage-exp-date)
 | 

Alphanumeric name of location
 | 

 Quantity closest to fulfilling demand

 For comprehensive examples of how to use each removal strategy, refer to each individual documentation page.

Note

 FIFO is the default removal strategy. When a removal strategy is not set for the location or the product category, FIFO is used.

## Configuration[](#configuration)

Removal strategies are set at either the product category or the storage location level.

Configure removal strategies on the location by going to Inventory ‣ Configuration ‣ Locations, and selecting the desired location. On the location form, choose a removal strategy from the Removal Strategy field’s drop-down menu options.

Important

 To set a removal strategy on a location, the Storage Locations and Multi-Step Routes settings** must** be enabled in Inventory ‣ Configuration ‣ Settings.

These features are** only** necessary when setting the removal strategy for a location.

Configure removal strategies on product categories by going to Inventory ‣ Configuration ‣ Categories, then selecting the intended product category. Next, choose a removal strategy from the Force Removal Strategy drop-down menu options.

Important

 When different removal strategies are applied to both the location and product category for a product, the value set in the Force Removal Strategy field on the category form takes priority.

## Required features[](#required-features)

While some removal strategies are available by default, some additional features** must** be enabled in Inventory ‣ Configuration ‣ Settings for the removal strategy option to appear in the drop-down menu of the Force Removal Strategy or Removal Strategy field.

Refer to the table below for a summary of required features. Otherwise, refer to the dedicated sections for the removal strategy for more details on requirements and usage.
 |  | 

FIFO
 | 

 LIFO
 | 

 FEFO
 | 

 Closest Location
 | 

 Least Packages
 | 

 Required features
 | 

 Lots & Serial Numbers
 | 

 Lots & Serial Numbers
 | 

 Lots & Serial Numbers, Expiration Date
 | 

 Storage Locations, Multi-Step Routes
 | 

 Packages

###  Lots and serial numbers[](#lots-and-serial-numbers)

Lots and serial numbers differentiate identical products and track information like arrival or expiration dates. To enable this feature, navigate to Inventory ‣ Configuration ‣ Settings. Under the* Traceability* heading, check the box beside Lots & Serial Numbers to enable the feature.

Next, ensure the intended product is tracked by lots or serial numbers by navigating to the product form through Inventory ‣ Products ‣ Products, and selecting the desired product. On the product form, switch to the Inventory tab, and under the Tracking field, select either the By Unique Serial Number or By Lots options.

After enabling the features, assign lot or serial numbers to products using an[ inventory adjustment](../warehouses_storage/inventory_management/count_products.html)or during[ product reception](../product_management/product_tracking/lots.html#inventory-product-management-assign-lots).

### Locations and routes[](#locations-and-routes)

**Storage locations** and** multi-step routes** are necessary features for setting** all** types of removal strategies on a location. However, these features are specifically required for the closest location removal strategy, as it is applied at the location level.

To activate these features, navigate to Inventory ‣ Configuration ‣ Settings. Under the* Warehouse* heading, enable the Storage Location and Multi-Step Routes features.

### Expiration date[](#expiration-date)

Enable the** expiration date** feature to track expiration dates, best-before dates, removal dates, and alert dates on a lot or serial number by navigating to Inventory ‣ Configuration ‣ Settings.

Under the* Traceability* heading, ensure the Lots & Serial Numbers feature is selected, and then select the check box for Expiration Dates to enable the feature.

### Packages[](#packages)

The* packages* feature is used to group products together and is required for the least packages removal strategy.

Navigate to Inventory ‣ Configuration ‣ Settings and select the check box for the Packages feature.

See also

- 

[ Packages](../product_management/configure/package.html)

- 

[2-step delivery](daily_operations/receipts_delivery_two_steps.html)

- 

[3-step delivery](daily_operations/delivery_three_steps.html)

- [FIFO removal](removal_strategies/fifo.html)
- [LIFO removal](removal_strategies/lifo.html)
- [FEFO removal](removal_strategies/fefo.html)
- [Closest location removal](removal_strategies/closest_location.html)
- [Least packages removal](removal_strategies/least_packages.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](removal_strategies/fifo.html)|
- [previous](picking_methods/wave.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Shipping and receiving](../shipping_receiving.html)»
- [Removal strategies]()