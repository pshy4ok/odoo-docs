> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/payments/batch.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/payments/batch.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/payments/batch.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/payments/batch.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/payments/batch.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/payments/batch.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/payments/batch.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/payments/batch.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/payments/batch.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/payments/batch.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/payments/batch.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/payments/batch.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/payments/batch.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/payments/batch.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/payments/batch.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/payments/batch.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/payments/batch.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/payments/batch.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/payments/batch.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/payments/batch.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/payments/batch.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](batch_sdd.html)|
- [previous](online.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Payments](../payments.html)»
- [Batch payments]()

# Batch payments[](#batch-payments)

Batch payments allow grouping payments from multiple customers or vendors into a single batch and generating a detailed deposit slip or payment file with a batch reference. This reference can be used during[ reconciliation](../bank/reconciliation.html)to match bank transactions with the corresponding payments. This feature is particularly useful for submitting[ SEPA Direct Debit payments](batch_sdd.html), depositing cash payments or[ checks](../payments.html#accounting-payments-checks), or generating outgoing payment files, such as[ SEPA](pay_sepa.html)or[ NACHA](../../fiscal_localizations/united_states.html#l10n-us-nacha).

## Configuration[](#configuration)

To enable batch payments, go to Accounting ‣ Configuration ‣ Settings, scroll down to the Customer Payments section, and enable Batch Payments.

## Batch creation[](#batch-creation)

To create a batch payment, follow these steps:

- 

Make sure all payments to be included in the batch have been[ registered](../payments.html#accounting-payments-from-invoice-bill).

- 

Go to Accounting ‣ Customers ‣ Payments.

- 

Select the payments to include in the batch.

Note

 All payments in the batch must use the same payment method. If needed, payments can be grouped using the Payment Method Line.

- 

Click Create batch or click** Actions and select Create batch payment.

- 

In the batch payment form, review the selected payments. If any individual payments were missed, click Add a line and select the missing payments to be included in the batch.

- 

Once all relevant payments are included, click Validate to finalize the batch.

Note

 Once validated, no additional payments can be added to a batch.

Tip

- 

 Click Print to download a list of the included payments.

- 

To view existing batch payments, go to Accounting ‣ Customers ‣ Batch Payments.

### Bank reconciliation[](#bank-reconciliation)

Once the bank transactions[ have been created](../bank/transactions.html)in your database, you can[ reconcile](../bank/reconciliation.html#accounting-reconciliation-reconcile)them with the batch payment.

See also

- 

[ Payments](../payments.html)

- 

[SEPA Direct Debit (SDD) customer payments](batch_sdd.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/payments/batch.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](batch_sdd.html)|
- [previous](online.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Payments](../payments.html)»
- [Batch payments]()