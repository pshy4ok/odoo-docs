> Source: https://www.odoo.com/documentation/19.0/applications/websites/ecommerce/order_handling.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/ecommerce/order_handling.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/ecommerce/order_handling.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/ecommerce/order_handling.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/ecommerce/order_handling.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/ecommerce/order_handling.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/ecommerce/order_handling.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/ecommerce/order_handling.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/ecommerce/order_handling.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/ecommerce/order_handling.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/ecommerce/order_handling.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/ecommerce/order_handling.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/ecommerce/order_handling.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/ecommerce/order_handling.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/ecommerce/order_handling.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/ecommerce/order_handling.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/ecommerce/order_handling.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/ecommerce/order_handling.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/ecommerce/order_handling.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/ecommerce/order_handling.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/ecommerce/order_handling.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](performance.html)|
- [previous](shipping.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [eCommerce](../ecommerce.html)»
- [Order handling]()

# Order handling[](#order-handling)

In Odoo’s e-commerce workflow, an online purchase typically goes through three main steps:[sale](#ecommerce-handling-sales),[delivery](#ecommerce-handling-delivery), and[ invoicing](#ecommerce-handling-invoices). Each step generates key documents, including sales orders upon order confirmation, delivery orders to manage[ picking](../../inventory_and_mrp/inventory/shipping_receiving/picking_methods.html),[packing](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/multipack.html), and[ shipping](shipping.html), and invoices. Odoo eCommerce also offers additional tools to send[ abandoned cart emails](#ecommerce-handling-abandoned-cart), ensure[ stock availability](#ecommerce-handling-stock-management), and handle product[ returns and refunds](#ecommerce-handling-returns).

## Sale[](#sale)

To view all quotations and orders, navigate to Website ‣ eCommerce ‣ Orders, and select one to open it. The status bar at the top of the order shows its current status:

- 

Quotation: A product has been[ added to the cart](checkout.html#ecommerce-checkout-add-to-cart), but the customer has not yet completed the[ checkout process](checkout.html#ecommerce-checkout-steps). If the customer is not logged in, the quotation is assigned to the default* Public User* contact.

- 

Quotation Sent: The customer has completed the[ checkout process](checkout.html#ecommerce-checkout-steps)and confirmed the order, but the[ payment](checkout.html#ecommerce-checkout-payment)has not yet been confirmed.

- 

Sales Order: The customer has completed the[ checkout process](checkout.html#ecommerce-checkout-steps), confirmed the order, and the[ payment](checkout.html#ecommerce-checkout-payment)has been successfully received.

Tip

- 

 The Confirmed filter is enabled by default in the Orders list. To view* all* quotations and orders, remove the filter.

- 

To view only orders in the Quotation Sent stage, go to Website ‣ eCommerce ‣ Orders and remove the Confirmed filter. Then, open the** dropdown menu and, under Filters, select Unpaid.

- 

E-commerce orders can be automatically assigned to a specific sales team or salesperson. To do so, go to Website ‣ Configuration ‣ Settings. In the eCommerce section, under Orders Assignment, select the relevant Sales Team or Salesperson.

Note

- 

 This three-step process is not visible to customers. However, they can view their orders and check their status through the customer[ portal](../../general/users/user_portals.html).

- 

If the customer pays via[ wire transfer](../../finance/payment_providers/bank_payments.html#payment-providers-bank-payments-wire-transfer), the quotation is* not* automatically confirmed. In this case, the customer receives a notification on the My account page of their[ customer account](configuration/customer_accounts.html)to review and pay for the order. After the payment is received, the order must be manually confirmed in the backend.

See also

- 

[ Ordering and checkout](checkout.html)

- 

[Online payments](../../finance/payment_providers.html)

### Abandoned carts[](#abandoned-carts)

An abandoned cart is created when a customer adds products to the cart but does not go through the[ checkout process](checkout.html#ecommerce-checkout-steps)or leaves the website before completing it. It is possible to automatically send an email reminder to the customer for these pending orders.

To enable abandoned cart reminders:

- 

Go to Website ‣ Configuration ‣ Settings.

- 

In the eCommerce section, enable Follow up abandoned carts.

- 

Set the time delay after which the reminder email is sent in the Send after field, then click Save.

- 

If needed, click the** Customize Abandoned Email Template link to customize the[ email template](../../general/companies/email_template.html).

To view all abandoned carts, go to Website ‣ eCommerce ‣ Orders and remove the Confirmed filter. Open the** dropdown menu and, under Filters, select Abandoned.

Note

- 

 To receive reminders, customers must have entered their contact details during checkout or be logged in when adding items to the cart. Without the customer details, it remains a[ quotation](#ecommerce-handling-sales)with no follow-up.

- 

Abandoned cart reminders are only sent for carts created after the feature is enabled. Existing abandoned carts are not affected.

## Delivery[](#delivery)

Note

- 

 The[ Inventory app](../../inventory_and_mrp/inventory.html)must be installed to process deliveries.

- 

Delivery orders are not generated for Service or[ subscription](../../sales/subscriptions.html)products.

Once a sales order is confirmed, a delivery order is automatically created. To access it, click the** Delivery smart button on the sales order.

The next step is preparing e-commerce orders in the warehouse. Depending on order volume, refill and stock management strategies, or available resources, different[ stock handling flows for receipts and deliveries](../../inventory_and_mrp/inventory/shipping_receiving/daily_operations.html)can be implemented. These flows may involve manually receiving,[picking](../../inventory_and_mrp/inventory/shipping_receiving/picking_methods.html), and[ packing](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/multipack.html)products, printing[ shipping labels](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/labels.html), and[ shipping](shipping.html)orders to customers, or handling these processes through[ dropshipping](../../inventory_and_mrp/inventory/shipping_receiving/daily_operations/dropshipping.html)or[ consignment flows](../../inventory_and_mrp/inventory/shipping_receiving/daily_operations/owned_stock.html).

After completing the warehouse operations, return to the delivery order and click Validate once the order has been shipped.

Tip

 To enable automatic confirmation emails for completed delivery orders (Done status), go to Inventory ‣ Configuration ‣ Settings, scroll to the Shipping section, and enable Email Confirmation.

### Stock management[](#stock-management)

To ensure that products ordered by customers are reserved in stock, go to Inventory ‣ Configuration ‣ Operation Types, click the Delivery Orders operation type, and set the Reservation Method field to[ At Confirmation](../../inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html). When enabled, product quantities are automatically reserved once the order is confirmed, preventing items from becoming unavailable after the order is placed.

Note

 If the customer pays by[ wire transfer](../../finance/payment_providers/bank_payments.html#payment-providers-bank-payments-wire-transfer), products are not reserved in stock until the payment is received and the order is manually confirmed.

See also

[ Delivery](shipping.html)

### Returns and refunds[](#returns-and-refunds)

Customers can[ return](../../sales/sales/products_prices/returns.html)products through the[ customer portal](../../general/users/user_portals.html)by navigating to the Your Orders section, selecting the relevant order, and clicking the Return button. A return document is automatically generated.

Once the returned items are received, initiate the[ return and refund process](../../sales/sales/products_prices/returns.html)in the backend.

Note

- 

[ Returning](../../sales/sales/products_prices/returns.html)products may not be possible depending on the[ product type](../../inventory_and_mrp/inventory/product_management/configure/type.html).

- 

To issue[ refunds](../../finance/accounting/customer_invoices/credit_notes.html), the payment must have been made through a[ refund-compatible payment provider](../../finance/payment_providers.html#payment-providers-supported-providers).

See also

[ After-Sales services](../../services/helpdesk/advanced/after_sales.html)

## Invoicing[](#invoicing)

The final step of an e-commerce order is generating and sending the[ customer invoice](../../finance/accounting/customer_invoices.html). Depending on your needs, invoices can be generated manually or automatically.

To automate invoicing:

- 

Go to Website ‣ Configuration ‣ Settings.

- 

In the eCommerce section, enable Automatic Invoice.

- 

Select the relevant Email Template, then click Save.

- 

If needed, click the** icon next to the template name to customize the[ email template](../../general/companies/email_template.html).

Note

- 

 Customers can view their invoices under Your Invoices in the[ portal](../../general/users/user_portals.html).

- 

Invoices are only sent automatically if (and when) the[ payment](../../finance/payment_providers.html)is registered.

- 

When automatic invoicing is disabled and invoices are created manually, they appear as[ pro-forma invoices](../../sales/sales/invoicing/proforma.html)in the customer portal until they are manually[ sent to the customer](../../finance/accounting/customer_invoices.html#accounting-invoice-sending).

See also

- 

[ Payments](../../finance/accounting/payments.html)

- 

[Invoicing policies](../../sales/sales/invoicing/invoicing_policy.html)

- 

[Create a customer invoice from a sales order](https://www.youtube.com/watch?v=14AIEJ_B7rA)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/ecommerce/order_handling.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](performance.html)|
- [previous](shipping.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [eCommerce](../ecommerce.html)»
- [Order handling]()