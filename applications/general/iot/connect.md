> Source: https://www.odoo.com/documentation/19.0/applications/general/iot/connect.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot/connect.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot/connect.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot/connect.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot/connect.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot/connect.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot/connect.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot/connect.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot/connect.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot/connect.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot/connect.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot/connect.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot/connect.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot/connect.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot/connect.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot/connect.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot/connect.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot/connect.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot/connect.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot/connect.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot/connect.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](iot_advanced.html)|
- [previous](windows_iot.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Internet of Things (IoT)](../iot.html)»
- [IoT system connection to Odoo]()

# IoT system connection to Odoo[](#iot-system-connection-to-odoo)

## Prerequisites[](#prerequisites)

To connect the IoT system to an Odoo database, the following prerequisites must be met:

- 

The Internet of Things (IoT) app must be[ installed](../apps_modules.html#general-install).

- 

The IoT system must be connected to the network.

- 

The device connecting to Odoo must be on the same network as the IoT system.

Note

 It is recommended to connect the IoT system to a** production** instance, as other types of environments may cause issues (e.g., with[ HTTPS certificate generation](#iot-https-certificate-iot-iot-eligibility)).

See also

- 

[ IoT box](iot_box.html)

- 

[Windows virtual IoT](windows_iot.html)

## Connection[](#connection)

To connect the IoT system to an Odoo database, open the IoT app and click Connect.

The browser then scans the network to which the computer is connected for available IoT systems. If an IoT system is detected, it is connected automatically. If multiple IoT systems are found, select the appropriate one in the popup that opens, then click Connect. If no IoT system is detected automatically, try connecting it to the database using a[ pairing code](#iot-connect-pairing-code)or a[ connection token](#iot-connect-token).

Tip

 The IoT system’s name is composed of either the[ IoT box](iot_box.html)or the[ Windows computer](windows_iot.html)’s motherboard serial number, followed by its[ pairing code](#iot-connect-pairing-code).

### Connection using a pairing code[](#connection-using-a-pairing-code)

Note

- 

 The pairing code is valid for up to 2 hours after the IoT system powers on. If the code is no longer valid, restart the IoT box or[ restart the Windows virtual IoT service](windows_iot.html#iot-windows-iot-restart)to display another pairing code. Alternatively, connect the IoT system to the database using a[ connection token](#iot-connect-token).

- 

The pairing code is not displayed if the IoT system is already connected to a database (e.g., a test database). If necessary,[disconnect the IoT system from the database](#iot-connect-disconnect).

- 

Retrieve the IoT system’s pairing code:

Connect the IoT box to an external monitor or a USB printer. If the IoT box was already plugged prior to this,[restart](iot_box.html#iot-iot-box-restart)it.

  - 

External monitor: The pairing code will be displayed on the screen after (re)starting the IoT box.

  - 

USB-connected printer: The pairing code should be printed automatically.

Tip

 If no external monitor or printer is connected to the IoT box, access the[ IoT box’s homepage](iot_box.html#iot-iot-box-homepage); the code is displayed in the Pairing Code section.

On the computer with the Windows virtual IoT installed, open the IoT system’s homepage in a web browser by navigating to the URL` http://localhost:8069`. Then, scroll to the Pairing Code section.

- 

In Odoo, open the IoT app and click Connect.

- 

In the Searching for an IoT Box popup that opens, click Use Pairing Code.

- 

Enter the Pairing code and click Connect.

### Connection using a connection token[](#connection-using-a-connection-token)

- 

[Enable the developer mode](../developer_mode.html#developer-mode).

- 

In Odoo, open the IoT app and click Connect.

- 

In the Searching for an IoT Box popup that opens, click Offline pairing.

- 

In the Pair an IoT Box offline popup that opens, copy the Token.

- 

Access the[ IoT box’s](iot_box.html#iot-iot-box-homepage)or[ Windows virtual IoT’s](windows_iot.html#iot-windows-iot-homepage)homepage.

- 

In the** Odoo database connected section, click Configure.

- 

Paste the token into the Server Token field and click Connect.

Note

 Once the IoT system is connected to a database:

- 

If the[ Point of Sale app](../../sales/point_of_sale.html)is installed, a popup appears to select the[ POS the IoT system should be associated with](../../sales/point_of_sale/configuration/pos_iot.html).

- 

If using an[ IoT box](iot_box.html), wait a few minutes for it to update before using the connected[ devices](devices.html).

- 

The IoT system automatically requests an[ HTTPS certificate](#iot-connect-https-certificate)and its homepage is updated to a new HTTPS URL ending with`.odoo-iot.com` when it becomes available.

See also

[ Troubleshooting](iot_advanced/troubleshooting.html)

## IoT system form[](#iot-system-form)

Once the IoT system is connected to the Odoo database, it is displayed as a card in the IoT app. Click the card to access the IoT system’s form, which allows to access the[ IoT box’s](iot_box.html#iot-iot-box-homepage)or[ Windows virtual IoT’s](windows_iot.html#iot-windows-iot-homepage)homepage and view the list of[ devices](devices.html)connected to the IoT system.

Tip

 Enable the[ developer mode](../developer_mode.html#developer-mode)to access the IoT system’s Technical Information, such as its Domain Address,Image Version, and[ SSL Certificate](#iot-connect-https-certificate)End Date. By default, drivers are automatically[ updated](iot_advanced/updating_iot.html#iot-updating-iot-handlers)every time the IoT system is restarted. To disable automatic updates, uncheck the Automatic drivers update option.

## Disconnecting an IoT system from a database[](#disconnecting-an-iot-system-from-a-database)

To disconnect the IoT system from a database, follow these steps:

- 

Open the IoT app and click the relevant IoT system’s card.

- 

Click the**(Actions)icon, and select Delete.

Tip

 Alternatively:

- 

Access the[ IoT box’s](iot_box.html#iot-iot-box-homepage)or[ Windows virtual IoT’s](windows_iot.html#iot-windows-iot-homepage)homepage.

- 

Click Configure in the** Odoo database connected section.

- 

Click Disconnect in the popup that opens.

## HTTPS certificate[](#https-certificate)

HTTPS is the secure, encrypted version of HTTP. It uses TLS(previously SSL) certificates to authenticate the server and protect the data exchanged between a browser and a website. Some network devices, such as payment terminals, require a valid HTTPS certificate to communicate with the IoT system; without it, they cannot interact properly.

Note

 In this documentation and throughout Odoo, the term* HTTPS certificate* refers to a valid SSL certificate that allows an HTTPS connection.

When the IoT system is (re-)started and connected to a database, it automatically downloads the HTTPS certificate if the database meets the following eligibility criteria:

- 

The database must be a** production** instance. The database instance should not be a copy, a duplicate, a staging, or a development environment.

- 

The Odoo subscription must be ongoing (In Progress status).

When the certificate has been received:

- 

The IoT system’s homepage address is updated to a new HTTPS URL ending with`.odoo-iot.com`.

- 

The HTTPS certificate banner displays the certificate’s validity period. To view this information, click the**(cogs) button at the top-right of the IoT system’s homepage.

See also

[ HTTPS certificate generation issues and errors](iot_advanced/troubleshooting.html#iot-troubleshooting-https-certificate)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot/connect.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](iot_advanced.html)|
- [previous](windows_iot.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Internet of Things (IoT)](../iot.html)»
- [IoT system connection to Odoo]()