> Source: https://www.odoo.com/documentation/19.0/applications/hr/employees/equipment.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/employees/equipment.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/employees/equipment.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/employees/equipment.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/employees/equipment.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/employees/equipment.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/employees/equipment.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/employees/equipment.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/employees/equipment.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/employees/equipment.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/employees/equipment.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/employees/equipment.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/employees/equipment.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/employees/equipment.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/employees/equipment.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/employees/equipment.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/employees/equipment.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/employees/equipment.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/employees/equipment.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/employees/equipment.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/employees/equipment.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](offboarding.html)|
- [previous](badges.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Employees](../employees.html)»
- [Equipment]()

# Equipment[](#equipment)

Many employees are given various items to use while they work, such as laptops, phones, and printers. Most companies track their equipment, to see who is using what, as well as having a record of important information regarding the equipment, such as serial numbers, warranty information, and maintenance history.

Note

 To track employee equipment, the** Maintenance** app* must* be installed.

## Individual employee equipment[](#individual-employee-equipment)

Employee equipment is tracked on the employee record. To view all equipment currently assigned to an employee, navigate to the Employees app, and click on the desired employee record.

At the top of the record, an** Equipment Count smart button appears, with a number indicating how many, if any, items are currently assigned to that employee.

Click the** Equipment Count smart button, and all equipment currently assigned to the employee appears in individual Kanban cards.

Each Kanban card displays the equipment’s name and model on the first line, followed by the serial number (if available), and lastly, the employee’s name. Any current maintenance requests appear at the bottom of the card in a red box.

Note

 A serial number is** not** required when logging equipment.

## All employee equipment[](#all-employee-equipment)

To view all equipment for all employees, start on the[ equipment record of an individual employee](#employees-equipment).

Note

 It does not matter what employee is selected, or whether they have any equipment assigned to them. This step is only used to get to the Equipment list.

In the Kanban view of the employee’s equipment, clear the default Assigned Employee filter in the search bar. This presents* all* equipment in the database, including those assigned to individual employees and whole departments.

Click into the search bar, and select Employee in the** Group By column. The equipment is now organized in a Kanban view, by employee.

In the Kanban view displaying all employee equipment records, equipment can be reassigned by clicking and dragging an equipment card to the desired employee. This changes ownership of the equipment.

## Add equipment to an employee record[](#add-equipment-to-an-employee-record)

To add equipment to an employee’s record, open the Employees app, click on the desired employee record, then click the** Equipment Count smart button at the top.

All equipment currently assigned to the employee appears in individual Kanban cards. To add a new equipment record, click the New button in the upper-left corner, and a blank Equipment form loads.

[Fill out the equipment form](../../inventory_and_mrp/maintenance/add_new_equipment.html)for the employee’s equipment.

Tip

 Instead of filling out a new Equipment form for the same item, a form can be duplicated, then updated.

On the Equipment form, click the**(Actions)icon in the upper-left corner, then select** Duplicate.

An identical form appears, with* all* the information filled out, except for the Serial Number.

Enter the Serial Number on the form, and make any other necessary changes, such as the assigned Employee.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/employees/equipment.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](offboarding.html)|
- [previous](badges.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Employees](../employees.html)»
- [Equipment]()