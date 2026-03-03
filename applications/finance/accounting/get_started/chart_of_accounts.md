> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/get_started/chart_of_accounts.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/get_started/chart_of_accounts.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/get_started/chart_of_accounts.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/get_started/chart_of_accounts.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/get_started/chart_of_accounts.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/get_started/chart_of_accounts.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/get_started/chart_of_accounts.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/get_started/chart_of_accounts.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/get_started/chart_of_accounts.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/get_started/chart_of_accounts.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/get_started/chart_of_accounts.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/get_started/chart_of_accounts.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/get_started/chart_of_accounts.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/get_started/chart_of_accounts.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/get_started/chart_of_accounts.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/get_started/chart_of_accounts.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/get_started/chart_of_accounts.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/get_started/chart_of_accounts.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/get_started/chart_of_accounts.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/get_started/chart_of_accounts.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/get_started/chart_of_accounts.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](consolidation.html)|
- [previous](cheat_sheet.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Get started](../get_started.html)»
- [Chart of accounts]()

# Chart of accounts[](#chart-of-accounts)

The** chart of accounts (COA)**is the list of all the accounts used to record financial transactions in the general ledger of an organization. The chart of accounts can be found under Accounting ‣ Configuration ‣ Chart of Accounts.

When browsing your chart of accounts, you can sort the accounts by Code,Account Name, or Type, but other options are available in the drop-down menu

##  Configuration of an account[](#configuration-of-an-account)

The country you select during the creation of your database (or additional company in your database) determines which[ fiscal localization package](../../fiscal_localizations.html)is installed by default. This package includes a standard chart of accounts already configured according to the country’s regulations. You can use it directly or set it according to your company’s needs.

To create a new account, go to Accounting ‣ Configuration ‣ Chart of Accounts, click Create, and fill in (at the minimum) the required fields (Code, Account Name, Type).

Warning

 It is not possible to modify the** fiscal localization** of a company once a journal entry has been posted.

### Code and name[](#code-and-name)

Each account is identified by its Code and Name, which also indicate the account’s purpose.

### Type[](#type)

Correctly configuring the** account type** is critical as it serves multiple purposes:

- 

Information on the account’s purpose and behavior

- 

 Generate country-specific legal and financial reports

- 

 Set the rules to close a fiscal year

- 

 Generate opening entries

 To configure an account type, open the Type field’s drop-down selector and select the corresponding type from the following list:
 | 

Report
 | 

 Category
 | 

 Account Types
 | 

 Description
 | 

 Balance Sheet
 | 

 Assets
 | 

 Receivable
 | 

 Money owed to the company by customers for goods or services delivered
 | 

 Bank and Cash
 | 

 Funds held in company bank accounts or on hand as cash
 | 

 Current Assets
 | 

 Short-term assets expected to be converted into cash within a year
 | 

 Non-current Assets
 | 

 Long-term assets not expected to be converted to cash within a year
 | 

 Prepayments
 | 

 Payments made in advance for goods or services to be received in the future
 | 

 Fixed Assets
 | 

 Tangible long-term assets like buildings, machinery, and vehicles used in operation and subject to depreciation
 | 

 Liabilities
 | 

 Payable
 | 

 Money the company owes to suppliers or vendors
 | 

 Credit Card
 | 

 Balances and transactions associated with company credit card usage
 | 

 Current Liabilities
 | 

 Obligations due within one year, such as short-term loans or accrued expenses
 | 

 Non-current Liabilities
 | 

 Long-term debts and financial obligations due beyond one year
 | 

 Equity
 | 

 Equity
 | 

 The owner’s residual interest in the company after liabilities are deducted from assets
 | 

 Current Year Earnings
 | 

 The company’s net profit or loss accumulated in the current fiscal year
 | 

 Profit & Loss
 | 

 Income
 | 

 Income
 | 

 Revenue generated from the company’s primary business activities
 | 

 Other Income
 | 

 Revenue from secondary or non-operational sources, like interest or asset sales
 | 

 Expense
 | 

 Expense
 | 

 Costs incurred during operations to generate revenue
 | 

 Depreciation
 | 

 The allocation of the cost of tangible assets over their useful life
 | 

 Cost of Revenue
 | 

 Direct costs attributable to the production or delivery of goods and services
 | 

 Other
 | 

 Other
 | 

 Off-Balance Sheet
 | 

 Transactions not displayed on the balance sheet or profit and loss report

####  Assets[](#assets)

Some** account types** can** automate** the creation of[ asset](../vendor_bills/assets.html#assets-automation)entries. To** automate** entries, click View on an account line and go to the Automation tab.

You have three choices for the Automation tab:

- 

No: this is the default value. Nothing happens.

- 

Create in draft: whenever a transaction is posted on the account, a draft entry is created but not validated. You must first fill out the corresponding form.

- 

Create and validate: you must also select a Deferred Expense Model. Whenever a transaction is posted on the account, an entry is created and immediately validated.

### Default taxes[](#default-taxes)

In the View menu of an account, select a** default tax** to be applied when this account is chosen for a product sale or purchase.

### Tags[](#tags)

Some accounting reports require** tags** to be set on the relevant accounts. To add a tag, under View, click the Tags field and select an existing tag or Create a new one.

### Account groups[](#account-groups)

**Account groups** are useful to list multiple accounts as* sub-accounts* of a bigger account and thus consolidate reports such as the** Trial Balance**. By default, groups are handled automatically based on the code of the group. For example, a new account` 131200` is going to be part of the group` 131000`. You can attribute a specific group to an account in the Group field under View.

#### Create account groups manually[](#create-account-groups-manually)

Note

 Regular users should not need to create account groups manually. The following section is only intended for rare and advanced use cases.

To create a new account group, activate[ developer mode](../../../general/developer_mode.html#developer-mode)and head to Accounting ‣ Configuration ‣ Account Groups. Here, create a new group and enter the name, code prefix, and company to which that group account should be available. Note that you must enter the same code prefix in both From and to fields.

To display your** Trial Balance** report with your account groups, go to Accounting ‣ Reporting ‣ Trial Balance, then open the Options menu and select Hierarchy and Subtotals.

### Allow reconciliation[](#allow-reconciliation)

To keep the reconciliation process simple, when reconciling a bank, cash, or credit card transaction with an existing journal item, only journal items that debit or credit accounts with the Allow reconciliation option enabled are displayed as possible matches.

To enable this option on an account, tick the Allow Reconciliation checkbox in the account’s settings, and Save; or enable the button from the chart of accounts view.

### Shared Accounts[](#shared-accounts)

The** Shared Accounts** feature allows the creation of a single account for a specific purpose and sharing it between multiple companies. It is especially useful for multi-company environments where a similar account might be used across different companies.

### Deprecated[](#deprecated)

It is not possible to delete an account once a transaction has been recorded on it. You can make them unusable by using the** Deprecated** feature: check the Deprecated box in the account’s settings, and Save.

See also

- 

[ Accounting cheat sheet](cheat_sheet.html)

- 

[Non-current assets and fixed assets](../vendor_bills/assets.html)

- 

[Deferred expenses](../vendor_bills/deferred_expenses.html)

- 

[Deferred revenues](../customer_invoices/deferred_revenues.html)

- 

[Fiscal localizations](../../fiscal_localizations.html)

- 

[Odoo Tutorials: Chart of accounts](https://www.odoo.com/slides/slide/chart-of-accounts-6834)

- 

[Odoo Tutorials: Update your chart of accounts](https://www.odoo.com/slides/slide/update-your-chart-of-accounts-6391)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/get_started/chart_of_accounts.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](consolidation.html)|
- [previous](cheat_sheet.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Get started](../get_started.html)»
- [Chart of accounts]()