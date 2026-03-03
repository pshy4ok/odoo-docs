> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/bank/internal_transfers.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/bank/internal_transfers.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/bank/internal_transfers.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/bank/internal_transfers.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/bank/internal_transfers.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/bank/internal_transfers.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/bank/internal_transfers.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/bank/internal_transfers.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/bank/internal_transfers.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/bank/internal_transfers.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/bank/internal_transfers.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/bank/internal_transfers.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/bank/internal_transfers.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/bank/internal_transfers.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/bank/internal_transfers.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/bank/internal_transfers.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/bank/internal_transfers.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/bank/internal_transfers.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/bank/internal_transfers.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/bank/internal_transfers.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/bank/internal_transfers.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](foreign_currency.html)|
- [previous](reconciliation_models.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Bank and cash accounts](../bank.html)»
- [Internal transfers]()

# Internal transfers[](#internal-transfers)

Internal money transfers can be handled in Odoo. At least two bank or cash accounts are needed to make internal transfers.

See also

[ How to add an additional bank account](../bank.html#accounting-bank-create)

## Configuration[](#configuration)

An internal transfer account is automatically created on your database based on your company’s[ localization](../../fiscal_localizations.html)and depending on your country’s legislation. To modify the default Internal Transfer account, go to Accounting ‣ Configuration ‣ Settings and scroll down to the Default Accounts section.

## Register an internal transfer from one bank to another[](#register-an-internal-transfer-from-one-bank-to-another)

When money is transferred from one bank or cash account to another, that amount appears as two transactions on the corresponding journals, whether the transactions are created manually, via import, or via[ bank synchronization](bank_synchronization.html). When reconciling the transaction, select the Internal Transfers[ reconciliation model](reconciliation_models.html)button. This reconciliation model button writes the transaction off to the Internal Transfer account.

Important

 Remember to reconcile the transaction for both the outgoing transaction on the journal that sends the payment and the incoming transaction on the journal that receives the payment.

Example

 Take, for example, a transfer of $1000 from Bank A to Bank B:

- 

Bank journal (Bank A)
 | 

**Account**
 | 

** Debit**
 | 

** Credit**
 | 

 Bank A account
 |  | 

$1,000
 | 

** Internal transfer account**
 | 

**$1,000**
 | 
- 

 Bank journal (Bank B)
 | 

**Account**
 | 

** Debit**
 | 

** Credit**
 | 

 Bank B account
 | 

$1,000
 |  | 

** Internal transfer account**
 |  | 

**$1,000**

 See also

- 

[ Bank reconciliation](reconciliation.html)

- 

[Reconciliation models](reconciliation_models.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/bank/internal_transfers.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](foreign_currency.html)|
- [previous](reconciliation_models.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Bank and cash accounts](../bank.html)»
- [Internal transfers]()