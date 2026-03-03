> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](replenishment/mto.html)|
- [previous](inventory_management/product_catalog.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Warehouses and storage](../warehouses_storage.html)»
- [Replenishment]()

# Replenishment[](#replenishment)

In Odoo, stock can be replenished one of three ways:*reordering rules*, the* make to order*(MTO) route, or using the* master production schedule*(MPS).

Each replenishment mechanism triggers the creation or suggestion of a purchase order (PO) or manufacturing order (MO), with the best choice depending on the business process.
[

#### Reordering rules

 Automatically suggest or generate POs or MOs when stock falls below a minimum level.
Recommended
](replenishment/reordering_rules.html)[

#### Just in time logic

 Avoid overstocking by placing order precisely to meet deadlines.
Recommended
](replenishment/just_in_time.html)[

#### MTO

 Automatically generate POs or MOs when sales orders are confirmed.
Beginner-friendly
](replenishment/mto.html)[

#### MPS

 Manage long-term replenishment based on inputted sales forecasts, via a dashboard.
](../../manufacturing/workflows/use_mps.html)[

#### Suggest quantities

 Suggest quantities to order based on a past sales.
Beginner-friendly
](../../purchase/advanced/suggest.html)

## Replenishment strategies[](#replenishment-strategies)

### Replenishment report and reordering rules[](#replenishment-report-and-reordering-rules)

Reordering rules are rules that can be set up to maintain a minimum stock level. They are often configured to support manufacturing or sales requirements. When a product’s stock falls at or below the minimum level, Odoo generates (or suggests) a purchase or manufacturing order to replenish stock to the maximum level.

When using automatic reordering rules, Odoo generates a new order. When using manual, Odoo suggests orders on the replenishment report. For detailed guidance, refer to the[ replenishment report](replenishment/report.html)and[ reordering rules](replenishment/reordering_rules.html).

Key points include:

- 

[Automatic reordering rules](replenishment/reordering_rules.html#inventory-warehouses-storage-auto-rr): Automatically create POs or MOs when stock falls below the minimum level. While this is convenient, it is less flexible.

- 

[Manual reordering rules](replenishment/reordering_rules.html#inventory-warehouses-storage-manual-rr): Generate suggestions in the replenishment report for user review, allowing adjustments and batch orders while meeting deadlines.

- 

[Just in time logic](replenishment/just_in_time.html): A strategy to replenish only what is needed to prevent overstocking.

See also

- 

[ Reordering rules](replenishment/reordering_rules.html)

- 

[Replenishment report](replenishment/report.html)

### Make to order[](#make-to-order)

An MTO strategy means that procurement or production is triggered only after a sales order has been confirmed. This strategy is recommended when products are customizable, demand is unpredictable, there is limited storage capacity, and when products are high in value and low in demand. In such cases, it does not make sense to keep on-hand inventory.

Unlike products replenished using reordering rules, Odoo automatically links the sales order to the PO or MO generated by the MTO route.

Another difference between reordering rules and MTO is, with MTO, Odoo generates a draft PO or MO immediately after the SO is confirmed. With reordering rules, Odoo generates a draft PO or MO when the product’s forecasted stock falls below the set minimum quantity.

In addition, Odoo automatically adds quantities to the PO or MO as the forecast changes, so long as the PO or MO is not confirmed.

The MTO route is the best replenishment strategy for products that are customized, and/or for products that have no stock kept on-hand.

See also

[ Replenish on order (MTO)](replenishment/mto.html)

### Master production schedule[](#master-production-schedule)

The MPS is a dashboard where products and their forecasted quantities are entered. Based on confirmed manufacturing and purchase orders, the dashboard recommends amounts to order or produce.

This a useful** manual** tool for keeping track of quantities. The MPS** should absolutely not** be used alongside reordering rules, as the automated workflow disrupts its manual replenishment method.

See also

[ Master production schedule](../../manufacturing/workflows/use_mps.html)

- [Replenish on order (MTO)](replenishment/mto.html)
- [Reordering rules](replenishment/reordering_rules.html)
- [Just in time logic](replenishment/just_in_time.html)
- [Replenishment report](replenishment/report.html)
- [Lead times](replenishment/lead_times.html)
- [Inter-warehouse replenishment](replenishment/resupply_warehouses.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](replenishment/mto.html)|
- [previous](inventory_management/product_catalog.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Warehouses and storage](../warehouses_storage.html)»
- [Replenishment]()