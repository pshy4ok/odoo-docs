> Source: https://www.odoo.com/documentation/19.0/applications/finance/accounting/taxes/vat_verification.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/accounting/taxes/vat_verification.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/accounting/taxes/vat_verification.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/accounting/taxes/vat_verification.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/accounting/taxes/vat_verification.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/accounting/taxes/vat_verification.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/accounting/taxes/vat_verification.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/accounting/taxes/vat_verification.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/accounting/taxes/vat_verification.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/accounting/taxes/vat_verification.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/accounting/taxes/vat_verification.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/accounting/taxes/vat_verification.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/accounting/taxes/vat_verification.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/accounting/taxes/vat_verification.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/accounting/taxes/vat_verification.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/accounting/taxes/vat_verification.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/accounting/taxes/vat_verification.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/accounting/taxes/vat_verification.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/accounting/taxes/vat_verification.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/accounting/taxes/vat_verification.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/accounting/taxes/vat_verification.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](fiscal_positions.html)|
- [previous](retention.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Taxes](../taxes.html)»
- [VAT numbers verification (VIES)]()

# VAT numbers verification (VIES)[](#vat-numbers-verification-vies)

[VAT Information Exchange System](https://ec.europa.eu/taxation_customs/vies/#/vat-validation), or** VIES**, is a tool provided by the European Commission that allows you to check the validity of VAT numbers for companies registered in the European Union.

Odoo’s VAT Validation feature uses the VIES to verify your contacts’ VAT numbers directly from Odoo’s interface.

Note

 Regardless of whether or not the Verify VAT Numbers feature is enabled, Odoo checks the format of a contact’s VAT against the[ expected format of VAT numbers](https://en.wikipedia.org/wiki/VAT_identification_number)from that country.

## VIES VAT number verification[](#vies-vat-number-verification)

To activate this feature, go to Accounting ‣ Configuration ‣ Settings. In the Taxes section, enable the Verify VAT Numbers feature, and click on Save.

Once the Verify VAT Numbers feature is enabled, if the contact’s Tax ID field is populated* and* its country is different from your company’s country, Odoo displays an Intra-Community Valid checkbox. Odoo tests the VAT number through the VIES and automatically checks or unchecks the Intra-Community Valid checkbox depending on the validity of the VAT number.

Important

 It is possible to manually override the Intra-Community Valid field on a contact in case the automatic VIES check is incorrect (for example, if the company was recently created and its VAT is not yet in the VIES). This change is logged in the chatter for transparency.

Note

 Odoo can[ automatically apply fiscal positions](fiscal_positions.html#fiscal-positions-automatic). If the Verify VAT Numbers feature is enabled, any fiscal positions with VAT required enabled will require Intra-Community valid VAT numbers to apply automatically.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/accounting/taxes/vat_verification.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](fiscal_positions.html)|
- [previous](retention.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Finance](../../../finance.html)»
- [Accounting and Invoicing](../../accounting.html)»
- [Taxes](../taxes.html)»
- [VAT numbers verification (VIES)]()