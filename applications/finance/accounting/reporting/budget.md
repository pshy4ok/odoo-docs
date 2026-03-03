> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/reporting/budget.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/reporting/budget.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/reporting/budget.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/reporting/budget.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/reporting/budget.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/reporting/budget.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/reporting/budget.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/reporting/budget.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/reporting/budget.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/reporting/budget.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/reporting/budget.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/reporting/budget.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/reporting/budget.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/reporting/budget.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/reporting/budget.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/reporting/budget.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/reporting/budget.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/reporting/budget.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/reporting/budget.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/reporting/budget.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/reporting/budget.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](intrastat.html)|
- [previous](analytic_accounting.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Reporting](../reporting.html)»
- [Budgets]()

# Budgets[](#budgets)

[Analytic budgets](#accounting-budgets-analytic-budgets)track specific activities and projects using analytic accounts, helping businesses make informed decisions about specific departments, projects, or other groups of transactions. In contrast,[financial budgets](#accounting-budgets-financial)are tied to the general ledger accounts that appear on the profit and loss and focus on the company’s overall economic position.

## Analytic budgets[](#analytic-budgets)

Analytic budgets allow for allocating and tracking income and expenses in detail, breaking down costs and revenues by specific projects, departments, or groups of transactions. Analytic budgets can be applied across various departments or projects to measure profitability and performance. Odoo manages analytic budgets using[ analytic accounting](analytic_accounting.html).

To activate the option for creating analytic budgets, go to Accounting ‣ Configuration ‣ Settings, and enable Budget Management in the Analytics section.

Important

 Odoo structures budgets using[ plans](analytic_accounting.html#accounting-analytic-accounting-analytic-plans)and[ accounts](analytic_accounting.html#accounting-analytic-accounting-analytic-accounts), which must be configured* before* creating a budget.

### Set an analytic budget[](#set-an-analytic-budget)

To create a new budget, go to Accounting ‣ Accounting ‣ Analytic Budgets and click New. Make sure the following fields are appropriately completed:Budget Name,Period, and Budget Type.

Click Add a line in the Budget Lines tab to structure the budget with the[ analytic plans](analytic_accounting.html#accounting-analytic-accounting-analytic-plans)and[ accounts](analytic_accounting.html#accounting-analytic-accounting-analytic-accounts)previously created. While the[ analytic plans](analytic_accounting.html#accounting-analytic-accounting-analytic-plans)correspond to the column names, select the[ analytic accounts](analytic_accounting.html#accounting-analytic-accounting-analytic-accounts)to define the budget lines and set the amounts for each in the Budgeted column. Once all the budget lines are settled, click Open. If changes need to be made once the budget’s status is Open, there are two options:

- 

Reset to Draft: To overwrite the data, then reopen the budget.

- 

Revise: A new budget will be created. Once it is Open, a Rev reference is added to the Budget Name. The original budget is then Revised.

### Check an analytic budget[](#check-an-analytic-budget)

Once the budget is Open, two additional columns are available:Committed and Achieved. These columns’ amounts are automatically calculated based on the related[ analytic distribution](analytic_accounting.html#accounting-analytic-accounting-analytic-distribution)of journal items. When the[ analytic distribution](analytic_accounting.html#accounting-analytic-accounting-analytic-distribution)of a journal item within the budget’s period is updated, the budget’s columns for the analytic account(s) selected in the distribution are automatically updated. The Achieved amount reflects the current result according to the items of confirmed journal entries for the associated[ analytic account](analytic_accounting.html#accounting-analytic-accounting-analytic-accounts). In contrast, the Committed amount displays the full value of the Achieved amount, plus any confirmed purchase orders that have not yet been billed.

Note

- 

 When a line in a request for quotation or purchase order includes an analytic distribution, a Budget smart button appears, providing a link to the[ budget report](#accounting-budgets-analytic-budget-reporting)for more details.

- 

For Open budgets, if a request for quotation or a purchase order is created using the associated analytic distribution and exceeds the allocated budget amount, the corresponding purchase order line is highlighted in red.

To reveal the Theoretical amount or percentage, use the**(adjust settings) icon in the Budget Lines’ header. The Theoretical amount represents the amount of money that could theoretically have been spent or should have been received based on the current date relative to the start/end dates. Click Details to open a filtered view of the[ budget report](#accounting-budgets-analytic-budget-reporting)related to that specific budget line.

Note

 Deleting a budget is only allowed in the Draft and Cancelled stages.

To view the budget lines of one or multiple budgets directly from the Budgets list view, select the budget(s) and click Budget Lines.

### Generate periodic budgets[](#generate-periodic-budgets)

To create periodic budgets (monthly, quarterly, and yearly) for the selected Analytic Plans, click Generate. A new budget is created for each Period between the start and end dates:

- 

If a single analytic plan is selected, each budget includes a line for each account in that analytic plan.

- 

If multiple analytic plans are selected, each budget includes a line for each account/analytic plan combination.

To generate periodic budgets, follow these steps:

- 

In the Budgets list view, click Generate.

- 

In the Generate Budget window, set the dates and select the Period and the Analytic Plans.

- 

Click Split to create the periodic budgets.

- 

Click Budgets in the top-left corner to return to the Budgets list view.

- 

One by one, click on the different periodic budgets with the Draft status to open them and set the amounts in the Budgeted column for each analytic account linked to the chosen analytic plans.

- 

Click Open for each periodic budget.

### Reporting[](#reporting)

To perform various reporting actions, go to Accounting ‣ Reporting ‣ Budget Report, then:

- 

Track, analyze, and compare budget data.

- 

Filter and group data using the**(plus-square) or**(minus-square)icon.

- 

Drill down into the report to see more details on the actual amounts and transactions.

- 

Export the data for further analysis or reporting needs.

## Financial budgets[](#financial-budgets)

Financial budgets are structured around specific income and expense accounts and transactions for official financial reporting and compliance purposes.

Note

 Financial budgets are available on the[ Profit and Loss](../reporting.html#accounting-reporting-profit-and-loss)report.

### Set a financial budget[](#set-a-financial-budget)

To create a new financial budget, follow these steps:

- 

Go to Accounting ‣ Reporting ‣ Profit and Loss to open the[ Profit and Loss](../reporting.html#accounting-reporting-profit-and-loss)report.

- 

Click the**(calendar)button to use the date selector and choose a period.

- 

Click the** Budget button and name the budget. A new column labeled with the budget name will appear next to the Balance column.

- 

Assign amounts to each account requiring analysis.

- 

A new%column will appear to the right of the new budget column, indicating the current status.

Different financial budgets can be created using these steps for comparison purposes.

Note

 The date selector enables the division of periods and navigation between periods, automatically updating the amounts accordingly.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/reporting/budget.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](intrastat.html)|
- [previous](analytic_accounting.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Reporting](../reporting.html)»
- [Budgets]()