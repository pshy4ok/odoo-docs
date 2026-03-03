> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/bank/bank_synchronization.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/bank/bank_synchronization.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/bank/bank_synchronization.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/bank/bank_synchronization.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/bank/bank_synchronization.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/bank/bank_synchronization.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/bank/bank_synchronization.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/bank/bank_synchronization.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/bank/bank_synchronization.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/bank/bank_synchronization.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/bank/bank_synchronization.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/bank/bank_synchronization.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/bank/bank_synchronization.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/bank/bank_synchronization.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/bank/bank_synchronization.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/bank/bank_synchronization.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/bank/bank_synchronization.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/bank/bank_synchronization.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/bank/bank_synchronization.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/bank/bank_synchronization.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/bank/bank_synchronization.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](bank_synchronization/ponto.html)|
- [previous](../bank.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Bank and cash accounts](../bank.html)»
- [Bank synchronization]()

# Bank synchronization[](#bank-synchronization)

Odoo synchronizes directly with your bank institution to automatically import all bank transactions into the database. It supports over 26,000 financial institutions worldwide and relies on multiple[ third-party providers](#accounting-bank-synchronization-third-party-providers)to connect with banks.

Note

 To use this service, a valid Odoo Enterprise subscription is required.

Tip

 To check if your bank is compatible with Odoo, go to[ Odoo Accounting Features](https://www.odoo.com/app/accounting-features#part_5), and click See list of supported institutions in the Bank & Cash section.

See also

[ Transactions](transactions.html)

## Configuration[](#configuration)

### First synchronization[](#first-synchronization)

To synchronize the database with a bank, go to the Accounting Dashboard, click New, and select the Bank card. In the Add a Bank Account window, select the relevant bank and click Connect.

Tip

- 

 Alternatively, click the**(vertical ellipsis)icon of the Bank journal, and Connect bank, or click Search over 26000 banks in the Accounting dashboard.

- 

Depending on your bank and country, you can select the Type of account and/or choose another[ third-party provider](#accounting-bank-synchronization-third-party-providers)to connect with the bank if needed before clicking Connect.

- 

If your bank is not listed in the Search for an institution window, scroll down the list and click** Add new bank to create a bank account manually. Fill in the Account Number,Bank, and SWIFT Code, and click Connect. A bank journal is then created and named using the account number. Note that in this case, the bank is not synchronized.

- 

If issues occur during the first synchronization, check that no firewall or proxy is blocking the address[ https://production.odoofin.com/](https://production.odoofin.com/). Make sure your web browser allows pop-ups and that any ad-blocker is disabled.

Important

 When setting up bank synchronization, accounting transactions are automatically recorded from the date of the last transaction +1 day (e.g., if the last transaction date is 31/12/2025, the recording starts on 01/01/2026). If the journal contains no transactions, all available past transactions are retrieved. To limit the retrieval period, go to Accounting ‣ Accounting ‣ Lock Dates, and set a date in the Lock Everything field.

Note

- 

 Some banks are in a Beta status, meaning they’re not yet fully supported by third-party providers. This may lead to bugs or other issues. Although they can be used, Odoo does not provide technical support in this case.

- 

The[ third-party provider](#accounting-bank-synchronization-third-party-providers)may request more information to connect with a bank. This information is not stored on Odoo’s servers.

- 

To view all past synchronizations, activate the[ developer mode](../../../general/developer_mode.html#developer-mode)and go to Accounting ‣ Configuration ‣ Online Synchronization.

### Manual synchronization[](#manual-synchronization)

After the[ first synchronization](#accounting-bank-synchronization-first-synchronization), bank journals are synchronized by default every twelve hours. To manually trigger synchronization, go to the Accounting dashboard and click Fetch Transactions on the relevant bank journal.

Tip

 Alternatively, activate the[ developer mode](../../../general/developer_mode.html#developer-mode), go to Accounting ‣ Configuration ‣ Online Synchronization, select the relevant bank, and click Fetch transactions.

Note

- 

 Some banks do not support automatic transaction fetching. For these institutions, an error message appears during the automatic account synchronization, prompting the user to disable the automatic synchronization. This message is also logged in the chatter of the online synchronization. In such cases, disable the Automatic synchronization option in the corresponding bank’s Online Synchronization and make sure to perform manual synchronizations by clicking Fetch Transactions on the relevant bank journal.

- 

For some bank institutions, transactions can only be fetched up to three months in the past. If older transactions are needed, they can be[ imported](transactions.html#accounting-transactions-import).

### Update synchronization credentials[](#update-synchronization-credentials)

To update bank credentials, activate the[ developer mode](../../../general/developer_mode.html#developer-mode), and go to Accounting ‣ Configuration ‣ Online Synchronization. Open the connection that needs to be updated, click Update Credentials, and follow the steps.

Note

- 

 The steps may vary depending on the third-party provider, as each provider follows its own process.

- 

When updating bank credentials, make sure all accounts are selected for synchronization, including those from other banking institutions if applicable.

### Third-party providers[](#third-party-providers)

Odoo relies on third-party providers to securely connect to your bank accounts and automatically import transactions and financial data into the database. The following providers are used:

- 

[Plaid](https://plaid.com/discover-apps/)(supported in the[ United States of America and Canada](https://plaid.com/docs/institutions/))

- 

[Yodlee](https://www.yodlee.com/)(supported in Europe)

- 

[Salt Edge](https://www.saltedge.com/)(supported[ worldwide](https://www.saltedge.com/products/account_information/coverage))

- 

[Ponto](bank_synchronization/ponto.html)(supported in Europe)

- 

[Enable Banking](https://enablebanking.com/)(supported in[ Scandinavian countries](https://enablebanking.com/open-banking-apis))

Tip

 When[ connecting a bank to Odoo](#accounting-bank-synchronization-first-synchronization):

- 

Depending on your bank and country, change the default third-party provider when selecting the bank, if necessary.

- 

Make sure to check the consent checkbox to allow information to be shared with Odoo.

- 

Select all accounts that need access and synchronization, including those from other banking institutions.

See also

- 

[ Bank synchronization troubleshooting](#accounting-bank-synchronization-troubleshooting)

- 

[Salt Edge bank synchronization troubleshooting](#accounting-bank-synchronization-troubleshooting-saltedge)

- 

[Ponto bank synchronization troubleshooting](bank_synchronization/ponto.html#accounting-bank-synchronization-ponto-troubleshooting)

## Duplicate transactions[](#duplicate-transactions)

When importing transactions, some may appear[ duplicated](transactions.html#accounting-transactions-duplicate)due to the same online transaction identifier or the same currency, amount, account number, and date.

## Missing transactions[](#missing-transactions)

Missing or pending transactions are entries that the bank has not yet validated.

To find missing and pending transactions, access the[ bank reconciliation view](reconciliation.html#accounting-reconciliation-access), click the**(gear)icon, and select Find Missing Transactions.

To import a posted missing transaction, select it and click Import Transactions.

Note

- 

 Make sure the connection with the bank is active to find missing transactions.

- 

Pending transactions cannot be imported.

## Troubleshooting[](#troubleshooting)

See also

[ Bank synchronization troubleshooting - Ponto](bank_synchronization/ponto.html#accounting-bank-synchronization-ponto-troubleshooting)

### Synchronization errors or disconnections[](#synchronization-errors-or-disconnections)

To report a connection error to[ Odoo support](https://www.odoo.com/help), activate the[ developer mode](../../../general/developer_mode.html#developer-mode), go to Accounting ‣ Configuration ‣ Online Synchronization, select the failed connection, and copy the error description and the reference.

If the connection with the proxy is lost and reconnection using the Reconnect option isn’t successful, contact[ support](https://www.odoo.com/help)directly. Provide the client ID or the error reference from the chatter.

### Why is the synchronization not working in real-time?[](#why-is-the-synchronization-not-working-in-real-time)

Synchronization is not designed to work in real time, as third-party providers synchronize accounts at different intervals. To manually trigger synchronization and retrieve bank transactions, go to the Accounting Dashboard, and click Fetch Transactions.

Alternatively, to synchronize and fetch transactions, activate the[ developer mode](../../../general/developer_mode.html#developer-mode)and go to Accounting ‣ Configuration ‣ Online Synchronization.

Some providers restrict refreshes to once per day. If transactions have already been fetched, clicking Fetch Transactions again may not retrieve the latest data.

Transactions may appear on a bank account, but cannot be fetched if they have a Pending status; only transactions with a Posted status are retrieved.

### Why do my transactions only synchronize when I refresh manually?[](#why-do-my-transactions-only-synchronize-when-i-refresh-manually)

Some banks implement additional security measures and require extra steps, such as an SMS or email authentication code, or another type of MFA. As a result, the third-party provider cannot retrieve transactions until the security code is provided.

### Why are no transactions visible?[](#why-are-no-transactions-visible)

There are a few possible reasons for this issue:

- 

No bank accounts were synchronized during the[ first synchronization](#accounting-bank-synchronization-first-synchronization).

- 

There may be no new transactions available to fetch.

If the bank account is correctly linked to a journal, but posted transactions still aren’t visible in the database, contact[ support](https://www.odoo.com/help).

### Why are no accounts shown after synchronization?[](#why-are-no-accounts-shown-after-synchronization)

During the synchronization process, a bank institution was selected, but no bank accounts from this institution were authorized during the[ first synchronization](#accounting-bank-synchronization-first-synchronization).

### Saltedge troubleshooting[](#saltedge-troubleshooting)

#### Why is there an error when deleting a synchronization in Odoo?[](#why-is-there-an-error-when-deleting-a-synchronization-in-odoo)

Odoo can’t permanently delete the connection established with the banking institution. However, it revokes consent, which prevents Odoo from accessing the account. The error message indicates that the consent has been revoked, but the record could not be deleted as it remains in Salt Edge.

To delete the connection, connect to the[ Salt Edge account](https://www.saltedge.com/dashboard)and manually remove the synchronization. Once this is done, the record can be deleted in Odoo.

#### I have an error saying that this account has already been synchronized[](#i-have-an-error-saying-that-this-account-has-already-been-synchronized)

The bank account has already been synchronized with Salt Edge. Access the Salt Edge[ dashboard](https://www.saltedge.com/dashboard)to check if a connection with the same credentials exists. There are two options:

- 

If a connection with the same credentials exists in Salt Edge but has not been synchronized with Odoo, delete the existing connection and create a new one from the Odoo database.

- 

If a connection with the same credentials exists in Salt Edge and has already been synchronized with Odoo,[update the synchronization credentials](#accounting-bank-synchronization-update-credentials)to reactivate the connection.

- [Ponto](bank_synchronization/ponto.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/bank/bank_synchronization.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](bank_synchronization/ponto.html)|
- [previous](../bank.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Bank and cash accounts](../bank.html)»
- [Bank synchronization]()