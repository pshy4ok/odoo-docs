> Source: https://www.odoo.com/documentation/19.0/applications/hr/payroll/work_entry_analysis.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/payroll/work_entry_analysis.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/payroll/work_entry_analysis.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/payroll/work_entry_analysis.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/payroll/work_entry_analysis.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/payroll/work_entry_analysis.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/payroll/work_entry_analysis.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/payroll/work_entry_analysis.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/payroll/work_entry_analysis.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/payroll/work_entry_analysis.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/payroll/work_entry_analysis.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/payroll/work_entry_analysis.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/payroll/work_entry_analysis.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/payroll/work_entry_analysis.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/payroll/work_entry_analysis.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/payroll/work_entry_analysis.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/payroll/work_entry_analysis.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/payroll/work_entry_analysis.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/payroll/work_entry_analysis.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/payroll/work_entry_analysis.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/payroll/work_entry_analysis.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](payroll_localizations.html)|
- [previous](headcount.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Payroll](../payroll.html)»
- [Work entry analysis]()

# Work entry analysis[](#work-entry-analysis)

The default* Work Entries Analysis* report provides an overview of the validated work entries for the current month. To view this report, navigate to Payroll app ‣ Reporting ‣ Work Entry Analysis.

The work entries appear in a pivot table, with the default filters of Current month: (Month)(Year)and Validated. The various types of[ Work entries](work_entries.html)populate the rows, while the Total values populate the only visible column.

To change the displayed information, click** Total above the main column, revealing a drop-down menu of available metrics. Click on one of the available groupings, and the data is further organized by that selected metric. The default options are Work Entry Type,Employee, and Department. If in a multi-company database, a Company option also appears.

## Work entry analysis comparison[](#work-entry-analysis-comparison)

It is possible to compare the work entries from one time period to a previous time period. To view this comparison, first navigate to Payroll app ‣ Reporting ‣ Work Entry Analysis.

Next, click the**(down arrow)icon in the search bar, revealing a drop-down menu. Under the** Comparison section, click on either Current Month: Previous Period or Current Month: Previous Year.

The report updates and displays the data for the current time period, data for the selected previous time period, as well as the Variation between the two, in a percentage.

Note

 If no work entries for a specific[ work entry type](work_entries.html#payroll-work-entry-types)are logged for the time period, it does** not** appear on the report. That does** not** mean the work entry type does not exist, or is not configured.

Additionally, if the default Current month: (Month)(Year)filter is removed from the search bar, the Comparison column does** not** appear; there must be a time-frame selected to view the Comparison column.

## Use case: overtime report comparison[](#use-case-overtime-report-comparison)

It is possible to alter the* Work Entries Analysis* report to show a comparison of only overtime work entries, grouped by employee, for a specific time period. To view this data, first navigate to the default* Work entry analysis* report by going to Payroll app ‣ Reporting ‣ Work Entry Analysis.

Next, click the**(down arrow)icon in the search bar, revealing a drop-down menu. Under the** Filters column, click Add Custom Filter, and a Add Custom Filter pop-up window appears.

Using the drop-down menu, select Work Entry Type for the first field, leave the middle field as-is (with is in populating the field), and select Overtime Hours for the last field. Click Add, and all other work entry types disappear, and Overtime Hours appear in the sole row.

To compare overtime from the current month to the previous month, to see which month had more overtime logged, click the**(down arrow)icon again in the search bar. Under the** Comparison section, click Current Month: Previous Period. Click away from the drop-down menu to close it.

Now, the report displays the Overtime Hours for the current month and the previous month, along with the Variation, in a percentage.

To view which employees received the most overtime, click** Overtime Hours, revealing a drop-down menu of options. Click Employee, and all employees with overtime work entries for either the current or previous month appears.

In this example, it can be determined that Marc Demo worked the most overtime in August 2024, whereas Beth Evans worked the most overtime hours in September 2024. Additionally,Mitchell Admin had the largest variation change, with a-100%change from August 2024 to September 2024.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/payroll/work_entry_analysis.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](payroll_localizations.html)|
- [previous](headcount.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Payroll](../payroll.html)»
- [Work entry analysis]()