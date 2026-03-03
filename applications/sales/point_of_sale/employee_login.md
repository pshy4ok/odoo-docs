> Source: https://www.odoo.com/documentation/19.0/applications/sales/point_of_sale/employee_login.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/point_of_sale/employee_login.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/point_of_sale/employee_login.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/point_of_sale/employee_login.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/point_of_sale/employee_login.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/point_of_sale/employee_login.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/point_of_sale/employee_login.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/point_of_sale/employee_login.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/point_of_sale/employee_login.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/point_of_sale/employee_login.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/point_of_sale/employee_login.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/point_of_sale/employee_login.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/point_of_sale/employee_login.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/point_of_sale/employee_login.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/point_of_sale/employee_login.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/point_of_sale/employee_login.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/point_of_sale/employee_login.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/point_of_sale/employee_login.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/point_of_sale/employee_login.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/point_of_sale/employee_login.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/point_of_sale/employee_login.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](preparation.html)|
- [previous](pos_hardware.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Multi-employee management]()

# Multi-employee management[](#multi-employee-management)

Odoo Point of Sale (POS) offers a** Log in with Employees** feature, allowing multiple users to[ log into the POS register](#pos-employee-login-use). Activating this feature enables the following actions:

- 

Select specific users who can[ log into the POS](#pos-employee-login-use).

- 

[Assign minimal, basic or advanced permissions](#pos-employee-login-configuration)to these users.

- 

[Track the employees involved in each order for enhanced analytics](reporting.html#pos-analytics).

## Configuration[](#configuration)

Access the multi-employee setting from the PoS Interface section of the[ POS settings](use.html#pos-use-settings). Then,

- 

Activate the Log in with Employees feature.

- 

Add the employees with** basic POS functionality** access in the Basic rights field.

- 

Add the employees with** extended POS functionalities** in the Advanced rights field.

- 

Add the employees with** minimal POS functionality** access in the Minimal rights field.

Note

- 

 Leaving the Minimal rights and Basic rights field empty allows all employees to log in.

- 

Leaving the Advanced rights field empty grants extended rights to Odoo users only.

Tip

 Click the**(vertical ellipsis) button on the top right corner of a POS card and Edit to access the setting from the main POS dashboard.

See also

[ Access rights](../../general/users/access_rights.html)

Employees with minimal rights can perform the following actions within the POS:

**Register management:**

- 

Lock and unlock an open POS register.

- 

Reload data.

**Sales transactions:**

- 

[Process standard sales transactions](use.html#pos-use-sell).

- 

[Set customers](use.html#pos-use-customers).

- 

[Add notes to orders](use.html#pos-use-notes).

**Pricing and discounts:**

- 

Enter promotional codes.

In addition to the minimal rights, employees with basic rights can also:

**Register management:**

- 

[Open the POS register](use.html#pos-use-open-register).

- 

[Perform cash-in and cash-out operations](use.html#pos-use-cash-register).

**Sales transactions:**

- 

[Create customers](use.html#pos-use-customers).

- 

[Process refunds](use.html#pos-use-refund).

- 

[Access and handle sales orders](shop/sales_order.html).

- 

Access past and current order history.

- 

Cancel orders.

**Pricing and discounts:**

- 

Manually select another[ pricelist](pricing/pricelists.html).

- 

[Manually apply discounts](pricing/discounts.html).

- 

Manually[ change a product’s price](use.html#pos-use-sell).

- 

Give loyalty program’s rewards.

- 

Switch between[ fiscal positions](pricing/fiscal_position.html).

In addition to the minimal and basic rights, employees with advanced rights can also:

- 

Create products.

- 

Access the Odoo backend interface.

- 

[Close the current POS register](use.html#pos-use-register-close).

Note

 An employee with advanced POS rights who is not a database user cannot access the backend.

## Usage guidelines[](#usage-guidelines)

### Logging in[](#logging-in)

Once the** Log in with Employees** feature is enabled, employees must log in to[ open the POS register](use.html#pos-use-open-register)and access the POS interface. They can[ scan their employee badge](#pos-employee-login-badge), click the** icon (users) to select their name from the list of authorized users, or by entering[ their PIN code](#pos-employee-login-pin)in the Enter your PIN field.

To switch between users from the[ POS interface](use.html#pos-use-open-register), click on the currently logged-in employee’s name at the top right of the POS screen and select the user to switch to.

Tip

 In the absence of a scanner, click the** icon (barcode) to scan barcodes using the webcam.

### Logging in with badges[](#logging-in-with-badges)

Employees can log in using their badge. To configure badge-based login, assign a unique badge ID to the employee’s profile in the** Employees** module:

- 

Navigate to the** Employees** module.

- 

Open the form view of the specific employee.

- 

Go to the Settings tab.

- 

The Attendance/Point of Sale/Manufacturing category offers two options:

  - 

Manually enter any badge ID in the Badge ID field.

  - 

Click Generate to create a unique badge ID automatically.

- 

Click Print Badge to generate a barcode representation of the assigned badge ID.

To switch between users from the[ POS interface](use.html#pos-use-open-register), using a badge, you must first lock the register. To do so, click the** icon (lock) to return to the login screen. Then, the new employee can scan their badge to log in.

### Adding a PIN Code[](#adding-a-pin-code)

For enhanced security, employees may be forced to enter a PIN code each time they log into the POS register. To set up a PIN code for an employee:

- 

Navigate to the** Employees** module.

- 

Open the form view of the relevant employee.

- 

Go to the Settings tab.

- 

Enter a desired numerical code in the PIN Code field of the Attendance/Point of Sale/Manufacturing category.

Note

 The PIN code must consist of a sequence of digits only.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/point_of_sale/employee_login.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](preparation.html)|
- [previous](pos_hardware.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Sales](../../sales.html)»
- [Point of Sale](../point_of_sale.html)»
- [Multi-employee management]()