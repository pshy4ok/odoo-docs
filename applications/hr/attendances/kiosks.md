> Source: https://www.odoo.com/documentation/19.0/applications/hr/attendances/kiosks.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/attendances/kiosks.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/attendances/kiosks.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/attendances/kiosks.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/attendances/kiosks.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/attendances/kiosks.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/attendances/kiosks.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/attendances/kiosks.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/attendances/kiosks.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/attendances/kiosks.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/attendances/kiosks.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/attendances/kiosks.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/attendances/kiosks.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/attendances/kiosks.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/attendances/kiosks.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/attendances/kiosks.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/attendances/kiosks.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/attendances/kiosks.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/attendances/kiosks.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/attendances/kiosks.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/attendances/kiosks.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](attendance_onboarding.html)|
- [previous](check_in_check_out.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Attendances](../attendances.html)»
- [Kiosks]()

# Kiosks[](#kiosks)

Odoo’s** Attendances** app allows employees to check in and out of work directly from the database or a kiosk.

A kiosk is a[ dedicated device](hardware.html)(a PC, tablet, or mobile phone) for employees to use when they check in and out.

Kiosks are needed for employees who do** not** have access to the database.

Only employees with access to the Odoo database can check in and out from the** Attendances** app, and they are referred to as* users*.

Important

 If employees[ check in and out](#attendances-kiosk-mode-entry)using a badge or an RFID, then an[ accessible device](hardware.html)in[ Kiosk Mode](#attendances-kiosk-mode)**must** be available in order to use these two methods.

## Configuration[](#configuration)

To use kiosks in the** Attendances** application, navigate to Attendances app ‣ Configuration ‣ Settings, and configure the[ Modes section](#attendances-kiosk-mode)and the[ Kiosk Settings section](#attendances-kiosk-settings).

Once all desired settings have been configured, click the Save button on the Settings page to activate and enable them.

### Modes section[](#modes-section)

Determine how an employee checks in at a kiosk, either by searching for their name (Manual Selection), scanning an employee ID or key fob (Barcode/RFID), or both.

On the settings page, using the drop-down menu for the Kiosk Mode** field in the Modes section, make the desired selection. Options are Barcode/RFID,Barcode/RFID and Manual Selection, or Manual Selection.

Note

 The** Barcode** application** does not** need to be installed to use one of the Barcode/RFID settings.

### Kiosk Settings section[](#kiosk-settings-section)

The various settings in the Kiosk Settings section determine how employees check in and out with kiosks.

- 

Barcode Source**: This setting appears** only** if one of the two* Barcode/RFID* selections were configured for the[ Kiosk Mode](#attendances-kiosk-mode)setting.

If available, select how barcodes are scanned at the kiosk from the drop-down menu. Barcodes can be scanned with a dedicated Scanner, or with a device’s Front Camera or Back Camera.

- 

Display Time**: Determine how many seconds a check-in/check-out confirmation message remains on the kiosk screen before returning to the main check-in screen.

- 

Employee PIN Identification: Click this checkbox to require employees to use a unique PIN to check in. PINs are configured on each individual employee record. Refer to the[ new employee documentation](../employees/new_employee.html#employees-hr-settings)for more information on setting up PINs.

- 

Attendance Kiosk Url: Odoo generates a unique web address (URL) to use a device as a kiosk, without having to sign in to the Odoo database. When setting up a kiosk device, navigate to this unique web address in a web browser to present the** Attendances** app kiosk.

Important

 These kiosk URLs are** not** secured with any type of access code. Anyone who has the URL can access the** Attendances** app kiosk. If the URL is compromised for any reason, such as in the event of a security breach, click** Generate new URL, located beneath the link, to generate a new URL and update the kiosk accordingly.

## Kiosk mode[](#kiosk-mode)

Entering* Kiosk Mode* is** only** available for users with specific[ access rights](../attendances.html#attendances-access-rights).

*Kiosk Mode* can be activated in two different ways:

- 

Navigate to the Attendances app, and click Kiosk Mode in the top menu. The device then signs out of Odoo and enters* Kiosk Mode*.

- 

Navigate to the Attendances app ‣ Configuration. In the Kiosk Settings section, use the link in the Attendance Kiosk Url field to open* Kiosk Mode* on any device.

Important

 As a security measure, once a device is in* Kiosk Mode*, it is not possible to go back into the database without signing back in.

Note

 At any time, a new kiosk URL can be generated, if needed. Click the** Generate a new Kiosk Mode URL

 The kiosk loads, displaying the current date and time, along with the following banner at the top:Connect an RFID reader, and scan a token. ‘Read the Documentation’/ ‘Buy an RFID Device.

Click the text link Read the Documentation to open the[ corresponding documentation](hardware.html)in a new tab. Click the text link Buy an RFID Device to open a new tab with available products to purchase on Amazon. Close either tab to return to the kiosk.

At the end of the text, an X appears. Click the X to close the banner. Closing the banner hides it from that point on, and* cannot be enabled again*.

To exit* Kiosk Mode*, either close the tab in the web browser or return to the main log-in screen of Odoo.

## Check in and out with a kiosk[](#check-in-and-out-with-a-kiosk)

### Badge[](#badge)

To check in or out using a badge, tap the** Scan your badge image in the center of the kiosk.

Then, scan the barcode on the badge using the method configured in the[ Kiosk Settings](#attendances-kiosk-settings)section of the configuration menu.

Once the barcode is scanned, the employee is checked in or out, and a[ confirmation message](#attendances-confirmation)appears with all the information.

### RFID[](#rfid)

To check in or out using an RFID key fob, scan the fob with an RFID reader.

Once scanned, the employee is either checked in or checked out, and a[ confirmation message](#attendances-confirmation)appears with all the information.

### Manually[](#manually)

Users who do not have a scannable badge or an RFID fob can manually check in and out at a kiosk.

Tap the** Identify Manually button on the kiosk, and a screen appears with all the employees who can be checked in or out. Tap on a person to check them in or out, and a[ confirmation message](#attendances-confirmation)appears.

To find a specific person, either:

- 

Search: Tap into the search bar and enter the desired person’s name. As the name is typed, matching results are displayed on the screen.

- 

By department: Tap on any desired selection in the department section, located on the left side of the screen, to** only** view employees from that specific department. The number at the end of each listed department represents how many employees that department has.

#### PIN[](#pin)

If the Employee PIN Identification checkbox was ticked in the[ Kiosk Settings](#attendances-kiosk-settings)section of the configuration menu, the employee is prompted to enter a PIN when manually checking in or out.

After the employee is selected, a number pad appears with a message. When checking in,(Employee) Please enter your PIN to check in appears above the numbers. When checking out,(Employee) Please enter your PIN to check out appears above the numbers.

Tap in the PIN using the number pad, then tap OK when done. The employee is then checked in or out, and a[ confirmation message](#attendances-confirmation)appears.

### Confirmation message[](#confirmation-message)

When an employee checks in or out, a confirmation message appears, with all the check-in or check-out information.

When checking in, the Welcome (Employee)message appears, along with the current date and time. If the employee has already checked in and out that day, an Hours Previously Today: HH:MM message also appears, showing the total hours logged earlier.

When checking out,Goodbye (Employee)appears, as well as the date and time of checkout. Beneath the message is an Hours Today: HH:MM field, with the total hours and minutes logged for the day.

Beneath both the “welcome” and “goodbye” messages is an OK button. To exit the screen before the preset time in the kiosk, tap the OK button.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/attendances/kiosks.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](attendance_onboarding.html)|
- [previous](check_in_check_out.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Attendances](../attendances.html)»
- [Kiosks]()