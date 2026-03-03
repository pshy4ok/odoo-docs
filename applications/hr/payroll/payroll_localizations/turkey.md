> Source: https://www.odoo.com/documentation/19.0/applications/hr/payroll/payroll_localizations/turkey.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/payroll/payroll_localizations/turkey.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/payroll/payroll_localizations/turkey.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/payroll/payroll_localizations/turkey.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/payroll/payroll_localizations/turkey.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/payroll/payroll_localizations/turkey.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/payroll/payroll_localizations/turkey.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/payroll/payroll_localizations/turkey.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/payroll/payroll_localizations/turkey.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/payroll/payroll_localizations/turkey.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/payroll/payroll_localizations/turkey.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/payroll/payroll_localizations/turkey.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/payroll/payroll_localizations/turkey.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/payroll/payroll_localizations/turkey.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/payroll/payroll_localizations/turkey.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/payroll/payroll_localizations/turkey.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/payroll/payroll_localizations/turkey.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/payroll/payroll_localizations/turkey.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/payroll/payroll_localizations/turkey.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/payroll/payroll_localizations/turkey.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/payroll/payroll_localizations/turkey.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](united_arab_emirates.html)|
- [previous](saudi_arabia.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Human resources](../../../hr.html)»
- [Payroll](../../payroll.html)»
- [Payroll localizations](../payroll_localizations.html)»
- [Türkiye]()

# Türkiye[](#turkiye)

The Türkiye payroll localization covers salary computations for employees, including both employee and employer payroll taxes. It accounts for federal and state regulations.

Before configuring the Türkiye localization, refer to the general[ payroll](../../payroll.html)documentation, which includes the basic information for all localizations, as well as all universal settings and fields.

## Apps & modules[](#apps-modules)

[Install](../../../general/apps_modules.html#general-install)the following modules to get all the features of the Türkiye payroll localization:
 | 

Name
 | 

 Technical name
 | 

 Dependencies
 | 

 Description
 | 

 Türkiye - Payroll
 | 

` l10n_tr_hr_payroll`
 | 
- 

 hr_payroll
 | 

 Includes all salary rules, leave logic, and compensation rules compliant with Türkiye labor laws.
 | 

Türkiye - Payroll with Accounting
 | 

` l10n_tr_hr_payroll_account`
 | 
- 

 hr_payroll_account

- 

 l10n_tr_hr_payroll_account

- 

 l10n_tr_hr_payroll
 | 

 Links payroll and accounting by creating journal entries (per payslip if needed) to record payroll in the company’s books.

## General configurations[](#general-configurations)

First, the company must be configured. Navigate to Settings app ‣ Users & Companies ‣ Companies. From the list, select the desired company, and configure the following fields:

- 

Company Name: Enter the business name in this field.

- 

Address: Complete the full address, including the City,State,ZIP, and Country.

- 

Tax ID: Enter the company’s tax ID.

- 

Company ID: Enter the business’s ID number.

- 

Currency: By default,TRY is selected. If not, select TRY from the drop-down menu.

- 

Phone: Enter the company phone number.

- 

Email: Enter the email used for general contact information.

## Employees[](#employees)

Every employee being paid must have their employee profiles configured for the Türkiye payroll localization. Additional fields are present after configuring the database for Türkiye.

To update an employee form, open the Employees app and click on the desired employee record. On the employee form, configure the required fields in the related tabs.

### Work tab[](#work-tab)

Enter the Work Address for the employee in the Location section of the Work tab.

### Personal tab[](#personal-tab)

Ensure the employee has a minimum of one[ trusted bank account](../../employees/new_employee.html#employees-private-contact)listed in the Bank Accounts field in the Private Contact section.

These accounts are used to pay the employee. Payroll** cannot** be processed for employees without a* trusted*[ bank account](../../employees/new_employee.html#employees-private-contact). If no trusted bank account is set, a warning appears on the** Payroll** dashboard and an error occurs when attempting to run payroll.

### Payroll tab[](#payroll-tab)

#### Contract overview section[](#contract-overview-section)

This section holds information that drives salary calculations. Ensure the following fields are configured:

- 

Contract: Ensure a contract start date is entered in the first field.

- 

Wage Type: Select how the employee is paid.

  - 

Select Fixed Wage for salaried employees who receive the same amount each pay period.

  - 

Select Hourly Wage for employees paid based on hours worked.

Tip

 Set a default Wage Type in the salary[ Structure Type](../salaries.html#payroll-structure-types)to configure employees in bulk. If needed, the default can be overridden on individual employee records if exceptions are needed.

- 

Net to Gross: Leave this box unchecked if the gross salary is based on a fixed gross and a dynamically computed net (Gross to Net). Activate this option if the gross salary is based on a fixed net and a dynamically computed gross (Net to Gross).

- 

Wage: If Net to Gross is unchecked, this field displays Wage. If it is checked, this field displays Net Wage. Enter the monthly amount earned by the employee.

- 

Employee Type: May affect the working hours for the employee.

- 

Contract Type: Determines how the employee is paid and classified, such as Permanent,Temporary, or Student.

- 

Pay Category: Select Türkiye: Employee for this field. This defines when the employee is paid, their default working schedule, and the work entry type it applies to.

#### Schedule section[](#schedule-section)

- 

Work Entry Source: Defines how[ work entries](../work_entries.html)are generated for payroll during the specified pay period. The options are:

  - 

Working Schedule: Based on the employee’s assigned[ working schedule](../../employees/new_employee.html#employees-schedule)(e.g., 40 hours per week).

  - 

Attendances: Based on[ approved checked-in hours](../../attendances/management.html)in the** Attendances** app.

  - 

Planning: Based on[ scheduled shifts](../../../services/planning.html#planning-shifts)in the** Planning** app.

- 

Working Hours: Using the drop-down menu, select the default work schedule. This is particularly important for employees available to receive overtime pay (typically hourly employees, not salaried).

## Payroll configuration[](#payroll-configuration)

Several sections within the** Payroll** app install a Salary Structure, Structure Type, Rules, and Parameters specific to Türkiye.

### Salary structures & structure types[](#salary-structures-structure-types)

When the** l10n_tr_payroll** module is[ installed](#payroll-turkey-apps), a new Salary Structure gets installed,Türkiye: Regular Pay. This structure includes one Structure Type,Türkiye: Employee.

The Salary Structure contains all the individual[ salary rules](#payroll-turkey-rules)that informs the** Payroll** app how to calculate employee payslips.

### Salary rules[](#salary-rules)

To view the salary rules that inform the salary structure what to do, navigate to Payroll app ‣ Configuration ‣ Structures and expand the Türkiye: Employee group to reveal the Türkiye: Monthly Pay structure type. Click Türkiye: Monthly Pay to view the detailed salary rules.

Each rule defines how pay is calculated, taking into account factors such as commissions, bonuses, taxes, and insurance.

### Rule parameters[](#rule-parameters)

Some calculations require specific rates associated with them, or wage caps.*Rules Parameters* are capable of listing a value, either a percentage or a fixed amount, to reference in the salary rules.

Most rules pull information stored in the parameters module to get the rate of the rule (a percentage) and the cap (a monetary amount).

To view rule parameters, navigate to Payroll app ‣ Configuration ‣ Rule Parameters. Here, all rule parameters are displayed with their linked Salary Rules, which can be accessed. Review the parameters associated with a rule by looking for the Name of the rule, and make any edits as needed.

Ensure the following rules parameters are up to date with current rules and regulations:

- 

Türkiye Minimum Wage

- 

 Türkiye SSI Base Amount Ceiling

- 

 Türkiye Tax Exemption Amount

- 

 Türkiye Stamp Tax Percentage

- 

 Türkiye Tax Bracket Rates

- 

 Türkiye SSI Company Contribution

 Example

 The minimum wage is updated, and is different from the one added by default in Odoo. To update this, navigate to Payroll app ‣ Configuration ‣ Rule Parameters, then click the rule parameter Türkiye Minimum Wage. Click Add a line and add the new Parameter Value(minimum wage), and reference the date the change goes into effect.

Important

 Odoo adds updated rule parameters for the current calendar year. It is** not** recommended to edit rule parameters** unless a parameter has changed**, and is different from the rule parameters created by Odoo. Check with all local and national regulations* before* making any changes to rule parameters.

## Türkiye taxes[](#turkiye-taxes)

The following sections explain in detail the various employer and employee taxes specific to Türkiye.

### Social insurance[](#social-insurance)

Social insurance rules calculate the contribution amounts that are to be paid by the employer and employee to the SSI. This is** only** available for Türkiye employees.

Social insurance consists of two main categories:

- 

**Social Insurance**: Employers contribute 15% of their employee’s salaries to the SSI, while employees contribute 14% of their salaries, which is deducted from their payslips.

- 

**Unemployment Insurance**: Employers contribute 2% of their employee’s salaries to the SSI, while employees contribute 1% of their salary, which is deducted from their payslips.

Important

 Employer and employee contributions for both categories are calculated according to a salary maximum that is revised each year. Therefore, it is necessary to check the corresponding[ rule parameters](#payroll-turkey-rule-parameters)to ensure all taxes are current.

### Income tax[](#income-tax)

Employees in Türkiye are subject to a progressive income tax system, where tax rates increase with higher annual income levels.

To calculate the deductible tax amount for the current month, the following is done:

- 

**Compute year-to-date gross amount**: This serves as the base amount for calculating the employee’s taxable salary.

- 

**Determine year-to-date taxable amount**: The taxable amount is compared to progressive tax brackets to compute the year-to-date tax amount due.

- 

**Subtract prior month’s tax**: The amount taxed in previous months is subtracted from the year-to-date tax to obtain the pre-exemption tax amount due for the current month.

- 

**Deduct exemption amount**: The exemption amount is deducted from the pre-exemption tax to determine the final tax due amount post-exemptions.

#### Tax brackets[](#tax-brackets)

As of 2025, and depending on the annual income of the employee, the following rates apply:
 | 

Taxable Bracket
 | 

 Range
 | 

 15%
 | 

0.00 - 158,000.00
 | 

 20%
 | 

158,000.00 - 330,000.00
 | 

 27%
 | 

330,000.00 - 800,000.00
 | 

 35%
 | 

800,000.00 - 4,300,000.00
 | 

 40%
 | 

above 4,300,000.00

 Note

 Tax brackets are applied progressively. This means each portion of an employee’s income is taxed at its respective rate within each bracket, rather than their entire income being taxed at the highest rate they fall into.

Important

 Turkish employees benefit from a monthly personal income tax** exemption**, which is adjusted each year. For 2025, the exemption amount is TRY 3,315.70 per month, from January through July.

#### Stamp Tax[](#stamp-tax)

Stamp tax is applied to gross salary payments in Türkiye. The standard rate is 0.759% (i.e. 7.59 per thousand), which is withheld from the employee’s gross wage and remitted to the tax authority GIB by the employer.

The base amount for the stamp tax is the total gross salary amount (including bonuses or extras).

Important

 Turkish employees receive a personal stamp tax** exemption**, the value of which is updated annually. As of 2025, the exemption amount is TRY 197.38 per month, from January through July. This applies to gross earnings up to the legal minimum wage level before calculating stamp tax.

### Net to gross[](#net-to-gross)

On an employee record, if the option Net to Gross is enabled in the[ contract section](#payroll-turkey-contract)of the payroll tab, the net salary is fixed, and specified in the Net Wage field, while the gross wage is recalculated each month, and increases throughout the year.

The gross wage is what tax calculations are based on, so for these employees, the monthly* net* wage does** not** change, but the monthly* gross* amount is recalculated each month, changing the taxes with it.

In this scenario, the least amount of taxes are paid in the beginning of the year, and taxes increase as the year progresses.

Example

 On January 31st, an employee’s year-to-date total income is ₺10,000. The income tax is calculated based on the ₺10,000, which in this example is ₺800. In February, the employee’s year-to-date gross is ₺20,000, and the taxes are calculated based on that figure, for a total of ₺2,000.

Since the employee already paid ₺800 in January, the taxes due for February are ₺1,200 because the employee already paid ₺800 toward that total (₺2,000 - ₺800 = ₺1,200).

### Gross to net[](#gross-to-net)

On an employee record, if the option Net to Gross is** not** enabled in the[ contract section](#payroll-turkey-contract)of the payroll tab, the gross salary is calculated based on the Wage field.

The gross wage then has all the salary rules computed, to determine the* net* wage. The taxes are then computed based on the gross wage. In this scenario, unlike with net to gross, taxes are more consistent and do not change that much, from month to month.

Note

 The gross from net calculation depends on the salary rules defined in the Türkiye: Monthly Pay salary structure. Changes made to those rules affect the computed amount.

## Run Türkiye payroll[](#run-turkiye-payroll)

Before running payroll, the payroll officer must validate employee[ work entries](../work_entries.html)to confirm pay accuracy and catch errors. This includes checking that all time off is approved and any overtime is appropriate.

Work entries sync based on the employee’s[ contract](../contracts.html)configuration. Odoo pulls from the assigned working schedule, attendance records, planning schedule, and approved time off.

Any[ discrepancies or conflicts](../work_entries.html#payroll-conflicts)must be resolved, then the work entries can be[ regenerated](../work_entries.html#payroll-regenerate-work-entries).

Once everything is correct, draft payslips can be[ created individually](../payslips.html#payroll-process)or in[ groups](../pay_runs.html), referred to in the** Payroll** app as* Pay Runs*.

Note

 To cut down on the payroll officer’s time, it is typical to process payslips in batches, either by wage type (fixed salary vs hourly), pay schedule (weekly, bi-weekly, monthly, etc.), department (direct cost vs. administration), or any other grouping that best suits the company.

The process of running payroll includes different actions that need to be executed to ensure that the amount withheld from payroll taxes is correct, the amount that the employee receives as their net salary is correct, and the computation of hours worked reflects the employee’s actual hours worked, among others.

When running a payroll batch, check that the period, company, and employees included are correct* before* starting to analyze or validate the data.

Once the payslips are drafted, review them for accuracy. Check the Worked Days & Inputs tab, and ensure the listed worked time is correct, as well as any other inputs. Add any missing inputs, such as commissions, tips, reimbursements, that are missing.

Next, check the various totals (gross pay, employee taxes, benefits, employer taxes, net salaries), then click Compute Sheet to update the salary calculations, if there were edits. If everything is correct, click Validate.

### Accounting check[](#accounting-check)

The accounting process when running payroll has two components:[creating journal entries](#payroll-journal-tr)and[ registering payments](#payroll-register-tr).

#### Journal entry creation[](#journal-entry-creation)

After payslips are confirmed and validated, journal entries are posted either individually, or in a batch. The journal entry is created first as a draft.

Important

 It must be decided if journal entries are done individually or in batches* before* running payroll.

### Register Payments[](#register-payments)

After the[ journal entries](#payroll-journal-tr)are validated, Odoo can generate payments.

Important

 To generate payments from payslips, employees** must** have a* trusted* bank account. If the employee’s bank account is* not* marked as` trusted`, payments** cannot** be generated through Odoo.

Payments can be Grouped by Partner if there is a partner associated with a salary rule.

### Close Payroll[](#close-payroll)

If there are no errors, payroll is completed for the pay period.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/payroll/payroll_localizations/turkey.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](united_arab_emirates.html)|
- [previous](saudi_arabia.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Human resources](../../../hr.html)»
- [Payroll](../../payroll.html)»
- [Payroll localizations](../payroll_localizations.html)»
- [Türkiye]()