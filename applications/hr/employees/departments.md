> Source: https://www.odoo.com/documentation/19.0/applications/hr/employees/departments.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/employees/departments.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/employees/departments.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/employees/departments.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/employees/departments.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/employees/departments.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/employees/departments.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/employees/departments.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/employees/departments.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/employees/departments.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/employees/departments.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/employees/departments.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/employees/departments.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/employees/departments.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/employees/departments.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/employees/departments.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/employees/departments.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/employees/departments.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/employees/departments.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/employees/departments.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/employees/departments.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](learning.html)|
- [previous](onboarding.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Employees](../employees.html)»
- [Departments]()

# Departments[](#departments)

All employees in the** Employees** app fall under specific departments within a company.

## Create new departments[](#create-new-departments)

To make a new department, navigate to Employees app ‣ Departments, then click the New button in the top-left corner to reveal a blank department form. Fill out the following information on the department form:

- 

Department Name: Enter a name for the department.

- 

Manager: Select the department manager using the drop-down menu.

- 

Parent Department: If the new department is housed within another department (has a parent department), select the parent department using the drop-down menu.

- 

Company: Select the company the department is part of using the drop-down menu. This field only appears in a multi-company database.

- 

Color: Select a color for the department. Click the colored box to display all the color options. Click on a color to select it.

After the form is completed, click the**(Save manually)icon to manually save the changes. When saved, a DEPARTMENT ORGANIZATION chart appears in the right of the department card, illustrating where the department lies in the organization, and how many employees are within each listed department.

Note

 The form auto-saves while data is entered, however the Department Organization chart does** not** appear until the form is manually saved. If the form is not saved, the Department Organization chart is visible upon opening the department card from the Departments dashboard.

## Departments dashboard[](#departments-dashboard)

To view the currently configured departments, navigate to Employees app ‣ Departments. All departments appear in a Kanban view, and are listed in alphabetical order.

The default view for the Departments dashboard is a[ Kanban view](#employees-department-kanban). It is possible to view the departments in two other forms: a[ list view](#employees-department-list)and a[ hierarchy view](#employees-department-hierarchy).

### Kanban view[](#kanban-view)

Each department has its own Kanban card on the main Departments dashboard. Each department card displays the following information, if available:

- 

Name: The name of the department.

- 

Manager: The name and image of the department manager.

- 

Company: The company the department is part of, including the location icon.

- 

Employees: The number of employees within the department.

- 

Appraisals: The number of appraisals scheduled for employees in the department.

- 

Time Off Requests: The number of unapproved time off requests for employees in the department[ awaiting approval](../time_off/management.html#time-off-manage-time-off). This** only** appears if there are requests to approve.

- 

Allocation Requests: The number of unapproved allocation requests for employees in the department[ awaiting approval](../time_off/management.html#time-off-manage-allocations). This** only** appears if there are requests to approve.

- 

New Applicants: The number of[ new applicants](../recruitment/recruitment-flow.html#recruitment-new)for a position within the department. This** only** appears if there are new applicants.

- 

Expenses: The number of employees in the department with[ open expenses to approve](../../finance/expenses/approve_expenses.html). This** only** appears if there are any expenses waiting for approval.

- 

Absence: The number of employees with approved time off for the current day.

- 

Color bar: the selected color for the department appears as a vertical bar on the left side of the department card.

Note

 Click on an alert in a department card, such as Time Off Requests, to reveal a list view of the requests to approve for that department.

### List view[](#list-view)

To view the departments in a list view, click the**(list)icon in the top-right corner. The departments appear in a list view, which displays the Department Name,Company,Manager,Employees,Parent Department, and Color for each department.

The departments are sorted alphabetically by Department Name, by default.

### Hierarchy view[](#hierarchy-view)

To view the departments in a hierarchy view, click the**(Hierarchy)icon in the top-right corner. The departments appear in an organizational chart format, with the highest-level department at the top (typically` Executive Management`), and all other departments beneath it. All child departments of the first-level child departments are folded.

Each department card displays the Department Name, the Manager(and their profile image), the Number of Employees in the department, and the number of any child departments.

Click the Unfold button on a department card to expand it. Once expanded, the Unfold button changes to a Fold button. To collapse the department, click the Fold button. Only** one** department* per row* can be unfolded at a time.

Click anywhere on a department card to open the department form. Click the(#) Employees smart button to view a list of all the employees in that department.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/employees/departments.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](learning.html)|
- [previous](onboarding.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Employees](../employees.html)»
- [Departments]()