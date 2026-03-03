> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](use_locations.html)|
- [previous](../inventory_management.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Inventory management](../inventory_management.html)»
- [Warehouses]()

# Warehouses[](#warehouses)

In the Odoo* Inventory* app, a* warehouse* is a physical space with an address for storing items, such as a storage facility, distribution center, or physical store.

Each database has a pre-configured warehouse with the company’s address. Users can set up multiple warehouses, and[ create stock moves](../../shipping_receiving/daily_operations/use_routes.html)between them.

## Configuration[](#configuration)

To create or manage warehouses, go to Inventory app ‣ Configuration ‣ Warehouses.

Then, select an existing warehouse, or create a new one by clicking New. Doing so opens the warehouse form, which contains the following fields:

- 

Warehouse(*required field*): the full name of the warehouse.

- 

Short Name(*required field*): the abbreviated code for the warehouse (maximum five characters). The short name for the default warehouse in Odoo is` WH`.

Important

 The Short Name appears on warehouse documents, so it is recommended to use a memorable one, like “WH[first letters of location]” (e.g.`WHA`,`WHB`, etc.).

- 

Address(*required field*): the address of the warehouse. To change the warehouse address when creating two or more warehouses, hover over the field, and click the**(right arrow).

- 

Company(*required field*): the company that owns the warehouse; this can be set as the company that owns the Odoo database, or the company of a customer or vendor.

- 

Intrastat region:[region name](../../../../finance/accounting/reporting/intrastat.html)required for companies in the European Union.

Important

 The options below are available** only** when the* Multi-Step Routes* feature is enabled in Inventory app ‣ Configuration ‣ Settings.

- 

Incoming Shipments: select the option to receive products from the warehouse in[ one](../../shipping_receiving/daily_operations/receipts_delivery_one_step.html),[two](../../shipping_receiving/daily_operations/receipts_delivery_two_steps.html), or[ three](../../shipping_receiving/daily_operations/receipts_three_steps.html)steps.

- 

Outgoing Shipments: select the option to deliver products from the warehouse in[ one](../../shipping_receiving/daily_operations/receipts_delivery_one_step.html),[two](../../shipping_receiving/daily_operations/receipts_delivery_two_steps.html), or[ three](../../shipping_receiving/daily_operations/delivery_three_steps.html)steps.

- 

Dropship Subcontractors: available with the* Subcontracting* feature enabled in Manufacturing app ‣ Configuration ‣ Settings. Tick this checkbox to purchase components from vendors, and dropship them to subcontractors.

- 

Resupply Subcontractors: available with the* Subcontracting* feature, tick this checkbox to supply subcontractors with raw materials stored in* this* specific warehouse.

- 

Manufacture to Resupply: tick this checkbox to allow for items to be manufactured in this warehouse.

- 

Manufacture: choose whether to manufacture products in[ one](../../../manufacturing/basic_setup/one_step_manufacturing.html),[two](../../../manufacturing/basic_setup/two_step_manufacturing.html), or[ three steps](../../../manufacturing/basic_setup/three_step_manufacturing.html).

- 

Buy to Resupply: tick this checkbox to allow for purchased products to be delivered to the warehouse.

- 

Resupply From: available with multiple warehouses in the database, select warehouses to pull stock* from* to fulfill orders.

See also

[ Use inventory adjustments to add stock to new warehouses](count_products.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](use_locations.html)|
- [previous](../inventory_management.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Inventory management](../inventory_management.html)»
- [Warehouses]()