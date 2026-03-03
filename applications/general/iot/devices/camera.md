> Source: https://www.odoo.com/documentation/19.0/applications/general/iot/devices/camera.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot/devices/camera.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot/devices/camera.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot/devices/camera.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot/devices/camera.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot/devices/camera.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot/devices/camera.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot/devices/camera.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot/devices/camera.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot/devices/camera.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot/devices/camera.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot/devices/camera.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot/devices/camera.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot/devices/camera.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot/devices/camera.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot/devices/camera.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot/devices/camera.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot/devices/camera.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot/devices/camera.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot/devices/camera.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot/devices/camera.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](footswitch.html)|
- [previous](measurement_tool.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Devices](../devices.html)»
- [Connect a camera]()

# Connect a camera[](#connect-a-camera)

A camera can be connected to an IoT box with an Odoo database in just a few steps. Once a camera is connected to an IoT box, it can be used in a manufacturing process, or it can be linked to a quality control point/quality check. Doing so allows for the taking of pictures when a chosen quality control point/check has been reached, or when a specific key is pressed during manufacturing.

## Connection[](#connection)

To connect a camera to an IoT box, simply connect the two via cable. This is usually done with a USB cable of some sort.

If the camera is[ supported](https://www.odoo.com/page/iot-hardware), there is no need to set up anything, as it’ll be detected as soon as it’s connected.

## Link camera to quality control point in manufacturing process[](#link-camera-to-quality-control-point-in-manufacturing-process)

In the Quality app, a device can be set up on a Quality Control Point. To do that, navigate to the Quality app ‣ Quality Control ‣ Control Points and open the desired Control Point that’ll be linked to the camera.

On the control point form, edit the control point by selecting the Type field, and clicking on Take a Picture from the drop-down menu. Doing so reveals a field called Device, wherein the attached* device* can be selected.Save the changes, if required.

The camera is now useable with the selected quality control point. When the quality control point is reached during the manufacturing process, the database prompts the operator to take a picture.

Note

 Quality control points can also be accessed by navigating to IoT App ‣ Devices. From here, select the device. There is a Quality Control Points tab, where they can be added with the device.

Tip

 On a quality check form, the Type of check can also be specified to Take a Picture. Navigate to Quality app ‣ Quality Control ‣ Quality Checks ‣ New to create a new quality check from the Quality Checks page.

See also

- 

[ Quality control points](../../../inventory_and_mrp/quality/quality_management/quality_control_points.html)

- 

[Quality alerts](../../../inventory_and_mrp/quality/quality_management/quality_alerts.html)

## Link camera to a work center in the Manufacturing app[](#link-camera-to-a-work-center-in-the-manufacturing-app)

To link a camera to an action, it first needs to be configured on a work center. Navigate to Manufacturing app ‣ Configuration ‣ Work Centers. Next, go to the desired Work Center in which a camera will be used to reveal that specific work center’s detail form. From here, add the device in the IoT Triggers tab, in the Device column, by clicking Add a Line.

Now, the camera device can be linked to the Action column drop-down option labeled Take a Picture. A key can also be added to trigger the action.

Important

 The first trigger listed is chosen first. The order of triggers matters, and they can be dragged into any desired order.

Note

 On the Work Order screen, a status graphic indicates whether the database is correctly connected to the camera.

See also

[ Integrate IoT devices](../../../inventory_and_mrp/manufacturing/advanced_configuration/using_work_centers.html#workcenter-iot)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot/devices/camera.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](footswitch.html)|
- [previous](measurement_tool.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Devices](../devices.html)»
- [Connect a camera]()