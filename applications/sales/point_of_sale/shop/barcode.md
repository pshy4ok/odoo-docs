> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/shop/barcode.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/shop/barcode.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/shop/barcode.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/shop/barcode.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/shop/barcode.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/shop/barcode.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/shop/barcode.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/shop/barcode.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/shop/barcode.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/shop/barcode.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/shop/barcode.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/shop/barcode.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/shop/barcode.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/shop/barcode.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/shop/barcode.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/shop/barcode.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/shop/barcode.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/shop/barcode.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/shop/barcode.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/shop/barcode.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/shop/barcode.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](serial_numbers.html)|
- [previous](sales_order.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Shop features](../shop.html)»
- [Barcodes]()

# Barcodes[](#barcodes)

Using a barcode scanner to process point-of-sale orders improves your efficiency in providing quicker customer service. Barcode scanners can be used both to scan products or to log employees into the POS register.

## Configuration[](#configuration)

To use a barcode scanner, you must enable the feature in the Inventory app. Go to Inventory ‣ Configuration ‣ Settings, in the Barcode section, tick Barcode Scanner and save.

See also

- 

[ Set up a barcode scanner](../../../inventory_and_mrp/barcode/setup/hardware.html)

- 

[Activate barcode scanners](../../../inventory_and_mrp/barcode/setup/software.html)

Once enabled in** Inventory**, you can use the barcode feature in** Point of Sale** with products that have a barcode number assigned.

## Assign barcodes[](#assign-barcodes)

### To your products[](#to-your-products)

To use this feature in POS, your products must have barcodes assigned. To do so, go to Point of Sale ‣ Products ‣ Products and open a** product form**. Add a barcode number in the Barcode field in the General Information tab.

### To your employees[](#to-your-employees)

To add an identification number to an employee, go to the** Employees** app and open an** employee form**. Choose an identification number for your employee and fill in the PIN Code field in the HR Settings tab.

## Use barcodes[](#use-barcodes)

### Scan products[](#scan-products)

Scan a product’s barcode using a barcode scanner. Doing so adds it directly to the cart. To change the quantity, scan a product as many times as needed, or click Qty and enter the number of products using the keypad.

You can also enter the barcode number manually in the search bar to look for the product. Then, click it to add it to the cart.

### Log employees[](#log-employees)

You can also use a barcode scanner to log your employees. To do so,[restrict access](../employee_login.html#pos-employee-login-configuration)to the POS and[ use barcodes to log your employees in](../employee_login.html#pos-employee-login-badge)your POS.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/shop/barcode.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](serial_numbers.html)|
- [previous](sales_order.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Shop features](../shop.html)»
- [Barcodes]()