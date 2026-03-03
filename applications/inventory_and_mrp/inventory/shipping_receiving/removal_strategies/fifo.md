> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](lifo.html)|
- [previous](../removal_strategies.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Removal strategies](../removal_strategies.html)»
- [FIFO removal]()

# FIFO removal[](#fifo-removal)

The* First In, First Out*(FIFO) removal strategy selects products with the earliest arrival dates. This method is useful for companies selling products that have short demand cycles, like clothes. By using FIFO, companies can prevent prolonged stock retention of specific styles.

Example

 Different shipments of t-shirts, tracked by lot numbers, arrive in a business’s warehouse between August 1st and August 25th. When a customer makes an order on September 1st, the FIFO removal strategy prioritizes lots that have been in stock the longest. So, products received on August 1st are selected first for picking.

## Enabling the FIFO removal strategy[](#enabling-the-fifo-removal-strategy)

Lots and serial numbers differentiate identical products and track information like arrival or expiration dates. To enable this feature, navigate to Inventory ‣ Configuration ‣ Settings. Under the Traceability section, check the box beside Lots & Serial Numbers.

### Enable tracking by lots or serial numbers[](#enable-tracking-by-lots-or-serial-numbers)

Next, ensure the intended product is tracked by lots or serial numbers by navigating to the product form through Inventory ‣ Products ‣ Products and selecting the desired product. On the product form, open the General Information tab and select the check box next to the Track Inventory field, then select either By Unique Serial Number or By Lots.

### Assigning lots and serial numbers[](#assigning-lots-and-serial-numbers)

After enabling the features, assign lot or serial numbers to products using an[ inventory adjustment](../../warehouses_storage/inventory_management/count_products.html)or[ during reception](../../product_management/product_tracking/lots.html#inventory-product-management-assign-lots).

### Setting removal strategies[](#setting-removal-strategies)

After lot or serial numbers have been assigned, set the removal strategy on the product category or storage location.

#### On the location[](#on-the-location)

Open Inventory app ‣ Configuration ‣ Locations. Select the desired location. On the location form, under the Logistics heading, select First In First Out (FIFO)from the list of removal strategies.

#### On the product category[](#on-the-product-category)

Configure removal strategies on product categories by going to Inventory app ‣ Configuration ‣ Categories and selecting the intended product category. Next, in the Force Removal Strategy field, specify First In First Out (FIFO).

Important

 When there are different removal strategies applied on both the location and product category for a product, the value set on the Force Removal Strategy field set on a product category form is applied as top priority.

## Arrival date[](#arrival-date)

To see the product lot or serial number that arrived in inventory first, navigate to Inventory app ‣ Products ‣ Lots/Serial Numbers. By default, this list is grouped by location. If necessary, remove that grouping and group by product instead.

Then, select the**(right-pointing arrow)icon on the left of a product line, in order to reveal a list of the product’s lots or serial numbers that are in stock. The Created on field shows the lot/serial number creation date, which the system considers to be the arrival date.

Example

 Serial number` 0000000000500` of the product,`Cabinet with Doors`, arrived on December 9th, as displayed in the Created on field.

## Workflow[](#workflow)

To understand how FIFO rotates products out, consider the following example, focusing on three lots of white shirts.

The shirts are from the* All/Clothes* category, where FIFO is set as the Force Removal Strategy.

The white shirts are tracked By Lots in the Inventory tab of the product form.

The following table represents the on-hand stock and lot number details of white shirts.
 |  | 

LOT1
 | 

 LOT2
 | 

 LOT3
 | 

 On-hand stock
 | 

 5
 | 

 3
 | 

 2
 | 

[ Created on](#inventory-warehouses-storage-arrival-date)
 | 

March 1
 | 

 April 1
 | 

 May 1

 To see the removal strategy in action, create a[ delivery order](../daily_operations/receipts_delivery_one_step.html#inventory-delivery-one-step)for six white shirts by navigating to the Sales app and creating a new quotation.

After clicking Confirm on the sales order, a delivery order with the oldest lot numbers for shirts are reserved, using the FIFO removal strategy.

To view the detailed pickings, click the Details link, located on the far-right of the white shirt’s product line in the Operations tab of the delivery order. Doing so opens the Detailed Operations pop-up window.

In the Detailed Operations pop-up window, the Pick From field displays where the quantities to fulfill the Demand are picked from. Since the order demanded six shirts, all five shirts from` LOT1`, and one shirt from` LOT2`, are selected.

See also

- 

[ Removal strategies](../removal_strategies.html)

- 

[Lot/serial number setup details](../removal_strategies.html#inventory-warehouses-storage-lots-setup)

- 

[Set up force removal strategy](../removal_strategies.html#inventory-warehouses-storage-removal-config)

- 

[Enable lots tracking](../removal_strategies.html#inventory-warehouses-storage-lots-setup)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/fifo.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](lifo.html)|
- [previous](../removal_strategies.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Removal strategies](../removal_strategies.html)»
- [FIFO removal]()