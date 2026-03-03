> Source: https://www.odoo.com/documentation/19.0/applications/general/iot/devices/scale.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot/devices/scale.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot/devices/scale.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot/devices/scale.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot/devices/scale.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot/devices/scale.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot/devices/scale.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot/devices/scale.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot/devices/scale.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot/devices/scale.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot/devices/scale.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot/devices/scale.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot/devices/scale.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot/devices/scale.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot/devices/scale.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot/devices/scale.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot/devices/scale.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot/devices/scale.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot/devices/scale.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot/devices/scale.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot/devices/scale.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](screen.html)|
- [previous](printer.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Devices](../devices.html)»
- [Connect a scale]()

# Connect a scale[](#connect-a-scale)

Important

 In EU member states,[certification is legally required](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=uriserv%3AOJ.L_.2014.096.01.0107.01.ENG)to use a scale as an integrated device.

To connect a scale to the IoT system, use a USB cable. In some cases, you may need a serial-to-USB adapter to complete the connection. If the scale is[ compatible with an IoT system](https://www.odoo.com/page/iot-hardware), no additional setup is required; the scale is automatically detected as soon as it is connected. If the scale is not detected, reboot the IoT box or[ restart the Windows virtual IoT service](../windows_iot.html#iot-windows-iot-restart)and[ update the scale’s drivers](../iot_advanced/updating_iot.html#iot-updating-iot-handlers).

Note

 If the scale still does not function after updating the drivers, it might not be[ compatible with the Odoo IoT system](https://www.odoo.com/page/iot-hardware). In such cases, a different scale must be used.

Once the scale is connected to the IoT system,[configure it in the POS settings](../../../sales/point_of_sale/pos_hardware.html#pos-hardware-scale).

See also

[ Connect an IoT system to a POS](../../../sales/point_of_sale/configuration/pos_iot.html)

## Ariva S scales[](#ariva-s-scales)

For Ariva S series scales (manufactured by Mettler-Toledo, LLC.) to function with IoT systems, a specific setting must be modified, and a dedicated Mettler USB-to-proprietary RJ45 cable is required.

Important

 The official Mettler USB-to-RJ45 cable (Mettler part number 72256236) must be used. Contact Mettler or a partner to purchase an authentic cable.**No other** cable works for this configuration.

To configure the Ariva S scale for IoT system recognition, refer to page 17 of[ Mettler’s Setup Guide for Ariva S series scales](https://www.mt.com/dam/RET_DOCS/Ariv.pdf)and follow these steps:

- 

Hold the**>T<**button for eight seconds, or until CONF appears.

- 

Press**>T<**until GRP 3 appears, then press**>0<**to confirm.

- 

At step 3.1, make sure the value is set to 1(USB Virtual COM ports) by pressing**>T<**to cycle through the options.

- 

Press**>0<**until 3.6(if available, otherwise skip the next step).

- 

At step 3.6, make sure the value is set to 3(8217 Mettler-Toledo (WO)) by pressing**>T<**to cycle through the options.

- 

Press**>0<**(multiple times if necessary) until GRP 4 appears.

- 

Press**>T<**until EXIT appears.

Important

 Do** not** make any other changes unless otherwise needed.

- 

Press**>0<**.

- 

Press**>0<**again to SAVE; the scale restarts.

- 

Reboot the IoT box or[ restart the Windows virtual IoT service](../windows_iot.html#iot-windows-iot-restart). The scale should then appear as` Toledo 8217`.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot/devices/scale.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](screen.html)|
- [previous](printer.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Devices](../devices.html)»
- [Connect a scale]()