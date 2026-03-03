> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/united_states.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/united_states.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/united_states.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/united_states.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/united_states.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/united_states.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/united_states.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/united_states.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/united_states.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/united_states.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/united_states.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/united_states.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/united_states.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/united_states.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/united_states.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/united_states.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/united_states.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/united_states.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/united_states.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/united_states.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/united_states.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](uruguay.html)|
- [previous](united_kingdom.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [United States]()

# United States[](#united-states)

The Odoo fiscal localization package for the United States follows the Generally Acceptable Accounting Principles (GAAP) accounting standards and rules used to prepare financial statements, as outlined by the Financial Accounting Standards Board (FASB) and adopted by the Securities and Exchange Commission (SEC).

See also

- 

[ Financial Accounting Standards Board (FASB)](https://asc.fasb.org/Home)

- 

[Securities and Exchange Commission (SEC)](https://www.sec.gov/)

In addition, a series of videos on the subject of Accounting are available through Odoo’s eLearning platform. These videos cover how to start from scratch, set up configurations, complete common workflows, and provide in-depth looks at some specific use cases, as well.

See also

- 

[ Odoo Tutorials: Accounting & Invoicing](https://www.odoo.com/slides/accounting-and-invoicing-19)

- 

[Odoo SmartClass: Accounting](https://www.odoo.com/slides/smartclass-accounting-121)

## Configuration[](#configuration)

Below are the available modules in Odoo for accounting use in the United States.

Note

 The modules listed below are either for reference only or are optional, as the core requirements to operate under the US fiscal localization in Odoo are already included under the default package that came installed during database initialization.

Verify the default package is in use by navigating to Accounting App ‣ Settings and under the Fiscal Localization section at the top, look for the` Generic Chart Template` selection to be listed next to the Package field label. This chart template includes the necessary settings for the US localization for the Odoo** Accounting** app.

### Modules installation[](#modules-installation)

[Install](../../general/apps_modules.html#general-install)the following modules to get all the features of the United States localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 United States - Accounting
 | 

` l10n_us`
 | 

 Base accounting module for United States localization.
 | 

[US - Accounting Reports](#l10n-us-reports)
 | 

`l10n_us_reports`
 | 

 Adds United States accounting reports.
 | 

US Checks Layout
 | 

` l10n_us_check_printing`
 | 

 Enables the printing of payments on pre-printed check paper. Supports the three most common check formats and will work out of the box with the linked checks from[ checkdepot.net](https://checkdepot.net/collections/computer-checks/Odoo).

- 

[Check on top: Quicken / QuickBooks standard](https://checkdepot.net/collections/computer-checks/odoo+top-check)

- 

[Check on middle: Peachtree standard](https://checkdepot.net/collections/computer-checks/odoo+middle-check)

- 

[Check on bottom: ADP standard](https://checkdepot.net/collections/computer-checks/odoo+Bottom-Check)
 | 

[NACHA Payments](#l10n-us-nacha)
 | 

`l10n_us_payment_nacha`
 | 

 Export payments as NACHA files for use in the United States.
 | 

[1099 Reporting](#l10n-us-1099-report)
 | 

`l10n_us_1099`
 | 

 Export 1099 data for e-filing with a third party.
 | 

[Avatax](#l10n-us-taxes-avatax)
 | 

`account_avatax`
 | 

 Module for the[ AvaTax integration](../accounting/taxes/avatax.html)with Odoo.
 | 

[United States - Payroll](#l10n-us-payroll)
 | 

`l10n_us_hr_payroll`
 | 

 Includes the necessary rules for United States payroll, including:

- 

Employee Details

- 

 Employee Contracts

- 

 Passport-based Contracts

- 

 Allowances/Deductions

- 

 Allow Configurations for Basic/Gross/Net Salary

- 

 Employee Payslip

- 

 Integration with Leaves Management
 | 

[ United States - Payroll with Accounting](#l10n-us-payroll)
 | 

`l10n_us_hr_payroll_account`
 | 

 Contains the necessary accounting data for the United States payroll rules.
 | 

[United States - Payroll - Export to ADP](#l10n-us-adp)
 | 

`l10n_us_hr_payroll_adp`
 | 

 Export Work Entries to the ADP payroll software.

## Chart of accounts[](#chart-of-accounts)

The[ chart of accounts (COA)](../accounting/get_started/chart_of_accounts.html)for the United States localization, in Odoo, follows the standard GAAP structure, with accounts grouped into seven main categories, with corresponding numeric values that prefix individual journal entries:

- 

**Receivable**: the balance of money (or credit) due to the business for goods or services delivered or used, but not yet paid for by customers.AR is indicated by the journal code labeled (or beginning) with 1.

- 

**Payable**: the business’s short-term obligations owed to its creditors or suppliers, which have not yet been paid.AP is indicated by the journal code labeled (or beginning) with 2.

- 

**Equity**: the amount of money that is returned to a company’s shareholders if all of the assets were liquidated and all of the company’s debt was paid off in the case of liquidation. Equity is indicated by the journal code labeled (or beginning) with 3 or 9.

- 

**Assets**: items listed on the balance sheet that contains economic value or have the ability to generate cash flows in the future, such as a piece of machinery, a financial security, or a patent. Assets are indicated by the journal code labeled (or beginning) with 1.

- 

**Liability**: refers to a company’s financial debts or obligations that arise during the course of business operations. Liabilities are indicated by the journal code labeled (or beginning) with 2.

- 

**Income**: synonymous with* net income*, this is the profit a company retains after paying off all relevant expenses from sales revenue earned. Income is indicated by the journal code labeled (or beginning) with 4 or 6.

- 

**Expenses**: the cost of operations that a company incurs to generate revenue. Expenses are indicated by the journal code labeled (or beginning) with a 6.

Tip

 Predefined accounts are included in Odoo, as part of the CoA that is installed with the US localization package. The accounts listed below are preconfigured to perform certain operations within Odoo. It is recommended to** not** delete these accounts; however, if changes are needed, rename the accounts instead.
 | 

Type
 | 

 Account Name
 | 

 Current Assets
 |  Bank Suspense Account
 Outstanding Receipts
 Outstanding Payments
 Liquidity Transfer
 Stock Valuation
 Stock Interim (Received)
Stock Interim (Delivered)
Cost of Production
 | 

 Income
 |  Foreign Exchange Gain
 Cash Difference Gain
 Cash Discount Gain
 | 

 Expenses
 |  Cash Discount Loss
 Foreign Exchange Loss
 Cash Difference Loss
 | 

 Current Year Earnings
 | 

 Undistributed Profits/Losses
 | 

 Receivable
 | 

 Account Receivable
 | 

 Payable
 | 

 Account Payable

 See also

- 

[ Chart of accounts](../accounting/get_started/chart_of_accounts.html)

- 

[Accounting cheat sheet](../accounting/get_started/cheat_sheet.html)

### View, edit, and sort accounts[](#view-edit-and-sort-accounts)

Access the* Chart of Accounts* dashboard in Odoo by navigating to Accounting app ‣ Configuration ‣ Accounting: Chart of Accounts.

From the Chart of Accounts dashboard, create new accounts by clicking the New button in the top-left corner of the dashboard and[ filling in the corresponding form](../accounting/get_started/chart_of_accounts.html#chart-of-account-create). Search and sort through existing accounts by using specific Filters and Group By criteria, which are available in the search drop-down menu.

To filter accounts by category, click the**(dropdown)icon to access the drop-down menu and look under the Filters column for individual selections. Clicking on a specific category will only show accounts that match that particular filter.

To view all the available account types, remove all of the filters in the search bar, and then click the**(dropdown)icon to access the drop-down menu. From there, select Account Type under the Group By column heading to list all of the account types in the table.

Besides structure, there are other key differences in the chart of accounts in the United States, compared to other countries:

- 

**Specificity**: US GAAP often requires more detailed accounts compared to some other countries. This can include separate accounts for various types of revenue, expenses, and assets, providing more granular information in financial reports.

- 

**Regulatory Requirements**: In the United States, there are specific regulatory requirements set by bodies such as the SEC for publicly traded companies. These requirements may influence the structure and content of the CoA to ensure compliance with reporting standards.

- 

**Industry Practices**: Certain industries in the United States may have unique accounting requirements or specialized CoA structures. For example, financial institutions often have specific accounts related to loans, investments, and interest income.

- 

**Tax Considerations**: The CoA may also reflect tax considerations, such as accounts for deductible expenses, deferred tax assets, and liabilities, to ensure compliance with tax laws and facilitate tax reporting.

These differences, ultimately, should be reflected in the CoA structure itself, with the addition of new accounts, as needed, in order to meet the demands of US accounting reporting requirements.

See also

- 

[ Create a new account](../accounting/get_started/chart_of_accounts.html#chart-of-account-create)

- 

[Search, filter, and group records](../../essentials/search.html)

## Taxes[](#taxes)

In the United States, tax rates and what is considered taxable vary by jurisdiction. Default* sales* and* purchase* taxes are created automatically when the Odoo** Accounting** app is installed. To manage existing or configure additional taxes, navigate to Accounting ‣ Configuration ‣ Taxes.

### AvaTax[](#avatax)

**Avalara AvaTax** is a cloud-based tax calculation and compliance software that integrates with Odoo for several localizations. Integrating AvaTax with Odoo provides real-time and region-specific tax calculations when items are sold, purchased, and invoiced in the database.

Important

 AvaTax is available for integration with databases/companies that have locations in the United States and Canada. Reference the[ Fiscal country](../accounting/taxes/avatax.html#accounting-avatax-fiscal-country)documentation for more information.

See also

 Refer to the documentation articles below to integrate and configure an AvaTax account with an Odoo database:

- 

[AvaTax integration](../accounting/taxes/avatax.html)

- 

[Avalara management portal](../accounting/taxes/avatax/avalara_portal.html)

- 

[Calculate taxes with AvaTax](../accounting/taxes/avatax/avatax_use.html)

- 

[US Tax Compliance: AvaTax elearning video](https://www.odoo.com/slides/slide/us-tax-compliance-avatax-2858?fullscreen=1)

- 

Avalara’s support documents:[About AvaTax](https://community.avalara.com/support/s/document-item?language=en_US&bundleId=dqa1657870670369_dqa1657870670369&topicId=About_AvaTax.html&_LANG=enus)

## Reports[](#reports)

A number of[ report selections](../accounting/reporting.html)are readily available for the US localization, under the Accounting app ‣ Reporting drop-down menu:

- 

[Balance Sheet](../accounting/reporting.html#accounting-reporting-balance-sheet): a “snapshot” of a company’s financial position at a specific point in time, which contains an overview of a company’s assets, liabilities, and equity.

- 

[Profit & Loss](../accounting/reporting.html#accounting-reporting-balance-sheet): otherwise known as a* P&L statement* or* income statement*, provides a summary of a company’s revenues, expenses, and profits/losses over a given period of time.

- 

[Cash Flow Statement](#l10n-us-cash-flow-statement): shows how much cash and cash equivalents a company has received and spent in a given period.

- 

[Executive Summary](../accounting/reporting.html#accounting-reporting-executive-summary): an overview report that covers the key performance indicators of a company’s financial position, such as revenue, profit, and debt.

- 

[Tax Report](../accounting/reporting.html#accounting-reporting-tax-report): an official form filed for a tax authority that reports income, expenses, and other pertinent tax information. Tax reports allow taxpayers to calculate their tax liability, schedule tax payments, or request refunds for the overpayment of taxes. In Odoo, the tax report can be made monthly, every two months, quarterly, every 4 months, semi-annually, and annually.

- 

Check Register: a report that displays cash transactions (regardless of the journal) with their running balance after the transaction. Only visible with the* US - Accounting Reports*(`l10n_us_reports`) module installed.

- 

[1099 Report](#l10n-us-1099-report): a CSV download of payments made to non-employees in a period to file electronically in a third-party service. Only visible with the* 1099 Reporting*(`l10n_us_1099`) module installed.

Depending on the type of report, certain filters are available at the top of the dashboard:

- 

a* date* filter, indicated by a**(calendar)icon that precedes a date in* MM/DD/YYYY* format. Use this to select a specific date or date range for the report.

- 

a** Comparison filter, to compare reporting periods against each other

- 

 a* journal* filter, as indicated by a**(book)icon and the default setting of All Journals. Use this filter to specify which journals should be included in the report.

- 

an* entries type* filter, as indicated by a**(filter)icon, with the default setting of Posted Entries Only, Accrual Basis. Use this filter to determine which type of journal entries should be included in the report (e.g. posted or draft), along with the type of accounting method (e.g. accrual or cash basis).

  - 

There are view options in this filter, as well, one that will Hide lines at 0 for more relevant viewing, along with a Split Horizontally option to keep the report above the screen’s fold, removing the need to scroll.

- 

a* decimal* filter, that by default, includes figures with cents, as indicated by the In .$setting. Use the other options in the drop-down menu to change figures in the report to whole numbers (In $), thousands (In K$), or millions (In M$) formats.

- 

a report* customization* filter, indicated by the**(gears)icon. Use this filter to customize the current report’s sections and line items, or build new reports, as desired.

See also

- 

[ Accounting reporting](../accounting/reporting.html)

- 

[Search, filter, and group records](../../essentials/search.html)

### 1099 report[](#report)

The 1099 report, available by[ installing](../../general/apps_modules.html#general-install)the* 1099 Reporting*(`l10n_us_1099`) module, includes payments that are made to non-employees across a given reporting period. Use the available CSV download from the report in Odoo to file 1099 payments electronically via a third-party service.

To generate a 1099 report, navigate to Accounting app ‣ Reporting ‣ Management: 1099 Report to open a 1099 Report wizard.

First, enter the date range of the transactions to report in the Start Date and End Date fields.

Then, edit the journal items that appear on the wizard. Click Add a line to add any items that are missing. Be sure to remove any items that should not be included in the report by clicking**(delete)on the row.

Finally, once all necessary items are included in the 1099 report, click on the Generate button. Doing so downloads a CSV file that groups transactions by the partner that received the payments.

### Cash flow statement[](#cash-flow-statement)

Navigate to the* Cash Flow Statement*(CFS) dashboard by going to Accounting app ‣ Reporting ‣ Statement Reports: Cash Flow Statement. From here,CFS reports can be generated using the various[ filters](#l10n-us-report-filters)that are available at the top of the dashboard.

Odoo uses the* direct* cash flow method to compile cash flow statements, which measures actual cash inflows and outflows from the company’s operations, such as when cash is received from customers or when cash payments are made to suppliers.

By default, an account labeled with any of the three default Tags on the Chart of Accounts dashboard is included in the report, which includes:Operating Activities,Financing Activities, and Investing & Extraordinary Activities.

Additionally, the cash flow statement in Odoo:

- 

is limited to the* Bank* and* Cash* journals to reflect money coming in or out; and

- 

 also contains* Expenses* accounts, to show the counterpart transactions versus* Bank* or* Cash* journal entries, while excluding AR and AP activity.

Example

 Create a vendor bill for $100, as an operating expense (not AP). Doing so will** not** reflect a transaction on the cash flow statement. However, register a corresponding payment for $100, and the transaction** will** reflect on the cash flow statement as Cash paid for operating activities.

## Cash discount[](#cash-discount)

Cash discounts can be configured from Accounting app ‣ Payment Terms. Each payment term can be set up with a cash discount and reduced tax.

See also

[ Cash discounts and tax reduction](../accounting/customer_invoices/cash_discounts.html)

## Writing checks[](#writing-checks)

Using checks is still a common payment practice in the US. Be sure the* US Checks Layout*(`l10n_us_check_printing`) module for the US localization is[ installed](../../general/apps_modules.html#general-install).

To enable check printing from Odoo, navigate to Accounting ‣ Configuration ‣ Settings and find the Vendor Payments section. From here, tick the Checks checkbox to reveal several fields for check configuration.

Select a pre-printed or blank Check Layout from the drop-down menu:

- 

Print Check (Top) - US

- 

 Print Check (Middle) - US

- 

 Print Check (Bottom) - US

- 

 Print Blank Check (Top) - US

- 

 Print Blank Check (Middle) - US

- 

 Print Blank Check (Bottom) - US

 Next, choose whether or not to enable the Multi-Pages Check Stub checkbox.

Optionally set a Check Top Margin and Check Left Margin, if required.

Once all check configurations are complete,Save the settings.

Tip

 Pre-printed check formats (non-blank checks) require pre-printed paper from a third-party vendor.[Pre-printed checks from checkdepot.net](https://checkdepot.net/collections/odoo-checks)are recommended.

Important

 Use one of the blank check formats to print the information of the check ad-hoc when needed. This requires the use of both MICR ink or toner complying with the standards for check printing, as well as[ check quality paper](https://checkdepot.net/collections/blank-check-paper/products/top-format-blank-check-paper-cdt164). Other information, such as the company name, bank account, and check number, is printed when creating the blank check.

See also

[ Pay by checks](../accounting/payments/pay_checks.html)

## Payroll[](#payroll)

The** Payroll** app is responsible for calculating an employee’s pay, taking into account all work, vacation, and sick time, benefits, and deductions. The** Payroll** app pulls information from the** Attendances**,**Timesheets**,**Time Off**,**Employees** and** Expenses** apps, to calculate the worked hours and compensation for each employee.

When using an external payroll provider, such as* ADP*, it is necessary to export the various payroll-related data, such as work entries, repayment of expenses, taxes, commissions, and any other relevant data, so the data can be uploaded into the payroll provider, who then issues the actual paychecks or directly deposits the funds into an employee’s bank account.

In order to export the payroll data, the work entries must first be validated and correct. Refer to the[ work entries](../../hr/payroll/work_entries.html)documentation for more information regarding validating work entries.

Once work entries are validated, the information can be[ exported to ADP](#l10n-us-adp).

After payments have been issued to employees, payslips can be processed into batches, validated, and posted to the corresponding accounting journals to keep all financial records in Odoo current.

### Required information[](#required-information)

It is important to have the** Employees** app installed, and all employee information populated. Several fields in both the[ employee records](#l10n-us-payroll-employee-records), as well as in an[ employee contracts](#l10n-us-payroll-employee-contracts), are necessary to properly process the employee’s pay. Ensure the following fields are filled out in their respective places.

#### Employee records[](#employee-records)

In each employee record, there is various information the** Payroll** app requires to properly process payslips, including various banking, tax, and work information.

Navigate to the Employees app and select an employee record to view the sections of the employee form that directly affect* Payroll*:

- 

Work Information tab:

  - 

Work Address: indicates where the employee is located, including the state, which affects the tax calculations.

  - 

Working Hours: determines how pay is calculated, and determines if an employee earns overtime.

- 

Private Information tab:

  - 

SSN No: the last four digits of the employee’s Social Security Number (SSN) appears on payslips.

  - 

Bank Account Number: the bank account associated with the NACHA payment file.

- 

HR Settings tab:

  - 

Federal Tax Filing Status: the tax status an employee uses for Payroll tax calculations, which can be different from their state status.

  - 

State Tax Filing Status: the tax status an employee uses for their state portion of the Payroll tax calculation.

  - 

W-2 Form: a US tax form indicating the summary of wages, taxes, and benefits paid to an employee during a tax period (typically one year).

  - 

W-4 Form: an IRS form that helps outline the amount of federal taxes to withhold for an employee, which is paid to the IRS by the company.

#### Employee contracts[](#employee-contracts)

Additionally, there is information that is found in an employee contract that also affects the** Payroll** app.

Navigate to the Employees app ‣ Employees ‣ Contracts and select a contract record to view the sections of a contract that directly affect* Payroll*:

- 

General Information:

  - 

Salary Structure Type: United States: Employee: defines when the employee is paid, their working schedule, and the work entry type.

  - 

Work Entry source: determines how work entries are calculated.

- 

Salary Information tab:

  - 

SSN No: the last four digits of the employee’s Social Security Number (SSN) appears on payslips.

  - 

Wage type: determines how the employee is paid, wether a Fixed wage (salary) or Hourly wage.

  - 

Schedule Pay: defines how often the employee is paid, either Annually,Semi-annually,Quarterly,Bi-monthly,Monthly,Semi-monthly,Bi-weekly,Weekly, or Daily. In the US, Semi-monthly (24 payments a year) or bi-weekly (26 payments a year) are the most common.

  - 

Wage, Yearly, and Monthly cost: used to show the total cost of an employee. It is recommended to populate the Yearly wage first, as it auto-populates the other fields.

  - 

Pre-tax benefits: populate this section according to the employee’s selections. Pre-tax benefits decrease the gross wage, which lowers the base amount that is taxed. These are displayed at the beginning of the payslip.

  - 

Post-tax benefits: these benefits are deductions made* after* taxes are calculated. These appear towards the end of the payslip before the net amount is displayed.

See also

[ Employees documentation](../../hr/employees/new_employee.html)

### Export work entries to ADP[](#export-work-entries-to-adp)

#### Requirements[](#requirements)

In order to create a report that can be uploaded to ADP, there are some initial configuration steps that must be completed first.

First, ensure the* United States - Payroll - Export to ADP*(`l10n_us_hr_payroll_adp`) module is[ installed](../../general/apps_modules.html#general-install).

Then, the company** must** have an* ADP Code* entered in the company settings. To do so, navigate to Payroll app ‣ Configuration ‣ Settings. Enter the ADP Code in the US Localization section.

Next, work entry types** must** have the correct ADP code listed in the* External Code* field for each work entry type that is being referenced.

Lastly, every employee** must** have an* ADP Code* entered on their employee form. To do so, navigate to Employees app, select an employee record, and open the HR Settings tab. Enter the ADP Code in the ADP Information section.

The ADP Code code is how ADP identifies that particular employee, and is typically a six-digit number.

See also

- 

[ Add a new work entry](../../hr/payroll/work_entries.html#payroll-new-work-entry)

- 

[New employees](../../hr/employees/new_employee.html)

#### Export data[](#export-data)

Once[ work entries](../../hr/payroll/work_entries.html)have been verified, the information can be exported to a CSV file, which can then be uploaded into ADP.

To export the data, navigate to Payroll app ‣ Reporting ‣ United States: ADP Export, then click New. Next, enter the Start Date and End Date for the work entries using the calendar pop-over.

Then, enter a Batch ID in the corresponding field. The recommendation for this field is to enter the date in a` YY-MM-DD` format, followed by any other characters to distinguish that specific batch, such as a department name, or any other defining characteristics for the batch.

Enter a Batch Description in the corresponding field. This should be short and descriptive, but distinct from the Batch Name.

Ensure the correct company populates the Company field. Change the selected company with the drop-down menu, if needed.

Lastly, add the employee’s work entry information to the list. Click Add a line and an Add: Employee pop-up window loads. The list can be[ filtered](../../essentials/search.html)to find the employees to add to the list.

Tip

 Process the data export in multiple groups instead of in one large group that contains all employees. This helps to meaningfully differentiate the batches and makes processing more tenable, overall. The most common ways to group employees is by department, or by wage type (hourly or salaried).

Select the employees to add to the list by ticking the box to the left of their name. Once all desired employees have been selected, click the Select button in the lower-left corner, and the employees appear in the list.

To create the CSV file, click the Generate button in the top-left corner.

## ACH - electronic transfers[](#ach-electronic-transfers)

Automated Clearing House (ACH) payments are a modern way to transfer funds electronically between bank accounts, replacing traditional paper-based methods.ACH payments are commonly used for direct deposits, bill payments, and business transactions.

### Receive ACH payments: payment provider integration[](#receive-ach-payments-payment-provider-integration)

ACH payments are supported by* Authorize.net* and* Stripe* payment integrations in Odoo.

See also

- 

[ Setting up Authorize.net for ACH payments (Odoo)](../payment_providers/authorize.html#authorize-ach-payments)

- 

[Authorize.net’s ACH payment processing for small businesses documentation](https://www.authorize.net/resources/blog/2021/ach-payments-for-small-businesses.html)

- 

[Setting up Stripe for ACH payments (Odoo)](../payment_providers/stripe.html)

- 

[Stripe’s ACH Direct Debit documentation](https://docs.stripe.com/payments/ach-debit)

### Send payments: NACHA files[](#send-payments-nacha-files)

Odoo can generate a National Automated Clearing House Association (NACHA) compatible ACH file to send to a company’s bank. For each individual* Bank* journal that the company wishes to pay vendors with, a NACHA configuration section needs to be filled out on the Odoo database.

#### Configuration[](#id1)

First, navigate to the Accounting app ‣ Configuration ‣ Journals. Open the bank journal and click into the Outgoing Payments tab.

Note

 The following NACHA configuration information is normally provided by the company’s financial institution once they have been approved to send payments via their account.

Under the section labeled,NACHA configuration are the fields required to generate a NACHA compatible ACH file to send to a company’s bank. First, enter the routing number of the financial institution in the field labeled,Immediate Destination. This information is widely available on the Internet and generally varies by bank location. This number is usually provided during the initial account setup.

Next, enter the registered name of the financial institution in the field called,Destination. This information is provided by the bank or credit union.

Following the Destination field is the Immediate Origin field. Enter the 9-digit company ID or Employer Identification Number (EIN) into this field. This information is provided by the financial institution.

Next, enter the Company Identification number, which is a 10-digit number made from combining the 9-digit company ID or Employer Identification Number (EIN), along with an additional number at the start of the sequence. This number is often a` 1`. Check with the financial institution should this first number differ to verify that it is correct, as this number is provided for ACH approved accounts.

Enter the Originating DFI Identification number next, which should contain an assigned 8-digit number from the financial institution.

Important

 Enter the numerical values in this section* exactly* as the company’s financial institution (e.g. bank or credit union) has provided them, otherwise risk failing a successful NACHA configuration in Odoo.

Two options are available for the next field:Standard Entry Class Code. Select the drop-down menu to the right of the field and pick either Corporate Credit or Debit (CCD)or Prearranged Payment and Deposit (PPD). Again, this information is provided by the financial institution. By default Corporate Credit or Debit (CCD)is selected.

Finally, the last option is for Generated Balanced Files. Tick the checkbox to the right of the field to enable Generated Balanced Files. Consult the company’s accountant or financial adviser to make an informed decision for this field.

Manually save the configuration by clicking the**(cloud upload)icon, or navigate away from this screen to auto-save. The configuration is now complete.

#### Create batch payment[](#create-batch-payment)

Now, record each payment in Odoo using the NACHA payment method.

See also

[ Register Payments in Odoo](../accounting/payments.html#accounting-payments-from-invoice-bill)

Important

 Be aware of the cut-off time for same-day payments. Either the file needs to have a future date associated with each payment or the file needs to be sent prior to the cut-off, if the dates included in it match today’s date. Consult the financial institution for the exact cut-off time for their processing of same-day payments.

Once all the payments to be included in the NACHA ACH file have been made, a batch payment needs to be made from the** Action menu.

To create the batch payments, access the payments page, by navigating to Accounting ‣ Vendors ‣ Payments. Select all the payments that should be included in the NACHA ACH file, by ticking the checkboxes to the far-left of the rows.

Important

 All payments in the batch** must** share the same NACHA payment method.

Next, navigate to the batched payment (Accounting ‣ Vendors ‣ Batch Payments). Click into the payment recently created and then click into the Exported File tab. The generated file is listed with the Generation Date. Click the**(download)button to download the file.

If any adjustments need to be made, click the Re-generate Export File button to recreate a new NACHA ACH file.

See also

- 

[ Batch payments](../accounting/payments/batch.html)

- 

[Europe’s direct debiting](../accounting/payments/batch_sdd.html)

## Pay by direct deposit[](#pay-by-direct-deposit)

Direct deposit is an electronic fund transfer primarily used in the United States, in which money is sent directly to a bank account without the use of a physical check or manual deposit. Odoo offers direct deposit through an international money transfer service called[ Wise.com](https://wise.com/).

Wise provides an API, invoicing tools, and business accounts. Businesses can send and receive payments using Wise’s cross-border payment technology without building everything from scratch.

This feature can be used to pay vendor bills.

### Configuration[](#id2)

#### Wise configuration[](#wise-configuration)

Wise configuration involves three main steps: creating a Wise account, linking a bank account to the Wise account, and generating API tokens from the Wise account. These steps are detailed below:

- 

Navigate to[ Wise.com](https://wise.com/)and click Sign-Up to create an account.

- 

Select Business Account and finish providing company and personal user details to complete the sign-up process.

  - 

Wise may require additional verification documents depending on the business type and country. This process can take 1–3 business days.

- 

Navigate to the account settings by clicking the Company Name in the top-right corner of the dashboard.

- 

Select Payment Methods ‣ Connected bank accounts and click Connect Your Bank Account.

- 

Search for the bank and add the bank account information. This bank account will be configured in Odoo as well.

- 

Go to the account settings by clicking the Company Name in the top-right corner of the dashboard.

- 

Select Integration and Tools ‣ API Tokens and click Add new token.

- 

Add a description and select Full Access, then click Create Token.

- 

Find the token under API tokens and click Reveal key.

- 

Copy the token to the clipboard.

#### Odoo configuration[](#odoo-configuration)

Odoo configuration involves four main steps: installing the Wise module, adding Wise API credentials, adding the company bank account, and adding the vendor bank account. These steps are detailed below:

- 

In the Odoo database,[install](../../general/apps_modules.html#general-install)the United States - Direct Deposit module.

Tip

 To see the module in search results, remove the[ Apps filter](../../general/apps_modules.html)from the search bar.

- 

Go to Accounting app ‣ Configuration ‣ Settings and scroll down to the Vendor Payments section.

- 

In the setting for U.S. Direct Deposit (via Wise), enter the Wise API token generated in Wise.

- 

Click** Connect to Wise to ensure the connection is established between the Odoo database and the Wise account.

- 

Create the company and vendor bank accounts:

  - 

Go to the Contacts app and select the company/vendor’s contact card.

  - 

Switch to the Accounting tab and click on the Bank accounts field, then click Create.

  - 

Click on the Bank field, then select the bank from the list, or click Search more if it’s not visible. If the bank isn’t listed, click Create new to fill out the bank details, then click Save.

  - 

Finally, enter the company bank account information (linked in Wise) or vendor bank account information, and click Save.

    - 

The Bank accounts field in the Accounting tab should now display the newly added bank account.

  - 

Repeat these steps for the** vendor** bank account.

Important

 To avoid errors when initiating payments to the vendor, ensure the following:

    - 

Verify the destination bank account with the vendor, then mark it as[ Trusted](../accounting/payments/trusted_accounts.html).

    - 

Select the correct Bank Account Type(checking or savings).

    - 

Select the preferred Direct Deposit Transfer Type for the vendor/destination account. Pricing can be verified directly in Wise.

    - 

See[ Wise US pricing](https://wise.com/us/pricing/business)to calculate price by feature & transaction amount; for pricing in other countries, select the country at the top of the page.

Note

 Wise offers a[ Sandbox environment](https://sandbox.transferwise.tech/login)for testing features and integrations.

Select the appropriate environment to ensure accurate results (*sandbox* for testing,*production* for real transactions).

### Pay vendor bills with direct deposit[](#pay-vendor-bills-with-direct-deposit)

After configuring direct deposit in both Wise and Odoo, vendor payments can be created individually in the Odoo database, batched for transfer, and then paid in Wise.

- 

[Create vendor bills](../accounting/vendor_bills.html#accounting-vendor-bills-creation).

- 

[Pay the vendor bills](../accounting/payments.html)using U.S. Direct Deposit as the Payment Method for the transaction.

- 

[Create a batch payment](../accounting/payments/batch.html). Batch payments can include payments from multiple vendors.

- 

Confirm the Batch Type is Outbound, and click Initiate payment. Odoo will redirect to Wise.

  - 

Sign into the Wise account if needed, and see all the pending transactions.

- 

Review the details and confirm the batch number is the same in Odoo and Wise.

- 

Click Pay for this batch or I’ve now paid to pay for the entire batch.

Note

 If pop-ups are blocked in the browser settings, Odoo can’t redirect to Wise. Instead, Odoo displays a message stating:

`"A popup window has been blocked.You may need to change your browser settings to allow popup windows for this page."`

The payment record is still created in Wise, and can be accessed by clicking View Batch on the batch payment.

### Cancel a batch payment[](#cancel-a-batch-payment)

To cancel a batch payment, follow these steps:

- 

Navigate to Accounting ‣ Vendors ‣ Batch Payments.

- 

Select the batch payment to cancel, then click View Batch. Odoo will redirect to the batch in Wise. Sign into the Wise account if needed.

- 

Click Cancel batch in Wise.

## ISO 20022[](#iso-20022)

ISO 20022 is a global standard for sending financial information between banks and payment systems using XML files. It can be thought of as a universal language for money messages.

This standard helps banks all over the world talk to each other in the same way, or* language*, so information is transferred correctly, making sending and receiving money faster, clearer, and safer.

In Odoo, ISO 20022 files are generated from[ batch payments](#l10n-us-batch-payment).

### Configurations[](#configurations)

Before creating ISO 20022 records, several configurations must be made, including[ general settings](#l10n-us-settings), contact information for the[ company](#l10n-us-contact-info-company), and contact and banking information for all[ recipients](#l10n-us-contact-info-recipient).

#### Settings[](#settings)

First, navigate to Acounting app ‣ Configuration ‣ Settings, scroll to the Customer Payment section, and enable the Batch Payments option.

Then scroll to the Vendor Payments section and enable the SEPA Credit Transfer / ISO20022 option. Once Enabled, three fields appear:Your Company,Name Identification, and Issuer. Enter the information for these fields. The information entered is required by the bank to identify the account, and is added to the XML file.

Click Save after making changes.

Note

 The Name Identification and Issuer information are typically provided by the bank.

#### Company information[](#company-information)

Ensure the company’s address information is correct, as the XML files generated include the company address. Navigate to the Settings app ‣ Users & Companies ‣ Companies, and click on the desired company to open the company form. Ensure the Address fields are fully configured in the General Information tab.

#### Recipient information[](#recipient-information)

The XML file generated contains the address and banking information for* all* recipients. Open the** Contacts** app and ensure every contact record that receives payments, both persons and companies, includes complete Address information in the top-half of the contact form.

Next, click into the Accounting tab, and ensure at least one trusted bank account populates the Banks field. If no bank is listed, add a[ new bank account](#l10n-us-add-bank).

##### Add a bank account[](#add-a-bank-account)

To add a bank account on a contact record, open the** Contacts** app and click on the contact record, and click into the Accounting tab. Click into the blank field next to Banks, click Create…, and a Create Banks pop-up window loads. Fill out the following fields on the form, then click Save:

- 

Account Number: Enter the bank account number.

- 

ABA/Routing Number: Enter the ABA or routing number for the account.

- 

Account Holder: Using the drop-down menu, select the owner of the bank account. The contact name (person or company) populates this field by default.

- 

Bank: Using the drop-down menu, select the bank for the account. If the bank does not appear in the list, add a new bank by clicking Search more…then click New, and fill out the Create Bank form.

- 

Send Money: Ensure this slider is set to Trusted. The slider and text appears green if the bank account is trusted. If this is** not** set to trusted, an error appears when attempting to make a payment to the contact.

Note

 Trusted bank accounts appear in green in the Accounting tab.

#### Bank journal settings[](#bank-journal-settings)

Ensure the ISO payment methods appear in the bank journal, and are configured correctly. Navigate to Accounting app ‣ Configurations ‣ Journals and click on the journal Bank. Click into the Outgoing Payments tab, and ensure that in the Payment Method column, both` ISO20022` and` U.S.ISO20022` appear.

Next, ensure all entries listed have the 101404 Outstanding Payments account selected in the Outstanding Payments accounts column. This allows Odoo to create journal entries for payments.

### ISO20022 vs U.S. ISO20022[](#iso20022-vs-u-s-iso20022)

The U.S. ISO20022 is similar to the ISO standard, with some U.S.-specific rules and formatting.

Example

 The U.S. ISO20022 uses ABA routing numbers, which are specific to the U.S., while the generic ISO20022 uses IBAN numbers.
 | 

Feature
 | 

 Global ISO 20022
 | 

 U.S. ISO 20022
 | 

 Developed by
 | 

 ISO (global organization)
 | 

U.S. payment system operators (Fed, TCH, NACHA)
 | 

Used for
 | 

 Global & cross-border payments
 | 

 Domestic U.S. payments
 | 

 Format
 | 

 XML-based standard
 | 

 XML (same base) with U.S. data rules
 | 

 Examples
 | 

 SEPA Credit Transfer (Europe), SWIFT MX messages
 | 

 Fedwire ISO 20022, CHIPS ISO 20022
 | 

 Differences
 | 

 Global fields and formats
 | 

 Trimmed or modified to fit U.S. needs (e.g., ABA routing numbers instead of IBANs)

Tip

 It is recommended to use the generic ISO20022 for* international* transfers, and use the U.S. ISO20022 for* domestic* transfers.

### Workflow[](#workflow)

First,[create](../accounting/vendor_bills.html#accounting-vendor-bills-creation)and[ confirm](../accounting/vendor_bills.html#accounting-vendor-bills-bill-confirmation)a vendor bill. Then, click the Pay button, and a Pay pop-up window loads. Using the drop-down menu, select ISO20022 in the Payment Method field, then click Create Payment.

A green In Payment banner now appears on the vendor bill. Next, navigate to Accounting ‣ Vendors ‣ Payments, and tick the checkbox next to the payment that was paid using ISO20022 file to select it. Click Create Batch, then click Validate on the batch form. Once validated, the batch payment moves to the Sent stage, and the U.S. ISO20022 XML file is created and added to the chatter. The XML file can be downloaded and used to initiate a bank payment.

Once the XML file is created, the following steps occur** outside** of the Odoo database.

Log into the bank’s online portal or payment system. Most banks that support ISO 20022 have a special section for` file uploads` or` import payments`. Upload the XML ISO 20022 file created by Odoo (ending in`.xml`) and upload it to the bank system.

The bank checks the XML file by reading the file and making sure all details (accounts, amounts, etc.) are valid. The list of payments appears inside the file. Review and confirm the information, then click` Approve` or` Submit`.

The bank processes each payment in the file and transfers the funds to the recipients.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/united_states.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](uruguay.html)|
- [previous](united_kingdom.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [United States]()