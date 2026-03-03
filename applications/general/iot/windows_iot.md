> Source: https://www.odoo.com/documentation/19.0/applications/general/iot/windows_iot.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot/windows_iot.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot/windows_iot.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot/windows_iot.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot/windows_iot.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot/windows_iot.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot/windows_iot.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot/windows_iot.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot/windows_iot.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot/windows_iot.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot/windows_iot.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot/windows_iot.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot/windows_iot.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot/windows_iot.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot/windows_iot.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot/windows_iot.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot/windows_iot.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot/windows_iot.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot/windows_iot.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot/windows_iot.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot/windows_iot.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](connect.html)|
- [previous](iot_box.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Internet of Things (IoT)](../iot.html)»
- [Windows virtual IoT]()

# Windows virtual IoT[](#windows-virtual-iot)

To start using the Windows virtual IoT:

- 

Make sure the computer runs an updated version of Windows (Windows 10 or Windows 11), whether it’s a laptop, desktop, or server.

- 

[Install the Windows virtual IoT](#iot-windows-iot-installation)on the Windows computer.

- 

Connect your[ devices](devices.html)to the Windows virtual IoT.

- 

[Configure the Windows Firewall](#iot-windows-iot-firewall).

- 

[Connect the Windows virtual IoT to your Odoo database](connect.html).

Note

- 

 MRP devices, including cameras and measurement tools, are not compatible with Windows virtual IoT.

- 

It is also possible to create a Windows Virtual Machine on a macOS/Linux computer. However, this option is not supported by Odoo, and no troubleshooting assistance will be provided.

See also

[ Troubleshooting](iot_advanced/troubleshooting.html)

Important

 Never make the Windows virtual IoT accessible from the public Internet. IoT systems are designed to provide your database with access to devices on your local network. Exposing them to the public Internet would create a** security risk**.

## Installation[](#installation)

To install the Windows virtual IoT on a Windows computer:

- 

Access[ Odoo’s download page](https://odoo.com/download), scroll down to the Virtual IOT section, and click Download.

- 

Open the downloaded`.exe` file, allow the app to make changes to your device, select a language, and click OK.

- 

Click Next, then I Agree to accept the terms and conditions and continue.

- 

Verify you have the required space on your computer and click Next.

- 

In the Destination folder, enter C:\odoo and click Install.

Warning

 Do not install Odoo’s Windows virtual IoT in any Windows user directory, as this can cause issues with[ HTTPS certificate generation](connect.html#iot-connect-https-certificate).

- 

Set up GPL Ghostscript: Click Next, agree to the terms and conditions, click Install, then Finish.

- 

Click Next and Finish to complete the setup. The[ IoT system’s homepage](#iot-windows-iot-homepage)automatically opens in a web browser with the URL` http://localhost:8069`.

- 

[Restart](#iot-windows-iot-restart)the Windows virtual IoT service.

- 

Check that you can access the[ IoT system’s homepage](#iot-windows-iot-homepage)in a web browser:

  - 

on the Windows virtual IoT computer, and

  - 

 on another device** on the same network as the IoT system** by navigating to the URL` http://xxx:8069`(where` xxx` is the IoT system’s IP address).

  - 

on another device** on the same network as the IoT system** by navigating to the URL` https://xxx`(where` xxx` is the IoT system’s IP address) to test for[ HTTPS](connect.html#iot-connect-https-certificate)connection.

Tip

 If you cannot access the[ IoT system’s homepage](#iot-windows-iot-homepage)from another device, create a[ Windows Firewall](#iot-windows-iot-firewall)rule to allow communication through port` 8069`.

## Device connection[](#device-connection)

Most[ devices](devices.html)automatically connect to the Windows computer used for the Windows Virtual IoT through[ Windows Plug and Play (PnP)](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/introduction-to-plug-and-play). However, if Windows does not recognize the device automatically upon connection, the administrator may need to manually install the appropriate drivers.

Tip

 After connecting the devices to the computer, refresh the[ IoT system’s homepage](#iot-windows-iot-homepage)to verify that the device is listed. If the device does not appear,[reload the handlers](iot_advanced/updating_iot.html#iot-updating-iot-handlers)from the[ IoT system’s homepage](#iot-windows-iot-homepage).

## Windows Firewall configuration[](#windows-firewall-configuration)

Firewalls help keep devices secure but can sometimes block legitimate connections. If the Windows virtual IoT isn’t accessible on the LAN, for example, from another device, it could be due to a firewall blocking the connection. To prevent this issue, configure exceptions for network discovery in the OS or firewall settings.

Note

 If third-party firewall software is installed on the Windows computer, refer to the software’s documentation to configure firewall exceptions.

To create a rule on Windows Defender and allow communication through the required ports, follow these steps:

- 

Search the Windows start menu for` firewall` and select the Windows Defender Firewall with Advanced Security app.

- 

In the left part of the window, select Inbound Rules.

- 

In the right part of the window, under Actions, click New Rule.

- 

In the New Inbound Rule Wizard that opens, select the Port type of rule and click Next.

- 

On the Protocols and Ports page, make sure TCP and Specified local ports are selected, enter the following in the field:`8069,80,443`, and click Next.

Note

 Other ports may be required depending on your IoT devices. For example, add port` 9050` for the[ Worldline](../../sales/point_of_sale/payment_methods/terminals/worldline.html)payment terminal and port` 9000` for the[ Ingenico](../../sales/point_of_sale/payment_methods/terminals/ingenico.html)payment terminal.

- 

On the Action page, select Allow the connection and click Next.

- 

On the Profile page, disable any connection type(s) that don’t apply to your Windows computer and click Next.

- 

On the Name page, provide a Name(e.g.,`Odoo`) and, optionally, a brief Description, then click Finish.

See also

[ Windows Firewall rules documentation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules)

## Windows virtual IoT homepage[](#windows-virtual-iot-homepage)

To access the Windows virtual IoT’s homepage, navigate to the URL` http://localhost:8069` on the Windows virtual IoT computer or open a web browser from another computer** on the same network as the IoT system** and navigate to the URL` http://xxx:8069`(where` xxx` is the IoT system’s IP address).

Once the Windows virtual IoT is[ connected to the Odoo database](connect.html), its homepage can be accessed from Odoo by opening the IoT app, clicking the relevant IoT box’s card, and clicking Homepage.

Note

 Make sure the[ Windows Firewall is configured](#iot-windows-iot-firewall)to allow access.

## Windows virtual IoT restart[](#windows-virtual-iot-restart)

To manually restart the Windows IoT server, search the Windows start menu for` services` and select the Services app. Scroll down to the odoo-server-xxx service, right-click it, and select Start or Restart.

## Windows virtual IoT uninstall[](#windows-virtual-iot-uninstall)

To uninstall the Windows virtual IoT,[uninstall](https://support.microsoft.com/en-us/windows/uninstall-or-remove-apps-and-programs-in-windows-4b55f974-2cc6-2d2b-d092-5905080eaf98#ID0EBD=Windows_11)the Odoo program on your Windows computer. Confirm the uninstallation and complete the steps in the Odoo Uninstall dialog.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot/windows_iot.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](connect.html)|
- [previous](iot_box.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Internet of Things (IoT)](../iot.html)»
- [Windows virtual IoT]()