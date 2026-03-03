> Source: https://www.odoo.com/documentation/19.0/applications/general/iot/iot_advanced/updating_iot.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot/iot_advanced/updating_iot.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot/iot_advanced/updating_iot.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot/iot_advanced/updating_iot.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot/iot_advanced/updating_iot.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot/iot_advanced/updating_iot.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot/iot_advanced/updating_iot.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot/iot_advanced/updating_iot.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot/iot_advanced/updating_iot.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot/iot_advanced/updating_iot.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot/iot_advanced/updating_iot.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot/iot_advanced/updating_iot.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot/iot_advanced/updating_iot.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot/iot_advanced/updating_iot.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot/iot_advanced/updating_iot.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot/iot_advanced/updating_iot.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot/iot_advanced/updating_iot.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot/iot_advanced/updating_iot.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot/iot_advanced/updating_iot.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot/iot_advanced/updating_iot.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot/iot_advanced/updating_iot.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](ssh_connect.html)|
- [previous](troubleshooting.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Advanced](../iot_advanced.html)»
- [IoT system updates]()

# IoT system updates[](#iot-system-updates)

Due to the complexity of IoT systems, the term* updating* can refer to several processes, including:

- 

[Updating the IoT system’s image and/or core code](#iot-updating-iot-image-code);

- 

[Updating the handlers](#iot-updating-iot-handlers), which include the interfaces and drivers.

## Image and core code update[](#image-and-core-code-update)

To check if the IoT box is up-to-date (and update it if needed),[access the IoT box’s homepage](../iot_box.html#iot-iot-box-homepage), click the**(cogs) button at the top-right, then Update in the Version section.

Tip

[ Enable the developer mode](../../developer_mode.html#developer-mode)to view the current versions of the IoT box’s image and core code.

**Image update**

 To update the IoT box’s image, flash its SD card. Flashing can be performed using[ balenaEtcher](https://etcher.balena.io), a free and open-source tool for writing disk images to SD cards.

Note

- 

 Updating the IoT system’s image is often required after upgrading the Odoo database to a newer version.

- 

A computer with a micro SD card reader/adapter is required to flash the micro SD card.

- 

An alternative software for flashing the micro SD card is[ Raspberry Pi Imager](https://www.raspberrypi.com/software/).

- 

[Download balenaEtcher.](https://etcher.balena.io/#download-etcher)

- 

Insert the IoT box’s micro SD card into the computer or adapter.

- Open balenaEtcher, click Flash from URL, and enter the following URL:
`http://nightly.odoo.com/master/iotbox/iotbox-latest.zip`.

- 

Click Select target and select the SD card.

- 

Click Flash and wait for the process to finish.

**Core code update**

 To update the IoT box’s core code, click Update under IoT Box Update in the Update popup.

Warning

** Do not turn off or unplug the IoT box** during the update process, as doing so could leave the device in an inconsistent state, requiring the IoT box to be reflashed with a new image.

To update the Windows virtual IoT’s image and code,[uninstall the program](../windows_iot.html#iot-windows-iot-uninstall)and[ reinstall](../windows_iot.html#iot-windows-iot-installation)the latest package.

## Handler (driver) update[](#handler-driver-update)

To update the IoT system’s handlers (i.e., drivers and interfaces) and synchronize them with the configured server handler’s code, for example, to resolve issues where[ devices](../devices.html)are not functioning properly with the IoT system, proceed as follows:

- 

Access the[ IoT box’s](../iot_box.html#iot-iot-box-homepage)or[ Windows virtual IoT’s](../windows_iot.html#iot-windows-iot-homepage)homepage and click the**(cogs) button at the top-right.

- 

Click Update in the Version section.

- 

In the Update popup that opens, click Force Drivers Update.

Important

 If you have an[ on-premise](../../../../administration/on_premise.html)or[ Odoo.sh](../../../../administration/odoo_sh.html)database, the configured server must be up-to-date to ensure the handlers’ code includes the latest fixes and patches.

Note

 A handler update is also performed automatically every time the IoT system is restarted unless the Automatic drivers update option is disabled in the Technical information tab in the[ IoT system’s form](../connect.html#iot-connect-iot-form)in Odoo.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot/iot_advanced/updating_iot.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](ssh_connect.html)|
- [previous](troubleshooting.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Advanced](../iot_advanced.html)»
- [IoT system updates]()