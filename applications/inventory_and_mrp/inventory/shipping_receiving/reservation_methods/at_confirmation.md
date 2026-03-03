> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](manually.html)|
- [previous](../reservation_methods.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Reservation methods](../reservation_methods.html)»
- [At confirmation reservation]()

# At confirmation reservation[](#at-confirmation-reservation)

The* at confirmation* reservation method reserves products** only** when a sales order (SO) is confirmed,**and** if enough stock of the products included in the SO is already available.

See also

[ About reservation methods](../reservation_methods.html)

## Configuration[](#configuration)

To set the reservation method to* at confirmation*, navigate to Inventory app ‣ Configuration ‣ Operations Types. Then, select the desired Operation Type to configure, or create a new one by clicking New.

In the General tab on the operation type form, locate the Reservation Method field, and select At Confirmation.

## Workflow[](#workflow)

To see the* at confirmation* reservation method in action, create a new SO by navigating to Sales app ‣ New.

Add a customer in the Customer field. Then, in the Order Lines tab, click Add a product, and select a product to add to the quotation from the drop-down menu. Finally, in the Quantity column, adjust the desired quantity of the product to sell.

Once ready, click Confirm to confirm the sales order.

Click the📈 (area graph)icon on the product line to reveal the product’s Availability tooltip, which reveals the Reserved number of units for this order.

Note

 If there is** not** sufficient quantity of stock for the product included in the SO, the📈 (area graph)icon is red, instead of green.

Instead of revealing the reserved number of units for the order, the Availability tooltip reads Available, and reveals the available number of units (e.g.,`0 Units`).

Forecasted Report

 To see all the factors that affect product reservation, click the View Forecast internal link arrow to view the Forecasted Report dashboard.

The Forecasted Report displays forecast information about the product(s) included in the sales order; namely, any live receipts of the product, and any active sales orders, which are listed in the Used By column. See how each order is fulfilled in the Replenishment column.

Additionally, the Forecasted quantity is calculated at the top of the page, by adding the On Hand and Incoming quantity, and subtracting the Outgoing quantity, as shown below:

If one order should be prioritized over another order, click the Unreserve button on the corresponding order line in the Replenishment column.

To deliver the products, click the Delivery smart button at the top of the sales order form. To confirm that the reservation worked properly, ensure that the Product Availability field reads` Available`(in green text), and the numbers in the Demand and Quantity columns match (in this case, both should read` 100.00`).

Once ready, click Validate.

See also

- 

[ Manual reservation](manually.html)

- 

[Before scheduled date reservation](before_scheduled_date.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](manually.html)|
- [previous](../reservation_methods.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Reservation methods](../reservation_methods.html)»
- [At confirmation reservation]()