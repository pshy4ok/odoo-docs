> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/get_started/journals.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/get_started/journals.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/get_started/journals.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/get_started/journals.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/get_started/journals.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/get_started/journals.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/get_started/journals.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/get_started/journals.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/get_started/journals.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/get_started/journals.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/get_started/journals.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/get_started/journals.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/get_started/journals.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/get_started/journals.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/get_started/journals.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/get_started/journals.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/get_started/journals.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/get_started/journals.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/get_started/journals.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/get_started/journals.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/get_started/journals.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](multi_currency.html)|
- [previous](consolidation.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Get started](../get_started.html)»
- [Journals]()

# Journals[](#journals)

Journal entries are recorded in different** journals** to maintain an organized record of a company’s financial transactions. Odoo uses six different types of journals to organize accounting records:

- 

[Bank](#accounting-journals-bank)

- 

[Cash](#accounting-journals-cash)

- 

[Credit Card](#accounting-journals-credit)

- 

[Sales](#accounting-journals-sales)

- 

[Purchase](#accounting-journals-purchase)

- 

[Miscellaneous](#accounting-journals-misc)

Note

 It is possible to have multiple journals of the same type, such as two separate bank journals, each for a unique bank account, or two separate sales journals to track B2B versus B2C income.

Each card on the Accounting Dashboard represents a journal. To edit the configuration of a journal, click the**(vertical ellipsis)on the journal card, then click Configuration. Alternatively, go to Accounting ‣ Configuration ‣ Journals to select and edit an existing journal or to create a new one.

While different journal types have slightly different fields to configure, some fields are consistent across all the journal types:

- 

Short Code: Each journal must have a unique code (from 1 to 5 characters long). The short code is used as the prefix for all journal entries belonging to this journal.

- 

Currency: If desired, set the currency of this journal. For bank and cash journals, this is the currency of the journal’s[ transactions](../bank/transactions.html). This field is only visible when[ multiple currencies](multi_currency.html)are enabled.

The Advanced Settings tab contains more technical options:

- 

Allowed accounts: Limit which accounts are available when recording journal entries in this journal. Leave this field blank to allow all accounts.

- 

Email Alias: Set an email address to create journal entries by digitizing PDFs sent to this address. This is most commonly used to create[ customer invoices and vendor bills](../vendor_bills/invoice_digitization.html#accounting-bill-digitization-email-alias).

- 

Secure Posted Entries with Hash: Restrict the[ alterability](../reporting/data_inalterability.html)of this journal’s entries to comply with tax authorities in certain countries.

Warning

 The Secure Posted Entries with Hash option cannot be removed from a journal once the journal has a posted journal entry.

Note

- 

 Bank and cash journals do not have the Secure Posted Entries with Hash or Email Alias fields.

- 

If an[ alias domain](../../../general/email_communication/email_servers_inbound.html#email-inbound-custom-domain)has not yet been configured, a link to** Configure Alias Domain is displayed instead of the Email Alias field.

## Bank, cash, and credit card journals[](#bank-cash-and-credit-card-journals)

Bank, cash, and credit card journals share the following features:

- 

Suspense Account:[Transactions](../bank/transactions.html)on this journal are posted on this account until they are reconciled, at which point this account is replaced with the account the transaction was reconciled against. At any moment, the suspense account’s balance in the general ledger shows the balance of transactions that have not yet been reconciled.

Note

 When a bank transaction is reconciled, the journal entry is modified to replace the bank suspense account with the account of the journal item it is reconciled with. This account is usually either:

  - 

the[ outstanding receipts or payments account](#accounting-journals-outstanding-accounts)if reconciling with a registered payment; or

  - 

 the account receivable or payable if reconciling with an invoice or bill directly.

- 

Dedicated Payment Sequence: Tick this field to use separate sequences for payments and transactions posted on this journal.

Note

 If the Dedicated Payment Sequence field is ticked, payments that use an[ outstanding account](#accounting-journals-outstanding-accounts)will have references that add P before the journal’s short code. Otherwise, the references will begin with PAY.

The Incoming Payments and Outgoing Payments tabs contain the[ payment methods](../payments.html#accounting-payments-payment-methods)of this journal. Different payment methods are available depending on the journal type. If desired, set[ outstanding accounts](#accounting-journals-outstanding-accounts)on the payment methods.

See also

- 

[ Bank and cash accounts](../bank.html)

- 

[Multi-currency system](multi_currency.html)

- 

[Transactions](../bank/transactions.html)

- 

[Bank configuration](https://www.youtube.com/watch?v=tVhhXw-VnGE)

### Outstanding accounts[](#outstanding-accounts)

By default, payments in Odoo do not create journal entries, but they can be configured to create journal entries by using** outstanding accounts** on[ bank](#accounting-journals-bank)and[ cash](#accounting-journals-cash)journals.

- 

An** outstanding receipts account** is where incoming payments are posted until they are linked with incoming bank transactions.

- 

An** outstanding payments account** is where outgoing payments are posted until they are linked with outgoing bank transactions.

These accounts are usually of[ type](chart_of_accounts.html#chart-of-account-type)Current Assets and Current Liabilities.

Payments that are registered in Odoo are posted to the outstanding receipts and outstanding payments accounts until they are reconciled. At any moment, the outstanding receipts account’s balance in the general ledger shows the balance of registered incoming payments that have not yet been reconciled, and the outstanding payments account’s balance in the general ledger shows the balance of registered outgoing payments that have not yet been reconciled.

#### Configuration[](#configuration)

To configure outstanding accounts, go to Accounting ‣ Configuration ‣ Journals and select or create a bank or cash journal. In the Incoming Payments and Outgoing Payments tabs, set Outstanding Receipts accounts and Outstanding Payments accounts for each payment method that you want to create journal entries.

Note

- 

 If the main bank account of the journal is added as an outstanding receipts account or outstanding payments account, when a payment is registered, the invoice or bill’s status is directly set to Paid.

- 

If the outstanding receipts or outstanding payments account for a payment method is left blank, registering a payment with that payment method will not create any journal entry.

### Bank[](#bank)

Bank journals are used to record journal entries related to[ bank transactions](../bank/transactions.html)and incoming and outgoing[ payments](../payments.html). The following fields are specific to bank journals:

- 

Bank Account: This Bank and Cash type account is the default account for this bank journal.

- 

Account Number: The bank account’s number is used when registering payments and is required for generating outgoing payment files, such as[ SEPA](../payments/pay_sepa.html)or[ NACHA](../../fiscal_localizations/united_states.html#l10n-us-nacha). To edit the bank account details, click on the**(Internal link)button next to the Account Number and update the account information accordingly.

- 

Bank: The bank name is used when registering payments and is required for generating outgoing payment files. To edit the bank account details, click on the**(Internal link)button next to the Bank name and update the account information accordingly.

- 

Bank Feeds: Define the method of creating bank[ transactions](../bank/transactions.html), whether Manual or via[ Online Synchronization](../bank/bank_synchronization.html).

- 

Split Transactions: Split collective payments for CODA files.

Multiple payment methods are available for bank journals, as are configurations for generating outgoing payment files, such as[ SEPA](../payments/pay_sepa.html)or[ NACHA](../../fiscal_localizations/united_states.html#l10n-us-nacha).

### Cash[](#cash)

Cash journals are used to record journal entries related to cash[ transactions](../bank/transactions.html). The following fields are specific to cash journals:

- 

Cash Account: This Bank and Cash type account is the default account for this cash journal.

- 

Profit Account: This Income or Other Income type account is used to register a profit when the ending balance of a cash register is greater than expected.

- 

Loss Account: This Expenses type account is used to register a loss when the ending balance of a cash register is less than expected.

Only manual payment methods are available for cash journals.

### Credit card[](#credit-card)

Credit card journals are used to record journal entries related to credit cards. The following fields are specific to credit card journals:

- 

Journal Account: This Credit Card type account is the default account for this credit card journal.

- 

Bank Feeds: Define the method of creating credit card transactions, whether manual or via[ Online Synchronization](../bank/bank_synchronization.html).

Only manual payment methods are available for credit card journals.

## Sales, purchase, and miscellaneous journals[](#sales-purchase-and-miscellaneous-journals)

### Sales[](#sales)

Sales journals, also known as income journals, are used to record journal entries related to[ customer invoices](../customer_invoices.html). The following fields are specific to customer invoice journals:

- 

Default Income Account: Invoices in this journal use this Income or Other Income type account unless overwritten by another income account set on the product category, product, or invoice line itself.

- 

Dedicated Credit Note Sequence: Check this box to use a separate sequence for the reference of credit notes that increments separately from the main invoice sequence and adds an` R` to the reference before the journal’s short code.

- 

Dedicated Debit Note Sequence: Check this box to use a separate sequence for the reference of credit notes that increments separately from the main invoice sequence and adds a` D` before the journal’s short code.

Sales journals have additional fields in the Advanced Settings tab that allow you to set the default communication format that will appear on customer invoices so that the customer can refer to that particular invoice when making a payment:

- 

Communication Type: Choose if the format of the payment reference communicated to the customer should be based on the invoice number or the customer’s number.

- 

Communication Standard: Choose the format of the payment reference itself that is communicated to the customer.

### Purchase[](#purchase)

Purchase journals are used to record journal entries related to[ vendor bills](../vendor_bills.html). The following fields are specific to purchase journals:

- 

Default Expense Account: Vendor bills in this journal use this Expense type account unless overwritten by another expense account set on the product category, product, or expense.

- 

Private Part Account: Select the account to be used to register the private part of mixed expenses.

- 

Dedicated Credit Note Sequence: Check this box to use a separate sequence for the reference of credit notes that increments separately from the main vendor bill sequence and adds an` R` to the reference before the journal’s short code.

- 

Dedicated Debit Note Sequence: Check this box to use a separate sequence for the reference of credit notes that increments separately from the main invoice sequence and adds a` D` before the journal’s short code.

### Miscellaneous[](#miscellaneous)

Miscellaneous journals are used to record journal entries that are not related to any of the other journal types such as tax closing journal entries.

See also

- 

[ Tax return eLearning](https://www.odoo.com/slides/slide/tax-return-10564)

- 

[Tax return (VAT report)](../reporting/tax_returns.html)

- 

[Taxes](../taxes.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/get_started/journals.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](multi_currency.html)|
- [previous](consolidation.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Get started](../get_started.html)»
- [Journals]()