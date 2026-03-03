> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../../inventory_valuation.html)|
- [previous](closest_location.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Removal strategies](../removal_strategies.html)»
- [Least packages removal]()

# Least packages removal[](#least-packages-removal)

The* Least Packages* removal strategy fulfills an order by opening the fewest number of packages, which is ideal for maintaining organized stock without needing to open multiple boxes.

Example

 To understand how the removal strategy works, consider the following example, featuring a warehouse that stores packages of flour in bulk packages of` 100 kg`.

To minimize moisture and prevent possible loss of product due to spillage and repacking, the least packages removal strategy is used to fill the order by opening the fewest packages of flour, instead of opening multiple packages.

A package of` 100 kg` of flour is depleted to` 54 kg` after fulfilling some orders. There are other packages of` 100 kg` in stock.

When an order for` 14 kg` of flour is placed, the package of` 54 kg` is selected, leaving` 40 kg` of flour in the bag. Another order for` 80 kg` of flour is placed. An unopened` 100 kg` package is used to fulfill the order.

While this temporarily results in two open packages, one for` 40 kg` and another for` 20 kg`, these open packages are prioritized in the next pickings that are those sizes or smaller.

## Enabling the least packages removal strategy[](#enabling-the-least-packages-removal-strategy)

A* package* is a physical container holding one or more products. Packages can also be used to store items in bulk.

The packages feature is used to group products together and is required for the* least packages* removal strategy.

Navigate to Inventory app ‣ Configuration ‣ Settings and in the Operations section, select the check box for the Packages feature.

### Store products in packages[](#store-products-in-packages)

First, products are received either in packages or individually. Next, the received products are stored in packages created[ during a transfer](../../product_management/configure/package.html#inventory-warehouses-storage-pack).

### Set the removal strategy[](#set-the-removal-strategy)

After you have configured your product inventory, set the removal strategy on the[ storage location](#inventory-warehouses-storage-lp-location)or[ product category](#inventory-warehouses-storage-lp-category).

#### On the storage location[](#on-the-storage-location)

To set a removal strategy on a storage location, you must first enable a couple settings in the** Inventory** configuration settings. Open Inventory app ‣ Configuration ‣ Settings, and in the Warehouse section, enable Storage Locations and Multi-Step Routes.

Next, open Inventory app ‣ Configuration ‣ Locations. Open an existing location or create a new location. On the location form, under the Logistics heading, set the Removal Strategy. to Least Packages

####  On the product category[](#on-the-product-category)

Configure removal strategies on product categories by going to Inventory app ‣ Configuration ‣ Categories and selecting the intended product category. Next, in the Force Removal Strategy field, select Least Packages.

Important

 When there are different removal strategies applied on both the location and product category for a product, the value set on the Force Removal Strategy field set on a product category form is applied as top priority.

For example, flour is stored in 100-kilogram packages. It is stored in a location with other heavy items. To minimize how far pickers have to walk, the location uses the[ closest location removal strategy](closest_location.html). To further optimize the picking time, and to reduce the number of packages opened during picking, the flour’s product category,`Baking Materials`, uses the least packages removal strategy.

## Workflow[](#workflow)

Using the* least packages* removal strategy, the fewest number of packages is used to fulfill an order.

Consider the following example, featuring the product,`Flour(kg)`. The product’s[ unit of measure](../../product_management/configure/uom.html), located on the product form, is set to` kg`. The product is stored in packages of` 100 kg`, with one remaining package containing` 54 kg`. The product category’s Force Removal Strategy is set to Least Packages.

Tip

 You can verify the product’s on-hand stock in the Locations report. Open Inventory app ‣ Reporting ‣ Locations. Click in the Search field to filter by On Hand, as well as product.

A sales order is created for eighty kilograms of flour by going to the Sales app and creating a new quotation. After clicking Confirm, the[ delivery order](../daily_operations/receipts_delivery_one_step.html#inventory-delivery-one-step)is created.

On the delivery order, the Quantity field displays the amount automatically picked, according to the removal strategy.

For more details about* where* the units were picked, click Details on the product line. Doing so opens the Detailed Operations pop-up window, displaying how the reserved items were picked, according to the removal strategy.

In the Detailed Operations pop-up window, the Pick From field displays where the quantities to fulfill the Demand are picked. Because the order demands eighty kilograms, which exceeds the quantity in the opened package of` 54 kg`, an unopened package of` 100 kg` is selected.

See also

- 

[ About removal strategies](../removal_strategies.html)

- 

[Odoo Tutorials: Least Packages](https://www.odoo.com/slides/slide/5477/share)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/removal_strategies/least_packages.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../../inventory_valuation.html)|
- [previous](closest_location.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Removal strategies](../removal_strategies.html)»
- [Least packages removal]()