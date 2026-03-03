> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/canada.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/canada.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/canada.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/canada.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/canada.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/canada.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/canada.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/canada.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/canada.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/canada.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/canada.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/canada.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/canada.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/canada.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/canada.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/canada.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/canada.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/canada.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/canada.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/canada.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/canada.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](chile.html)|
- [previous](brazil.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Canada]()

# Canada[](#canada)

The Odoo Canada localization package provides tailored features and configurations for Canadian businesses.

A series of videos on the subject of Accounting are available through Odoo’s eLearning platform. These videos cover how to start from scratch, set up configurations, complete common workflows, and provide in-depth looks at some specific use cases.

See also

- 

[ Odoo Tutorials: Accounting & Invoicing](https://www.odoo.com/slides/accounting-and-invoicing-19)

- 

[Odoo SmartClass: Accounting](https://www.odoo.com/slides/smartclass-accounting-121)

## Configuration[](#configuration)

Below are the available modules in Odoo for accounting use in Canada.

### Modules installation[](#modules-installation)

[Install](../../general/apps_modules.html#general-install)the following modules to get all the features of the Canadian localization:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 Canada - Accounting
 | 

` l10n_ca`
 | 

 Base accounting module for Canadian localization.
 | 

Canada - Accounting Reports
 | 

` l10n_ca_reports`
 | 

 Adds Canadian accounting reports.
 | 

Canadian Checks Layout
 | 

` l10n_ca_check_printing`
 | 

 Enables the printing of payments on pre-printed check paper. Supports the three most common check formats and works natively with the linked checks from[ checkdepot.net](https://checkdepot.net/collections/computer-checks/Odoo).

- 

[Check on top: Quicken / QuickBooks standard](https://checkdepot.net/collections/computer-checks/odoo+top-check)

- 

[Check on middle: Peachtree standard](https://checkdepot.net/collections/computer-checks/odoo+middle-check)

- 

[Check on bottom: ADP standard](https://checkdepot.net/collections/computer-checks/odoo+Bottom-Check)

## Chart of accounts[](#chart-of-accounts)

The[ chart of accounts (COA)](../accounting/get_started/chart_of_accounts.html)for the Canadian localization, in Odoo, has accounts grouped into seven main categories, with corresponding numeric values that prefix individual journal entries:

- 

**Receivable**: the balance of money (or credit) due to the business for goods or services delivered or used, but not yet paid for by customers.AR is indicated by the journal code labeled (or beginning) with 1.

- 

**Payable**: the business’s short-term obligations owed to its creditors or suppliers, which have not yet been paid.AP is indicated by the journal code labeled (or beginning) with 2.

- 

**Equity**: the amount of money that would be returned to a company’s shareholders if all of the assets were liquidated and all of the company’s debt was paid off in the case of liquidation. Equity is indicated by the journal code labeled (or beginning) with 3 or 9.

- 

**Assets**: items listed on the balance sheet that contains economic value or have the ability to generate cash flows in the future, such as a piece of machinery, a financial security, or a patent. Assets are indicated by the journal code labeled (or beginning) with 1.

- 

**Liability**: refers to a company’s financial debts or obligations that arise during the course of business operations. Liabilities are indicated by the journal code labeled (or beginning) with 2.

- 

**Income**: synonymous with* net income*, this is the profit a company retains after paying off all relevant expenses from sales revenue earned. Income is indicated by the journal code labeled (or beginning) with 4 or 6.

- 

**Expenses**: the cost of operations that a company incurs to generate revenue. Expenses are indicated by the journal code labeled (or beginning) with a 6.

Tip

 Predefined accounts are included in Odoo, as part of the CoA that’s installed with the Canadian localization package. The accounts listed below are preconfigured to perform certain operations within Odoo. It is recommended to** not** delete these accounts; however, if changes are needed, rename the accounts instead.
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

## Fiscal positions[](#fiscal-positions)

Canadian tax rates and taxable items vary by province and territory. Default fiscal positions are automatically created when the Odoo** Accounting** application is installed. To manage or configure additional fiscal positions, navigate to Accounting ‣ Configuration ‣ Fiscal Positions.

The following fiscal positions are available by default:

- 

Alberta (AB)

- 

British Columbia (BC)

- 

Manitoba (MB)

- 

New Brunswick (NB)

- 

Newfoundland and Labrador (NL)

- 

Nova Scotia (NS)

- 

Northwest Territories (NT)

- 

Nunavut (NU)

- 

Ontario (ON)

- 

Prince Edward Islands (PE)

- 

Quebec (QC)

- 

Saskatchewan (SK)

- 

Yukon (YT)

- 

International (INTL)

Note

 When considering what taxes to be applied, it is the province where the delivery occurs that matters. Therefore, delivery is the responsibility of the vendor and is accounted for at the customer location.

Example

-  A delivery is made to a customer from another province.

Set the fiscal position on the customer’s record to the province of the customer.

- A customer from another province comes to pick up products.

No fiscal position should be set on the customer’s record.

- An international vendor doesn’t charge any tax, but taxes are charged by the customs broker.

Set the fiscal position on the vendor’s record to* International*.

- An international vendor charges provincial tax.

Set the fiscal position on the vendor’s record to your position.

See also

[ Fiscal positions (tax and account mapping)](../accounting/taxes/fiscal_positions.html)

## Taxes[](#taxes)

In Canada, tax rates and what is considered taxable vary by province and territory. Default* Sales* and* Purchases* taxes are created automatically when the Odoo** Accounting** application is installed. To manage existing or configure additional taxes, navigate to Accounting ‣ Configuration ‣ Taxes.

### AvaTax[](#avatax)

**Avalara AvaTax** is a cloud-based tax calculation and compliance software that integrates with Odoo for several localizations, including Canada. Integrating AvaTax with Odoo provides real-time and region-specific tax calculations when items are sold, purchased, and invoiced in the database.

Important

 AvaTax is available for integration with databases/companies that have locations in Canada and/or the United States. Reference the[ Fiscal country](../accounting/taxes/avatax.html#accounting-avatax-fiscal-country)documentation for more information.

See also

 Refer to the documentation articles below to integrate and configure an AvaTax account with an Odoo database:

- 

[AvaTax integration](../accounting/taxes/avatax.html)

- 

[Avalara management portal](../accounting/taxes/avatax/avalara_portal.html)

- 

[Calculate taxes with AvaTax](../accounting/taxes/avatax/avatax_use.html)

- 

Avalara’s support documents:[About AvaTax](https://community.avalara.com/support/s/document-item?language=en_US&bundleId=dqa1657870670369_dqa1657870670369&topicId=About_AvaTax.html&_LANG=enus)

## Reports[](#reports)

A number of[ report selections](../accounting/reporting.html)are readily available for the Canadian localization, under the Accounting app ‣ Reporting drop-down menu:

- 

[Balance Sheet](../accounting/reporting.html#accounting-reporting-balance-sheet): a “snapshot” of a company’s financial position at a specific point in time, which contains an overview of a company’s assets, liabilities, and equity.

Be sure to select the Balance sheet (CA)option from the** Report filter.

- 

[Profit & Loss](../accounting/reporting.html#accounting-reporting-balance-sheet): otherwise known as a* P&L statement* or* income statement*, provides a summary of a company’s revenues, expenses, and profits/losses over a given period of time.

Be sure to select the Profit and loss (CA)option from the** Report filter.

- 

Cash Flow Statement: shows how much cash and cash equivalents a company has received and spent in a given period.

- 

[Executive Summary](../accounting/reporting.html#accounting-reporting-executive-summary): an overview report that covers the key performance indicators of a company’s financial position, such as revenue, profit, and debt.

- 

[Tax Report](../accounting/reporting.html#accounting-reporting-tax-report): an official form filed for a tax authority that reports income, expenses, and other pertinent tax information. Tax reports allow taxpayers to calculate their tax liability, schedule tax payments, or request refunds for the overpayment of taxes. In Odoo, the tax report can be made monthly, every two months, quarterly, every 4 months, semi-annually, and annually.

See also

- 

[ Accounting reporting](../accounting/reporting.html)

- 

[Search, filter, and group records](../../essentials/search.html)

## Cash discount[](#cash-discount)

Cash discounts can be configured from Accounting app ‣ Payment Terms. Each payment term can be set up with a cash discount and reduced tax.

See also

[ Cash discounts and tax reduction](../accounting/customer_invoices/cash_discounts.html)

## Writing checks[](#writing-checks)

The Canadian localization allows users to print checks for vendor payments. Be sure the* Canadian Checks Layout*(`l10n_ca_check_printing`) module for the CA localization is[ installed](../../general/apps_modules.html#general-install).

To enable check printing from Odoo, navigate to Accounting ‣ Configuration ‣ Settings and find the Vendor Payments section. From here, tick the Checks checkbox to reveal several fields for check configuration.

Select a Check Layout from the drop-down menu:

- 

Print Check (Top) - CA

- 

 Print Check (Middle) - CA

- 

 Print Check (Bottom) - CA

 Next, choose whether or not to enable the Multi-Pages Check Stub checkbox.

Optionally set a Check Top Margin,Check Left Margin, or Check Right Margin if required.

Tick the Print Date Label checkbox if a date label is required.

Once all check configurations are complete,Save the settings.

Tip

 Some of the check formats may require pre-printed paper from a third party vendor.[Pre-printed checks from checkdepot.net](https://checkdepot.net/collections/odoo-checks)are recommended.

See also

[ Pay by checks](../accounting/payments/pay_checks.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/canada.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](chile.html)|
- [previous](brazil.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Canada]()