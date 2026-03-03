> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/get_started/consolidation.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/get_started/consolidation.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/get_started/consolidation.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/get_started/consolidation.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/get_started/consolidation.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/get_started/consolidation.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/get_started/consolidation.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/get_started/consolidation.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/get_started/consolidation.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/get_started/consolidation.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/get_started/consolidation.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/get_started/consolidation.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/get_started/consolidation.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/get_started/consolidation.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/get_started/consolidation.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/get_started/consolidation.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/get_started/consolidation.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/get_started/consolidation.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/get_started/consolidation.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/get_started/consolidation.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/get_started/consolidation.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](journals.html)|
- [previous](chart_of_accounts.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Get started](../get_started.html)»
- [Consolidation]()

# Consolidation[](#consolidation)

Consolidation allows combining financial data from** multiple separate companies**, each with its own books, into a unified view, providing a “fair image” of the entire group’s financial health.

It helps create a clear, comprehensive view of the group’s financial performance by combining data from multiple companies.

Note

 Consolidating companies involves** legally separate entities**, whereas[ branches](../../../general/companies.html#general-branches)are** subdivisions** of a single legal entity which often share the head office’s resources (journals, taxes, accounts, fiscal positions) and are not consolidated in the same way.

## Consolidation tools[](#consolidation-tools)

**Several tools** combined together will contribute to the construction of the financial consolidation:

- 

**Account Mapping:**Similar accounts from different companies can be mapped together. This allows Odoo to combine them correctly in consolidated reports. To map accounts, go to Accounting ‣ Configuration ‣ Chart of Accounts. Click View on the account line. In the Mapping tab, enter a code in the corresponding company Code column to map the account.

Note

[ Import mapping](#consolidation-import-account-mapping)or merge existing accounts using the[ merging tool](#consolidation-merge-tool)can simplify the process.

When multiple accounts from one company are mapped to a single account in another, it is then possible to group the multiple accounts into a single line in the other company’s reporting by[ grouping by](../reporting/customize.html#customize-reports-lines-group-by)the* account code*(`account_code`) rather than the* account ID*(`account_id`).

Note

 Some reports, such as the[ profit and loss](../reporting.html#accounting-reporting-profit-and-loss), split the lines into different sections by account type. When these reports are grouped by account code, the section splits are maintained, but within each section, line grouping by account code is respected.

Example

 Belgian Company is a parent company with a subsidiary, American Company. American Company has five income accounts:

  - 

400000 Product Sales - Domestic

  - 

 400100 Product Sales - International

  - 

 410000 Service Revenue - Consulting

  - 

 420000 Subscription Revenue

  - 

 430000 Freight & Handling Revenue

 All five of the US income accounts correspond to one single income account (700000 Income) in the Belgian Company.

For the Belgian Company’s profit and loss report to show one line for all of the American Company’s combined income accounts related to the Belgian Company’s single income account, all five income accounts from the American Company must be mapped to The Belgian Company’s 700000 Income account, and the report’s lines must be[ grouped by](../reporting/customize.html#customize-reports-lines-group-by)the account code.

- 

**Multi-Ledgers:**Ledgers are fundamental to the process of consolidation. They are either:

  - 

*Regular Ledgers:*Each company in the consolidation scope has its own standard accounting ledger where all the regular day-to-day transactions are recorded. It excludes the company’s consolidation adjustment journals.

  - 

*Multi-Ledger for Consolidation:*The company doing the actual consolidation also has a special multi-ledger. This one includes all the other companies’ consolidation adjustments journals (the ones excluded from their own ledgers). This allows for viewing the total impact of all the adjustments.

To create a new ledger, go to Accounting ‣ Configuration ‣ Multi-Ledgers and hit the New button. Enter a name, pick the company the ledger is linked to and most importantly, determine which journals are to be excluded from the ledger.

- **Multi-Company Selector:**The consolidated view can be accessed using the multi-company

 selector. Selecting the consolidating company as the current company and making the other companies visible in the selector, all the journal items are displayed from the consolidating company’s perspective.

- **Horizontal Groups:**Odoo’s reporting tools allow for combining multi-ledgers and using

 horizontal groups to view the consolidated Balance Sheet or P&L. They also show how much each company contributes to the overall consolidated figures.

Follow these steps to create an Horizontal Group:

  - 

Activate the[ developer mode](../../../general/developer_mode.html#developer-mode).

  - 

Go to Accounting ‣ Configuration ‣ Horizontal Groups and click New.

  - 

Add a Group Name and select the Reports where the horizontal group can be used.

  - 

In the Field column, click Add a line.

  - 

In the Create rules window, add a Field and create a new Domain rule if needed. Then, click Save & Close.

Important

 When opened, financial reports usually default to a statutory view, using the company’s regular ledger (including its consolidation adjustment). To see the full consolidation picture,**make sure to select the multi-ledger** that includes all the consolidation adjustments.

- 

**Cumulative Translation Adjustments:**When consolidating companies with different currencies, Odoo handles the translation.

  - 

*Equity accounts:*Use the historical exchange rate.

  - 

*Profit & Loss (P&L) accounts:*Use the average exchange rate.

  - 

*Balance sheet accounts (excluding equity):*Use the closing exchange rate.

Important

 The rates used are those of the company currently selected.

## Account merging[](#account-merging)

Accounts can be merged to reduce the number of accounts and standardize them across companies. This is optional; consolidation works without it.

To use the merge tool, select all the companies with an account that needs to be merged in the company selector in the top right corner of the screen.

Then, go to Accounting ‣ Configuration ‣ Chart of Accounts and select the accounts to merge. Click the** Actions menu and select Merge accounts.

In the Merge accounts window, enable the Group by name?option if needed and click Merge.

The selected accounts are then merged into a single shared account, accessible by all the chosen companies, just as if the account had been directly created to be shared.

## Account unmerging[](#account-unmerging)

Accounts can also be unmerged if needed.

Warning

 Note that unmerging accounts** will not unmerge the chatters** of the accounts. Once merged, the changes’ histories are permanently merged.

To unmerge accounts, select a company with a shared account in the company selector at the top right corner of the screen. Then, go to Accounting ‣ Configuration ‣ Chart of Accounts and select the account to unmerge. Click the** Actions menu and select Unmerge accounts.

An Odoo Warning confirmation pop-up window will appear, listing how the accounts will be split.

Click Unmerge. A new account linked to each company will be created for the previously shared account.

## Import a mapping[](#import-a-mapping)

To** import an account mapping**, select all the related companies in the company selector at the top right corner of the screen and go to Accounting ‣ Configuration ‣ Chart of Accounts.

First, to choose the fields to export, select the accounts, click the** Actions button and select Export. Then, in the Export data window, add the Code mapping/Code,Code Mapping/Company and External ID fields using the** icon and click Export. No other field is required.

Second, rework it in a spreadsheet adding the desired code for each company on desired accounts.

Third, to reimport the file (xlsx or csv format) in Odoo, click Import and, in the Import Chart of Accounts section, click Import CoA. In the Accounting Import Guide, drop or click Upload Data File to import the file. Then, click Import.

Finally, the codes now take into account the mapping company per company.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/get_started/consolidation.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](journals.html)|
- [previous](chart_of_accounts.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Get started](../get_started.html)»
- [Consolidation]()