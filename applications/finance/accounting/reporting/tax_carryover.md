> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/reporting/tax_carryover.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/reporting/tax_carryover.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/reporting/tax_carryover.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/reporting/tax_carryover.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/reporting/tax_carryover.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/reporting/tax_carryover.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/reporting/tax_carryover.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/reporting/tax_carryover.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/reporting/tax_carryover.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/reporting/tax_carryover.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/reporting/tax_carryover.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/reporting/tax_carryover.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/reporting/tax_carryover.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/reporting/tax_carryover.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/reporting/tax_carryover.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/reporting/tax_carryover.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/reporting/tax_carryover.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/reporting/tax_carryover.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/reporting/tax_carryover.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/reporting/tax_carryover.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/reporting/tax_carryover.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](analytic_accounting.html)|
- [previous](tax_returns.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Reporting](../reporting.html)»
- [Tax carryover]()

# Tax carryover[](#tax-carryover)

When performing tax reports, the** tax carryover** feature allows carrying amounts from one period to another without creating new entries.

It has been created to meet the legal requirements of specific locations, where amounts must be transferred from period to period (for example, because the total of the line is negative).

The feature is activated by default in countries where it is required, such as Belgium, France, and Italy. There is no specific configuration required.

Let’s take an example of a Belgian company that created a credit note of 100 for one of their customers. The due tax is 21%.

In this case, as per local regulation, grid 81 of the tax report may contain a negative amount. But it must be declared to the government as zero, and the negative amount should be carried over to the next period.

If we go to Accounting app ‣ Reporting ‣ Tax Report, a pop-up on line 81 explains that the amount will be carried over in the next period.

At the time of the tax closing period, the tax report shows that the amount was carried over from the previous period. It also indicates the amount that will be carried over to this line in the next period based on the existing transactions and the carryover from the previous period.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/reporting/tax_carryover.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](analytic_accounting.html)|
- [previous](tax_returns.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Reporting](../reporting.html)»
- [Tax carryover]()