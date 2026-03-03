> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](fefo.html)|
- [previous](fifo.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Removal strategies](../removal_strategies.html)»
- [LIFO removal]()

# LIFO removal[](#lifo-removal)

The* Last In, First Out*(LIFO) removal strategy picks the** newest** products on-hand, based on the date they entered a warehouse’s stock.

Every time an order is placed for products using the LIFO strategy, a transfer is created for the lot/serial number that has most recently entered the stock (the** last** lot/serial number that entered the warehouse’s inventory).

Warning

 In many countries, the LIFO removal strategy is banned, since it can potentially result in old, expired, or obsolete products being delivered to customers.

## Enabling the LIFO removal strategy[](#enabling-the-lifo-removal-strategy)

Lots and serial numbers differentiate identical products and track information like arrival or expiration dates. To enable this feature, navigate to Inventory ‣ Configuration ‣ Settings. Under the Traceability section, check the box beside Lots & Serial Numbers to enable the feature.

### Enable tracking by lots or serial numbers[](#enable-tracking-by-lots-or-serial-numbers)

Next, ensure the intended product is tracked by lots or serial numbers by navigating to the product form in the Inventory app ‣ Products ‣ Products, then selecting the desired product. On the product form, open the General Information tab, select the checkbox next to the Track Inventory field, then choose either By Unique Serial Number or By Lots.

### Assigning lots and serial numbers[](#assigning-lots-and-serial-numbers)

After enabling the features, assign lot or serial numbers to products using an[ inventory adjustment](../../warehouses_storage/inventory_management/count_products.html)or[ during reception](../../product_management/product_tracking/lots.html#inventory-product-management-assign-lots).

### Setting removal strategies[](#setting-removal-strategies)

After lots or serial numbers have been assigned, set the removal strategy on the product category or storage location.

#### On the storage location[](#on-the-storage-location)

Open Inventory app ‣ Configuration ‣ Locations. Select the desired location. On the location form, under the Logistics heading, select Last In First Out (LIFO)from the list of removal strategies.

#### On the product category[](#on-the-product-category)

Configure removal strategies on product categories by going to Inventory app ‣ Configuration ‣ Categories and selecting the intended product category. In the Logistics section, specify Last In First Out (LIFO)in the Force Removal Strategy field.

Important

 When there are different removal strategies applied on both the location and product category for a product, the value set on the Force Removal Strategy field set on a product category form is applied as top priority.

## Workflow[](#workflow)

Consider the following example, with the product,`Cinder Block`, which is tracked By Lots in the General Information tab of the product form. The Force Removal Strategy for the cinder block’s product category is set to Last In, First Out (LIFO).

The following table lists the cinder blocks in stock and their respective lot numbers.
 |  | 

LOT1
 | 

 LOT2
 | 

 LOT3
 | 

 On-hand stock
 | 

 10
 | 

 10
 | 

 10
 | 

[ Created on](fifo.html#inventory-warehouses-storage-arrival-date)
 | 

June 1
 | 

 June 3
 | 

 June 6

 To see the removal strategy in action, create a[ delivery order](../daily_operations/receipts_delivery_one_step.html#inventory-delivery-one-step)for seven cinder blocks by navigating to the** Sales** app and creating a new quotation.

Click Confirm on the sales order form to create a delivery order. Doing so reserves the newest lot numbers using the LIFO removal strategy.

To view the detailed pickings, click the Details link at the far-right of the cinder block’s product line in the Operations tab of the delivery order.

Clicking the Details link opens the Detailed Operations pop-up window.

In the Detailed Operations pop-up window, the Pick From field shows where the quantities to fulfill the Demand are picked. Since the order demanded seven cinder blocks, the newest cinder blocks from` LOT3` are selected using the LIFO removal strategy.

See also

- 

[ Removal strategies](../removal_strategies.html)

- 

[Enable lots tracking](../removal_strategies.html#inventory-warehouses-storage-lots-setup)

- 

[Check arrival date](fifo.html#inventory-warehouses-storage-arrival-date)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/lifo.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](fefo.html)|
- [previous](fifo.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Removal strategies](../removal_strategies.html)»
- [LIFO removal]()