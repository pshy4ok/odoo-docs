> Source: https://www.odoo.com/documentation/19.0/applications/sales/subscriptions/subscriptions_deliveries.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/subscriptions/subscriptions_deliveries.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/subscriptions/subscriptions_deliveries.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/subscriptions/subscriptions_deliveries.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/subscriptions/subscriptions_deliveries.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/subscriptions/subscriptions_deliveries.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/subscriptions/subscriptions_deliveries.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/subscriptions/subscriptions_deliveries.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/subscriptions/subscriptions_deliveries.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/subscriptions/subscriptions_deliveries.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/subscriptions/subscriptions_deliveries.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/subscriptions/subscriptions_deliveries.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/subscriptions/subscriptions_deliveries.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/subscriptions/subscriptions_deliveries.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/subscriptions/subscriptions_deliveries.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/subscriptions/subscriptions_deliveries.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/subscriptions/subscriptions_deliveries.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/subscriptions/subscriptions_deliveries.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/subscriptions/subscriptions_deliveries.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/subscriptions/subscriptions_deliveries.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/subscriptions/subscriptions_deliveries.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../rental.html)|
- [previous](automatic_payments.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Subscriptions](../subscriptions.html)»
- [Subscriptions with deliveries]()

# Subscriptions with deliveries[](#subscriptions-with-deliveries)

Subscriptions and subscription products are compatible with deliveries. With some minor configuration, it is possible to offer customers subscriptions of regularly delivered physical goods such as a meal delivery box or magazine.

Example

 An independent coffee shop offers local customers a monthly coffee bean subscription service. Each month, Odoo automatically generates a sales order and invoice in the Sales app and a delivery order in the Inventory app to ensure that the coffee beans get delivered to subscribed customers.

## Configuration[](#configuration)

Selling deliverable subscription products requires that two different apps be[ installed](../../general/apps_modules.html#general-install): the** Subscriptions** app and the** Inventory** app. The** Subscriptions** app allows for the creation and management of subscription products while the** Inventory** app, in addition to managing inventory, allows for adding shipping information to quotations and automatically creating delivery orders when invoices are created.

After installing both** Subscriptions** and** Inventory**, enter the** Settings** app, search for “delivery”, and tick the[ Delivery Methods](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)box in the Inventory section. This allows for adding the cost of shipping to quotations and invoices.

## Creating a subscription delivery product[](#creating-a-subscription-delivery-product)

To create a deliverable subscription product, navigate to Subscriptions app ‣ Products ‣ Products. Click an existing product or create a new one and set the Product Type to` Goods`. Click the Recurring prices tab and Add a line. Choose an existing Recurring plan or create a new one, and add a Pricelist.

### Choosing a delivery method[](#choosing-a-delivery-method)

Navigate to Inventory app ‣ Configuration ‣ Delivery Methods. By default there is only one delivery method available: Standard delivery. Businesses with more substantial delivery needs can[ create new delivery methods](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)or[ add third-party shipping carrier integration](../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration/third_party_shipper.html)to their Odoo databases.

## Creating a subscription delivery quotation[](#creating-a-subscription-delivery-quotation)

As with creating a subscription delivery product, creating a subscription delivery quotation is similar to[ the regular process](../subscriptions.html#subscriptions-quotations), but with an additional step. After entering all other information for the quotation, click the Add shipping button in the Order Lines tab. Choose a shipping method from the dropdown and, if necessary, enter the item’s weight and dimensions and click the Get rate button. Then click Add to add the delivery details as a line item to the quotation. From here, proceed with confirming the quotation and generating a sales order as normal.

## Validating delivery orders[](#validating-delivery-orders)

Once the sales order for a subscription delivery product has been finalized, a Delivery smart button appears that opens the delivery order for the sale. After clicking through, if there is enough stock to fulfill the delivery order, it appears as being in the Ready stage. If there is not enough stock to fulfill the order, it appears as being In Progress instead. Once the delivery order is in the Ready stage, click Validate to advance the stage to Done and automatically generate a delivery slip and send it to the customer.

See also

- 

[ Subscriptions](../subscriptions.html)

- 

[Renew subscriptions](renewals.html)

- 

[Create quotations](../sales/sales_quotations/create_quotations.html)

- 

[Online payment order confirmation](../sales/sales_quotations/get_paid_to_validate.html)

- 

[Pricelists](../sales/products_prices/prices/pricing.html)

- 

[Subscriptions and automatic payments](automatic_payments.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/subscriptions/subscriptions_deliveries.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../rental.html)|
- [previous](automatic_payments.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Subscriptions](../subscriptions.html)»
- [Subscriptions with deliveries]()