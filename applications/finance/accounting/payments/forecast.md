> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/payments/forecast.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/payments/forecast.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/payments/forecast.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/payments/forecast.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/payments/forecast.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/payments/forecast.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/payments/forecast.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/payments/forecast.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/payments/forecast.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/payments/forecast.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/payments/forecast.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/payments/forecast.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/payments/forecast.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/payments/forecast.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/payments/forecast.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/payments/forecast.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/payments/forecast.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/payments/forecast.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/payments/forecast.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/payments/forecast.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/payments/forecast.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](trusted_accounts.html)|
- [previous](pay_checks.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Payments](../payments.html)»
- [Forecast future bills to pay]()

# Forecast future bills to pay[](#forecast-future-bills-to-pay)

In Odoo, you can manage payments by setting automatic** Payments Terms** and** follow-ups**.

## Configuration: payment terms[](#configuration-payment-terms)

In order to track vendor conditions, we use** Payment Terms** in Odoo. They allow keeping track of due dates on invoices. Examples of** Payment Terms** are:

- 

50% within 30 days

- 

 50% within 45 days

 To create them, go to Accounting ‣ Configuration ‣ Invoicing: Payment Terms and click on Create to add new terms or click existing ones to modify them.

See also

[ Odoo Tutorials: Payment Terms](https://www.odoo.com/slides/slide/payment-terms-terms-and-conditions-6852)

Once** Payment Terms** are defined, you can assign them to your vendor by default. To do so, go to Vendors ‣ Vendors, select a vendor, click the Sales & Purchase tab, and select a specific** Payment Term**. This way, every time you purchase from this vendor, Odoo automatically proposes the chosen Payment Term.

Note

 If you do not set a specific Payment Term on a vendor, you can still set one on the vendor bill.

## Forecast bills to pay with the aged payable report[](#forecast-bills-to-pay-with-the-aged-payable-report)

To track amounts to be paid to the vendors, use the** Aged Payable** report. To access it, go to Accounting ‣ Reporting ‣ Partner Reports: Aged Payable. This report gives you a summary per vendor of the amounts to pay, compared to their due date (the due date being computed on each bill using the terms). This report tells you how much you will have to pay within the following months.

## Select bills to pay[](#select-bills-to-pay)

You can get a list of all your vendor bills by going to Vendors ‣ Bills. To view only the bills that you need to pay, click Filters ‣ Bills to Pay. To view only overdue payments, select the Overdue filter instead.

You can also group bills by their due date by clicking Group By ‣ Due Date and selecting a time period.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/payments/forecast.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](trusted_accounts.html)|
- [previous](pay_checks.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Payments](../payments.html)»
- [Forecast future bills to pay]()