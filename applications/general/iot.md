> Source: https://www.odoo.com/documentation/19.0/applications/general/iot.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](iot/iot_box.html)|
- [previous](companies/email_template.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Internet of Things (IoT)]()

# Internet of Things (IoT)[](#internet-of-things-iot)

Odoo Internet of Things (IoT) allows to connect physical devices such as barcode scanners, receipt printers, payment terminals, measurement tools, etc. to an Odoo database using an IoT system.

The following IoT systems are supported:

- 

[IoT box](iot/iot_box.html): micro-computer, plug-and-play device (i.e., the Odoo IoT program is pre-installed);

- 

[Windows virtual IoT](iot/windows_iot.html): Odoo IoT program for Windows that can be installed on a Windows computer.

Note

- 

 MRP devices, including cameras and measurement tools, are not compatible with the Windows virtual IoT.

- 

Multiple IoT systems can be used at the same time.

- 

It is also possible to create a Windows Virtual Machine on a MacOS/Linux computer. However, this option is not supported by Odoo, and no troubleshooting assistance will be provided.

## IoT box subscription[](#iot-box-subscription)

An IoT box subscription is required for production use of IoT systems and generating the[ HTTPS certificate](iot/connect.html#iot-connect-https-certificate). It is created automatically when an IoT system is[ connected to the database](iot/connect.html). If you have issues related to your subscription, contact the database’s account manager or Odoo partner for assistance.

See also

- 

[ Odoo’s compatible IoT devices](https://www.odoo.com/app/iot-hardware)

- 

[Odoo Tutorials: Internet of Things (IoT) Tutorials](https://www.odoo.com/slides/internet-of-things-iot-175)

- 

[IoT system FAQ](https://www.odoo.com/app/iot-faq)

- 

[Magic Sheet - Odoo Internet of Things [PDF]](https://drive.google.com/file/d/18D0VqlGvW6kUg-xKmyELrQqJ6J3bHKGy/view)
[

#### IoT box

 Set up an IoT box.
](iot/iot_box.html)[

#### Windows virtual IoT

 Set up a Windows virtual IoT.
](iot/windows_iot.html)[

#### IoT system connection to Odoo

 Connect the IoT system to your Odoo database and troubleshoot potential connection issues.
](iot/connect.html)[

#### Devices

 Connect devices such as printers, screens, measurement tools, etc., to the IoT system.
](iot/devices.html)[

#### Troubleshooting

 Diagnose and resolve common IoT system connection and configuration issues.
](iot/iot_advanced/troubleshooting.html)[

#### IoT system updates

 Update your IoT system’s image, core code, and handlers to benefit from the latest IoT fixes and features or reset the IoT system if needed.
](iot/iot_advanced/updating_iot.html)

- [IoT box](iot/iot_box.html)
- [Windows virtual IoT](iot/windows_iot.html)
- [IoT system connection to Odoo](iot/connect.html)
- [Advanced](#)
  - [Troubleshooting](iot/iot_advanced/troubleshooting.html)
  - [IoT system updates](iot/iot_advanced/updating_iot.html)
  - [IoT box SSH connection](iot/iot_advanced/ssh_connect.html)
- [Devices](iot/devices.html)
  - [Connect a printer](iot/devices/printer.html)
  - [Connect a scale](iot/devices/scale.html)
  - [Connect a screen](iot/devices/screen.html)
  - [Connect a measurement tool](iot/devices/measurement_tool.html)
  - [Connect a camera](iot/devices/camera.html)
  - [Connect a footswitch](iot/devices/footswitch.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](iot/iot_box.html)|
- [previous](companies/email_template.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Internet of Things (IoT)]()