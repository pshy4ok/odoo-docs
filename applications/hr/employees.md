> Source: https://www.odoo.com/documentation/19.0/applications/hr/employees.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/employees.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/employees.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/employees.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/employees.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/employees.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/employees.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/employees.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/employees.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/employees.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/employees.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/employees.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/employees.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/employees.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/employees.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/employees.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/employees.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/employees.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/employees.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/employees.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/employees.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](employees/new_employee.html)|
- [previous](attendances/attendance_reporting.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Human resources](../hr.html)»
- [Employees]()

# Employees[](#employees)

Odoo** Employees** centralizes[ personnel files](employees/new_employee.html), employment[ contracts](payroll/contracts.html), and[ departmental hierarchies](employees/departments.html)in one system. In addition, each employee record tracks[ certifications](employees/certifications.html)and[ training](employees/learning.html), earned[ badges](employees/badges.html), and all assigned[ equipment](employees/equipment.html). Customizable[ onboarding](employees/onboarding.html)and[ offboarding](employees/offboarding.html)programs ensure all employees are trained and ready for work, and all required steps are taken when they leave.

Properly configuring the settings in the** Employees** app ensures the dashboard shows each employee’s real-time attendance and work location—data that drives payroll accuracy, capacity planning, and compliance reporting.
[

#### New employees

 Set up new employee records.
](employees/new_employee.html)[

#### Onboarding

 Ensure new employees are properly trained and ready to work.
](employees/onboarding.html)[

#### Departments

 Create and manage the departments employees are a part of.
](employees/departments.html)[

#### Learning

 Create and manage virtual and in-person employee training.
](employees/learning.html)[

#### Contracts

 Manage and create employee contracts.
](payroll/contracts.html)[

#### Certifications

 Certify employees as subject-matter experts with certifications.
](employees/certifications.html)[

#### Badges

 Grant badges to employees for performance and achievements.
](employees/badges.html)[

#### Equipment

 Manage and track employee equipment.
](employees/equipment.html)[

#### Offboarding

 Take care of employee records when collaboration ends.
](employees/offboarding.html)[

#### Employee retention report

 Gain insight into a company’s retention rate.
](employees/retention_report.html)

## Settings[](#settings)

To view and configure the available settings, navigate to Employees app ‣ Configuration ‣ Settings.

### Employees[](#id1)

- 

Presence Display: Select how the employee’s availability status is calculated.

  - 

Based on attendances: Employees are marked available when[ checked into](attendances/check_in_check_out.html#attendances-check-in)the** Attendances** app.

  - 

Based on user status in system: Employees are marked available when they[ log in to Odoo](attendances/check_in_check_out.html).

- 

Advanced Presence Control: When enabled, presence status can be calculated from operational signals rather than check-ins or logins:

  - 

Based on number of emails sent: An employee is marked present if they send at least # emails per hour; otherwise, they are marked absent. Enter the minimum number of emails that must be sent in the Sent Emails field.

  - 

Based on IP Address: An employee is marked present only when connected from one of the specified corporate IP addresses. Enter the IP addresses in the IP Addresses field, separating each address with a comma.

- 

Skills Management: Enable this option to display the[ resumé tab](employees/new_employee.html#employees-resume)on employee profiles. This allows for the display of[ work experience](employees/new_employee.html#employees-resume),[skills](employees/new_employee.html#employees-skills), and[ certifications](employees/certifications.html).

### Work organization[](#work-organization)

Using the drop-down menu, select the default Company Working Hours. The default options are a Standard 40 hours/week or an Appointment Resource Default Calendar.

The available working hours listed are the same as the configured[ working schedules](payroll/working_schedules.html)in the** Payroll** app. Working hours can be created and modified from both the** Payroll** and** Employees** apps.

### Contract[](#contract)

Define the number of days in advance that a manager is notified about an upcoming contract or work permit expiration in the respective Contract Expiration Notice Period and Work Permit Expiration Notice Period fields.

### Salary configurator[](#salary-configurator)

Define how long an offer remains valid when extending a job offer or changing a salary. Enter the duration, in days, in the Salary Package Configurator field.

This field only appears if the** Salary Configurator** module is installed.

### Extra time off allocation[](#extra-time-off-allocation)

During salary package negotiations, enable the checkbox in this section if additional time off requests are allowed. When enabled, select the[ Time Off Type](time_off.html#time-off-time-off-types)created for the additional days using the drop-down menu.

The default available options are Paid Time Off,Compensatory Days, and Extra Time Off. If other time off types are configured in the** Time Off** app, they are available in the drop-down menu.

This field only appears if the** Salary Configurator** module is installed.

- [New employees](employees/new_employee.html)
- [Onboarding](employees/onboarding.html)
- [Departments](employees/departments.html)
- [Learning](employees/learning.html)
- [Certifications](employees/certifications.html)
- [Badges](employees/badges.html)
- [Equipment](employees/equipment.html)
- [Offboarding](employees/offboarding.html)
- [Employee retention report](employees/retention_report.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/employees.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](employees/new_employee.html)|
- [previous](attendances/attendance_reporting.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Human resources](../hr.html)»
- [Employees]()