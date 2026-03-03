> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/bank/bank_synchronization/ponto.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/bank/bank_synchronization/ponto.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/bank/bank_synchronization/ponto.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/bank/bank_synchronization/ponto.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../transactions.html)|
- [previous](../bank_synchronization.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Finance](../../../../finance.html)»
- [Accounting and Invoicing](../../../accounting.html)»
- [Bank and cash accounts](../../bank.html)»
- [Bank synchronization](../bank_synchronization.html)»
- [Ponto]()

# Ponto[](#ponto)

[Ponto](https://myponto.com/)is a paid third-party service that enables companies and professionals to connect multiple bank accounts to a single platform. It provides a unified view of all transactions within a single interface. When integrated with Odoo, it automatically synchronizes bank transactions directly into its database.

Note

 Using Ponto is subject to applicable fees.

See also

- 

[ Bank synchronization](../bank_synchronization.html)

- 

[Financial institutions connected to Ponto](https://www.isabelgroup.eu/banks)

## Configuration[](#configuration)

To connect a bank with Odoo using Ponto as the third-party provider, follow these steps:

- 

Set up your email address: Click the profile icon in the upper-right corner, select My profile, and fill in the Email field.

- 

[Create a Ponto account](#accounting-bank-synchronization-ponto-ponto-account-creation)if needed.

- 

[Connect Odoo to your bank](#accounting-bank-synchronization-ponto-odoo-connection).

### Ponto account creation[](#ponto-account-creation)

- 

Access the[ Ponto website](https://myponto.com).

- 

Click Login, then Not a user yet?and follow the instructions to create a new account.

Note

 Use the same email address as the one[ used for your Odoo profile](#accounting-bank-synchronization-ponto-configuration).

- 

After logging in, create an Organization and provide the necessary contact details.

- 

Give consent to Ponto to access the bank account data.

- 

Click Accounts,Add account, then Choose your bank, enter the bank account reference, and follow the on-screen steps to complete the linking process.

- 

Add all relevant bank accounts that need to be synchronized with Odoo, then proceed to the next steps.

### Connection with Odoo[](#connection-with-odoo)

When[ connecting a bank to Odoo](../bank_synchronization.html#accounting-bank-synchronization-first-synchronization)using Ponto as the third-party provider, follow these steps:

- 

When connecting to the desired bank, make sure Ponto is selected as the third-party Provider.

- 

Select the account(s) to grant Ponto access to account balances and transactions, then confirm the selection.

- 

Authorize Odoo to request account information and initiate payment orders.

- 

Select the specific bank account to connect.

Tip

- 

 Make sure to check the consent checkbox to allow information to be shared with Odoo.

- 

Select all accounts that need access and synchronization, including those from other banking institutions.

See also

[ Update synchronization credentials](../bank_synchronization.html#accounting-bank-synchronization-update-credentials)

## Vendor payments with Ponto[](#vendor-payments-with-ponto)

Important

 Before managing vendor payments with Ponto, make sure the following steps are completed:

- 

[SEPA Credit Transfer is activated (SCT)](../../payments/pay_sepa.html#accounting-pay-sepa-activate-sepa).

- 

[The SEPA Credit Transfer payment method has been added to the bank journal](../../payments/pay_sepa.html#accounting-pay-sepa-activate-sepa-bank-journal).

- 

[The vendor’s bank account has been marked as trusted](../../payments/trusted_accounts.html).

- 

The Account Online Payment(`account_online_payment`) module is[ installed](../../../../general/apps_modules.html#general-install).

To register a vendor payment using Ponto, follow these steps:

- 

Go to Accounting ‣ Vendors ‣ Payments and create the payment. Fill in the relevant bank Journal field, select[ SEPA Credit Transfer](../../payments/pay_sepa.html#accounting-pay-sepa-registering-payments-sepa)as the Payment Method, and enter the Vendor Bank Account. Then click Confirm.

- 

Go to Accounting ‣ Vendors ‣ Batch Payments and[ create a batch](../../payments/batch.html#accounting-batch-creation). Select the same bank Journal and Payment Method, and click Add a line to select the payment created in the previous step.

- 

Click Initiate Payment to connect to Ponto and follow the steps to sign the payment.

## Troubleshooting[](#troubleshooting)

See also

[ Bank synchronization troubleshooting](../bank_synchronization.html#accounting-bank-synchronization-troubleshooting)

### Why has the authorization expired?[](#why-has-the-authorization-expired)

Every six months (180 days), the connection between a bank account and Ponto must be re-authorized via the[ Ponto website](https://myponto.com). Failure to do so will result in synchronization stopping for those accounts.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/bank/bank_synchronization/ponto.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../transactions.html)|
- [previous](../bank_synchronization.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Finance](../../../../finance.html)»
- [Accounting and Invoicing](../../../accounting.html)»
- [Bank and cash accounts](../../bank.html)»
- [Bank synchronization](../bank_synchronization.html)»
- [Ponto]()