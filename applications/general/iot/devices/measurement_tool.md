> Source: https://www.odoo.com/documentation/19.0/applications/general/iot/devices/measurement_tool.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot/devices/measurement_tool.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot/devices/measurement_tool.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot/devices/measurement_tool.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot/devices/measurement_tool.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot/devices/measurement_tool.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot/devices/measurement_tool.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot/devices/measurement_tool.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot/devices/measurement_tool.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot/devices/measurement_tool.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot/devices/measurement_tool.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot/devices/measurement_tool.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot/devices/measurement_tool.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot/devices/measurement_tool.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot/devices/measurement_tool.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot/devices/measurement_tool.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot/devices/measurement_tool.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot/devices/measurement_tool.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot/devices/measurement_tool.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot/devices/measurement_tool.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot/devices/measurement_tool.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](camera.html)|
- [previous](screen.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Devices](../devices.html)»
- [Connect a measurement tool]()

# Connect a measurement tool[](#connect-a-measurement-tool)

With Odoo’s IoT box, it is possible to connect measurement tools to the Odoo database for use in the* Quality app* on a quality control point/quality check, or for use in a work center during the manufacturing process.

Find the list of supported devices here:[Supported devices](https://www.odoo.com/page/iot-hardware).

## Connect with universal serial bus (USB)[](#connect-with-universal-serial-bus-usb)

To add a device connected by USB, plug the USB cable into the IoT box, and the device appears in the Odoo database.

## Connect with bluetooth[](#connect-with-bluetooth)

Activate the Bluetooth functionality on the device (see the device manual for further explanation), and the IoT box automatically connects to the device.

## Link a measurement tool to a quality control point in the manufacturing process[](#link-a-measurement-tool-to-a-quality-control-point-in-the-manufacturing-process)

In the* Quality app*, a device can be set up on a quality control point. To do that, navigate to Quality app ‣ Quality Control ‣ Control Points, and open the desired control point to which the measurement tool should be linked.

From here, edit the control point, by selecting the Type field, and clicking Measure from the drop-down menu. Doing so reveals a field called Device, where the attached device can be selected.

Additionally,Norm and Tolerance can be configured.Save the changes, if required.

At this point, the measurement tool is linked to the chosen quality control point. The value, which usually needs to be changed manually, is automatically updated while the tool is being used.

Tip

 Quality control points can also be accessed by navigating to IoT App ‣ Devices, then select the device. There is a Quality Control Points tab, where they can be added with the device.

Note

 On a quality check detail form, the Type of check can also be specified to Measure. Access a new quality check detail page, by navigating to Quality app ‣ Quality Control ‣ Quality Checks ‣ New.

See also

- 

[ Quality control points](../../../inventory_and_mrp/quality/quality_management/quality_control_points.html)

- 

[Quality alerts](../../../inventory_and_mrp/quality/quality_management/quality_alerts.html)

## Link a measurement tool to a work center in the Manufacturing app[](#link-a-measurement-tool-to-a-work-center-in-the-manufacturing-app)

To link a measurement tool to an action, it first needs to be configured on a work center. To do that, navigate to Manufacturing app ‣ Configuration ‣ Work Centers. Then, select the desired work center in which the measurement tool will be used.

On the work center page, add the device in the IoT Triggers tab, under the Device column, by selecting Add a Line. Then, the measurement tool can be linked to the Action drop-down menu option labeled Take Measure. A key can be added to trigger the action.

Important

 It should be noted that the first listed trigger is chosen first. The order matters, and these triggers can be dragged into any order.

Note

 On the Work Order screen, a status graphic indicates whether the database is correctly connected to the measurement tool.

See also

[ Integrate IoT devices](../../../inventory_and_mrp/manufacturing/advanced_configuration/using_work_centers.html#workcenter-iot)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot/devices/measurement_tool.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](camera.html)|
- [previous](screen.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Devices](../devices.html)»
- [Connect a measurement tool]()