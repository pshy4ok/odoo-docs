> Source: https://www.odoo.com/documentation/19.0/applications/hr/payroll.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/payroll.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/payroll.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/payroll.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/payroll.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/payroll.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/payroll.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/payroll.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/payroll.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/payroll.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/payroll.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/payroll.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/payroll.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/payroll.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/payroll.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/payroll.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/payroll.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/payroll.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/payroll.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/payroll.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/payroll.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](payroll/contracts.html)|
- [previous](fleet/cost_analysis.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Human resources](../hr.html)»
- [Payroll]()

# Payroll[](#payroll)

Odoo’s** Payroll** app is used to calculate employees’ worked time in conjunction with other Odoo apps, such as** Employees**,**Time Off**,**Attendances**, and** Planning**, and create corresponding payslips.

When an employee is hired, they must sign a[ contract](payroll/contracts.html). The contract outlines how the employee is compensated, including the salary structure and rules their pay is calculated from, when they work (their` working schedule`), and what benefits they receive.

Important

 It is critical to install the correct[ country-specific localization](payroll/payroll_localizations.html), as this configures all local and national rules, regulations, and applicable taxes for the selected country.

In addition to the employee contract, any[ salary attachments](payroll/salary_attachments.html)must be configured before running payroll.

When it is time to run payroll according to the business’s schedule (monthly, weekly, bi-weekly, etc.),[payslips](payroll/payslips.html)can be created individually or in[ groups](payroll/pay_runs.html). Odoo calculates when the employees worked based on their[ work entries](payroll/work_entries.html). Work entries are created according to their[ contracts](payroll/contracts.html), based on information from the** Attendances**,**Planning**, or** Timesheets** apps. Any errors with work entries** must** be resolved* before* continuing to process payroll.

After all issues or conflicts are resolved, payslips are[ processed](payroll/payslips.html#payroll-process), and then[ employees are paid](payroll/payslips.html#payroll-pay-employee), either with a wire transfer or a physical check.

Note

 It is possible to pay employees with cash, but this is not recommended.

## Settings[](#settings)

Before running payroll, various settings for the** Payroll** app** must** be configured. Navigate to Payroll app ‣ Configuration ‣ Settings. The various settings for[ accounting](#payroll-accounting),[localizations](#payroll-localizations),[time off](#payroll-time-off), and[ general payroll settings](#payroll-payroll-settings)are specified here.

### Accounting[](#accounting)

Configure the following in the accounting section of the configuration menu:

- 

Payroll Entries: Enable this option to post payroll slips in the** Accounting** app, in a` Salaries` box on the main dashboard.

- 

Payroll SEPA: Enable this option to create SEPA payments.

- 

Batch Account Move Lines: Enable this option to have a single account move line created from all the accounting entries of the same period. This anonymizes accounting entries and disables the creation of individual payments.

### Localizations[](#localizations)

*Localizations* are country-specific settings preconfigured in Odoo at the creation of the database, which account for all taxes, fees, and allowances for that particular country.

The Localization section of the** Payroll** app Settings page includes specific settings that need to be configured for the specific country.

The settings and options shown in this section vary, depending on the[ localization enabled](payroll/payroll_localizations.html)for the database.

Warning

 It is** not** recommended to alter the localization settings, unless specifically required due to special circumstances. For example, a new law is passed that changes basic salary rules, or a company is exempt from specific taxes.

Note

 Odoo can handle multi-company configurations. This is generally done when there is a main company or office location, such as a headquarters, with other offices or branches located either in the country or internationally, that fall under that main company or headquarters. In Odoo, each company, including the headquarters,**must** be set up as its own company or branch using the multi-company method.

Each company can have a different localization setting, since locations can vary worldwide, where rules and laws differ.

For more information on companies, refer to the[ companies](../general/companies.html)documentation, or the[ multi-company](../general/companies/multi_company.html)documentation, which covers how to set up multiple companies.

See also

[ Payroll localizations](payroll/payroll_localizations.html)

### Time off[](#time-off)

Deferred Time Off: If time off is taken* after* payslips are validated, the time off must be applied to the following pay period to avoid cancelling then reprocessing payslips. Select the person responsible for these specific time off situations using the drop-down menu in the Responsible field.

Example

 An employee is paid on the 15th of the month and the last day of the month. Payslips are typically processed one day before.

An employee’s payslip is approved and processed on the 30th, but that same employee took an unexpected sick day on the 31st.

Since the employee was already paid for a regular workday on the 31st, to keep the time off balances correct, the sick day is applied to the 1st of the next month (during the next pay period).

### Payroll[](#payroll-payroll-settings)

The payroll section allows for the installation of a[ payroll localization](payroll/payroll_localizations.html). Click** Choose a Payroll Localization and a Kanban view of all available payroll localizations loads. Click Install on the desired localization to install it. If a localization has been installed, only a Module Info button appears for that specific localization.

Once a localization has been installed, configure the following fields:

- 

Contract Expiration Notice Period: Enter the number of Days before a contract expires, when Odoo notifies the responsible person about the upcoming expiration.

- 

Payslip PDF Display: Enable this option to show the payslip’s PDF when the state is validated.

- 

Work Permit Expiration Notice Period: Enter the number of Days before a work permit expires, when Odoo notifies the responsible person about the upcoming expiration.

- 

YTD Reset Date: Enter the date when the YTD is reset to. By default, this field is set to January 1st.

See also

- 

[ Contracts](payroll/contracts.html)

- 

[Salaries](payroll/salaries.html)

- 

[Work entries](payroll/work_entries.html)

- 

[Working schedules](payroll/working_schedules.html)

- 

[Time off to report](payroll/time_off_to_report.html)

- 

[Salary adjustments](payroll/salary_attachments.html)

- 

[Payslips](payroll/payslips.html)

- 

[Pay runs](payroll/pay_runs.html)

- 

[Commissions](payroll/commissions.html)

- 

[Payroll analysis](payroll/payroll_analysis.html)

- 

[Headcount report](payroll/headcount.html)

- 

[Work entry analysis](payroll/work_entry_analysis.html)

- 

[Payroll localizations](payroll/payroll_localizations.html)

- [Contracts](payroll/contracts.html)
- [Salaries](payroll/salaries.html)
- [Work entries](payroll/work_entries.html)
- [Working schedules](payroll/working_schedules.html)
- [Time off to report](payroll/time_off_to_report.html)
- [Salary adjustments](payroll/salary_attachments.html)
- [Payslips](payroll/payslips.html)
- [Pay runs](payroll/pay_runs.html)
- [Commissions](payroll/commissions.html)
- [Payroll analysis](payroll/payroll_analysis.html)
- [Headcount report](payroll/headcount.html)
- [Work entry analysis](payroll/work_entry_analysis.html)
- [Payroll localizations](payroll/payroll_localizations.html)
  - [Australia](payroll/payroll_localizations/australia.html)
  - [Belgium](payroll/payroll_localizations/belgium.html)
  - [Egypt](payroll/payroll_localizations/egypt.html)
  - [Hong Kong](payroll/payroll_localizations/hong_kong.html)
  - [India](payroll/payroll_localizations/india.html)
  - [Jordan](payroll/payroll_localizations/jordan.html)
  - [Mexico](payroll/payroll_localizations/mexico.html)
  - [Saudi Arabia](payroll/payroll_localizations/saudi_arabia.html)
  - [Türkiye](payroll/payroll_localizations/turkey.html)
  - [United Arab Emirates](payroll/payroll_localizations/united_arab_emirates.html)
  - [United States](payroll/payroll_localizations/united_states.html)
  - [Employment Hero Payroll](payroll/payroll_localizations/employment_hero.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/payroll.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](payroll/contracts.html)|
- [previous](fleet/cost_analysis.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Human resources](../hr.html)»
- [Payroll]()