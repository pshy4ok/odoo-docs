> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/shop/ship_later.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/shop/ship_later.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/shop/ship_later.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/shop/ship_later.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/shop/ship_later.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/shop/ship_later.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/shop/ship_later.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/shop/ship_later.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/shop/ship_later.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/shop/ship_later.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/shop/ship_later.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/shop/ship_later.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/shop/ship_later.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/shop/ship_later.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/shop/ship_later.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/shop/ship_later.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/shop/ship_later.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/shop/ship_later.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/shop/ship_later.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/shop/ship_later.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/shop/ship_later.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../restaurant.html)|
- [previous](serial_numbers.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Shop features](../shop.html)»
- [Ship later]()

# Ship later[](#ship-later)

The** Ship Later** feature allows you to sell products and schedule delivery at a later date. It is useful, for example, when a product is out of stock or so voluminous that it requires to be shipped, or if, for any reason, the customer needs their order to be shipped later, etc.

## Configuration[](#configuration)

[Go to the POS settings](../use.html#pos-use-settings), scroll down to the Inventory section, and enable Allow Ship Later.

Once activated, you can:

- 

Choose the location from where the products are shipped by selecting a Warehouse.

- 

Define a Specific route, or leave this field empty to use the default route.

- 

Define the Shipping Policy; select As soon as possible if the products can be delivered separately or When all products are ready to ship all the products at once.

See also

- 

[ Delivery methods](../../../inventory_and_mrp/inventory/shipping_receiving/setup_configuration.html)

- 

[Warehouses](../../../inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html)

## Practical application[](#practical-application)

- 

[Access the POS register](../use.html#pos-use-open-register)and make a sale.

- 

On the payment screen, set a customer and select Ship Later.

- 

On the popup window, set a shipping date and click Confirm to proceed to payment.

The system instantly creates a delivery order from the warehouse to the shipping address.

Note

 The selected customer must have referenced an address in the system for products to be shipped.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/shop/ship_later.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../restaurant.html)|
- [previous](serial_numbers.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Shop features](../shop.html)»
- [Ship later]()