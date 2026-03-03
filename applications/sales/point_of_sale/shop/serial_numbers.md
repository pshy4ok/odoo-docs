> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/shop/serial_numbers.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/shop/serial_numbers.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/shop/serial_numbers.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/shop/serial_numbers.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/shop/serial_numbers.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/shop/serial_numbers.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/shop/serial_numbers.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/shop/serial_numbers.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/shop/serial_numbers.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/shop/serial_numbers.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/shop/serial_numbers.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/shop/serial_numbers.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/shop/serial_numbers.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/shop/serial_numbers.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/shop/serial_numbers.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/shop/serial_numbers.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/shop/serial_numbers.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/shop/serial_numbers.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/shop/serial_numbers.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/shop/serial_numbers.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/shop/serial_numbers.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](ship_later.html)|
- [previous](barcode.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Shop features](../shop.html)»
- [Serial numbers and lots]()

# Serial numbers and lots[](#serial-numbers-and-lots)

Working with** serial numbers** and** lots** allows tracking your products’ movements. When products are tracked, the system identifies their location based on their last movement.

To enable traceability, go to Point of Sale ‣ Products ‣ Products. Then, select a product and check the Tracking By Unique Serial Number or the Tracking By Lots box in the Inventory tab.

## Serial numbers and lots importation[](#serial-numbers-and-lots-importation)

You can import serial numbers in Point of Sale. To do so, select a** sales order** or a** quotation** containing tracked products. Then, agree to load the** Lots or Serial Numbers** linked to the SO.

The imported tracking numbers appear below the tracked products. You can modify them by clicking on the list-view button next to the products.

See also

- 

[ Sales orders](sales_order.html)

## Serial numbers and lots creation[](#serial-numbers-and-lots-creation)

If a tracked product is available in your POS, adding the product to the cart opens a pop-up window where you can type or scan the product’s serial or lot numbers. To add more than one of the same tracked products, click on** enter** to validate and start a new line.

Note

- 

 Changing a tracked product’s quantity using the numpad turns the list-view button red. Click on it to add the missing lot and serial numbers.

- 

Lot & Serial Number(s)are required on tracked products but not mandatory. Meaning that not attributing some or any does** not** prevent from completing the sale.

See also

- 

[ Serial numbers](../../../inventory_and_mrp/inventory/product_management/product_tracking/serial_numbers.html)

- 

[Lot numbers](../../../inventory_and_mrp/inventory/product_management/product_tracking/lots.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/shop/serial_numbers.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](ship_later.html)|
- [previous](barcode.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Shop features](../shop.html)»
- [Serial numbers and lots]()