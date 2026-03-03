> Source: https://www.odoo.com/documentation/19.0/applications/hr/payroll/time_off_to_report.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/payroll/time_off_to_report.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/payroll/time_off_to_report.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/payroll/time_off_to_report.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/payroll/time_off_to_report.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/payroll/time_off_to_report.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/payroll/time_off_to_report.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/payroll/time_off_to_report.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/payroll/time_off_to_report.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/payroll/time_off_to_report.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/payroll/time_off_to_report.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/payroll/time_off_to_report.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/payroll/time_off_to_report.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/payroll/time_off_to_report.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/payroll/time_off_to_report.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/payroll/time_off_to_report.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/payroll/time_off_to_report.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/payroll/time_off_to_report.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/payroll/time_off_to_report.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/payroll/time_off_to_report.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/payroll/time_off_to_report.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](salary_attachments.html)|
- [previous](working_schedules.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Payroll](../payroll.html)»
- [Time off to report]()

# Time off to report[](#time-off-to-report)

Payroll is often processed a few days before the end of a pay period, so that employees can be paid in a timely manner. When work schedules are predictable, this method often works. However, sometimes employees take time off unexpectedly, especially sick time. When this occurs, there can be discrepancies in payroll that must be addressed.

Example

 The payroll department for a medium-sized company processes paychecks every two weeks, on Wednesdays. Each employee is paid on the Friday after.

One employee is sick on the last Thursday and Friday of the two-week pay period. Since they have automatically generated work entries based on their working schedule, and payroll is processed on Wednesdays, the paycheck they receive incorrectly states that they were paid for a regular work day for all ten days of the two-week pay period.

Instead of cancelling the paycheck and reissuing it, causing delays for the employee and more work for the payroll department, Odoo allows for the deferral of the time off taken, to the following pay period.

This ensures all time off balances are correct, and the employee is properly compensated for their time.

## Time off dashboard[](#time-off-dashboard)

When time off requests are submitted for a time period that was already processed on a payslip, the time off requests appear in the* Time Off* page of the** Payroll** app. To access this, navigate to Payroll app ‣ Work Entries ‣ Time Off to Report.

The Time Off page default filter is To Defer, and displays all requests with a Payslip State of To defer to next payslip. This is because the employee was* already paid* for that time as worked time, and it was logged as regular time spent at work.

## Defer multiple time off entries[](#defer-multiple-time-off-entries)

In order to keep the employee’s time off balances correct, the time off request** must** be applied to the following pay period. This not only ensures time off request balances are current, it also eliminates the need to redo work entries, cancel paychecks, and reissue paychecks.

To select the work entries to defer, tick the box to the left of the work entry line on the[ Time Off page](#payroll-time-off-dashboard). To select all work entries in the list, tick the box to the left of the Employee column title, at the top of the list.

Once any work entry is selected, two buttons appear at the top of the report: a(#) selected button, and an** Actions button. The(#) selected button indicates how many entries are currently selected.

When all the desired work entries are selected, click the** Actions button, and a menu appears with several choices. Click Defer to Next Month in the list, and all selected entries are deferred to the following month.

## Defer individual time off entries[](#defer-individual-time-off-entries)

Time off requests appearing on the[ Time Off page](#payroll-time-off-dashboard)can be deferred individually. Click on an individual time off request, and the details for that request load.

The specific details for the time off request appear on the left-hand side, and all of the employee’s submitted time off requests appear on the right-hand side (including the request in the details on the left-hand side).

To defer the time off request to the next payslip, click the Report to Next Month button in the upper-left corner. Once processed, the Report to Next Month button disappears, and the Payslip State changes from To defer to next payslip to Computed in Current Payslip.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/payroll/time_off_to_report.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](salary_attachments.html)|
- [previous](working_schedules.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Payroll](../payroll.html)»
- [Time off to report]()