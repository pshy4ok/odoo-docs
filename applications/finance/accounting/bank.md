> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/bank.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/bank.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/bank.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/bank.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/bank.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/bank.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/bank.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/bank.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/bank.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/bank.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/bank.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/bank.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/bank.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/bank.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/bank.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/bank.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/bank.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/bank.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/bank.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/bank.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/bank.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](bank/bank_synchronization.html)|
- [previous](payments/trusted_accounts.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Accounting and Invoicing](../accounting.html)»
- [Bank and cash accounts]()

# Bank and cash accounts[](#bank-and-cash-accounts)

You can manage as many bank or cash accounts as needed on your database. Configuring them correctly allows you to have all your banking data up-to-date and ready for[ reconciliation](bank/reconciliation.html)with your journal entries.

In Odoo Accounting, each bank account has a dedicated journal set to post all entries in a dedicated account. Both the journal and the account are automatically created and configured whenever you add a bank account.

Note

[ Cash journals](get_started/journals.html#accounting-journals-cash)and accounts must be configured manually.

Bank journals are displayed by default on the Accounting Dashboard in the form of cards which include action buttons.

## Manage bank and cash accounts[](#manage-bank-and-cash-accounts)

### Connect a bank for automatic synchronization[](#connect-a-bank-for-automatic-synchronization)

To connect your bank account to your database, go to the Accounting Dashboard and on the kanban card of an unconnected bank, click Search over 26000 banks. Select your bank from the list, click on Connect, and follow the instructions.

See also

[ Bank synchronization](bank/bank_synchronization.html)

### Create a bank account[](#create-a-bank-account)

If your banking institution is not available in Odoo, or if you don’t want to connect your bank account to your database, you can configure your bank account manually.

To manually add a bank account, go to the Accounting Dashboard and on the kanban card of an unconnected bank, click Search over 26000 banks. Then, click on Record transactions manually(at the bottom right), fill out the bank information, and click Create.

Note

- 

 Odoo automatically detects the bank account type (e.g., IBAN) and enables some features accordingly.

- 

A default[ bank journal](get_started/journals.html#accounting-journals-bank)is available and can be used to configure your bank account by going to Accounting ‣ Configuration ‣ Accounting: Journals ‣ Bank. Open it and edit the different fields to match your bank account information.

- [Bank synchronization](bank/bank_synchronization.html)
  - [Ponto](bank/bank_synchronization/ponto.html)
- [Transactions](bank/transactions.html)
- [Bank reconciliation](bank/reconciliation.html)
- [Reconciliation models](bank/reconciliation_models.html)
- [Internal transfers](bank/internal_transfers.html)
- [Manage a bank account in a foreign currency](bank/foreign_currency.html)
- [Loans management](bank/loans.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/bank.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](bank/bank_synchronization.html)|
- [previous](payments/trusted_accounts.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Accounting and Invoicing](../accounting.html)»
- [Bank and cash accounts]()