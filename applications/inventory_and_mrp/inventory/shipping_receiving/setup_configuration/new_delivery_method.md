> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](third_party_shipper.html)|
- [previous](../setup_configuration.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [Add a new delivery method]()

# Add a new delivery method[](#add-a-new-delivery-method)

The* Delivery Methods* setting adds the option of calculating the cost of shipping on sales orders and e-commerce shopping carts. The shipping cost can then be added to a sales order as a delivery product, and the shipping details can be added to the delivery order.

See also

[ Delivery methods](../setup_configuration.html)

## Configuration[](#configuration)

To configure delivery methods, go to Inventory ‣ Configuration ‣ Delivery Methods.

Note

 If the Delivery Methods option is not available from the Configuration drop-down menu, verify whether the feature is enabled by following these steps:

- 

Go to Inventory ‣ Configuration ‣ Settings.

- 

Scroll to the Shipping section and enable the Delivery Methods feature by checking the corresponding checkbox.

On the Delivery Methods page, add a method by clicking New. Doing so opens a form to provide details about the shipping provider, including:

- 

Delivery Method(*Required field*): the name of the delivery method (e.g.`flat-rate shipping`,`same day delivery`, etc.).

- 

Website: configure shipping methods for an** eCommerce** page. Select the applicable website from the drop-down menu, or leave it blank to apply the method to all web pages. This field only appears when the** eCommerce** app is enabled.

- 

Provider(*Required field*): choose the delivery service, like FedEx, if using a[ third-party carrier](third_party_shipper.html#inventory-shipping-third-party). Ensure the integration with the shipping carrier is properly installed and select the provider from the drop-down menu. For more details on configuring custom shipping methods, such as[ fixed price](#inventory-shipping-fixed)or[ based on rules](#inventory-shipping-rules)options, refer to their respective sections below.

- 

Cash on Delivery: allow customers to choose the[ Cash on Delivery](../../../../finance/payment_providers/inperson_payments.html#payment-providers-inperson-payments-cash-on-delivery)payment method when selecting this delivery option on the ecommerce website.

- 

Company: If the shipping method should apply to a specific company, select it from the drop-down menu. Leave the field blank to apply the method to all companies. This field only appears in multi-company databases.

- 

Routes: select the applicable routes to define different delivery methods, such as standard or express shipping, based on varying lead times. This field only appears when you have enabled multi-step routes in your inventory configuration settings. For more information, refer to the[ Set routes on shipping method](#inventory-shipping-receiving-shipping-route)section.

- 

Delivery Product(*Required field*): the product listed on the[ sales order line](../setup_configuration.html#inventory-shipping-sales-order)as the delivery charge.

- 

Free if order amount is above: checking this box enables free shipping if the customer spends above the specified amount.

- 

Tracking Link: This option adds a link to the portal so the customer can track their delivery. When a custom carrier is added in a delivery order, the tracking button is enabled, and the link directs to the tracking portal with that URL.

Example

 To set up`$200` flate-rate shipping, fill in the following fields:

- 

Delivery Method:`Furniture Delivery(Manual)`

- 

Provider:Fixed Price

- 

 Fixed Price:`200`

- 

 Delivery Product:Furniture Delivery (manual)

Use the Availability tab to define conditions for the delivery method based on the order’s content or destination:

- 

Countries: Specify one or more countries where the method is available.

- 

Max Weight: Set a maximum weight; the method is only available for orders below this limit.

- 

Max Volume: Set a maximum volume; the method is only available for orders below this limit.

- 

Must Have Tags: The method is available only if at least one product in the order has one of these tags.

- 

Excluded Tags: The method is unavailable if at least one product in the order has one of these tags.

For examples on how to configure specific shipping methods, refer to the sections below.

## Fixed price[](#fixed-price)

To configure a shipping price that is the same for all orders, go to Inventory ‣ Configuration ‣ Delivery Methods. Then, click New, and on the shipping method form, set the Provider to the Fixed Price option. Selecting this option makes the Fixed Price field become available, which is where the fixed rate shipping amount is defined.

To enable free shipping if the amount of the order exceeds a specified amount, check the box Free if order amount is above and fill in the amount.

Example

 To set up`$20` flat-rate shipping that becomes free if the customer spends over`$100`, fill in the following fields:

- 

Delivery Method:`Flat-rate shipping`

- 

 Provider:Fixed Price

- 

 Fixed Price:`$20.00`

- 

 Free if order amount is above:`$100.00`

- 

 Delivery Product:`[SHIP]Flat`

##  Based on rules[](#based-on-rules)

To calculate the price of shipping based on pricing rules, set the Provider field to the Based on Rules option. Optionally, adjust Margin on Rate and Additional margin to include additional shipping costs.

### Create pricing rules[](#create-pricing-rules)

Navigate to the Pricing tab and click Add a line. Doing so opens the Create Pricing Rules window, where the Condition related to the product weight, volume, price, or quantity is compared to a defined amount to calculate the Delivery Cost.

Once finished, click either Save & New to add another rule, or Save & Close.

Example

 To charge customers $20 in shipping for orders with five or fewer products, set the Condition to` Quantity<=5.00`, and the Delivery Cost to`$20`.

To restrict shipping to specific destinations on the** eCommerce** website, in the shipping method form, navigate to the Destination Availability tab and define the Countries,States, and Zip Prefixes. Leave these fields empty if all locations apply.

### Calculate delivery cost[](#calculate-delivery-cost)

Shipping cost is the Delivery cost specified in the rule that satisfies the Condition, plus any extra charges from the Margin on rate and Additional margin.
\[Total = Rule's~Delivery~Cost + (Margin~on~rate \times Rule's~Delivery~Cost) + Additional~margin\]

Example

 With the two following rules set up:

- 

If the order contains five or fewer products, shipping is $20

- 

 If the order contains more than five products, shipping is $50.

Margin on Rate is` 10%`and Additional margin is`$9.00`.

When the first rule is applied, the delivery cost is $31 (20 + (0.1 * 20) + 9). When the second rule is applied, the delivery cost is $64 (50 + (0.1 * 50) + 9).

## Route on shipping method[](#route-on-shipping-method)

Optionally, set different warehouse delivery processes for a shipping method by configuring different[ routes](../daily_operations/use_routes.html)for it.

Example

 Configuring multiple routes per shipping method is helpful for adjusting warehouse delivery processes based on:

- 

speed (e.g., use[ one-step delivery](../daily_operations/receipts_delivery_one_step.html)for express shipping, or[ two-step](../daily_operations/receipts_delivery_two_steps.html)for standard shipping).

- 

international shipping (e.g. use[ three-step delivery](../daily_operations/delivery_three_steps.html)to prepare documents for customs)

- 

in-store pickup or home delivery: ship from the central warehouse, or pick from the store’s stock, depending on customer selection.

To set up routes, go to Inventory ‣ Configuration ‣ Routes. Click New, or select the desired route.

On the route form, in the Applicable On section, tick the Shipping Methods checkbox.

Routes form with the Shipping Method checkbox ticked.[](#id1)

Then, go to Inventory ‣ Configuration ‣ Delivery Methods, and select the desired shipping method.

On the shipping method form, in the Routes field, select the available fulfillment routes from the drop-down menu.

Note

 If the desired route is not selectable, check that the* Shipping Methods* option is enabled in the route’s* Applicable On* section.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration/new_delivery_method.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](third_party_shipper.html)|
- [previous](../setup_configuration.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Shipping and receiving](../../shipping_receiving.html)»
- [Delivery methods](../setup_configuration.html)»
- [Add a new delivery method]()