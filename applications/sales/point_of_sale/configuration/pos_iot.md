> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/configuration/pos_iot.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/configuration/pos_iot.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/configuration/pos_iot.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/configuration/pos_iot.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/configuration/pos_iot.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/configuration/pos_iot.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/configuration/pos_iot.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/configuration/pos_iot.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/configuration/pos_iot.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/configuration/pos_iot.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/configuration/pos_iot.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/configuration/pos_iot.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/configuration/pos_iot.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/configuration/pos_iot.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/configuration/pos_iot.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/configuration/pos_iot.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/configuration/pos_iot.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/configuration/pos_iot.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/configuration/pos_iot.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/configuration/pos_iot.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/configuration/pos_iot.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../pos_hardware.html)|
- [previous](epos_ssc.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Configuration](../configuration.html)»
- [IoT system connection]()

# IoT system connection[](#iot-system-connection)

To connect the POS with an[ IoT system](../../../general/iot.html):

- 

Make sure both the Point of Sale and Internet of Things (IoT) apps are installed on your database.

- 

Set up the[ IoT box](../../../general/iot/iot_box.html)or[ Windows virtual IoT](../../../general/iot/windows_iot.html).

- 

Connect the peripheral devices to the IoT system:
 | 

Device
 | 

 Instructions
 | 

 Printer
 | 

 Connect a supported receipt printer to a USB port or to the network, and power it on. Refer to[ Order printing](../restaurant.html#pos-restaurant-orders-printing).
 | 

Cash drawer
 | 

 The cash drawer should be connected to the printer with an RJ25 cable.
 | 

Barcode scanner
 | 

 The barcode scanner must end barcodes with an` ENTER` character (keycode 28) in order for the barcode scanner to be compatible. This is most likely the barcode scanner’s default configuration.
 | 

Scale
 | 

[ Connect the scale and power it on](../pos_hardware.html#pos-hardware-scale).
 | 

Customer display
 | 

[ Connect a screen](../pos_hardware.html#pos-hardware-display)to the IoT box to display the PoS order.
 | 

Payment terminal
 | 

 The connection process depends on the terminal. Refer to the[ payment terminals documentation](../payment_methods.html).

- 

[Connect the IoT system to your Odoo database](../../../general/iot/connect.html).

- 

In the Connect to a Point of Sale popup that opens, select the Associated POS and click Continue. The IoT system and its devices are automatically linked to the POS.

Tip

 Alternatively,[access the POS settings](../use.html#pos-use-settings)and select the POS, or click the vertical ellipsis button (⋮) on a POS card and click Edit. Then, enable IoT Box, select the devices to use with the POS, and click Save.

See also

- 

[ List of supported hardware](https://www.odoo.com/page/point-of-sale-hardware).

- 

[IoT documentation](../../../general/iot.html)

## Setup example[](#setup-example)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/configuration/pos_iot.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../pos_hardware.html)|
- [previous](epos_ssc.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Configuration](../configuration.html)»
- [IoT system connection]()