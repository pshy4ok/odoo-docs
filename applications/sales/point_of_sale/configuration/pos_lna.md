> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/configuration/pos_lna.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/configuration/pos_lna.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/configuration/pos_lna.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/configuration/pos_lna.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/configuration/pos_lna.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/configuration/pos_lna.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/configuration/pos_lna.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/configuration/pos_lna.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/configuration/pos_lna.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/configuration/pos_lna.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/configuration/pos_lna.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/configuration/pos_lna.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/configuration/pos_lna.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/configuration/pos_lna.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/configuration/pos_lna.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/configuration/pos_lna.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/configuration/pos_lna.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/configuration/pos_lna.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/configuration/pos_lna.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/configuration/pos_lna.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/configuration/pos_lna.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](epos_printers.html)|
- [previous](../configuration.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Configuration](../configuration.html)»
- [Local Network Access]()

# Local Network Access[](#local-network-access)

[Local Network Access](https://developer.chrome.com/release-notes/142#local_network_access_restrictions)is a security feature that limits a website’s ability to send requests to servers on a local network. Access requires explicit user permission, which makes it possible to grant network access to a specific web page. Using LNA, Odoo Point of Sale can communicate with devices with local access, such as[ supported ePOS printers](epos_printers.html#pos-epos-printers-supported-printers), directly from the browser and without requiring an[ SSL certificate](epos_ssc.html).

Note

 Local Network Access is available in most browsers based on[ Chromium version 142](https://developer.chrome.com/release-notes/142)or higher, including Google Chrome, Brave, Microsoft Edge, Vivaldi, and Opera.

Important

 The ePOS printer must have a** static IP address**; otherwise, it may become unreachable. The static IP should be configured through the router.

## Activation[](#activation)

To activate LNA and ensure POS uses it over a secure connection, create a new system parameter as follows:

- 

[Enable the developer mode](../../../general/developer_mode.html#developer-mode).

- 

Go to Settings ‣ Technical ‣ System Parameters.

- 

Click New and fill in the fields:

  - 

Key:`point_of_sale.use_lna`

  - 

 Value:`True`

- 

 Click Save.

## Browser permission[](#browser-permission)

Once LNA is activated in Odoo and a device with local access, such as an[ ePOS printer](epos_printers.html#pos-epos-printers-supported-printers), is configured, the browser displays a popup requesting permission to communicate with the devices on the local network.

Note

- 

 If the popup does not appear, permission can be granted manually through the browser’s site settings.

- 

Some browsers may require enabling a flag to activate the feature:

  - 

Brave:`brave://flags/#local-network-access-check`

  - 

 Google Chrome:`chrome://flags/#local-network-access-check`

##  Point of sale LNA status[](#point-of-sale-lna-status)

To view the point of sale’s LNA status,[open](../use.html#pos-use-open-register)or access the register, click the**(hamburger menu) icon in the top-right corner, then click the Local Network Access button at the bottom of the menu. The current LNA status details are then displayed in the LNA Permission status popup.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/configuration/pos_lna.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](epos_printers.html)|
- [previous](../configuration.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [Point of Sale](../../point_of_sale.html)»
- [Configuration](../configuration.html)»
- [Local Network Access]()