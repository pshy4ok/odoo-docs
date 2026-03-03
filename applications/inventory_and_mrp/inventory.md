> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](inventory/product_management.html)|
- [previous](../inventory_and_mrp.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Supply Chain](../inventory_and_mrp.html)»
- [Inventory]()

# Inventory[](#inventory)

Odoo* Inventory* is both an inventory application and a warehouse management system. The app allows users to easily manage lead times, automate replenishment, configure advanced routes, and more.

See also

- 

[ Odoo Tutorials: Inventory](https://www.odoo.com/slides/inventory-24)

- [Product management](#)
  - [Configure product](inventory/product_management/configure.html)
    - [Product type](inventory/product_management/configure/type.html)
    - [Units of measure](inventory/product_management/configure/uom.html)
    - [Packages](inventory/product_management/configure/package.html)
    - [Pack-in-pack](inventory/product_management/configure/pack_in_pack.html)
    - [Packaging](inventory/product_management/configure/packaging.html)
  - [Product tracking](inventory/product_management/product_tracking.html)
    - [Serial numbers](inventory/product_management/product_tracking/serial_numbers.html)
    - [Lot numbers](inventory/product_management/product_tracking/lots.html)
    - [Reassign lot/serial numbers](inventory/product_management/product_tracking/reassign.html)
    - [Expiration dates](inventory/product_management/product_tracking/expiration_dates.html)
- [Warehouses and storage](#)
  - [Inventory management](inventory/warehouses_storage/inventory_management.html)
    - [Warehouses](inventory/warehouses_storage/inventory_management/warehouses.html)
    - [Locations](inventory/warehouses_storage/inventory_management/use_locations.html)
    - [Inventory adjustments](inventory/warehouses_storage/inventory_management/count_products.html)
    - [Cycle counts](inventory/warehouses_storage/inventory_management/cycle_counts.html)
    - [Scrap inventory](inventory/warehouses_storage/inventory_management/scrap_inventory.html)
    - [Product catalog](inventory/warehouses_storage/inventory_management/product_catalog.html)
  - [Replenishment](inventory/warehouses_storage/replenishment.html)
    - [Replenish on order (MTO)](inventory/warehouses_storage/replenishment/mto.html)
    - [Reordering rules](inventory/warehouses_storage/replenishment/reordering_rules.html)
    - [Just in time logic](inventory/warehouses_storage/replenishment/just_in_time.html)
    - [Replenishment report](inventory/warehouses_storage/replenishment/report.html)
    - [Lead times](inventory/warehouses_storage/replenishment/lead_times.html)
    - [Inter-warehouse replenishment](inventory/warehouses_storage/replenishment/resupply_warehouses.html)
  - [Reporting](#)
    - [Forecasted report](inventory/warehouses_storage/reporting/forecast.html)
    - [Stock report](inventory/warehouses_storage/reporting/stock.html)
    - [Locations report](inventory/warehouses_storage/reporting/locations.html)
    - [Moves history report](inventory/warehouses_storage/reporting/moves_history.html)
    - [Inventory dashboards](inventory/warehouses_storage/reporting/dashboards.html)
- [Shipping and receiving](#)
  - [Inbound and outbound flows](inventory/shipping_receiving/daily_operations.html)
    - [Routes and push/pull rules](inventory/shipping_receiving/daily_operations/use_routes.html)
    - [One-step receipt and delivery](inventory/shipping_receiving/daily_operations/receipts_delivery_one_step.html)
    - [Two-step receipt and delivery](inventory/shipping_receiving/daily_operations/receipts_delivery_two_steps.html)
    - [Three-step receipt](inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
    - [Three-step delivery](inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
    - [Putaway rules](inventory/shipping_receiving/daily_operations/putaway.html)
    - [Storage categories](inventory/shipping_receiving/daily_operations/storage_category.html)
    - [Sell stock from multiple warehouses using virtual locations](inventory/shipping_receiving/daily_operations/stock_warehouses.html)
    - [Consignment: buy and sell stock without owning it](inventory/shipping_receiving/daily_operations/owned_stock.html)
    - [Dropshipping](inventory/shipping_receiving/daily_operations/dropshipping.html)
  - [Delivery methods](inventory/shipping_receiving/setup_configuration.html)
    - [Add a new delivery method](inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
    - [Third-party shipping carriers](inventory/shipping_receiving/setup_configuration/third_party_shipper.html)
    - [Print shipping labels](inventory/shipping_receiving/setup_configuration/labels.html)
    - [Bpost integration](inventory/shipping_receiving/setup_configuration/bpost.html)
    - [DHL integration](inventory/shipping_receiving/setup_configuration/dhl_credentials.html)
    - [EasyPost integration](inventory/shipping_receiving/setup_configuration/easypost.html)
    - [Envia.com integration](inventory/shipping_receiving/setup_configuration/envia_shipping.html)
    - [FedEx integration](inventory/shipping_receiving/setup_configuration/fedex.html)
    - [Sendcloud integration](inventory/shipping_receiving/setup_configuration/sendcloud_shipping.html)
    - [Starshipit shipping](inventory/shipping_receiving/setup_configuration/starshipit_shipping.html)
    - [UPS integration](inventory/shipping_receiving/setup_configuration/ups_credentials.html)
    - [Zebra label configuration](inventory/shipping_receiving/setup_configuration/zebra.html)
    - [How to cancel a shipping request to a shipper?](inventory/shipping_receiving/setup_configuration/cancel.html)
    - [Shipping cost invoicing](inventory/shipping_receiving/setup_configuration/invoicing.html)
    - [Change shipping label size](inventory/shipping_receiving/setup_configuration/label_type.html)
    - [Multi-package shipments](inventory/shipping_receiving/setup_configuration/multipack.html)
    - [Printable delivery PDFs](inventory/shipping_receiving/setup_configuration/print_on_validation.html)
    - [Dispatch management system](inventory/shipping_receiving/setup_configuration/dispatch.html)
  - [Reservation methods](inventory/shipping_receiving/reservation_methods.html)
    - [At confirmation reservation](inventory/shipping_receiving/reservation_methods/at_confirmation.html)
    - [Manual reservation](inventory/shipping_receiving/reservation_methods/manually.html)
    - [Before scheduled date reservation](inventory/shipping_receiving/reservation_methods/before_scheduled_date.html)
  - [Picking methods](#)
    - [Batch picking](inventory/shipping_receiving/picking_methods/batch.html)
    - [Cluster picking](inventory/shipping_receiving/picking_methods/cluster.html)
    - [Wave transfers](inventory/shipping_receiving/picking_methods/wave.html)
  - [Removal strategies](inventory/shipping_receiving/removal_strategies.html)
    - [FIFO removal](inventory/shipping_receiving/removal_strategies/fifo.html)
    - [LIFO removal](inventory/shipping_receiving/removal_strategies/lifo.html)
    - [FEFO removal](inventory/shipping_receiving/removal_strategies/fefo.html)
    - [Closest location removal](inventory/shipping_receiving/removal_strategies/closest_location.html)
    - [Least packages removal](inventory/shipping_receiving/removal_strategies/least_packages.html)
- [Inventory valuation](#)
  - [Valuation cheat sheet](inventory/inventory_valuation/cheat_sheet.html)
  - [Landed costs](inventory/inventory_valuation/landed_costs.html)
  - [Valuation by lots/serial numbers](inventory/inventory_valuation/valuation_by_lots.html)
  - [Account for scrapped goods](inventory/inventory_valuation/scrapped_inventory_valuation.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](inventory/product_management.html)|
- [previous](../inventory_and_mrp.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Supply Chain](../inventory_and_mrp.html)»
- [Inventory]()