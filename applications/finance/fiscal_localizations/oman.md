> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations/oman.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations/oman.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations/oman.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations/oman.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations/oman.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations/oman.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations/oman.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations/oman.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations/oman.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations/oman.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations/oman.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations/oman.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations/oman.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations/oman.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations/oman.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations/oman.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations/oman.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations/oman.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations/oman.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations/oman.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations/oman.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](peru.html)|
- [previous](new_zealand.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Oman]()

# Oman[](#oman)

## Modules[](#modules)

The following modules related to the Omani localization are available:
 | 

Name
 | 

 Technical name
 | 

 Description
 | 

 Oman - Accounting
 | 

` l10n_om`
 | 

 Omani[ fiscal localization package](../fiscal_localizations.html#fiscal-localizations-packages), complete with the local chart of accounts, taxes, tax report, and fiscal positions.
 | 

Oman - Accounting Reports
 | 

` l10n_om_reports`
 | 

 Accounting reports for Oman.

Note

 The module automatically installs core configurations. A manual[ update](../../general/apps_modules.html)may be required for missing elements or updates.

## Localization overview[](#localization-overview)

The Omani localization package provides the necessary accounting setup for companies operating in Oman, including a pre-configured chart of accounts, taxes, fiscal positions, and a standard tax report format. It ensures alignment with Oman VAT regulations and Royal Decree requirements.

The Omani localization package provides the following key features to ensure compliance with local fiscal and accounting regulations:

- 

[Chart of Accounts](#localizations-oman-chart-of-accounts): based on Omani standards, with mapped account groups and default account mappings.

- 

[Taxes](#localizations-oman-taxes): standard 5% VAT, zero-rated domestic as well as exports, exempt, imports, and reverse charge taxes.

- 

[Fiscal Positions](../accounting/taxes/fiscal_positions.html): automated tax adjustments based on customer or supplier registration status.

- 

[Tax Report](#localizations-oman-tax-report): structured according to the Oman VAT return format, as issued by the Tax Authority.

### Chart of accounts[](#chart-of-accounts)

The Omani[ chart of accounts](../accounting/get_started/chart_of_accounts.html)is based on the local rules and regulations. This includes pre-configured account groups and mapped default accounts. Use the[ predefined structure](../accounting/get_started/chart_of_accounts.html#chart-of-account-create)or create new accounts, as needed.

Note

 Accounts are grouped under relevant categories such as assets, liabilities, income, and expenses in line with local standards.

### Taxes[](#taxes)

The following[ Taxes](../accounting/taxes.html), included in the Omani VAT system, are available by default with the Omani localization package:

- 

Standard Rate 5%: Applies to the sale of most goods and services within Oman.

- 

Zero-Rated Supplies (0%): Applies to essential supplies where the seller can still reclaim input VAT.

- 

Exports (0%): Applies to the supply of goods and services that are exported outside Oman.

- 

Exempt Supplies: Applies to supplies that are not subject to VAT, and for which the supplier cannot reclaim input VAT on related purchases.

- 

Reverse Charge Mechanism (RCM): Applies to taxable businesses in Oman receiving services or goods from non-resident suppliers not registered for VAT in Oman.

- 

Import VAT (5%): Applies to the importation of most goods into Oman, charged at the customs point of entry.

### Tax report[](#tax-report)

The[ VAT return](../accounting/reporting/tax_returns.html#accounting-tax-returns-report)provides a consolidated overview of the taxable sales and purchases, VAT collected and paid, and the total amount owed or refundable for the reporting period.

Important

- 

 The tax return aligns with official declarations required by[ Oman’s Tax Authority](https://tms.taxoman.gov.om/portal/web/taxportal/home).

- 

[VAT Taxpayer Guide](https://tms.taxoman.gov.om/portal/documents/20126/1414820/VAT+Taxpayer+Guide+-+VAT+Return+Filing.pdf/fae31d0c-e7e7-0014-9f28-a4c506b36614?t=1733169613409).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations/oman.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](peru.html)|
- [previous](new_zealand.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Fiscal localizations](../fiscal_localizations.html)»
- [Oman]()