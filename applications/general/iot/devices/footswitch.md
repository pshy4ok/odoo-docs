> Source: https://www.odoo.com/documentation/19.0/applications/general/iot/devices/footswitch.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/iot/devices/footswitch.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/iot/devices/footswitch.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/iot/devices/footswitch.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/iot/devices/footswitch.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/iot/devices/footswitch.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/iot/devices/footswitch.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/iot/devices/footswitch.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/iot/devices/footswitch.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/iot/devices/footswitch.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/iot/devices/footswitch.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/iot/devices/footswitch.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/iot/devices/footswitch.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/iot/devices/footswitch.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/iot/devices/footswitch.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/iot/devices/footswitch.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/iot/devices/footswitch.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/iot/devices/footswitch.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/iot/devices/footswitch.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/iot/devices/footswitch.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/iot/devices/footswitch.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../email_communication.html)|
- [previous](camera.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Devices](../devices.html)»
- [Connect a footswitch]()

# Connect a footswitch[](#connect-a-footswitch)

When working in a manufacturing environment, it’s always better for an operator to have both hands available at all times. Odoo’s IoT box makes this possible when using a footswitch.

In fact, with a footswitch, the operator is able to go from one screen to another, and perform actions using their foot. This can be configured in just a few steps on the work center in the* Manufacturing* app.

## Connection[](#connection)

To connect a footswitch to the IoT box, connect the two devices via cable. More often than not, this is done with a USB cable.

If the footswitch is a[ supported device](https://www.odoo.com/page/iot-hardware), there is no need to take further action, since it’ll be automatically detected when connected.

## Link a footswitch to a work center in the Odoo Manufacturing app[](#link-a-footswitch-to-a-work-center-in-the-odoo-manufacturing-app)

To link a footswitch to an action, it first needs to be configured on a work center. Navigate to Manufacturing ‣ Configuration ‣ Work Centers. From here, go to the desired Work Center in which the footswitch will be used, and add the device in the IoT Triggers tab, under the Device column, by selecting Add a Line. Doing so means the footswitch can be linked to an option in the Action column drop-down, and optionally, a key can be added to trigger it. An example of an Action in the* Manufacturing app* could be the Validate or Mark as Done buttons on a manufacturing work order.

Important

 Triggers are executed in the order they appear, with the first one taking priority. To reorder the triggers, click the**(draggable)icon to the left of each trigger, and drag it to the desired position.

Tip

- 

 To identify the key assigned to each pedal, connect the footswitch to any computer and press the pedals as if typing. Usually, the pedals are mapped by default to the keyboard keys` a`,`b`, and` c`.

- 

The Work Order list includes a status indicator that shows whether the database is successfully connected to the footswitch.

See also

[ Integrate IoT devices](../../../inventory_and_mrp/manufacturing/advanced_configuration/using_work_centers.html#workcenter-iot)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/iot/devices/footswitch.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../email_communication.html)|
- [previous](camera.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Internet of Things (IoT)](../../iot.html)»
- [Devices](../devices.html)»
- [Connect a footswitch]()