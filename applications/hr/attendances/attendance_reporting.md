> Source: https://www.odoo.com/documentation/19.0/applications/hr/attendances/attendance_reporting.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/attendances/attendance_reporting.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/attendances/attendance_reporting.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/attendances/attendance_reporting.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/attendances/attendance_reporting.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/attendances/attendance_reporting.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/attendances/attendance_reporting.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/attendances/attendance_reporting.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/attendances/attendance_reporting.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/attendances/attendance_reporting.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/attendances/attendance_reporting.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/attendances/attendance_reporting.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/attendances/attendance_reporting.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/attendances/attendance_reporting.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/attendances/attendance_reporting.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/attendances/attendance_reporting.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/attendances/attendance_reporting.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/attendances/attendance_reporting.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/attendances/attendance_reporting.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/attendances/attendance_reporting.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/attendances/attendance_reporting.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../employees.html)|
- [previous](hardware.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Attendances](../attendances.html)»
- [Attendance reporting]()

# Attendance reporting[](#attendance-reporting)

The** Attendances** app report helps managers find attendance issues with employees before they become a problem. The report can give insights on trends by determining[ which employees are working more overtime](#attendances-overtime), and who is[ not working their full shifts](#attendances-absent).

## View report[](#view-report)

To view the attendance report, click Reporting in the top menu. The default report displays attendance information for current employees over the past three months, in a default** Pivot table. The rows are populated by employee, while the columns are populated by the various attendance records. All entries are grouped by month.

The columns presented are:

- 

Worked Hours: The total logged time the employee worked for the month.

- 

Expected Hours: The number of hours the employee should have worked for the month, calculated from their[ working schedule](../employees/new_employee.html#employees-schedule), configured on their employee form.

- 

Difference: The difference from the Expected Hours and the Worked Hours for the employee that month.

- 

Balance: The difference between the* approved* overtime, and the* total* overtime worked.

To present different information, adjust the filters and groups in the same way as in the Overview dashboard.

## Use case: monthly overtime[](#use-case-monthly-overtime)

Overtime affects a company’s bottom line, as most companies budget for employee salaries. When salaries exceed the expected amount, companies may see a rise in overhead costs when salary budgets are exceeded. This is why the attendance report is needed, to ensure no excessive overtime is logged.

To view a specific month’s overtime, by employee, click Reporting in the top menu of the** Attendances** app. Remove the default** Date: Month > Employee grouping in the search bar. Click the**(Toggle Search Panel)icon at the end of the search bar, then click** Date, and click the desired month.

Next, click the Measures** button in the upper-left corner, and deselect Expected Hours and Worked Hours. This presents the Difference and Balance attendance data for the selected month, grouped by employee.

The Difference shows the month’s total overtime logged, and the Balance shows the portion still unapproved. Click the Difference column to sort by the amount of overtime. The highest positive number is the most overtime logged for that month.

Example

 In the below example, a total of 38 hours and 53 minutes of overtime was approved for the month of April.Michael Williams has the most overtime, with 10 hours and 25 minutes logged. Of that overtime, only 25 minutes was unapproved, for a total of ten paid overtime hours.

## Use case: absenteeism[](#use-case-absenteeism)

Employees with a negative Difference indicate that they have not worked their expected shifts. This can be from forgetting to log in and out of work, or for working less hours than expected, without any approved time off.

To view the attendance data for the last three months, to identify any trends, first open the** Attendances** app report. Next, click the Measures** button in the upper-left corner, and ensure** only** Difference is selected.

Next, reset the row data by clicking** Total at the top of the rows. Then click** Total and select Employee. Click the Difference column name to sort by the total difference in logged hours from the expected hours.

The employee who worked the least has the highest negative balance. Click on any of the numbers for the employee to view the detailed individual attendance records.

Example

 In the below example, the company has only been opened for two months, so data is only available for the last two months, even though the filter Last 3 Months is active.

From this report, it is determined that Abigail Peterson worked the least amount of hours over the past two months, working 25 hours less than was expected.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/attendances/attendance_reporting.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../employees.html)|
- [previous](hardware.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Attendances](../attendances.html)»
- [Attendance reporting]()