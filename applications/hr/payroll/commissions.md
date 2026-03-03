> Source: https://www.odoo.com/documentation/19.0/applications/hr/payroll/commissions.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/payroll/commissions.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/payroll/commissions.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/payroll/commissions.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/payroll/commissions.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/payroll/commissions.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/payroll/commissions.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/payroll/commissions.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/payroll/commissions.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/payroll/commissions.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/payroll/commissions.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/payroll/commissions.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/payroll/commissions.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/payroll/commissions.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/payroll/commissions.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/payroll/commissions.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/payroll/commissions.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/payroll/commissions.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/payroll/commissions.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/payroll/commissions.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/payroll/commissions.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](payroll_analysis.html)|
- [previous](pay_runs.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Payroll](../payroll.html)»
- [Commissions]()

# Commissions[](#commissions)

Commissions are payments made to employees that are earned as part of their salary. The payments are awarded after a sale has been made, and the amount depends on how much the sale was. Typically the amount is either a percentage of the sale, or a set commission based on a structure created by the company.

To pay an employee a commission they earned, a separate commission paycheck must be issued to the employee. In Odoo, a commission payslip is referred to as a* warrant payslip*.

## Create warrant payslips[](#create-warrant-payslips)

Warrant payslips are generated directly from the Payslips Batches dashboard, which is accessed by navigating to Payroll app ‣ Payslips ‣ Batches.

First, click the Generate Warrant Payslips button in the top-left corner. Doing so reveals a Generate Warrant Payslips pop-up window, in which the necessary information** must** be filled out.

Set the time frame the commission was earned, in the two fields next to Period. Click into each field, and a calendar pop-up window loads. Navigate to the desired date and click on it to select it.

Using the drop-down menu, select the Department in the corresponding field. When a department is selected, the employees listed for that department appear in the Employee section, below.

If a file is needed for the record, upload a file to the Import File field, such as a sales invoice, using the Upload your file button. Any file type is accepted.

Under the Employee section, enter the individual Commission Amount for each employee in the far-right column. To remove an employee, click the**(trash)icon to remove the line.

Add a new commission by clicking Add a Line, and entering the Employee and the appropriate Commission Amount.

Once all the commissions are properly entered, click the Generate Payslips button to create the warrant payslips in a group, which is reffered to as a* pay run* in Odoo, or click Export to export a CSV file of the commissions.

[Process the pay run](pay_runs.html#payroll-pay-run-process)in the same way as a typical batch to complete the payment process.

See also

[ Commissions](../../sales/sales/commissions.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/payroll/commissions.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](payroll_analysis.html)|
- [previous](pay_runs.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Payroll](../payroll.html)»
- [Commissions]()