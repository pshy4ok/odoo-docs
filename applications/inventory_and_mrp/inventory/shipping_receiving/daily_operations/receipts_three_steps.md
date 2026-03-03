> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](delivery_three_steps.html)|
- [previous](receipts_delivery_two_steps.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Inbound and outbound flows](../daily_operations.html)»
- [Three-step receipt]()

# Three-step receipt[](#three-step-receipt)

Some companies require a quality control process before receiving goods from suppliers. To accomplish this, Odoo has a three-step process for receiving goods.

In the three-step receipt process, products are received in an input area, then transferred to a quality area for inspection. Products that pass the quality inspection are then transferred into stock. The products are not available for further processing until they are transferred out of the quality area and into stock.

## Configuration[](#configuration)

Odoo is configured by default to[ receive and deliver goods in one step](receipts_delivery_one_step.html), so the settings need to be changed in order to utilize three-step receipts. First, make sure the* Multi-Step Routes* option is enabled in Inventory ‣ Configuration ‣ Settings ‣ Warehouse. Note that activating Multi-Step Routes will also activate* Storage Locations*.

Next, the warehouse needs to be configured for three-step receipts. To do that, go to Inventory app ‣ Configuration ‣ Warehouses, and select the desired warehouse to be edited. Doing so reveals the detail form for that specific warehouse.

On that Warehouse detail form page, select Receive goods in input, then quality and then stock (3 steps)for Incoming Shipments.

Activating three-step receipts and deliveries creates two new internal locations:*Input*(WH/Input), and* Quality Control*(WH/Quality Control). To rename these locations, go to Inventory app ‣ Configuration ‣ Locations, then click on the desired location to change (or update) the name.

## Receive in three steps (input + quality + stock)[](#receive-in-three-steps-input-quality-stock)

### Create a purchase order[](#create-a-purchase-order)

To create a new RfQ, navigate to Purchase app ‣ New, which reveals a blank RfQ form page. On this page, select a Vendor, add a storable Product, and click Confirm Order.

A Receipt smart button will appear in the top right, and the receipt will be associated with the purchase order. Clicking on the Receipt smart button will show the receipt order.

### Process a receipt[](#process-a-receipt)

Once the purchase order (PO) is confirmed, a receipt (`WH/IN`) operation is generated and ready to process.

The receipt can be confirmed from the original purchase order form, or it can be accessed by navigating to the Inventory app, and locating the Receipts task card.

Click the# To Process button to reveal all incoming receipts to process. Click the receipt associated with the previous purchase order.

Click Validate to validate the receipt, and move the product to the destination location,WH/Input.

### Process a transfer to Quality Control[](#process-a-transfer-to-quality-control)

Once the receipt has been validated, an internal transfer operation to move the product to quality control is ready to process.

Click Inventory Overview in the breadcrumbs to navigate back to the dashboard, and locate the Internal Transfers task card.

Select the# To Process button to reveal all internal transfers to process. Then, choose the internal transfer associated with the validated receipt.

Once ready, click Validate to complete the transfer, and move the product from WH/Input to WH/Quality Control.

## Process a transfer to stock[](#process-a-transfer-to-stock)

Once the internal transfer to move the product to quality control has been validated, another internal transfer operation to move the product into warehouse stock is ready to process.

Click YourCompany: Internal Transfers in the breadcrumbs to reveal the list of all internal transfers to process. Then, select the new internal transfer to move the product from` WH/Quality Control` to` WH/Stock`.

Once ready, click Validate to complete the transfer, and move the product from WH/Quality Control to WH/Stock.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/daily_operations/receipts_three_steps.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](delivery_three_steps.html)|
- [previous](receipts_delivery_two_steps.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Inbound and outbound flows](../daily_operations.html)»
- [Three-step receipt]()