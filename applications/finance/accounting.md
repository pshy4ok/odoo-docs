> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](accounting/get_started.html)|
- [previous](../finance.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Finance](../finance.html)»
- [Accounting and Invoicing]()

# Accounting and Invoicing[](#accounting-and-invoicing)

Odoo Invoicing is a standalone app designed to create invoices, send them to customers, and manage payments. It also handles flows involving vendor bills. On the other hand, the Accounting app is a comprehensive accounting solution that allows the same actions and includes additional features such as standard financial reports, bank reconciliation, budgets, asset management, and more.

See also

[ Odoo Tutorials: Accounting](https://www.odoo.com/slides/accounting-19)
[

#### Get started

 Basic concepts of accounting and initial setup of your accounting
](accounting/get_started.html)[

#### Taxes

 Taxes, fiscal positions, and integrations
](accounting/taxes.html)[

#### Customer invoices

 Customer invoices, payment terms, and electronic invoicing
](accounting/customer_invoices.html)[

#### Vendor bills

 Vendor bills, assets, and invoice digitization (OCR)
](accounting/vendor_bills.html)[

#### Payments

 Invoices and bills payments (online, checks, batches) and follow-up on invoices
](accounting/payments.html)[

#### Bank and cash accounts

 Bank synchronization, reconciliation, and cash registers
](accounting/bank.html)[

#### Reporting

 Reporting, declarations, and analytic accounting
](accounting/reporting.html)

## Double-entry bookkeeping[](#double-entry-bookkeeping)

Odoo automatically creates all the underlying journal entries for all accounting transactions (e.g., customer invoices, vendor bills, point-of-sales orders, expenses, inventory valuations, etc.).

Odoo uses the double-entry bookkeeping system, whereby every entry needs a corresponding and opposite counterpart in a different account, with one account debited and the other credited. It ensures that all transactions are recorded accurately and consistently and that the accounts always balance.

See also

[ Accounting Cheat Sheet](accounting/get_started/cheat_sheet.html)

## Accrual and cash basis[](#accrual-and-cash-basis)

Both accrual and cash basis accounting are supported in Odoo. This allows reporting income and expense either when the transaction occurs (accrual basis) or when the payment is made or received (cash basis).

See also

[ Cash basis](accounting/taxes/cash_basis.html)

## Multi-company[](#multi-company)

[Multiple companies](../general/companies/multi_company.html)can be managed within the same database. Each company has its own[ chart of accounts](accounting/get_started/chart_of_accounts.html), but[ accounts can be shared](accounting/get_started/consolidation.html#consolidation-account-mapping), which is useful when viewing consolidation reports. Users can view records and reports from multiple companies simultaneously but can only work on a single company’s accounting at a time.

See also

- 

[ Multi-company](../general/companies/multi_company.html)

- 

[Inter-company transactions](../general/companies/multi_company.html#general-multi-company-inter-company-transactions)

## Multi-currency environment[](#multi-currency-environment)

A[ multi-currency](accounting/get_started/multi_currency.html)environment with an automated exchange rate to ease international transactions is available in Odoo. Every transaction is recorded in the company’s default currency; for transactions occurring in another currency, Odoo stores both the value in the company’s currency and the transactions’ currency value. Odoo generates currency gains and losses after reconciling the journal items.

See also

[ Manage a bank in a foreign currency](accounting/bank/foreign_currency.html)

## Branches[](#branches)

Parent[ companies](../general/companies.html)and their[ branches](../general/companies.html#general-companies-branches)can be managed within a single database, operating under shared accounting and reporting rules, including the following:

- 

The parent company’s[ chart of accounts](accounting/get_started/chart_of_accounts.html),[main currency](accounting/get_started/multi_currency.html), and[ taxes](accounting/taxes.html)apply to all branches.

- 

Branches can manage their own dedicated journals and related records.

- 

The parent company manages a common[ fiscal period](accounting/reporting/year_end.html#accounting-year-end-fiscal-years), so its[ lock and closing dates](accounting/reporting/year_end.html#accounting-year-end-lock-everything-date)apply across all branches. However, branches may set earlier lock dates if needed.

- 

The parent company can access all[ reports](accounting/reporting.html),[invoices](accounting/customer_invoices.html),[bills](accounting/vendor_bills.html), etc., from its branches, while each branch can only view its own data.

Note

 The[ Fiscal localization](fiscal_localizations.html)package is set on the parent company.

Warning

 Adding a branch to a company enables[ multi-company functions](../general/companies/multi_company.html).

For more information, refer to[ Odoo’s pricing page](https://www.odoo.com/pricing-plan)or contact your Odoo account manager.

### Reporting[](#reporting)

The parent company consolidates accounting operations from all branches, providing a centralized view of[ financial reports](accounting/reporting.html), such as profit and loss or balance sheets.

### VAT[](#vat)

Each company and branch must be configured with its own legal information, including a VAT number when applicable. Depending on the structure, branches may share the parent company’s VAT number or have their own, resulting in a common or separate[ VAT return](accounting/reporting/tax_returns.html).

This flexible setup allows users to generate individual reports and tax returns for each entity if needed.

## International standards[](#international-standards)

Odoo Accounting supports over 100 countries and provides standardized features and mechanisms applicable across all regions. Country-specific modules are included to comply with local accounting regulations.[Fiscal localizations](fiscal_localizations.html)handle regional requirements, such as charts of accounts, taxes, or any other legal obligations.

## Accounts receivable and payable[](#accounts-receivable-and-payable)

By default, one account is designated for accounts receivable entries and another for accounts payable entries. As transactions are linked to** contacts**, it is possible to run a report per customer, vendor, or supplier.

The** Partner Ledger** report displays the balance of customers and suppliers. To access it, go to Accounting ‣ Reporting ‣ Partner Ledger.

## Reporting[](#accounting-reporting)

The following financial[ reports](accounting/reporting.html)are available and updated in real-time:
 | 

Financial reports
 | 

 Statement
 | 

 Balance sheet
 | 

 Profit and loss
 | 

 Cash flow statement
 | 

 Executive summary
 | 

 Tax return
 | 

 EC sales list
 | 

 Audit
 | 

 General ledger
 | 

 Trial balance
 | 

 Journal audit
 | 

 Intrastat report
 | 

 Check register
 | 

 Partner
 | 

 Partner ledger
 | 

 Aged receivable
 | 

 Aged payable
 | 

 Management
 | 

 Invoice analysis
 | 

 Analytic report
 | 

 Audit trail
 | 

 Budget report
 | 

 Unrealized currency gains/losses
 | 

 Deferred revenue
 | 

 Deferred expense
 | 

 Depreciation schedule
 | 

 Disallowed expenses
 | 

 Loans analysis
 | 

 Product margins
 | 

 1099 report

 Tip

[ Create and customize reports](accounting/reporting/customize.html)with Odoo’s report engine.

### Tax return[](#tax-return)

In the[ Tax return](accounting/reporting/tax_returns.html#accounting-tax-returns-report), Odoo computes all accounting transactions for the specific tax period and uses these totals to calculate the tax obligation.

Note

 Depending on the country’s localization, an XML version of the tax report can be generated to be uploaded to the VAT platform of the relevant taxation authority.

## Bank synchronization[](#bank-synchronization)

The bank synchronization system directly connects with banking institutions to automatically import all transactions into the database. It gives an overview of the cash flow without logging into an online banking system or waiting for paper bank statements.

See also

[ Bank synchronization](accounting/bank/bank_synchronization.html)

## Inventory valuation[](#inventory-valuation)

Both periodic (manual) and perpetual (automated) inventory valuations are supported in Odoo. The available methods are Standard Price, Average Cost (AVCO), and First In First Out (FIFO).

See also

[ Valuation cheat sheet](../inventory_and_mrp/inventory/inventory_valuation/cheat_sheet.html)

## Retained earnings[](#retained-earnings)

Retained earnings are the portion of income retained by a business. Odoo calculates current year earnings in real-time, so no year-end journal or rollover is required. The profit and loss balance is automatically reported on the balance sheet report.

See also

[ Accounting Cheat Sheet](accounting/get_started/cheat_sheet.html)

## Fiduciaries[](#fiduciaries)

The Accounting Firms mode can be activated by going to Accounting ‣ Configuration ‣ Settings. When enabled:

- 

The document’s sequence becomes editable on all documents;

- 

The Total (tax incl.)field appears to speed up and control the encoding by automating line creation with the right account and tax;

- 

Invoice Date and Bill Date are pre-filled when encoding a transaction.

- 

A Quick encoding option is available for customer invoices and vendor bills.

## Accountant access rights[](#accountant-access-rights)

To grant access to the company’s accountant,[add the accountant as a new user](../general/users.html#users-add-individual)and configure the appropriate[ access rights](../general/users/access_rights.html)in the Accounting section to enable access to the company’s financial data:

- 

Accounting: Select Administrator.

- 

Bank: Allow bank account validation.

Note

 Adding an accountant as a new user in[ Odoo Online](../../administration/odoo_online.html)is free if the accountant has an Odoo account registered with the same email address as the one listed for the company user. However,[Odoo.sh](../../administration/odoo_sh.html)and[ Odoo On-premise](../../administration/on_premise.html)may involve extra charges for each additional user. For more pricing information, see[ Odoo’s pricing](https://www.odoo.com/pricing-plan).

For a multi-company environment, set the appropriate[ access](../general/users.html#users-multi-companies).

- [Get started](accounting/get_started.html)
  - [Accounting cheat sheet](accounting/get_started/cheat_sheet.html)
  - [Chart of accounts](accounting/get_started/chart_of_accounts.html)
  - [Consolidation](accounting/get_started/consolidation.html)
  - [Journals](accounting/get_started/journals.html)
  - [Multi-currency system](accounting/get_started/multi_currency.html)
  - [Average price on returned goods](accounting/get_started/avg_price_valuation.html)
  - [Tax units](accounting/get_started/tax_units.html)
- [Taxes](accounting/taxes.html)
  - [Cash basis taxes](accounting/taxes/cash_basis.html)
  - [Tax computation](accounting/taxes/tax_computation.html)
  - [Withholding taxes](accounting/taxes/retention.html)
  - [VAT numbers verification (VIES)](accounting/taxes/vat_verification.html)
  - [Fiscal positions (tax and account mapping)](accounting/taxes/fiscal_positions.html)
  - [AvaTax integration](accounting/taxes/avatax.html)
    - [AvaTax use](accounting/taxes/avatax/avatax_use.html)
    - [Avalara (Avatax) portal](accounting/taxes/avatax/avalara_portal.html)
  - [EU intra-community distance selling](accounting/taxes/eu_distance_selling.html)
  - [B2B (tax excluded) and B2C (tax included) pricing](accounting/taxes/B2B_B2C.html)
- [Customer invoices](accounting/customer_invoices.html)
  - [Invoicing processes](accounting/customer_invoices/overview.html)
  - [Delivery and invoice addresses](accounting/customer_invoices/customer_addresses.html)
  - [Payment terms and installment plans](accounting/customer_invoices/payment_terms.html)
  - [Default terms and conditions (T&C)](accounting/customer_invoices/terms_conditions.html)
  - [Cash discounts and tax reduction](accounting/customer_invoices/cash_discounts.html)
  - [Credit notes and refunds](accounting/customer_invoices/credit_notes.html)
  - [Cash rounding](accounting/customer_invoices/cash_rounding.html)
  - [Deferred revenues](accounting/customer_invoices/deferred_revenues.html)
  - [Electronic invoicing (EDI)](accounting/customer_invoices/electronic_invoicing.html)
  - [Invoice sequence](accounting/customer_invoices/sequence.html)
  - [Snailmail](accounting/customer_invoices/snailmail.html)
  - [EPC QR codes](accounting/customer_invoices/epc_qr_code.html)
  - [Incoterms](accounting/customer_invoices/incoterms.html)
- [Vendor bills](accounting/vendor_bills.html)
  - [Document digitization](accounting/vendor_bills/invoice_digitization.html)
  - [Non-current assets and fixed assets](accounting/vendor_bills/assets.html)
  - [Deferred expenses](accounting/vendor_bills/deferred_expenses.html)
  - [Vendor bill sequence](accounting/vendor_bills/sequence.html)
- [Payments](accounting/payments.html)
  - [Online payments](accounting/payments/online.html)
  - [Batch payments](accounting/payments/batch.html)
  - [SEPA Direct Debit (SDD) customer payments](accounting/payments/batch_sdd.html)
  - [Follow-up on invoices](accounting/payments/follow_up.html)
  - [Pay with SEPA](accounting/payments/pay_sepa.html)
  - [Pay by checks](accounting/payments/pay_checks.html)
  - [Forecast future bills to pay](accounting/payments/forecast.html)
  - [Trusted accounts (send money)](accounting/payments/trusted_accounts.html)
- [Bank and cash accounts](accounting/bank.html)
  - [Bank synchronization](accounting/bank/bank_synchronization.html)
    - [Ponto](accounting/bank/bank_synchronization/ponto.html)
  - [Transactions](accounting/bank/transactions.html)
  - [Bank reconciliation](accounting/bank/reconciliation.html)
  - [Reconciliation models](accounting/bank/reconciliation_models.html)
  - [Internal transfers](accounting/bank/internal_transfers.html)
  - [Manage a bank account in a foreign currency](accounting/bank/foreign_currency.html)
  - [Loans management](accounting/bank/loans.html)
- [Reporting](accounting/reporting.html)
  - [Tax return (VAT report)](accounting/reporting/tax_returns.html)
  - [Tax carryover](accounting/reporting/tax_carryover.html)
  - [Analytic accounting](accounting/reporting/analytic_accounting.html)
  - [Budgets](accounting/reporting/budget.html)
  - [Intrastat](accounting/reporting/intrastat.html)
  - [Data inalterability check report](accounting/reporting/data_inalterability.html)
  - [Silverfin integration](accounting/reporting/silverfin.html)
  - [Custom reports](accounting/reporting/customize.html)
  - [Year-end closing](accounting/reporting/year_end.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](accounting/get_started.html)|
- [previous](../finance.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Finance](../finance.html)»
- [Accounting and Invoicing]()