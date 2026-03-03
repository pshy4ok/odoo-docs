> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/bank/reconciliation_models.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/bank/reconciliation_models.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/bank/reconciliation_models.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/bank/reconciliation_models.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/bank/reconciliation_models.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/bank/reconciliation_models.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/bank/reconciliation_models.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/bank/reconciliation_models.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/bank/reconciliation_models.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/bank/reconciliation_models.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/bank/reconciliation_models.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/bank/reconciliation_models.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/bank/reconciliation_models.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/bank/reconciliation_models.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/bank/reconciliation_models.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/bank/reconciliation_models.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/bank/reconciliation_models.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/bank/reconciliation_models.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/bank/reconciliation_models.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/bank/reconciliation_models.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/bank/reconciliation_models.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](internal_transfers.html)|
- [previous](reconciliation.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Bank and cash accounts](../bank.html)»
- [Reconciliation models]()

# Reconciliation models[](#reconciliation-models)

Reconciliation models are custom rules that complement the[ default set of matching rules](reconciliation.html#accounting-reconciliation-reconcile)and enable more advanced automation of the[ bank reconciliation](reconciliation.html)process. These models are especially useful when dealing with recurring flows like writing off bank fees or[ cash discounts](../customer_invoices/cash_discounts.html).

See also

[ Odoo Tutorials: Reconciliation models](https://www.odoo.com/slides/slide/reconciliation-models-6858)

## Configuration[](#configuration)

To access reconciliation models, go to the Accounting Dashboard, click the**(dropdown menu)menu on the bank journal, and select Models under the Reconciliation section.

To create a new reconciliation model, click New.

Reconciliation models can be either Manual or Automated. Manual reconciliation models appear as[ possible action buttons](reconciliation.html#accounting-reconciliation-action-buttons)when[ reconciling](reconciliation.html). Automatic reconciliation models apply automatically to transactions that meet the reconciliation model’s[ matching conditions](#accounting-rec-models-conditions).

Each reconciliation model is configured with[ matching conditions](#accounting-rec-models-conditions)to identify the relevant bank transactions and[ Counterpart Items](#accounting-rec-models-counterpart)to be generated during reconciliation.

Tip

 To create an activity on the transaction, select which type of activity to create in the Next Activity field.

Important

 If a record matches with several reconciliation models, the first one in the* sequence* of models is applied. Rearrange the order by dragging and dropping the handle next to the name.

### Matching conditions[](#matching-conditions)

A reconciliation model’s matching conditions determine to which transactions it applies.

The following fields can be used to restrict the reconciliation model’s availability to transactions that meet the conditions:

- 

Journals

- 

 Partners

- 

 Amount: Select Is lower than or equal to,Is greater than or equal to, or Is between and enter the amount(s).

- 

Label: Select Contains,Not Contains, or Match Regex and enter the transaction label’s matching condition.

Tip

[ Regular expressions](https://regexone.com/), often abbreviated as** regex**, can be used in Odoo in various ways to search, validate, and manipulate data. Regex can be powerful but also complex, so it’s essential to use it judiciously.

To use regular expressions in a reconciliation model, set the Label to Match Regex and add an expression. Odoo automatically retrieves the transactions that match the regex expression and the conditions specified in the reconciliation model.

Note

 A transaction must meet all conditions for the reconciliation model to be available for it. If no condition is defined (i.e., if all fields are left blank), the reconciliation model will be available for all transactions.

### Counterpart items[](#counterpart-items)

Each line in the Counterpart items tab creates a journal item with the specified details:

- 

Partner: Select the partner, if any, to set on the journal item.

- 

Account: Select the account, if any, to set on the journal item.

- 

Amount Type: Select how the amount of the journal item should be calculated:

  - 

Fixed: Use a fixed amount.

  - 

Percentage of balance: Use a percentage of the remaining balance of the transaction, regardless of the transaction total.

  - 

Percentage of statement line: Use a percentage of the transaction total, regardless of the remaining balance of the transaction.

  - 

From label: Use a percentage from the transaction’s label using regex.

- 

Amount: Enter the amount to be used on the journal item. This field will be either a fixed amount, percentage amount, or regex depending on the Account Type.

- 

Taxes: Select a tax, if any, to set on the journal item. This field is hidden behind the**(settings adjust)icon by default.

- 

Analytic: Select an analytic distribution, if any, to set on the journal item.

- 

Label: Enter a label, if any, to set on the journal item.

Note

- 

 While neither the Partner nor Account fields are mandatory, at least one of the two must be set for the reconciliation model to work correctly.

- 

The reconciliation model can be used for[ partner mapping](#accounting-rec-models-partner)if the Counterpart Items include a Partner but no Account.

## Default reconciliation models[](#default-reconciliation-models)

In Odoo, different models are available by default depending on the company’s[ fiscal localization](../../fiscal_localizations.html). These can be updated if needed. The following reconciliation models exist across most fiscal localizations.

### Internal Transfers[](#internal-transfers)

The Internal Transfers reconciliation model is used for making[ internal transfers](internal_transfers.html)from one bank or cash account to another by moving the entire transaction’s balance to a liquidity or internal transfer account. To fully transfer the amount from one account to another, this reconciliation model must be used on both the incoming journal’s transaction and the outgoing journal’s transaction.

See also

[ Internal transfers](internal_transfers.html)

### Bank Fees[](#bank-fees)

The Bank Fees reconciliation model generates a counterpart item that moves the remaining balance of a transaction to a bank fees account (that varies by[ fiscal localization](../../fiscal_localizations.html)) and includes “Bank Fees” in the Label of the new item that it creates. This reconciliation model is only applicable to transactions whose label contains “Bank Fees” due to its[ matching conditions](#accounting-rec-models-conditions).

Example

 An outgoing bank transaction for $103 is partially matched with a vendor bill for $100, leaving $3 of the transaction still unreconciled. Use the Bank Fees reconciliation model to create a new counterpart item for $3 and reconcile it with the remaining $3 of the bank transaction.

### Cash Discount[](#cash-discount)

The Cash Discount reconciliation model generates a counterpart item that moves the remaining balance of a transaction to a cash discount account (that varies by[ fiscal localization](../../fiscal_localizations.html)) and includes “Cash Discount” in the Label of the new item that it creates.

See also

[ Cash discounts and tax reduction](../customer_invoices/cash_discounts.html)

## Partner mapping[](#partner-mapping)

Partner mapping allows you to establish rules for automatically matching transactions to the correct partner account, saving time and reducing the risk of errors that can occur during manual reconciliation. For example, you can create a partner mapping rule for incoming payments with specific reference numbers or keywords in the transaction description. When an incoming payment meets these criteria, Odoo automatically maps it to the corresponding customer’s account.

To create a partner mapping rule, configure any[ matching conditions](#accounting-rec-models-conditions), such as a specific transaction label, and then configure the Partner and any other relevant fields in the[ Counterpart Items](#accounting-rec-models-counterpart)tab. Setting an Account is not mandatory for partner mapping.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/bank/reconciliation_models.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](internal_transfers.html)|
- [previous](reconciliation.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Bank and cash accounts](../bank.html)»
- [Reconciliation models]()