> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](setup_configuration/new_delivery_method.html)|
- [previous](daily_operations/dropshipping.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Shipping and receiving](../shipping_receiving.html)»
- [Delivery methods]()

# Delivery methods[](#delivery-methods)

In Odoo,*delivery methods* make it possible to calculate shipping costs directly on sales orders and e-commerce carts, providing customers and sales teams with accurate shipping fee information. This transparency helps close sales by showing customers the exact cost for each shipping carrier or delivery timeframe.

When activated in Odoo, the* Delivery Methods* setting adds the option of calculating the cost of shipping on sales orders and e-commerce shopping carts.

When integrated with a[ third-party carrier](setup_configuration/third_party_shipper.html#inventory-shipping-third-party), shipping prices are calculated based on the carrier’s pricing information.

See also

- 

[ Third-party shipping carrier setup](setup_configuration/third_party_shipper.html#inventory-shipping-third-party)

- 

[Odoo Tutorials: Delivery Prices](https://www.odoo.com/slides/slide/delivery-prices-613?fullscreen=1)

## Configuration[](#configuration)

To calculate shipping on sales orders and e-commerce, the** Delivery Costs** module must be installed. To do so, navigate to the Apps application from the main Odoo dashboard.

Then, remove the Apps filter, and type in` Delivery Costs` in the search bar. After finding the Delivery Costs module, click Install to install it.

## Add shipping[](#add-shipping)

Shipping methods are added to sales orders in the form of delivery products, which appear as individual line items. First, navigate to the desired sales order by going to Sales app ‣ Orders ‣ Orders.

Open the desired sales order, then click the Add shipping button. The Add a shipping method pop-up window opens. Then, using the drop-down menu, select an available shipping method.

The Total Order Weight is pre-filled based on product weights (that are defined in the[ Inventory](../product_management/configure/type.html#inventory-product-management-manufacture)tab for each product form). Edit the field to specify the exact weight, and then click Add to add the shipping method.

Important

 The amount defined in Total Order Weight overwrites the total product weights defined on the product form.

Note

 Some connected shipping methods require obtaining rates from the carrier. In this situation, click the** Get rate button, and the shipping costs are automatically updated from the carrier. These rates cannot be modified.

The shipping cost is added as a line item in the Order Lines tab as the Delivery Product detailed on the shipping method form.

Example

 A customer purchased a left-sided desk with storage and requested the item be delivered by hand. This delivery method is defined as` Furniture Delivery(Manual)`and has a cost of`$200`. The sales order contains two line items: one for the desk, and another for the delivery method.

### Delivery order[](#delivery-order)

The shipping method added to the sales order is linked to the shipping carrier details on the delivery order. After confirming the order, a** Delivery smart button appears at the top of the page. Click the** Delivery smart button to open the warehouse delivery form. To add or change the delivery method on the delivery itself, open the Additional Info tab and modify the Carrier field.

## Supported hardware[](#supported-hardware)

For label printers, Odoo recommends the[ Zebra ZD411](https://www.zebra.com/us/en/products/spec-sheets/printers/desktop/zd411-series.html), as Odoo supports the ZPL protocol for automatic printing from a point of sale.

This printer has been tested on most label formats (PDF, PNG, ZPL) for all carriers that Odoo supports.

- [Add a new delivery method](setup_configuration/new_delivery_method.html)
- [Third-party shipping carriers](setup_configuration/third_party_shipper.html)
- [Print shipping labels](setup_configuration/labels.html)
- [Bpost integration](setup_configuration/bpost.html)
- [DHL integration](setup_configuration/dhl_credentials.html)
- [EasyPost integration](setup_configuration/easypost.html)
- [Envia.com integration](setup_configuration/envia_shipping.html)
- [FedEx integration](setup_configuration/fedex.html)
- [Sendcloud integration](setup_configuration/sendcloud_shipping.html)
- [Starshipit shipping](setup_configuration/starshipit_shipping.html)
- [UPS integration](setup_configuration/ups_credentials.html)
- [Zebra label configuration](setup_configuration/zebra.html)
- [How to cancel a shipping request to a shipper?](setup_configuration/cancel.html)
- [Shipping cost invoicing](setup_configuration/invoicing.html)
- [Change shipping label size](setup_configuration/label_type.html)
- [Multi-package shipments](setup_configuration/multipack.html)
- [Printable delivery PDFs](setup_configuration/print_on_validation.html)
- [Dispatch management system](setup_configuration/dispatch.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/shipping_receiving/setup_configuration.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](setup_configuration/new_delivery_method.html)|
- [previous](daily_operations/dropshipping.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Inventory](../../inventory.html)»
- [Shipping and receiving](../shipping_receiving.html)»
- [Delivery methods]()