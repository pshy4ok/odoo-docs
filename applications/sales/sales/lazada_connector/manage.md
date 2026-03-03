> Source: https://www.odoo.com/documentation/19.0/applications/sales/sales/lazada_connector/manage.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/sales/lazada_connector/manage.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/sales/lazada_connector/manage.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/sales/lazada_connector/manage.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/sales/lazada_connector/manage.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/sales/lazada_connector/manage.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/sales/lazada_connector/manage.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/sales/lazada_connector/manage.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/sales/lazada_connector/manage.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/sales/lazada_connector/manage.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/sales/lazada_connector/manage.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/sales/lazada_connector/manage.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/sales/lazada_connector/manage.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/sales/lazada_connector/manage.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/sales/lazada_connector/manage.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/sales/lazada_connector/manage.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/sales/lazada_connector/manage.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/sales/lazada_connector/manage.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/sales/lazada_connector/manage.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/sales/lazada_connector/manage.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/sales/lazada_connector/manage.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../gelato.html)|
- [previous](setup.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Lazada Connector](../lazada_connector.html)»
- [Lazada Order Management]()

# Lazada Order Management[](#lazada-order-management)

This guide explains how to manage Lazada orders, inventory, deliveries, and sales reporting within Odoo using the** Lazada Connector**. It covers product catalog mapping, order synchronization, delivery processes, platform fee handling, and sales analysis to streamline your marketplace operations in Southeast Asia.

## Product Catalog Mapping[](#product-catalog-mapping)

### New Odoo Customers with No Existing Products[](#new-odoo-customers-with-no-existing-products)

If you are starting a new Odoo database and your products exist only on Lazada, you can import your Lazada product catalog into Odoo.

1. Export Lazada Catalog: In` Lazada Seller Center<https://sellercenter.lazada.com.ph/>`, use the Bulk Manage drop-down to export your product catalog, including Lazada SKUs.

- 

Import into Odoo: Import the exported catalog into Odoo via Inventory ‣ Products ‣ Import. Map the Lazada SKU to the Internal Reference field in Odoo to link your Lazada and Odoo products.

### Existing Odoo Customers with Products Already in Odoo[](#existing-odoo-customers-with-products-already-in-odoo)

If you have an existing product catalog in Odoo, map your Lazada listings to these products.

- 

Use the Sync Product Catalogue button in Odoo to automatically match active Lazada products.

Important

 Product catalog synchronization is an automated process initiated from the synchromization. Ensure accurate SKU mapping to avoid duplication errors.

## Order Synchronization[](#order-synchronization)

Orders are automatically fetched from Lazada and synchronized in Odoo at regular intervals (every 60 minutes).

- 

Synchronization Scope: Only orders with status READY_TO_SHIP or PROCESSED are fetched, as these require shipping action.

- 

Status Updates: When an order is canceled on Lazada, its status updates in Odoo. However, canceling an order in Odoo does not reflect on Lazada.

- 

Customer Creation: For each synchronized order, Odoo creates a sales order and a customer (contact) if the customer hasn’t been previously imported or doesn’t exist in the database.

Note

 Only orders requiring shipment are synchronized. Orders with statuses SHIPPED,CANCEL,UNPAID, or COMPLETED are excluded during synchronization.

## Force Synchronization[](#force-synchronization)

To synchronize an order whose status hasn’t changed since the last synchronization:

- 

Navigate to Sales ‣ Configuration ‣ Lazada ‣ Shops.

- 

Select the Lazada Shop and modify the Last Order Sync date under Synchronization Information to a date prior to the order’s last status change.

- 

Save to trigger synchronization.

Tip

 In Debug Mode, access the Lazada account in Odoo and click Sync Orders to immediately synchronize orders or Sync Inventory for inventory updates.

## Manage Deliveries in FBM[](#manage-deliveries-in-fbm)

For FBM orders, the** Lazada Connector** creates a picking in the Inventory app, along with a sales order and customer record, upon synchronization.

- 

Arrange Shipment: Confirm the picking in Odoo, then navigate to* Lazada Seller Center* and click Arrange Shipment to generate the shipping label and tracking number.

- 

Fetch Shipping Label: Odoo retrieves the shipping label and tracking number, attaching them to the corresponding delivery order.

- 

Validate Stock Out: Validate the stock movement in Odoo to update inventory levels and confirm the order has left the warehouse.

### Lazada Delivery Statuses[](#lazada-delivery-statuses)

Understanding Lazada delivery statuses is crucial for effective order management:

- 

Package Pending: The package has arrived at the logistics facility but is awaiting receipt, tagging, or processing in the warehouse system.

- 

Package Confirmed: The package has been packed by the seller or warehouse and is confirmed ready for courier pickup or dropoff.

- 

Ready to Ship: The order is ready for shipment arrangement.

- 

Shipment Arranged: The seller has arranged shipment and received a tracking number from the logistics provider.

- 

Shipped: The parcel has been dropped off or picked up by the logistics provider.

- 

Cancelled: The order has been canceled.

- 

Pickup Failed: The logistics provider failed to pick up the parcel, requiring the seller to rearrange shipment.

Important

 Lazada requires a tracking reference for each delivery. If the carrier doesn’t provide one automatically, set it manually in* Lazada Seller Center*. Check supported logistics providers for your region (e.g., Malaysia).

### Order Fulfillment Process[](#order-fulfillment-process)

- 

New Order Creation: Lazada orders are automatically created in Odoo as sales orders.

- 

Arrange Shipment on Lazada: Arrange shipment in* Lazada Seller Center*, selecting a logistics provider and generating a shipping label.

- 

Fetch Shipping Label: Odoo imports the shipping label (delivery note) and tracking number, associating them with the sales order.

- 

Validate Stock Out: Confirm the stock movement in Odoo to reduce inventory levels.

- 

Inventory Update on Lazada: Odoo pushes updated stock levels to Lazada to prevent overselling.

## Invoice and Register Payments[](#invoice-and-register-payments)

Due to Lazada’s policy of not sharing customer email addresses, invoices cannot be sent directly from Odoo. Instead:

- 

Issue Invoices: Generate invoices in Odoo and manually upload them to* Lazada Seller Center*.

- 

Register Payments:

  - 

Create a dedicated Bank Journal(e.g., “Lazada Payments”) with a Bank and Cash intermediary account.

  - 

Since Lazada processes weekly or monthly batch payments, select all invoices linked to a payment in Odoo.

  - 

Use Batch Deposit as the Payment Method, select the invoices, and go to Actions ‣ Create Batch Payment ‣ Validate.

- 

Reconcile Payments: When Lazada deposits the balance, record it in the bank statement and credit the Lazada intermediary account.

Tip

 Apply the same process for vendor bills related to Lazada commissions.

## Analyzing Lazada Sales with Odoo’s Reporting[](#analyzing-lazada-sales-with-odoo-s-reporting)

Odoo’s dashboard consolidates sales data from all channels. To analyze Lazada sales specifically:

- 

Set Up Sales Teams:

  - 

Navigate to Sales ‣ Configuration ‣ Settings ‣ Connectors ‣ Lazada Sync ‣ Lazada Accounts.

  - 

Assign a dedicated sales team to each Lazada shop for isolated reporting.

- 

Filter Sales Data: Use the dashboard filters to view sales data for the assigned Lazada sales team.

Tip

 Configure separate sales teams for each Lazada marketplace to generate detailed performance reports.

See also

- 

[ Lazada Connector Features](features.html)

- 

[Lazada Order Management](#)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/sales/lazada_connector/manage.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../gelato.html)|
- [previous](setup.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Sales](../../sales.html)»
- [Lazada Connector](../lazada_connector.html)»
- [Lazada Order Management]()