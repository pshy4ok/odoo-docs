> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/taxes/retention.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/taxes/retention.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/taxes/retention.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/taxes/retention.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/taxes/retention.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/taxes/retention.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/taxes/retention.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/taxes/retention.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/taxes/retention.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/taxes/retention.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/taxes/retention.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/taxes/retention.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/taxes/retention.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/taxes/retention.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/taxes/retention.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/taxes/retention.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/taxes/retention.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/taxes/retention.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/taxes/retention.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/taxes/retention.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/taxes/retention.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](vat_verification.html)|
- [previous](tax_computation.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Taxes](../taxes.html)»
- [Withholding taxes]()

# Withholding taxes[](#withholding-taxes)

A** withholding tax**, also known as retention tax, mandates the payer of a customer invoice to deduct a tax from the payment and remit it to the government. Typically, a tax is included in the subtotal to calculate the total amount paid, while withholding taxes are directly subtracted from the payment.

## Configuration[](#configuration)

In Odoo, a withholding tax is defined by creating a negative tax. To create one, go to Accounting ‣ Configuration ‣ Taxes and, in the Amount field, enter a negative amount.

Then, go to the Advanced Options tab and create a retention Tax Group.

Tip

 If the retention is a percentage of a regular tax, create a Tax with a Tax Computation as a Group of Taxes. Then, set both the regular tax and the retention one in the Definition tab.

## Retention taxes on invoices[](#retention-taxes-on-invoices)

Once the retention tax has been created, it can be used on customer forms, sales orders, and customer invoices. Several taxes can be applied on a single customer invoice line.

See also

[ Taxes](../taxes.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/taxes/retention.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](vat_verification.html)|
- [previous](tax_computation.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Taxes](../taxes.html)»
- [Withholding taxes]()