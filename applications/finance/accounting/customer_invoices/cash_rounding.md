> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/customer_invoices/cash_rounding.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/customer_invoices/cash_rounding.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/customer_invoices/cash_rounding.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/customer_invoices/cash_rounding.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](deferred_revenues.html)|
- [previous](credit_notes.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Cash rounding]()

# Cash rounding[](#cash-rounding)

**Cash rounding** is required when the lowest physical denomination of currency, or the smallest coin, is higher than the minimum unit of account.

For example, some countries require their companies to round up or down the total amount of an invoice to the nearest five cents, when the payment is made in cash.

## Configuration[](#configuration)

Go to Accounting ‣ Configuration ‣ Settings and enable* Cash Rounding*, then click on* Save*.

Go to Accounting ‣ Configuration ‣ Cash Roundings, and click on* Create*.

Define here your* Rounding Precision*,*Rounding Strategy*, and* Rounding Method*.

Odoo supports two** rounding strategies**:

- 

**Add a rounding line**: a* rounding* line is added on the invoice. You have to define which account records the cash roundings.

- 

**Modify tax amount**: the rounding is applied in the taxes section.

## Apply roundings[](#apply-roundings)

When editing a draft invoice, open the* Other Info* tab, go to the* Accounting Information* section, and select the appropriate* Cash Rounding Method*.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/customer_invoices/cash_rounding.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](deferred_revenues.html)|
- [previous](credit_notes.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Customer invoices](../customer_invoices.html)»
- [Cash rounding]()