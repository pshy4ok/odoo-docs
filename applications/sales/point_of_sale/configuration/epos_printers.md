> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/configuration/epos_printers.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/configuration/epos_printers.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/configuration/epos_printers.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/configuration/epos_printers.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/configuration/epos_printers.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/configuration/epos_printers.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/configuration/epos_printers.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/configuration/epos_printers.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/configuration/epos_printers.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/configuration/epos_printers.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/configuration/epos_printers.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/configuration/epos_printers.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/configuration/epos_printers.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/configuration/epos_printers.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/configuration/epos_printers.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/configuration/epos_printers.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/configuration/epos_printers.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/configuration/epos_printers.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/configuration/epos_printers.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/configuration/epos_printers.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/configuration/epos_printers.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](epos_ssc.html)|
- [previous](pos_lna.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Configuration](../configuration.html)»
- [ePOS printers]()

# ePOS printers[](#epos-printers)

ePOS printers are designed to work seamlessly with Point of Sale systems. Once connected, these devices automatically share information, allowing for direct printing of tickets from the POS system to the ePOS printer.

## Configuration[](#configuration)

To use an ePos printer in Point of Sale:

- 

[Access the POS settings](../use.html#pos-use-settings).

- 

Activate the ePos Printer feature.

- 

Fill in the field with your ePos IP address.

Note

 When the printer connects to a network, it automatically prints a ticket with its IP address.

## Directly supported ePOS printers[](#directly-supported-epos-printers)

The** Epson TM-m30 i/ii/iii (Wi-Fi or Ethernet only) models** are strongly recommended, as they have been fully tested with Odoo Point of Sale.

Other Wi-Fi or Ethernet Epson printer models that support the** ePoS protocol** should also be compatible.

Important

- 

 The ePoS printer must be capable of operating in HTTP mode.

- 

When using[ Local Network Access (LNA)](pos_lna.html), the ePOS printer must have a** static IP address**; otherwise, it may become unreachable. The static IP should be configured through the router.

## ePOS printers with IoT system integration[](#epos-printers-with-iot-system-integration)

The following printers require an[ IoT system](../../../general/iot/devices/printer.html)to be compatible with Odoo:

- 

Epson TM-T20 family (incompatible ePOS software)

- 

Epson TM-T88 family (incompatible ePOS software)

- 

Epson TM-U220 family (incompatible ePOS software)

Important

- 

 Epson printers using Wi-Fi/Ethernet connections and following the[ EPOS SDK Javascript protocol](https://download4.epson.biz/sec_pubs/pos/reference_en/technology/epson_epos_sdk.html)are compatible with Odoo** without** needing an[ IoT system](../../../general/iot/devices/printer.html).

- 

Thermal printers using ESC/POS are compatible** with** an[ IoT system](../../../general/iot/devices/printer.html).

- 

Epson printers using only USB connections are compatible** with** an[ IoT system](../../../general/iot/devices/printer.html).

- 

Epson printers that connect via Bluetooth are** not compatible**.

See also

- 

[ Local Network Access](pos_lna.html)

- 

[Self-signed certificate for ePOS printers](epos_ssc.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/configuration/epos_printers.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](epos_ssc.html)|
- [previous](pos_lna.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Configuration](../configuration.html)»
- [ePOS printers]()