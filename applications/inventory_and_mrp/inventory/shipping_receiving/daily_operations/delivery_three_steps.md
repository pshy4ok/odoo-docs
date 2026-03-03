> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](putaway.html)|
- [previous](receipts_three_steps.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Inbound and outbound flows](../daily_operations.html)»
- [Three-step delivery]()

# Three-step delivery[](#three-step-delivery)

Some companies process large amounts of deliveries every day, many of which include multiple products or require special packaging. To make this efficient, a packing step is needed before shipping out products. For this, Odoo has a three step process for delivering goods.

In the default three-step delivery process, products that are part of a delivery order are picked in the warehouse according to their removal strategy, and brought to a packing zone. After the items have been packed into the different shipments in the packing zone, they are brought to an output location before being shipped. These steps can be modified if they do not fit the needs of the business.

## Configuration[](#configuration)

To change delivery settings from[ one step](receipts_delivery_one_step.html)to three steps, make sure the* Multi-Step Routes* option is enabled in Inventory app ‣ Configuration ‣ Settings ‣ Warehouse. Note that activating Multi-Step Routes will also activate* Storage Locations*.

Next, the warehouse needs to be configured for three step deliveries. To do this, go to Inventory app ‣ Configuration ‣ Warehouses, and click on the warehouse to edit. Then, select Pack goods, send goods in output and then deliver (3 steps)for Outgoing Shipments.

Activating three-step receipts and deliveries creates two new internal locations: a* Packing Zone*(WH/Packing Zone), and* Output*(WH/Output). To rename these locations, go to Inventory app ‣ Configuration ‣ Locations, click on the Location to change, and update the name.

## Deliver in three steps (pick + pack + ship)[](#deliver-in-three-steps-pick-pack-ship)

### Create a sales order[](#create-a-sales-order)

To create a new quote, go to Sales app ‣ Create, which reveals a blank quotation form. On the blank quotation form, select a Customer, add a storable Product, and click Confirm.

A Delivery smart button appears in the top right of the quotation form. Clicking it opens the picking order to move the ordered product from` WH/Stock` to` WH/Packing Zone`.

### Process a picking[](#process-a-picking)

The picking order will be created once the sales order is confirmed. To view the picking, navigate to the Inventory app, and locate the Pick task card on the Inventory Overview dashboard.

Click the# To Process button, which reveals the picking order generated from the previously confirmed sales order.

Click on the picking to process. If the product is in stock, Odoo will automatically reserve the product. Click Validate to mark the picking as done, and complete the transfer to the Packing Zone.

### Process a packing[](#process-a-packing)

After validating the picking, the packing order is ready to process. Click back to the Inventory Overview, and locate the Pack task card on the dashboard.

Click the# To Process button (in this case,1 To Process). This reveals the packing order generated from the previously confirmed sales order.

Click on the packing order associated with the sales order, then click on Validate to complete the packing.

Once the packing order is validated, the product leaves the WH/Packing Zone location and moves to the WH/Output location. Then, the status of the document will change to Done.

### Process a delivery[](#process-a-delivery)

Once the packing order has been validated, the delivery order is ready to process. Navigate back to the original sales order to process the delivery by going to Sales app, and selecting the sales order created previously.

Tip

 Delivery orders can* also* be accessed by going to Inventory app ‣ Operations ‣ Deliveries.

The Delivery smart button now indicates there are 3 transfers, instead of one. Clicking the Delivery smart button shows the three operations for this sales order: the picking, the packing, and the delivery.

Click the delivery (WH/OUT) transfer to open the delivery order. Then, click Validate.

Once the delivery order is validated, the product leaves the WH/Output location and moves to the Partners/Customers location. Then, the status of the document will change to Done.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/delivery_three_steps.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](putaway.html)|
- [previous](receipts_three_steps.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Inbound and outbound flows](../daily_operations.html)»
- [Three-step delivery]()