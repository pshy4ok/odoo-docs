> Source: https://www.odoo.com/documentation/19.0/applications/hr/attendances/hardware.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/attendances/hardware.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/attendances/hardware.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/attendances/hardware.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/attendances/hardware.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/attendances/hardware.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/attendances/hardware.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/attendances/hardware.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/attendances/hardware.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/attendances/hardware.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/attendances/hardware.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/attendances/hardware.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/attendances/hardware.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/attendances/hardware.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/attendances/hardware.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/attendances/hardware.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/attendances/hardware.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/attendances/hardware.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/attendances/hardware.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/attendances/hardware.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/attendances/hardware.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](attendance_reporting.html)|
- [previous](overtime.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Attendances](../attendances.html)»
- [Hardware]()

# Hardware[](#hardware)

Employees who are** not** database users, and therefore, do** not** have access to the** Attendances** app, must sign in and out of work using a kiosk. The following are the physical requirements for setting up a kiosk.

## Kiosk devices[](#kiosk-devices)

A kiosk is a self-service station, where employees can[ check in and out of work](kiosks.html#attendances-kiosk-mode-entry)with either a[ badge](#attendances-hardware-badges)or an[ RFID key fob](#attendances-hardware-rfid). Typically, these devices are dedicated as kiosks only, but any device with an internet browser is able to be set up as a kiosk.

A kiosk is used by navigating to the webpage specified in the[ configuration](kiosks.html#attendances-kiosk-settings)section of the** Attendances** app.

Kiosks are set up using one of the following types of devices:

- 

Laptop or Desktop computer

- 

 Tablet

- 

 Mobile phone (Android or iOS)

Tip

 Touchscreens are easy to use, and tablets and mobile phones take up less space. That is why most consider using a smaller device with a touchscreen as a kiosk.

It is recommended to place kiosks on a secure stand, or mount them securely on a wall.

## Badges[](#badges)

Badges are a way for employees to quickly sign in and out from a kiosk, as badges are scanned by the kiosk’s camera to identify the employee.

To generate a badge, first navigate to the Employees app. Next, click on the desired employee card to open the employee’s form, then click the Settings tab.

Under the ATTENDANCE/POINT OF SALE/MANUFACTURING section, there is a Badge ID field. If this field is blank, click Generate at the end of the Badge ID line, and the field is automatically populated with a new badge ID number. Then, click Print Badge at the end of the badge ID number to create a PDF file of the badge.

If a badge ID number is already present on the employee form, there is no Generate button, only a Print Badge button.

The employee’s badge contains the employee’s photo, name, job position, company logo, and a barcode that can be scanned at a kiosk to check in and out.

Badges can be printed for employees using any thermal or inkjet printer.

Note

 Badges are** not** required, as employees can manually identify themselves on the kiosk.

### Barcode scanners[](#barcode-scanners)

When using badges to check in and out, the barcode** must** be scanned to identify the employee. This can be done with the kiosk’s camera, if one is available on the device.

If a camera is** not** available on the kiosk device, an external barcode scanner must be used to scan badges.

Kiosks work with most USB barcode scanners. Bluetooth barcode scanners are also supported for devices without USB ports, or if a wireless connection is desired.

Follow the manufacturer’s instructions on the barcode scanner to properly connect the barcode scanner to the kiosk device.

Tip

 If the barcode scanner is connected directly to a computer, it[ must be configured](../../inventory_and_mrp/barcode/setup/hardware.html)to use the computer’s keyboard layout.

Note

 An IoT box is** not** required to use a barcode scanner.

## RFID key fob readers[](#rfid-key-fob-readers)

Instead of using a[ badge](#attendances-hardware-badges), employees can scan a personal RFID key fob with an RFID reader to check in and out of work.

It is** required** to purchase* both* RFID key fobs and an RFID reader to use this method to check in and out. Follow the manufacturer’s directions to install the RFID reader, and set up the RFID key fob.

Note

 An IoT box is** not** required to use RFID key fobs.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/attendances/hardware.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](attendance_reporting.html)|
- [previous](overtime.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Attendances](../attendances.html)»
- [Hardware]()