> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/united_kingdom.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/united_kingdom.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/united_kingdom.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/united_kingdom.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/united_kingdom.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/united_kingdom.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/united_kingdom.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/united_kingdom.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/united_kingdom.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/united_kingdom.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/united_kingdom.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/united_kingdom.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/united_kingdom.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/united_kingdom.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/united_kingdom.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/united_kingdom.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/united_kingdom.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/united_kingdom.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/united_kingdom.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/united_kingdom.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/united_kingdom.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](united_states.html)|
- [previous](united_arab_emirates.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [United Kingdom]()

# United Kingdom[](#united-kingdom)

## Configuration[](#configuration)

[Install](../../general/apps_modules.html#general-install)the UK - Accounting and the UK - Accounting Reports modules to get all the features of the UK localization.
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 UK - Accounting
 | 

` l10n_uk`
 | 
- 

 CT600-ready chart of accounts

- 

 VAT100-ready tax structure

- 

 Infologic UK counties listing
 | 

 UK - Accounting Reports
 | 

` l10n_uk_reports`
 | 
- 

 Accounting reports for the UK

- 

 Allows sending the tax report via the MTD-VAT API to HMRC.
 | 

UK BACS Payment Files
 | 

` l10n_uk_bacs`
 | 

 Allows generating[ Bacs files](#localization-united-kingdom-bacs-files)for bill and invoice payments
 | 

 UK - Construction Industry Scheme
 | 

` l10n_uk_reports_cis`
 | 
- 

 Allows sending the Monthly return to HMRC

- 

 CIS Deduction (GB) report for UK construction industry
 | 

 UK - HMRC API
 | 

` l10n_uk_hmrc`
 | 

 Includes the HMRC basics.

Note

- 

 Only UK-based companies can submit reports to HMRC.

- 

Installing the module UK - Accounting Reports installs all two modules at once.

- 

The UK - Construction Industry Scheme module automatically includes the UK - HMRC API module during installation.

See also

- 

[ HM Revenue & Customs](https://www.gov.uk/government/organisations/hm-revenue-customs/)

- 

[Overview of Making Tax Digital](https://www.gov.uk/government/publications/making-tax-digital/overview-of-making-tax-digital/)

## Chart of accounts[](#chart-of-accounts)

The UK chart of accounts is included in the UK - Accounting module. Go to Accounting ‣ Configuration ‣ Accounting: Chart of Accounts to access it.

Setup your CoA by going to Accounting ‣ Configuration ‣ Settings ‣ Accounting Import section and choose to Review Manually or Import (recommended)your initial balances.

## Taxes[](#taxes)

As part of the localization module, UK taxes are created automatically with their related financial accounts and configuration.

Go to Accounting ‣ Configuration ‣ Settings ‣ Taxes to update the Default Taxes, the Tax Return Periodicity or to Configure your tax accounts.

To edit existing taxes or to Create a new tax, go to Accounting ‣ Configuration ‣ Accounting: Taxes.

See also

- 

[ taxes](../accounting/taxes.html)

- 

Tutorial:[Tax report and return](https://www.odoo.com/slides/slide/tax-report-and-return-1719?fullscreen=1).

### Making Tax Digital (MTD)[](#making-tax-digital-mtd)

In the UK, all VAT-registered businesses have to follow the MTD rules by using software to submit their VAT returns.

The** UK - Accounting Reports** module enables you to comply with the[ HM Revenue & Customs](https://www.gov.uk/government/organisations/hm-revenue-customs/)requirements regarding[ Making Tax Digital](https://www.gov.uk/government/publications/making-tax-digital/overview-of-making-tax-digital/).

Important

 If your periodic submission is more than three months late, it is no longer possible to submit it through Odoo, as Odoo only retrieves open bonds from the last three months. Your submission has to be done manually by contacting HMRC.

#### Register your company to HMRC before the first submission[](#register-your-company-to-hmrc-before-the-first-submission)

Go to Accounting ‣ Reporting ‣ Tax report and click on Connect to HMRC. Enter your company information on the HMRC platform. You only need to do it once.

#### Periodic submission to HMRC[](#periodic-submission-to-hmrc)

Import your obligations HMRC, filter on the period you want to submit, and send your tax report by clicking Send to HMRC.

Tip

 You can use dummy credentials to demo the HMRC flow. To do so, activate the[ developer mode](../../general/developer_mode.html#developer-mode)and go to General Settings ‣ Technical ‣ System Parameters. From here, search for` l10n_uk_reports.hmrc_mode` and change the value line to` demo`. You can get such credentials from the[ HMRC Developer Hub](https://developer.service.hmrc.gov.uk/api-test-user).

#### Periodic submission to HMRC for multi-company[](#periodic-submission-to-hmrc-for-multi-company)

Only one company and one user can connect to HMRC simultaneously. If several UK-based companies are on the same database, the user who submits the HMRC report must follow these instructions before each submission:

- 

Log into the company for which the submission has to be done.

- 

Go to General Settings, and in the Users section, click Manage Users. Select the user who is connected to HMRC.

- 

Go to the UK HMRC Integration tab and click Reset Authentication Credentials or Remove Authentication Credentials button.

- 

[Register your company to HMRC](#localization-united-kingdom-hmrc-registration)and submit the company’s tax report.

- 

Repeat the steps for other companies’ HMRC submissions.

Note

 During this process, the Connect to HMRC button no longer appears for other UK-based companies.

## Bacs files[](#bacs-files)

Bacs files are electronic files used in the UK to process payments and transfers between bank accounts.

To enable the use of Bacs files, make sure the[ UK BACS Payment Files](#localization-united-kingdom-modules)module is installed, then:

- 

Configure your Bacs Service User Number:

  - 

Go to Accounting ‣ Configuration ‣ Settings and scroll down to the Customer Payments section.

  - 

Enter your Service User Number under BACS and manually save.

- 

Configure your** bank** journal:

  - 

Go to Accounting ‣ Configuration ‣ Journals and select your** bank** journal.

  - 

In the Journal Entries tab, configure the Account Number and Bank fields.

  - 

In the Incoming Payments and Outgoing Payments tabs, make sure the BACS Direct Debit payment method is enabled.

- 

Configure the contacts for whom you wish to use Bacs files: Access the contact form and, in the Accounting tab, click Add a line and fill in the Account Number and Bank fields.

### Bill payments[](#bill-payments)

To generate Bacs files for bill payments, set the Payment Method to BACS Direct Debit when[ registering vendor payments](../accounting/payments.html).

Then, create a vendor batch payment:

- 

Go to Accounting ‣ Vendors ‣ Batch Payments, and click New.

- 

Select the bank journal in the Bank field, set the Payment Method to BACS Direct Credit, and select a BACS Processing Date.

- 

Optionally, you can also:

  - 

select a BACS Expiry Date;

  - 

enable BACS Multi Mode to process the payments on their individual date.

- 

Click Add a line, select the payments you want to include, click Select, then Validate.

Once validated, the Bacs file is available in the chatter. You can also Re-generate Export File if you need a new Bacs file for that batch payment.

See also

[ Batch payments](../accounting/payments/batch.html)

### Invoice payments[](#invoice-payments)

Before generating Bacs files for invoice payments, you must first create a** BACS Direct Debit Instruction**: Go to Accounting ‣ Customers ‣ BACS Direct Debit Instructions and click New. Select a Customer, their IBAN, and the Journal you wish to use.

To generate Bacs files for invoice payments, set the Payment Method to BACS Direct Debit when[ registering invoice payments](../accounting/payments.html).

Tip

 If you register the payment for an invoice linked to a subscription or via Accounting ‣ Customers ‣ Payments, you can select the BACS Payment Type:

- 

Direct debit-first collection of a series;

- 

Direct debit single collection;

- 

Direct debit repeating collection in a series;

- 

Direct debit-final collection of a series.

Then, create a customer batch payment:

- 

Go to Accounting ‣ Customers ‣ Batch Payments, and click New.

- 

Select the bank journal in the Bank field, set the Payment Method to BACS Direct Credit, and select a BACS Processing Date.

- 

Optionally, you can also:

  - 

select a BACS Expiry Date;

  - 

enable BACS Multi Mode to process the payments on their individual date.

- 

Click Add a line, select the payments you want to include, click Select, then Validate.

Once validated, the Bacs file is available in the chatter. You can also Re-generate Export File if you need a new Bacs file for that batch payment.

## Employment Hero payroll[](#employment-hero-payroll)

If your business is already up and running with[ Employment Hero](../../hr/payroll/payroll_localizations/employment_hero.html), you can use our connector as an alternative payroll solution.

Important

 To[ configure the Employment Hero API](../../hr/payroll/payroll_localizations/employment_hero.html#employment-hero-configuration)for** United Kingdom**, use the following value as Payroll URL:`https://api.yourpayroll.co.uk/`.

## CIS deduction[](#cis-deduction)

The Construction Industry Scheme deduction (CIS deduction) is a tax deduction system used in the UK designed specifically for the construction industry. It requires contractors to deduct a percentage of payments made to subcontractors and forward these deductions to HM Revenue and Customs (HMRC). These deductions apply only to the labor portion of the payments and serve as advance payments towards the subcontractor’s tax and National Insurance contributions. Contractors are required to register for the scheme, but subcontractors are not. However, subcontractors who are not registered face higher payment deductions. Under the CIS, contractors must deduct 20% from payments to registered subcontractors, while the deduction increases to 30% for unregistered ones.

See also

- 

[ Construction Industry Scheme (CIS)](https://www.gov.uk/what-is-the-construction-industry-scheme)

- 

[Guidelines for CIS contractors](https://www.gov.uk/what-you-must-do-as-a-cis-contractor)

- 

[Guidelines for CIS subcontractors](https://www.gov.uk/what-you-must-do-as-a-cis-subcontractor)

As a contractor, you are required to register with the CIS before hiring subcontractors and to check whether each subcontractor is registered with the CIS. You must also maintain records of all payments and deductions and submit monthly returns to HMRC, including the following details:

- 

information about the subcontractors

- 

 records of payments made and any deductions applied

- 

 a declaration confirming that the employment status of all subcontractors has been reviewed

- 

 a declaration confirming that all subcontractors requiring verification have been verified

 Note

 If no payments were made to subcontractors in the previous tax month, contractors must notify HMRC by the 19th of the month to avoid a penalty.

To submit Monthly Returns to HMRC,[install](../../general/apps_modules.html#general-install)the[ UK - Construction Industry Scheme](#localization-united-kingdom-modules)module.

Tip

 To enable the Test mode and use test credentials, open the Settings app, activate the[ developer mode](../../general/developer_mode.html#developer-mode)and go to Settings ‣ Technical ‣ System Parameters. Search for` l10n_uk_hmrc.api_mode`, select it, and change the Value from` production` to` test`.

### Monthly returns[](#monthly-returns)

Monthly returns only work for vendor bills and vendor refunds. To submit a complete return to HMRC, several steps must be followed to report all payments made to subcontractors under the scheme during the previous tax month:

- 

[Contractor (company) setup](#localization-united-kingdom-cis-contractor-setup)

- 

[Subcontractor setup](#localization-united-kingdom-cis-subcontractor-setup)

- 

[Vendor bills](#localization-united-kingdom-cis-vendorbills)

- 

[Monthly returns sending](#localization-united-kingdom-cis-monthly-return-sending)

#### Contractor (company) setup[](#contractor-company-setup)

To configure your company’s HMRC information, go to the Settings app and, in the Companies section, click Update Info. Open the HMRC tab and configure the information in the HMRC Credentials and the Contractor details sections. All fields are mandatory.

#### Subcontractor setup[](#subcontractor-setup)

Access the subcontractor’s contact form and select the Accounting tab. In the HMRC Details section, enable the Construction Industry Scheme option; the CIS-related fields are displayed.

By default, the Deduction rate is set to 30%. To modify it, first enter the Verification Number provided by HMRC when verifying the subcontractor’s status, then update the Deduction Rate accordingly.

Note

 The Forename and Surname fields are mandatory if the contact type is set to Individual.

#### Vendor bills[](#vendor-bills)

The appropriate CIS tax must be applied to** labor items** on vendor bills based on the subcontractor’s Deduction Rate:0% CIS,20% CIS or 30% CIS. To apply the rate, go to the Invoice Lines section of the vendor bill and select the appropriate CIS tax rate in the Taxes column of the** labor** items.

Note

- 

 The CIS tax rate is not necessary for material items on vendor bills.

- 

A yellow banner appears at the top of the page if:

  - 

The Construction Industry Scheme option hasn’t been enabled in the[ subcontractor](#localization-united-kingdom-cis-subcontractor-setup)’s Contact form when creating a vendor bill.

  - 

The CIS tax used in the vendor bill does not match the expected CIS deduction rate for a[ subcontractor](#localization-united-kingdom-cis-subcontractor-setup).

#### Monthly returns sending[](#monthly-returns-sending)

On the 6th of each month, Odoo sends a reminder email to submit a monthly return to HMRC. The recipient email address is the one entered in the company Email field. To send monthly returns to HMRC, go to Accounting ‣ Reporting ‣ Tax Return and follow these steps:

- 

Click** Report:and select CIS Deduction (GB).

- 

In the**(calendar)date selector, the Tax Period is automatically adjusted to match the CIS deduction period.

- 

Click on Send to HMRC in the top-left corner.

- 

In the CIS monthly return window, select the required options in the Declaration section:

  - 

Employment Status: To declare that the employment status of all subcontractors has been reviewed.

  - 

Subcontractor Verification: To declare that all submitted subcontractors requiring verification have been verified.

  - 

Inactivity Indicator: To declare temporary inactivity.

- 

In the Information correct declaration section, confirm the information is true and complete by checking the box. Then, enter the Password used in the HMRC Credentials section during[ contractor setup](#localization-united-kingdom-cis-contractor-setup).

- 

Click Send to prompt Odoo to request HMRC to initiate the transaction.

When HMRC replies to a transaction, Odoo automatically notifies the user who submitted it by email. The email informs them that the response is available in the company’s chatter with an attached XML document for download. Both the electronic and paper versions of the HMRC receipt should be retained. If an error is detected, a new submission is required to comply with HMRC requirements.

Note

- 

 Transactions are updated daily. To manually update the HMRC request, click the**(gear)icon and select Refresh HMRC request.

- 

CIS invoices are included in the CIS Deduction (GB)report but are not sent to HMRC.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/united_kingdom.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](united_states.html)|
- [previous](united_arab_emirates.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [United Kingdom]()