> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/get_started/tax_units.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/get_started/tax_units.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/get_started/tax_units.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/get_started/tax_units.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/get_started/tax_units.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/get_started/tax_units.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/get_started/tax_units.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/get_started/tax_units.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/get_started/tax_units.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/get_started/tax_units.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/get_started/tax_units.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/get_started/tax_units.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/get_started/tax_units.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/get_started/tax_units.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/get_started/tax_units.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/get_started/tax_units.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/get_started/tax_units.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/get_started/tax_units.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/get_started/tax_units.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/get_started/tax_units.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/get_started/tax_units.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../taxes.html)|
- [previous](avg_price_valuation.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Get started](../get_started.html)»
- [Tax units]()

# Tax units[](#tax-units)

Important

 This is only applicable to multi-company environments.

A** tax unit** is a group of VAT-taxable enterprises that are legally independent of each other but are closely linked financially, organizationally, and economically and therefore considered the same VAT-taxable enterprise.**Tax units** are not mandatory, but if created, constituent companies of the unit must belong to the same** country**, use the same** currency**, and one company must be designated as the** representative** company of the** tax unit**.**Tax units** receive a specific** tax ID** intended only for** tax returns**.**Constituent** companies keep their** tax ID** used for** commercial purposes**.

Example

 Enterprise** A** owes €300.000,00 of VAT taxes and enterprise** B** can recover €280.000,00 of VAT taxes. They form up as a** tax unit** so that the two amounts balance out and must conjointly only pay €20.000,00 of VAT taxes.

## Configuration[](#configuration)

To create a** tax unit**, go to Accounting ‣ Configuration ‣ Tax Units, and click New. Enter a** name** for the unit, select a Country, the Companies to incorporate in the unit, the Main Company, and the Tax ID of the** constituent** company of that tax unit.

### Fiscal position[](#fiscal-position)

As transactions between constituents of the same** tax unit** are not subject to VAT, it is possible to create a[ tax mapping (fiscal position)](../taxes/fiscal_positions.html)to avoid the application of VAT on inter-constituent transactions.

Be sure a constituent company has been selected before, then go to Accounting ‣ Configuration ‣ Fiscal Positions, and Create a new** fiscal position**. Click the Tax Mapping tab, select the Tax on Product usually applied for** non-constituent** transactions, and in Tax to Apply, select the 0% tax to apply for** constituent** transactions.

Do the same for the Account Mapping tab if required, and repeat this process for** each** constituent company on your database.

Example

 Depending on your[ localization package](../../fiscal_localizations.html), taxes may vary from the screenshot displayed.

Then, assign the fiscal position by opening the** Contacts** app. Search for a** constituent** company, and open the contact’s** card**. Click the Sales & Purchase tab, and in the Fiscal Position field, input the** fiscal position** created for the** tax unit**. Repeat the process for each** constituent** company card form, on each company database.

See also

[ Fiscal positions (tax and account mapping)](../taxes/fiscal_positions.html).

## Tax report[](#tax-report)

The** representative** company can access the aggregated tax report of the** tax unit** by going to Accounting ‣ Reporting ‣ Tax Report, and selecting the** tax unit** in Tax Unit. This report contains the aggregated transactions of all** constituents** and the .XML export contains the name and VAT number of the** main** company.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/get_started/tax_units.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../taxes.html)|
- [previous](avg_price_valuation.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Get started](../get_started.html)»
- [Tax units]()