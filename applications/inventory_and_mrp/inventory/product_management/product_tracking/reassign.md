> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](expiration_dates.html)|
- [previous](lots.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Product management](../../product_management.html)»
- [Product tracking](../product_tracking.html)»
- [Reassign lot/serial numbers]()

# Reassign lot/serial numbers[](#reassign-lot-serial-numbers)

Changing a product’s tracking settings to use lots or serial numbers,*after* storing products in Odoo without them, can lead to inconsistent records. Follow this documentation to learn how to use an inventory adjustment to assign lot or serial numbers to products that were not originally assigned lots.

Note

 This document outlines the process of using two inventory adjustments: one to remove incorrect records* without* lot numbers, and another to save the quantities* with* the lot numbers.

## Change product tracking and perform inventory adjustments[](#change-product-tracking-and-perform-inventory-adjustments)

To change the product’s settings to track by lots or serial numbers, begin by navigating to Inventory app ‣ Products ‣ Products, and select the intended product.

Next, change the Track Inventory setting to By Lots or By Unique Serial Number.

Click the Quantity On Hand value. The Locations page for the product opens.

In the Inventoried Quantity column, change the value to zero.

Note

 If the product is stored in multiple locations, make sure the** total** on hand quantity at** all** locations is zero.

Click the New button to add the products back into the inventory. Specify a Lot/Serial Number and the Inventoried Quantity.

Tip

 To find the original quantity, and adjust the Inventoried Quantity accordingly, after assigning a new lot or serial number, click the** History button on the far-right.

The inventory adjustment that changed the on-hand quantity to zero is displayed in the Quantity field.

See also

- 

[ Set up and use lot numbers](lots.html)

- 

[Use serial numbers](serial_numbers.html)

- 

[Inventory adjustments](../../warehouses_storage/inventory_management/count_products.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/product_management/product_tracking/reassign.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](expiration_dates.html)|
- [previous](lots.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Product management](../../product_management.html)»
- [Product tracking](../product_tracking.html)»
- [Reassign lot/serial numbers]()