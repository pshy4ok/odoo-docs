> Source: https://www.odoo.com/documentation/19.0/applications/general/iot/iot_box.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot/iot_box.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot/iot_box.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot/iot_box.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot/iot_box.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot/iot_box.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot/iot_box.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot/iot_box.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot/iot_box.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot/iot_box.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot/iot_box.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot/iot_box.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot/iot_box.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot/iot_box.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot/iot_box.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot/iot_box.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot/iot_box.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot/iot_box.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot/iot_box.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot/iot_box.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot/iot_box.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](windows_iot.html)|
- [previous](../iot.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Internet of Things (IoT)](../iot.html)»
- [IoT box]()

# IoT box[](#iot-box)

To start using an IoT box:

- 

Connect your[ devices](devices.html)to the IoT box.

- 

[Connect the IoT box to the network](#iot-iot-box-network).

- 

[Connect the IoT box to your Odoo database](connect.html).

See also

- 

[ Video: How to Set Up and Use the Odoo IoT Box: A Beginner’s Guide](https://www.youtube.com/watch?v=w2_Dcm3r_7o&ab_channel=Odoo)

- 

[Troubleshooting](iot_advanced/troubleshooting.html)

## Network connection[](#network-connection)

The IoT box can be connected to the network via[ Ethernet](#iot-iot-box-network-ethernet)or[ Wi-Fi](#iot-iot-box-network-wifi).

Note

 It is recommended to connect the IoT box to the same network as the[ devices](devices.html)connecting to it.

Important

 Never make the IoT box accessible from the public Internet. IoT systems are designed to provide your database with access to devices on your local network. Exposing them to the public Internet would create a** security risk**.

### Ethernet[](#ethernet)

Plug the Ethernet cable into the IoT box’s Ethernet port and an available port on your router, then connect the IoT box to a power source.

### Wi-Fi[](#wi-fi)

Make sure no Ethernet cable is connected to the IoT box and follow these steps:

- 

Connect the IoT box to a power source and wait a few minutes for it to power on.

- 

Access your computer’s Wi-Fi settings and select the IoT box’s network. The network name is in the format` IoTBox-xxxxxxxxxxxx`(where` xxxxxxxxxxxx` is a unique identifier).

- 

Connect to the IoT box’s Wi-Fi network and sign into it; your browser should automatically open and redirect to the[ IoT box’s homepage](#iot-iot-box-homepage).

Note

 Depending on your operating system, the browser might not open and redirect to the IoT box’s homepage. In this case, open your browser manually and navigate to` http://10.11.12.1` or any URL starting with** http**(e.g.,`http://odoo.com`).

- 

On the IoT box’s homepage, click Configure next to the Internet Status section.

- 

Wait a few minutes for the available networks to be scanned, select the network, enter the Wi-Fi’s password, and click Connect.

Note

 Once connected to the Wi-Fi network, the IoT box stops emitting its Wi-Fi signal, and the computer should automatically reconnect to its original network. If it does not, reconnect to it manually.

Tip

 If the IoT box is connected to an[ external monitor](devices/screen.html), you can also scan the first QR code displayed on the screen to connect to the network, then scan the second QR code to access the IoT box’s[ homepage](#iot-iot-box-homepage). On the homepage, click Configure in the Internet Status section, select the relevant Wi-Fi network, enter the password, and click Connect.

## LED status[](#led-status)

The IoT box features two LEDs, located to the right of the SD card slot, which show its status and help with troubleshooting when no display is connected. The LEDs can be interpreted as follows:

- 

**Red LED lit**: The IoT box has no Internet connection. Ensure the Ethernet cable is properly connected or[ connect the IoT box via Wi-Fi](#iot-iot-box-network-wifi).

- 

**Green LED flashing**: The IoT box is awaiting[ connection to a database](connect.html).

- 

**Green LED constantly lit**: The IoT box is connected to a database; no further action is required.

## IoT box homepage[](#iot-box-homepage)

To access the IoT box’s homepage, open a web browser** on the same network as the IoT box** and navigate to the IoT box’s IP address.

The IoT box’s IP address can be retrieved by:

- 

connecting the IoT box to an[ external monitor](devices/screen.html): the IP address is displayed on the screen.

- 

connecting the IoT box to a[ supported receipt or label printer](https://www.odoo.com/app/iot-hardware)with a USB cable: the IP address is automatically printed.

- 

accessing the administrator interface of the router to which the IoT box is connected or using third-party software to scan the network.

Tip

 If the IoT box is connected to an[ external monitor](devices/screen.html)or a[ printer](devices/printer.html), its homepage can also be accessed by scanning the displayed or printed QR code with a device connected to the same network as the IoT box.

Once the IoT box is[ connected to the Odoo database](connect.html), its homepage can be accessed from the IoT app: click the relevant IoT box’s card, then click Homepage.

## IoT box restart[](#iot-box-restart)

To manually restart the IoT box, access its[ homepage](#iot-iot-box-homepage), then click the**(power off)button in the top-right corner.

Tip

 You can also fully reboot the IoT box by unplugging and plugging it back in.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot/iot_box.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](windows_iot.html)|
- [previous](../iot.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Internet of Things (IoT)](../iot.html)»
- [IoT box]()