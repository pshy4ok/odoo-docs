> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/get_started/multi_currency.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/get_started/multi_currency.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/get_started/multi_currency.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/get_started/multi_currency.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/get_started/multi_currency.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/get_started/multi_currency.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/get_started/multi_currency.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/get_started/multi_currency.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/get_started/multi_currency.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/get_started/multi_currency.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/get_started/multi_currency.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/get_started/multi_currency.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/get_started/multi_currency.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/get_started/multi_currency.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/get_started/multi_currency.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/get_started/multi_currency.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/get_started/multi_currency.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/get_started/multi_currency.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/get_started/multi_currency.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/get_started/multi_currency.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/get_started/multi_currency.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](avg_price_valuation.html)|
- [previous](journals.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Get started](../get_started.html)»
- [Multi-currency system]()

# Multi-currency system[](#multi-currency-system)

Odoo allows you to issue invoices, receive bills, and record transactions in currencies other than the main currency configured for your company. You can also set up bank accounts in other currencies and run reports on your foreign currency activities.

See also

- 

[ Manage a bank account in a foreign currency](../bank/foreign_currency.html)

## Configuration[](#configuration)

### Main currency[](#main-currency)

The** main currency** is defined by default according to the company’s country. You can change it by going to Accounting ‣ Configuration ‣ Settings ‣ Currencies and changing the currency in the Main Currency setting.

### Enable foreign currencies[](#enable-foreign-currencies)

Go to Accounting ‣ Configuration ‣ Currencies, and enable the currencies you wish to use by toggling the Active button.

### Currency rates[](#currency-rates)

#### Manual update[](#manual-update)

To manually create and set a currency rate, go to Accounting ‣ Configuration ‣ Currencies, click on the currency you wish to change the rate of, and under the Rates tab, click Add a line to create a new rate.

#### Automatic update[](#automatic-update)

When you activate a second currency for the first time,Automatic Currency Rates appears under Accounting Dashboard ‣ Configuration ‣ Settings ‣ Currencies. By default, you have to click on the** Update now** button (🗘) to update the rates.

Odoo can update the rates at regular intervals. To do so, change the Interval from Manually to Daily,Weekly, or Monthly. You can also select the web service from which you want to retrieve the latest currency rates by clicking on the Service field.

### Exchange difference entries[](#exchange-difference-entries)

Odoo automatically records exchange differences entries on dedicated accounts, in a dedicated journal.

You can define which journal and accounts to use to** post exchange difference entries** by going to Accounting ‣ Configuration ‣ Settings ‣ Default Accounts and editing the Journal,Gain Account, and Loss Account.

Example

 If you receive a payment for a customer invoice one month after it was issued, the exchange rate has likely changed since. Therefore, this fluctuation implies some profit or loss due to the exchange difference, which Odoo automatically records in the default** Exchange Difference** journal.

### Chart of accounts[](#chart-of-accounts)

Each account can have a set currency. By doing so, all moves relevant to the account are forced to have that account’s currency.

To do so, go to Accounting ‣ Configuration ‣ Charts of Accounts and select a currency in the field Account Currency. If left empty, all active currencies are handled instead of just one.

### Journals[](#journals)

If a currency is set on a** journal**, that journal only handles transactions in that currency.

To do so, go to Accounting ‣ Configuration ‣ Journals, open the journal you want to edit, and select a currency in the field Currency.

## Multi-currency accounting[](#multi-currency-accounting)

### Invoices, bills, and other documents[](#invoices-bills-and-other-documents)

For all documents, you can select the currency and journal to use for the transaction on the document itself.

### Payment registration[](#payment-registration)

To register a payment in a currency other than your company’s main currency, click on the Register Payment payment button of your document and, in the pop-up window, select a** currency** in the Amount field.

### Bank transactions[](#bank-transactions)

When creating or importing bank transactions, the amount is in the company’s main currency. To input a** foreign currency**, select a currency in the Foreign Currency. Once selected, enter the Amount in your main currency for it to automatically get converted in the foreign currency in the Amount in Currency field.

When reconciling, Odoo displays both the foreign currency amount and the equivalent amount in your company’s main currency.

### Exchange rate journal entries[](#exchange-rate-journal-entries)

To see** exchange difference journal entries**, go to Accounting Dashboard ‣ Accounting ‣ Journals: Miscellaneous.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/get_started/multi_currency.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](avg_price_valuation.html)|
- [previous](journals.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Get started](../get_started.html)»
- [Multi-currency system]()