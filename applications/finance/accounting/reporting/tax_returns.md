> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/reporting/tax_returns.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/reporting/tax_returns.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/reporting/tax_returns.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/reporting/tax_returns.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/reporting/tax_returns.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/reporting/tax_returns.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/reporting/tax_returns.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/reporting/tax_returns.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/reporting/tax_returns.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/reporting/tax_returns.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/reporting/tax_returns.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/reporting/tax_returns.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/reporting/tax_returns.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/reporting/tax_returns.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/reporting/tax_returns.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/reporting/tax_returns.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/reporting/tax_returns.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/reporting/tax_returns.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/reporting/tax_returns.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/reporting/tax_returns.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/reporting/tax_returns.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](tax_carryover.html)|
- [previous](../reporting.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Reporting](../reporting.html)»
- [Tax return (VAT report)]()

# Tax return (VAT report)[](#tax-return-vat-report)

Companies with a registered VAT number are required to submit a tax return monthly or quarterly, depending on their turnover and the applicable regulatory requirements. A tax return - or VAT report - provides the tax authorities with information about the taxable transactions made by the company. The** output tax** is charged on the sale of goods and services, while the** input tax** refers to the tax included in the price of purchased goods or services. Based on these values, the company can calculate the tax amount they must pay or be refunded.

See also

- 

[ European Commission documentation on VAT](https://ec.europa.eu/taxation_customs/business/vat/what-is-vat_en).

- 

[Taxes](../taxes.html)

- 

[Get started](../get_started.html)

- 

[Fiscal localizations](../../fiscal_localizations.html)

## Configuration[](#configuration)

### Tax return periodicity[](#tax-return-periodicity)

The configuration of the tax return periodicity allows Odoo to compute tax returns correctly and automatically send reminders to make sure that deadlines are met.

To do so, go to Accounting ‣ Configuration ‣ Settings, navigate to the Tax Return Periodicity section, and update the following fields, if needed:

- 

Periodicity: Define the tax return periodicity.

- 

Deadline: Define when Odoo should send reminders to submit the tax return.

- 

Journal: Update the journal where the tax return is recorded, if needed.

Note

 This information is usually configured during the[ app’s initial setup](../get_started.html).

### Tax grids[](#tax-grids)

Odoo generates tax reports based on the Tax Grids settings configured for each tax. All recorded transactions must apply the correct tax rates to ensure accurate reporting.

Tax Grids are displayed in the Journal Items tab of any invoice or bill.

To configure tax grids for taxes, go to Accounting ‣ Configuration ‣ Taxes, open the relevant tax, and edit the tax settings and the tax grids used to record invoices or refunds.

Note

 Taxes and reports are usually pre-configured according to the country selected for the[ company](../../../general/companies.html).

### Tax returns journal[](#tax-returns-journal)

On the Accounting dashboard, complete the following actions displayed in the Tax Returns journal before creating tax returns:

- 

Set Company Data:[Configure the company details](../../../general/companies.html#general-companies-company).

- 

Set Periods: In the Accounting Periods window, fill in the Opening date,Fiscal Year End, and update the Periodicity if needed.

- 

Review Chart of Accounts

##  Close a tax period[](#close-a-tax-period)

### Tax return lock date[](#tax-return-lock-date)

Setting a tax lock date prevents changes that could impact VAT-related journal entries. Locking the period before processing the Closing Journal Entry helps ensure the accuracy of the final report and reduces the risk of tax errors.

To view or edit the current Lock Tax Return date, go to Accounting ‣ Accounting ‣ Lock Dates.

Note

 Any new transaction whose accounting date is before the Lock Tax Return date has its tax values moved to the next open tax period, preventing any changes to a report after its period is closed.

### Tax return[](#tax-return)

On the Accounting Dashboard, the Tax Returns journal displays automatic reminders to avoid missing important tasks and deadlines.

After completing all[ configurations](#accounting-tax-returns-configuration)and posting all tax-related transactions for the reporting period, click Tax Returns on the Tax Returns journal from the Accounting dashboard. Alternatively, go to Accounting ‣ Accounting ‣ Tax Returns.

The Tax Return view displays a chronological list of all pending[ tax returns (VAT report)](#accounting-tax-returns-vat-report)and[ advance payments](#accounting-tax-returns-advance-payments)(based on the[ fiscal localization](../../fiscal_localizations.html)). Each item on the list includes:

- 

A period (month or quarter).

- 

A deadline date.

- 

The related company and[ branch(es)](../../../general/companies.html#general-branches), if applicable.

- 

Action steps, such as[ Review](#accounting-tax-returns-vat-return-review),[Submit](#accounting-tax-returns-vat-return-submit), and[ Pay](#accounting-tax-returns-vat-return-pay), which turn green when completed.

- 

Action buttons: These are displayed as primary (purple) and secondary (grey) buttons to indicate their priority.

- 

A**(vertical ellipsis)menu for additional options.

Note

- 

 Before the tax return is reviewed, the number of Pending or Passed tax validation checks is displayed in red or green, respectively.

- 

If the Deadline date has passed, it appears in red.

Tip

 To export all tax returns from the selected period, click the**(gear) icon, then click** Export All to download the tax returns XLSX.

#### VAT report[](#vat-report)

Each pending tax return (VAT report) follows these steps:[review](#accounting-tax-returns-vat-return-review),[submit](#accounting-tax-returns-vat-return-submit), and[ pay](#accounting-tax-returns-vat-return-pay).

To access a tax return, click the local VAT report button (e.g.,VAT Return (BE)or Tax Report (US), depending on the[ fiscal localization](../../fiscal_localizations.html)) or the Generic Tax report button on the tax return line in the Tax Return view.

Tip

- 

 Click PDF or XLSX to generate a PDF or XLSX file, respectively.

- 

Click the**(gear) icon and Copy to Documents to save the report to the[ Documents](../../../productivity/documents.html)app. Select the format to Export to, the Documents Name, the Folder to store it in, and add any Tags. Then click Export.

To create a new return, click New, select the relevant Return Type, and fill in the required Dates. Then, click Generate Return. The following returns can be generated:

- 

Annual Closing: Corporate Tax

- 

 VAT(return)/Tax

- 

 VAT Listing(Belgium-specific)

- 

EC Sales List(EU-specific)

- 

Advance Payment(Belgium-specific)

- 

Intrastat(EU-specific)

##### Review[](#review)

To start the review of a tax return, click on the relevant tax return line:

- 

If all automatic tax validation checks have passed, click Validate to complete the Review step. The[ Lock Tax Return](#accounting-tax-returns-lock-date)date is automatically updated, and the closing journal entry is posted in the Tax Returns journal. The tax return can then be[ submitted](#accounting-tax-returns-vat-return-submit).

- 

If any automatic tax validation checks are pending, the Tax Checks view displays the following, depending on the[ fiscal localization](../../fiscal_localizations.html):

  - 

Bank Matching: This check is used to identify any missing bills; it is optional for VAT reports.

  - 

Bill attachments: Bills must have attached documents as proof in case of an audit.

  - 

Company data: Missing information (e.g., VAT number or country) can lead to errors in tax reports or exemptions.

  - 

Draft entries: Any draft invoices and bills within the corresponding period must be reviewed and posted, or assigned a different accounting date.

  - 

No negative amount in VAT report: Some countries only allow positive values in tax returns, as a negative amount could indicate misconfigurations.

  - 

Taxes and countries matching: Taxes applied on invoices and bills must match the customer’s country.

Each check card is either highlighted in green (Reviewed or Supervised), red (Anomaly) or grey (To review). If a check fails, there are two options:

  - 

Click on the failed check’s card to fix the issue.

  - 

Click Anomaly and select Reviewed or Supervised to pass the check without fixing the issue.

Once all checks have passed, click Validate. Then, depending on the[ fiscal localization](../../fiscal_localizations.html), click Lock in the Lock window.

On validating the tax return, the[ Lock Tax Return](#accounting-tax-returns-lock-date)date is automatically updated, and the closing journal entry is posted in the Tax Returns journal.

Tip

- 

 To add customized checks, activate[ developer mode](../../../general/developer_mode.html#developer-mode), and go to Accounting ‣ Configuration ‣ Check. Then, click New and complete the necessary fields.

- 

All check status changes are logged in the chatter.

Note

 If the Lock Tax Return date is not locked before reviewing the tax return, the fiscal period is automatically locked on the same date as the accounting date of the closing journal entry. While this feature helps prevent certain fiscal errors, it is recommended to set the[ Lock Tax Return date](#accounting-tax-returns-lock-date)manually beforehand.

Important

 After the tax report for a period has been posted, that period is locked to prevent new VAT-related journal entries from being created. Corrections to customer invoices or vendor bills must be recorded in the following period.

##### Submit[](#submit)

Once a tax return has completed the[ Review](#accounting-tax-returns-vat-return-review)step, proceed as follows:

- 

In the Tax Return view, click the local VAT report button (e.g.,VAT Return (BE)or Tax Report (US), depending on the[ fiscal localization](../../fiscal_localizations.html)) or the Generic Tax report button on the relevant tax return line to preview the tax return report.

- 

Once the tax return report has been verified, go back to the Tax Return view and click Submit.

- 

If a Submission Instructions pop-up window appears, follow the local Instructions, and click Mark as Submitted or[ Mark Paid](#accounting-tax-returns-vat-return-pay).

The submitted tax return contains all the values tax authorities need, and the amount to be paid or refunded.

Tip

- 

 To display all posted closing journal entries, click the Tax Returns journal in the Accounting dashboard.

- 

To display the tax return entry posted, click the**(vertical ellipsis)icon and select View Entry. The following options are available if needed:

  - 

Reverse Entry

  - 

 Reset to Draft: The Lock Tax Return date must be manually removed using a[ lock date exception](year_end.html#accounting-year-end-lock-date-exception)to reset a tax return entry to draft.

##### Pay[](#pay)

Once a tax return is submitted, a Payment window appears if a tax payment is required. It displays all necessary payment details to complete the transaction, including a QR code for the banking app, if available for the country’s[ fiscal localization](../../fiscal_localizations.html)package. There are three options:

- 

Click Mark Paid after completing the payment: the corresponding tax return line disappears from the Tax Return view.

- 

Click Send to email all payment information. Once sent, the tax return completes the Pay step, and its corresponding line disappears from the Tax Return view.

- 

Click Discard: the corresponding tax return line remains visible in the Tax Return view, indicating the amount due. Click the**(paperclip)icon to access the PDF and XLSX files of the submitted tax return.

#### Advance tax payments[](#advance-tax-payments)

Note

 Advance tax payments are specific to local[ fiscal localizations](../../fiscal_localizations.html)and the requirements of certain countries’ tax systems.

In the Tax Return view, click Pay on the relevant advance tax payment line that needs to be processed.

In the Advance Payment window, follow the local recommendations, fill in the required local fields, and use the provided payment details to finalize the transaction. Two options are available:

- 

Click Mark Paid once the payment is processed: The corresponding advance tax payment line disappears from the Tax Return view.

- 

Click Send to email all payment information. Once sent, the advance tax payment completes the Pay step, and its corresponding line disappears from the Tax Return view.

- 

Click Discard: The corresponding advance tax payment line remains visible in the Tax Return view.

Tip

 To mark a tax payment that has already been completed, click the**(vertical ellipsis)icon and select Mark as Completed.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/reporting/tax_returns.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](tax_carryover.html)|
- [previous](../reporting.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Reporting](../reporting.html)»
- [Tax return (VAT report)]()