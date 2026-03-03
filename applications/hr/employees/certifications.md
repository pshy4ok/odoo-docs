> Source: https://www.odoo.com/documentation/19.0/applications/hr/employees/certifications.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/employees/certifications.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/employees/certifications.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/employees/certifications.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/employees/certifications.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/employees/certifications.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/employees/certifications.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/employees/certifications.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/employees/certifications.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/employees/certifications.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/employees/certifications.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/employees/certifications.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/employees/certifications.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/employees/certifications.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/employees/certifications.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/employees/certifications.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/employees/certifications.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/employees/certifications.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/employees/certifications.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/employees/certifications.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/employees/certifications.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](badges.html)|
- [previous](learning.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Employees](../employees.html)»
- [Certifications]()

# Certifications[](#certifications)

When jobs require specific knowledge, training, or certifications, it is necessary to track employees’ certifications to ensure they are properly trained and that the necessary documentation is in place.

When jobs require specific knowledge, track employee certifications (e.g., classes, tests, seminars) to verify required skills. Odoo accepts any certification type without restriction.

Important

 To add certifications to an employee profile and to access the* Certifications* report, the** Surveys** app** must** be installed.

## Create certifications[](#create-certifications)

No certifications are preconfigured in Odoo’s** Employees** app; therefore, all certifications must be added to the database. To create a certification, navigate to the Employees app ‣ Configuration ‣ Skill Types. Click the New button in the upper-left corner, and a blank* Skill Types* form loads.

Enter the following information on the form:

- 

Skill Type: Enter the type of certification being added. This acts as the* category*, and individual certifications are nested beneath it.

- 

Color: Click on the existing color to view the available colors. Click the desired color to select it.

- 

Certification: Click the toggle to indicate the skill is a certification. The toggle turns green when it is active.

- 

Skills: Click Add a line and enter the Name for the specific certification.

- 

Levels: Click Add a line, and enter a Name and Progress percentage (`0`-`100`) for each level. Set a Default Level by clicking the toggle on the desired line (only one level can be selected).

Example

 A United States-based company requires its employees to complete various OSHA training and certify that the training is complete.

The company creates a new skill type and enters OSHA Training in the Skill Type field.

The various courses are entered in the* Skills* section, including OSHA 3115 - Fall Protection,OSHA 3095 - Electrical Standards, and more.

There is only one level in the* Levels* section,Certified, which is set to 100%.

## View certifications[](#view-certifications)

To view a full list of all employee certifications, navigate to the Employees app ‣ Learning ‣ Certifications.

All certifications appear in a list view, grouped by certification* type*. Each certification entry displays the following:

- 

Employee: The employee’s name, along with their avatar image.

- 

Certification: The name of the certification.

- 

From: When the employee received the certification.

- 

To: The date the certification expires. If the certification has no expiration date,Indefinite appears in this field.

Important

** Only** skill type records with the* Certification* toggle set to active appear on the Certifications report. All other certifications appear in the resume section of the[ employee form](new_employee.html#employees-resume).

### View certifications by expiration status[](#view-certifications-by-expiration-status)

When managing a large number of employees with a variety of certifications, it can be difficult to determine which employees need to keep necessary certifications current in the default list view. In this scenario, it is beneficial to view the certifications by expiration status.

To do so, navigate to the Employees app ‣ Learning ‣ Certifications. Next, clear the default** Type grouping in the search bar. Next, click the**(Toggle Search Panel)icon, then click Custom Group**, to reveal a drop-down menu. Click Validity Stop, then click away from the drop-down menu to close it.

After doing so, all the certifications are grouped by expiration month, in descending order, with the oldest at the top.

The entries are color-coded. Current certifications that are still valid appear in black, expired certifications appear in gray, and certifications that are going to expire within the next 90 days appear in orange.

Tip

 The time frame can be set to either Year,Quarter,Week, or Day. To change the presented time frame groups, click the search bar, then click** Validity Stop**, and select the desired time frame.

## Log a certification[](#log-a-certification)

To log a certification for an employee, navigate to the Employees app ‣ Learning ‣ Certifications. Click New to load a blank certification form. Enter the following information on the form:

- 

Employee: Select the employee who received the certification using the drop-down menu.

- 

Category: Click the* type* of certification received.

- 

Skill: Select the specific certification received. The presented options change if the Category is changed.

- 

Skill Level: If the selected certification has a set of* skill levels*, those levels appear in this section. Click on a level to select the level achieved from the certification.

- 

Validity: Set the validity start and end dates in the two fields. The current date is populated in the first field, and indefinite is populated in the To field, by default.

Once all the fields are configured, click the Save button. The certification is logged for the employee, and appears on the* Certifications* report and the employee record.

## Certifications Report[](#certifications-report)

To view a report of all employee certifications, navigate to the Employees app ‣ Reporting ‣ Certifications.

All certifications appear in a list view, grouped by employee. Each certification entry displays the following:

- 

Employee: The employee’s name, along with their avatar image.

- 

Certification Type: The* skill type* configured for the certification. This can be thought of as the certification* category*.

- 

Certification: The name of the certification.

- 

Validity Start: When the employee received the certification.

- 

Certification Level: The level the employee achieved for the certification. This is determined by the configured levels on the* skill type*.

- 

Current Level: The corresponding percentage for the Certification Level the employee achieved.

Important

** Only** certification records with the* Display Type* set to* Certification* on their[ certification form](#employees-certifications-form)appear on the Employee Certifications report. All other certifications appear in the resume section of the[ employee form](new_employee.html#employees-resume).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/employees/certifications.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](badges.html)|
- [previous](learning.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Employees](../employees.html)»
- [Certifications]()