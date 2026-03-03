> Source: https://www.odoo.com/documentation/19.0/applications/hr/payroll/payroll_localizations/india.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/payroll/payroll_localizations/india.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/payroll/payroll_localizations/india.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/payroll/payroll_localizations/india.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/payroll/payroll_localizations/india.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/payroll/payroll_localizations/india.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/payroll/payroll_localizations/india.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/payroll/payroll_localizations/india.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/payroll/payroll_localizations/india.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/payroll/payroll_localizations/india.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/payroll/payroll_localizations/india.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/payroll/payroll_localizations/india.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/payroll/payroll_localizations/india.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/payroll/payroll_localizations/india.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/payroll/payroll_localizations/india.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/payroll/payroll_localizations/india.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/payroll/payroll_localizations/india.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/payroll/payroll_localizations/india.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/payroll/payroll_localizations/india.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/payroll/payroll_localizations/india.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/payroll/payroll_localizations/india.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](jordan.html)|
- [previous](hong_kong.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Human resources](../../../hr.html)»
- [Payroll](../../payroll.html)»
- [Payroll localizations](../payroll_localizations.html)»
- [India]()

# India[](#india)

**Indian Payroll Localization** provides the complete Indian salary structure, including allowances, deductions, statutory compliance, and employee benefits. It automatically calculates and deducts contributions for both employees and employers, ensuring full compliance with Indian labor and taxation laws.

Before configuring the Indian localization, refer to the general[ payroll](../../payroll.html)documentation, which includes the basic information for all localizations, as well as all universal settings and fields.

## Apps & Modules[](#apps-modules)

[Install](../../../general/apps_modules.html#general-install)the following modules to get all the features of the Indian payroll localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 India - Payroll
 | 

` l10n_in_hr_payroll`
 | 

 Provides the statutory salary structure, allowances, deductions, and compliance rules for Indian payroll.
 | 

India - Payroll with Accounting
 | 

` l10n_in_hr_payroll_account`
 | 

 Adds accounting entries and mappings for payslips generated with the Indian localization.
 | 

India - Time Off
 | 

` l10n_in_hr_holidays`
 | 

 Adds India-specific leave policies, including sandwich leave and optional holidays.

See also

[ Configure the Indian fiscal localization](../../../finance/fiscal_localizations/india.html)

## General Configurations[](#general-configurations)

First, the company must be configured. Navigate to Settings app ‣ Users & Companies ‣ Companies. From the list, select the desired company, and configure the following fields:

- 

Company Name: Enter the business name in this field.

- 

Address: Complete the full address, including the City, State, Zip Code, and Country.

Important

 The state selected in the company’s address is associated as the work address by default for the employee, and the one used to calculate payroll taxes.

- 

GSTIN: Enter a 15-digit tax identification number required for GST-registered businesses in India.

- 

PAN: Enter a 10-character alphanumeric ID issued by the Income Tax Department for tax reporting.

- 

Company ID: Enter the business’s state ID number.

- 

Currency: By default, INR is selected. If not, select INR from the drop-down menu.

- 

UPI Id: Enter a virtual payment address used for receiving digital payments through India’s UPI system.

- 

Phone: Enter the company phone number.

- 

Email: Enter the email used for general contact information.

Next, configure the payroll settings for the Indian payroll localization. Navigate to Payroll app ‣ Configuration ‣ Settings, and enable the following options that apply to the company:

- 

[Employee Provident Fund](#payroll-epf): Enter your EPF Employer ID (alphanumeric code issued by the EPFO) to enable automatic PF deductions and contributions. Enabling this will activate the** Provident Fund (PF) contribution** section in employee payroll setting and contract template.

- 

[Professional Tax](#payroll-pt): Enter your state-issued PT registration number (usually numeric/alphanumeric) to allow salary-based professional tax deduction. Enabling this will activate the** Professional Tax slab** field under the** Tax Deductions** section in employee payroll setting and contract template.

- 

[Employee State Insurance](#payroll-esic): Enter your ESIC Employer Code/IP Number (10-digit numeric ID provided by ESIC) to process mandatory medical insurance contributions. Enabling this will activate the** ESIC (Employee State Insurance)**section in employee payroll setting and contract template.

- 

[Labour Welfare Fund](#payroll-lwf): Enter your LWF Establishment/Identification Number (state-issued numeric/alphanumeric ID) to deduct and remit statutory welfare fund contributions. Enabling this will activate the** Labour Welfare Fund (LWF)**section in employee payroll setting and contract template.

## Employees[](#employees)

Create the[ employee](../../employees/new_employee.html)record before configuring the salary package in the[ contract](../contracts.html).

Employee contracts serve as the foundation for payroll calculations, with the salary structure covering allowances, deductions, and statutory compliances configured directly within the contract.

### Personal Tab[](#personal-tab)

Configure the following information in the employee’s Personal Information section:

- 

UAN: A 12-digit unique identifier issued by the EPFO for each employee; it links all PF accounts across different employers and is used for tracking PF contributions, withdrawals, and transfers.

- 

ESIC Number: A 17-digit unique Insurance Number assigned to an employee under the Employee State Insurance Corporation; used to provide access to medical benefits, insurance coverage, and compliance under the ESI scheme.

- 

PAN: A 10-character alphanumeric identifier issued by the Income Tax Department; used for income-tax reporting, verifying employee identity, and ensuring correct TDS processing.

- 

LWF Account Number: A state-specific employee Labour Welfare Fund ID; used to record employee-level contributions toward the Labour Welfare Fund, enabling welfare-related statutory compliance.

### Payroll Tab[](#payroll-tab)

#### Statutory compliance[](#statutory-compliance)

##### Provident Fund (PF) Contribution[](#provident-fund-pf-contribution)

The** EPF** is a retirement benefit scheme for employees, where both the employer and employee contribute a fixed percentage of the employee’s salary each month.
The Provident Fund (PF) configuration option in Indian Payroll allows you to choose whether to:
- 

Cap Basic at ₹15,000 (as per EPF statutory rule), or

- 

 Calculate PF on the actual Basic (prorated wage) without cap.

See also

 More information about[ Employees’ Provident Fund Organisation (EPFO)](https://www.epfindia.gov.in/site_en/index.php)

##### Tax Deductions[](#tax-deductions)

Tax Deductions allow companies to define statutory and employer-specific tax deductions, such as Professional Tax and TDS, which are automatically applied during payslip computation.

- 

Tax deductions are statutory or company-defined amounts subtracted from an employee’s salary to comply with income tax and state tax regulations.

- 

The** Professional Tax** is a state-level tax levied on employees’ income.

- 

The system reads the employee’s income and state from the contract and automatically applies the correct PT slab rate when generating payslips.

See also

 More information about[ Professional Tax](https://cleartax.in/s/professional-tax)

##### Employee State Insurance (ESIC)[](#employee-state-insurance-esic)

The** ESIC** is a social security scheme that provides medical and cash benefits to employees and their families.

Both employer and employee contributions are automatically calculated as a percentage of the wage.

See also

 More information about[ Employees’ State Insurance Corporation (ESIC)](https://esic.gov.in/)

##### Labour Welfare Fund (LWF)[](#labour-welfare-fund-lwf)

The** Labour Welfare Fund (LWF)**is a statutory compliance aimed at the welfare of workers, managed by state-specific Labour Welfare Boards.

Fixed contributions for both employer and employee can be defined.

See also

 More information about[ Labour Welfare Fund (LWF)](https://cleartax.in/s/labour-welfare-fund)

#### Salary benefits[](#salary-benefits)

Salary benefits such as phone and internet subscriptions, meal vouchers, company transport, and medical insurance can be configured in employee contracts as allowances or benefits, and they will be automatically reflected in the employee’s payslip.

Configure the** Benefits** and** Insurance Benefits** sections on the contract, then set the monthly contribution amounts for each benefit. Typical examples include:

- 

**Benefits**: Phone subscription, internet subscription, meal vouchers, company transport, and similar allowances.

- 

**Insurance Benefits**: Medical insurance, insured spouse, insured first child, insured second child, etc.

#### Other Deductions[](#other-deductions)

Other Deductions include statutory items such as Gratuity.

Gratuity is a statutory employer contribution calculated as a percentage of the employee’s wage, accrued monthly as part of end-of-service benefits.

## Configure salary from contract template[](#configure-salary-from-contract-template)

Configure the Employee Salary page to automatically load and display details based on the default contract template.

When creating a new employee, load the default contract template in the Employee Payroll tab to configure a predefined salary package automatically.

The contract template defines the salary structure and includes all applicable salary components, statutory compliances, and benefits.

To configure the contract template go to Payroll app ‣ Configuration ‣ Contract Templates, create or open an existing contract template, then In the contract template, configure the salary package for the applicant/employee, including the** Salary components**,**Statutory compliances**,**Benefits** and** Insurance Benefits** described above.

## Time off Configuration[](#time-off-configuration)

The Indian Localization for Time Off includes specific leave management features designed for Indian organizations, such as[ Sandwich Leave](#payroll-in-sandwich)and[ Optional Holidays](#payroll-in-optional).

Install the India - Time Off application to enable these policies.

See also

[ About Time Off](../../time_off.html)

### Sandwich leave[](#sandwich-leave)

A* sandwich Leave* is a time off policy where weekends and public holidays falling between two applied leave days are also counted as time off. To enable this on a[ time off types](../../time_off.html#time-off-time-off-types)navigate to Time Off app ‣ Configuration ‣ Time Off Types, and click the desired time off type to enable this feature on. Tick the checkbox next to Sandwich Leave in the Configuration section of the Time Off Type form.

Example

 An employee applies for leave on Friday November 28th and Monday December 1st. Both Saturday November 29th and Sunday November 30th (the weekend) are also counted as time off, making the total time off requested** four** days* not*** two** days.

### Optional holidays[](#optional-holidays)

Optional Holidays, also called* Flexible Holidays* are special holidays assigned to specific calendar dates, such as regional or religious holidays. Employees may apply for leave only on these defined dates.

If an employee attempts to request leave on any other date, a validation error will be raised.

To enable this on a[ time off types](../../time_off.html#time-off-time-off-types)navigate to Time Off app ‣ Configuration ‣ Time Off Types, and create a new time off type or open an existing one, Tick the checkbox next to Limited to Optional Holiday in the Configuration section of the Time Off Type form. Then, go to Time Off app ‣ Configuration ‣ Optional Holidays. Create new optional holidays by assigning them to specific calendar dates The optional holiday can be seen on the dashboard

 Employees can request these leave types, but only on the configured optional (flexible) holiday dates.

## Payroll configuration[](#payroll-configuration)

When the** l10n_in_hr_payroll** module is[ installed](#payroll-indian-apps), a new salary structure for India is added:India: Regular Pay under the India: Employee Pay structure type.

The salary structure contains all salary rules needed to calculate wages, statutory salary structure, allowances, deductions, and compliance rules.

### Salary rules[](#salary-rules)

The salary rules control how each allowance, deduction, benefit, and statutory compliances is calculated.

To view the salary rules, navigate to Payroll app ‣ Configuration ‣ Structures. Click on India: Employee Pay to expand it, and then click India: Regular Pay.

### Rule parameters[](#rule-parameters)

Certain payroll calculations require specific rates or wage caps, and Rule Parameters provide values either as percentages or fixed amounts that can be referenced in salary rules.

Rule parameters can be accessed via Payroll app ‣ Configuration ‣ Rule Parameters. All the Rule parameters will be listed here with the associated salary rules.

Rule parameters are used by salary rules for statutory calculations, ensuring that payslips stay compliant with national and state-level regulations.

Important

 Odoo updates rule parameters as needed. It is recommended** not to modify** rule parameters unless there is an official change in national or state regulations.

## Run India Payroll[](#run-india-payroll)

Before running payroll, the payroll officer must validate employee[ work entries](../work_entries.html)to confirm pay accuracy and catch any errors. This includes ensuring that all time off is approved, any overtime is appropriate.

Work entries are synchronized based on the employee’s[ contract](../contracts.html)configuration. Odoo pulls from the assigned working schedule, attendance records, planning schedule, and approved time off.

Any[ discrepancies or conflicts](../work_entries.html#payroll-conflicts)must be resolved, then the work entries can be[ regenerated](../work_entries.html#payroll-regenerate-work-entries).

Once everything is correct, draft payslips can be[ created individually](../payslips.html#payroll-process)or in[ groups](../pay_runs.html), referred to in the Payroll app as Pay Runs.

Note

 To cut down on the payroll officer’s time, it is typical to process payslips in batches, either by wage type (fixed salary vs hourly), pay schedule (weekly, bi-weekly, monthly, etc.), department (direct cost vs. administration), or any other grouping that best suits the company.

The process of running payroll includes different actions that need to be executed to ensure that the amount withheld from payroll taxes is correct, the amount that the employee receives as their net salary is correct, and the computation of hours worked reflects the employee’s actual hours worked, among others.

When running a payroll batch, check that the period, company, and employees included are correct* before* starting to analyze or validate the data.

Once the payslips are drafted, review them for accuracy. Check the Worked Days & Inputs tab, and ensure the listed worked time is correct, as well as any other inputs. Add any missing inputs, such as commissions, tips, reimbursements, that are missing.

Next, check the various totals (gross pay, employee taxes, benefits, employer taxes, net salaries), then click Compute Sheet to update the salary calculations, if there were edits. If everything is correct, click Validate.

### Accounting check[](#accounting-check)

The accounting process when running payroll has two components:[creating journal entries](#payroll-in-journal), and[ registering payments](#payroll-in-register).

#### Journal entry creation[](#journal-entry-creation)

After payslips are confirmed and validated, journal entries are posted either individually, or in a batch. The journal entry is created first as a draft.

Important

 It must be decided if journal entries are done individually or in batches* before* running payroll.

Six accounts from the India CoA are included with the India payroll localization:

- 

`210100 Salary Expense`: Records the gross salary expense for employees, including the basic pay and any earnings not allocated to specific allowance accounts. This account captures the main salary cost for financial reporting.

- 

`300001 House Rent Allowance Expense`: Records the portion of salary paid as House Rent Allowance. Used to track HRA separately for statutory reporting and tax computation purposes.

- 

`300002 Standard Allowance Expense`: Records recurring allowances that are part of the salary package but do not fall under special categories like HRA or performance bonus. Examples include transport or utility allowances.

- 

`300005 Performance Bonus`: Records discretionary or performance-linked bonuses paid to employees. This account helps separate one-time or variable incentive costs from regular salary expenses.

- 

`300011 Leave Travel Allowance Expense`: Tracks Leave Travel Allowance paid to employees. LTA is often partially tax-exempt under Indian Income Tax rules, so tracking it separately is important for compliance.

- 

`300004 Fixed Allowance Expense`: Records fixed, recurring allowances paid to employees such as meal allowances, special duty allowances, or any other structured component of the salary.

Note

 The CoA configuration is set up by default when a company is located in India. The account codes and names can be customized to match the company’s salary structure and reporting requirements. If a salary rule (used in a salary structure) does not have an associated CoA account, Odoo will use the default account` Salary Expense` to create the journal entry, regardless of the type of move.

Once the journal entry draft appears correct, post the journal entries.

### Register Payments[](#register-payments)

After the[ journal entries](#payroll-in-journal)are validated, Odoo can generate payments.

Payments can be Grouped by Partner if there is a partner associated with a salary rule.

### Close Payroll[](#close-payroll)

If there are no errors, payroll is completed for the pay period.

## Understanding the Indian Payslip[](#understanding-the-indian-payslip)

This payslip provides detailed information on allowances, deductions, compliance requirements, and benefits. It helps employees understand how their salary is calculated, the statutory and organizational deductions applied, and the benefits they are entitled to, ensuring transparency and trust in the payroll process.

See also

[ Create a Payslip](../payslips.html)

## Payroll reports[](#payroll-reports)

The Indian payroll localization includes payslip-related reports and statutory compliance reports, including:

- 

[Salary Register](#payroll-in-salary-register)

- 

[EPF Report](#payroll-in-epf-report)

- 

[ESI Report](#payroll-in-esi-report)

- 

[Labour Wlefare Fund Report](#payroll-in-lwf-report)

- 

[Salary Statement Report](#payroll-in-salary-statement-report)

- 

[Yearly Salary by Employee](#payroll-in-yearly-salary-report)

### Salary Register[](#salary-register)

The Register report provides a detailed month-wise record of salaries paid to employees. This includes allowances, tax compliance, deductions, and benefits for each employee. Employers can use this report to track payroll expenditures and employee earnings.

To generate the report, navigate to Payroll app ‣ Reporting ‣ Salary Register. A Salary Register pop-up window will appear. Set the Start Date and End Date, select a specific Salary Structure to filter them by the Salary Structure (otherwise all employees are included), and choose the desired Payslip Status(Paid,Done, or both) to filter the payslips. Once the filters are set, click Export XLSX to download the salary register report.

### EPF Report[](#epf-report)

The EPF report lists the contributions made by both employer and employee toward the Provident Fund. It includes the employee’s EPF number, contribution amounts, and employer matching contributions, ensuring compliance with the Employees’ Provident Funds and Miscellaneous Provisions Act, 1952.

To generate the report, navigate to Payroll app ‣ Reporting ‣ EPF Report. Click on New, set desired Year and Month and click on Export XLSX File.

### ESI Report[](#esi-report)

The ESI report details the contributions made toward the ESI scheme. It provides both employer and employee contribution amounts, along with the employee’s ESI number, which is required for statutory filing with the Employee State Insurance Corporation.

To generate the report, navigate to Payroll app ‣ Reporting ‣ ESI Report. Click on New, set desired Year and Month, Select the Report type as per the need and click on Export XLSX File.

### Labour Welfare Fund (LWF) Report[](#labour-welfare-fund-lwf-report)

This report covers the contributions made toward the Labour Welfare Fund (LWF) by both employer and employee. It tracks the deduction amounts and helps ensure compliance with state-level welfare fund requirements.

To generate the report, navigate to Payroll app ‣ Reporting ‣ Labour Welfare Fund Report. A Labour Welfare Fund Report pop-up window will appear. Set the Start Date and End Date, select a specific Department to filter them by Department (otherwise all employees are included), click Export XLSX to download the Labour Welfare Fund Report report.

### Salary Statement Report[](#salary-statement-report)

The salary statement report is used to provide employees with their current salary and cumulative salary, along with all salary components, for the selected year.

To generate the report, navigate to Payroll app ‣ Reporting ‣ Salary Statement Report. Click on New, set desired Year and Month, set the description for pdf name. Then Click on Populate to create a pdf for each employee, which can be accessed through the smart button which appears after populating.

### Yearly Salary by Employee[](#yearly-salary-by-employee)

The Yearly Salary by Employee report provides month-wise salary details for the selected year, including salary components and the applicable salary structure.

To generate the report, navigate to Payroll app ‣ Reporting ‣ Yearly Salary by Employee. A Labour Welfare Fund Report pop-up window will appear. Set the Year, set Department or Job Position to filter out the employees. Click on Print to download Yearly Salary by Employee Report.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/payroll/payroll_localizations/india.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](jordan.html)|
- [previous](hong_kong.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Human resources](../../../hr.html)»
- [Payroll](../../payroll.html)»
- [Payroll localizations](../payroll_localizations.html)»
- [India]()