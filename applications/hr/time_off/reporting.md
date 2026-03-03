> Source: https://www.odoo.com/documentation/19.0/applications/hr/time_off/reporting.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/time_off/reporting.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/time_off/reporting.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/time_off/reporting.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/time_off/reporting.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/time_off/reporting.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/time_off/reporting.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/time_off/reporting.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/time_off/reporting.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/time_off/reporting.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/time_off/reporting.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/time_off/reporting.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/time_off/reporting.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/time_off/reporting.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/time_off/reporting.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/time_off/reporting.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/time_off/reporting.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/time_off/reporting.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/time_off/reporting.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/time_off/reporting.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/time_off/reporting.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../recruitment.html)|
- [previous](management.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Time off](../time_off.html)»
- [Reporting]()

# Reporting[](#reporting)

The** Time Off** app’s reporting feature lets managers view team time off by employee, type, or remaining balances. This allows managers to see[ who is taking time off, how much they have used](#time-off-by-employee),[which types are more commonly used](#time-off-by-type), and[ how much each employee still has available](#time-off-balance).

Any report can be added to a spreadsheet, when in either the**(Graph)or**(Pivot)view, through the* Insert in Spreadsheet* button that appears in the top-left of a report.

Note

 If the** Documents** app is installed, an option to add the report to a spreadsheet appears. If not, the report can be added to a* Dashboard*.

## By employee[](#by-employee)

Viewing time off by employee helps managers track usage patterns, monitor remaining balances, ensure policy compliance, and plan coverage for upcoming absences. To view a list of employee time off requests, navigate to Time Off app ‣ Reporting ‣ by Employee.

The default report presents the current year’s data in a list view, displaying all the employees in alphabetical order. Each employee’s line is collapsed by default. To expand a line, click anywhere on the line.

The view expands, and has the time off requests organized by time off type. Click anywhere on a time off type line to expand it, and view all the individual time off requests that fall under that type.

The information shown in the list includes: the Employee name,Number of Days off requested, the Start Date,End Date,Status, and Description.

The report can be displayed in other ways, as well. Click the corresponding button option in the top-right corner of the page to view the data in that specific way. The various options are a**(List), or default view,**(Graph),**(Pivot)table, or**(Calendar)view.

When a selection has been made, additional options appear for that particular selection. For more detailed information on the reports and their various options, refer to the[ reporting](../../essentials/reporting.html)documentation.

## By type[](#by-type)

Viewing company-wide time off by type can help managers determine if employees are using their time off, which types are used more than others, and can spot any trends. High totals in certain time off types, like sick time off, can indicate health or morale concerns.

To view a graph of all time off, organized by time off type, navigate to Time Off app ‣ Reporting ‣ by Type. This shows all time off requests in a default bar chart.

Hover over a bar to view the Duration (Days)of that specific time off type.

Click on a bar to go to a detailed list view of all the time off requests for that time off type.

Each request is listed, with the following information displayed: the Employee,Number of Days,Request Type,Start Date,End Date,Status, and the Description.

The report can be displayed in other ways, as well. Click the corresponding button option in the top-right corner of the page to view the data in that way. The various options are a**(Graph)(the default view),**(List), or**(Pivot)table.

When a selection has been made, additional options appear for that particular selection. For more detailed information on the reports, and their various options, refer to the[ reporting](../../essentials/reporting.html)documentation.

## Balance[](#balance)

When some time off types have restrictions, such as rollover rules and balance limits, viewing time off balances can help managers see a high-level overview of time off. If certain employees have a lot of time that will expire soon, they can inform their employees and adjust scheduled accordingly to be prepared for their absences.

To view a pivot table of all time off balances, organized by time off type, then further organized by how many days and hours are Left and Planned, navigate to Time Off app ‣ Reporting ‣ Balance.

This shows all time off balances in a default pivot table. The employees populate the rows, while the various time off types and balances populate the columns.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/time_off/reporting.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../recruitment.html)|
- [previous](management.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Time off](../time_off.html)»
- [Reporting]()