> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](daily_operations/use_routes.html)|
- [previous](../shipping_receiving.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Shipping and receiving](../shipping_receiving.html)»
- [Inbound and outbound flows]()

# Inbound and outbound flows[](#inbound-and-outbound-flows)

Configuring inbound and outbound flows in Odoo is key to optimizing efficiency, traceability, and cost. Warehouse managers must balance speed and control, choosing between a streamlined process or added checkpoints.

Odoo offers one-step, two-step, and three-step flows, with more steps providing greater control but increasing operations. The best setup depends on quality checks, packaging, and warehouse size.

This guide helps businesses determine the most suitable configuration.

## One-step flow[](#one-step-flow)

The* one-step inventory flow* is the simplest option, with minimal handling steps and the least traceability. In this setup, products move directly from vendors to stock or from stock to customers, with Odoo only tracking when items enter or leave the warehouse. This makes it ideal for businesses with high-volume, low-risk products or fast-moving operations where additional validation steps aren’t necessary.

- 

**Receiving**: Products go directly into stock.

- 

**Shipping**: Products ship directly from stock.

- 

**Best for**: Small warehouses, low stock levels, and non-perishable items, where minimal processing is needed before products are stored or shipped.

See also

[ One-step receipt and delivery](daily_operations/receipts_delivery_one_step.html)

## Two-step flow[](#two-step-flow)

A* two-step flow* adds an input or output area for processing products before storage or shipment. Incoming goods can be unboxed and inspected before shelving, while outgoing shipments are sorted and consolidated before dispatch. This setup improves efficiency by assigning storage teams to picking and stocking, while dedicated teams handle unboxing, (possibly) packing, and final verification to reduce order fulfillment errors.

- 

**Receiving**: Products move to an* input* area before being transferred into stock.

  - 

Until transferred, received products are not automatically reserved for manufacturing, shipping, or other operations.

- 

**Shipping**: Products move to an* output* before shipping to allow for[ sorting or consolidation](picking_methods.html).

- 

**Best for**: Large warehouses, high stock levels, bulky items, and workflows that separate receiving from storage to improve organization and efficiency.

See also

[ Two-step receipt and delivery](daily_operations/receipts_delivery_two_steps.html)

## Three-step flow[](#three-step-flow)

A three-step flow builds on the two-step process by adding a quality check and packing area, enforcing stricter processes and improving oversight.

Important

 While this setup enhances process control, separating picking and packing requires validation at each step. If the same person handles both, it may cause redundancy and slow operations.

Quality checks and packing do not require a three-step flow. Enable[ quality control points](../../quality/quality_management/quality_control_points.html)separately or activate the[ Packages feature](../product_management/configure/package.html#inventory-warehouses-storage-enable-package)in Odoo to incorporate these processes without adding extra transfer steps.

- 

**Receiving**: Products follow a structured process:*input area*→*quality control*→*stock*.

- 

**Shipping**: Products are* picked*,*packed*, and then* shipped*, ensuring proper handling and organization.

- 

**Best for**: Very large warehouses with strict quality control requirements, dedicated picking and packing workflows, and a need for clear traceability across multiple handling stages. Suitable when multiple teams manage different steps before products are stocked or shipped.

See also

- 

[ Three-step receipt](daily_operations/receipts_three_steps.html)

- 

[Three-step delivery](daily_operations/delivery_three_steps.html)

## Add-ons[](#add-ons)

To optimize each flow, Odoo provides additional features that can enhance the process.

### Storage[](#storage)

To organize and store products efficiently, use:
[

#### Putaway rules

 Guide products to specific storage locations based on predefined rules
](daily_operations/putaway.html)[

#### Storage categories

 Set item or weight limits to prevent overstocking at the location and ensure proper organization
](daily_operations/storage_category.html)[

#### Consignment

 Keep track of products owned by third parties
](daily_operations/owned_stock.html)

### Delivery[](#delivery)

Tailor the outgoing shipment process to fit the business needs. Picking methods and removal strategies control how products are reserved for orders, while dropshipping determines how they move. Configuring these options in Odoo ensures visibility into product movement and confirms that items reach customers efficiently.
[

#### Dropshipping

 Coordinate with vendors to deliver orders directly to customers, bypassing internal stock
](daily_operations/dropshipping.html)[

#### Picking methods

 Optimize picking operations using piece, batch, cluster, or wave picking techniques
](picking_methods.html)[

#### Removal strategies

 Use FIFO, LIFO, or FEFO strategies to automate the selection of products for delivery
](removal_strategies.html)

### Customization[](#customization)

Odoo’s flexible framework enables businesses to tailor workflows to match specific operational needs.
[

#### Custom routes

 Define tailored receiving or delivery workflows to meet specific business needs
](daily_operations/use_routes.html)

- [Routes and push/pull rules](daily_operations/use_routes.html)
- [One-step receipt and delivery](daily_operations/receipts_delivery_one_step.html)
- [Two-step receipt and delivery](daily_operations/receipts_delivery_two_steps.html)
- [Three-step receipt](daily_operations/receipts_three_steps.html)
- [Three-step delivery](daily_operations/delivery_three_steps.html)
- [Putaway rules](daily_operations/putaway.html)
- [Storage categories](daily_operations/storage_category.html)
- [Sell stock from multiple warehouses using virtual locations](daily_operations/stock_warehouses.html)
- [Consignment: buy and sell stock without owning it](daily_operations/owned_stock.html)
- [Dropshipping](daily_operations/dropshipping.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](daily_operations/use_routes.html)|
- [previous](../shipping_receiving.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Shipping and receiving](../shipping_receiving.html)»
- [Inbound and outbound flows]()