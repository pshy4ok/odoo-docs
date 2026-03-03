> Source: https://www.odoo.com/documentation/19.0/applications/hr/payroll/payroll_localizations/employment_hero.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/payroll/payroll_localizations/employment_hero.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/payroll/payroll_localizations/employment_hero.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/payroll/payroll_localizations/employment_hero.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../time_off.html)|
- [previous](united_states.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Human resources](../../../hr.html)»
- [Payroll](../../payroll.html)»
- [Payroll localizations](../payroll_localizations.html)»
- [Employment Hero Payroll]()

# Employment Hero Payroll[](#employment-hero-payroll)

The[ Employment Hero](https://employmenthero.com/)module synchronises payslip accounting entries (e.g., expenses, social charges, liabilities, taxes) automatically from Employment Hero to Odoo. Payroll administration is still done in Employment Hero, but the** journal entries** are done in Odoo.

Important

 KeyPay was rebranded as** Employment Hero** in March 2023.

## Configuration[](#configuration)

- 

[Activate](../../../general/apps_modules.html#general-install)the Employment Hero Payroll module (`l10n_employment_hero`).

- 

Configure the** Employment Hero API** by going to Accounting ‣ Configuration ‣ Settings. More fields become visible after clicking on Enable Employment Hero Integration.

  - 

The API Key can be found in the My Account section of the Employment Hero platform.

  - 

The** Payroll URL** is left empty by default to avoid any confusion. Please fill it according to the documentation specific to the localization.

Note

 Employment hero is available for[ Australia](australia.html#payroll-l10n-au-employment-hero),[Malaysia](../../../finance/fiscal_localizations/malaysia.html#malaysia-employment-hero),[New Zealand](../../../finance/fiscal_localizations/new_zealand.html#new-zealand-employment-hero),[Singapore](../../../finance/fiscal_localizations/singapore.html#singapore-employment-hero), and the[ United Kingdom](../../../finance/fiscal_localizations/united_kingdom.html#localization-united-kingdom-employment-hero).

  - 

The** Business ID** can be found in the Employment Hero URL. (i.e.,`189241`)

  - 

Choose any Odoo journal to post the payslip entries.

- 

Configure the tax by going to Accounting ‣ Configuration ‣ Taxes. Create the necessary taxes for the Employment Hero payslip entries. Fill in the tax code from** Employment Hero** in the Matching Employment Hero Tax field.

## How does the API work?[](#how-does-the-api-work)

The API syncs the journal entries from Employment Hero to Odoo and leaves them in draft mode. The reference includes the Employment Hero payslip entry ID in brackets for the user to easily retrieve the same record in Employment Hero and Odoo.

By default, the synchronisation happens once per week. The records can be fetched manually by going to Accounting ‣ Configuration ‣ Settings and, in the Enable Employment Hero Integration option, click on Fetch Payruns Manually.

Employment Hero payslip entries also work based on double-entry bookkeeping.

The accounts used by Employment Hero are defined in the section Payroll settings.

For the API to work, create the same accounts as the default accounts of the Employment Hero business (**same name and same code**) in Odoo. The correct account types must be chosen in Odoo to generate accurate financial reports.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/payroll/payroll_localizations/employment_hero.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../time_off.html)|
- [previous](united_states.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Human resources](../../../hr.html)»
- [Payroll](../../payroll.html)»
- [Payroll localizations](../payroll_localizations.html)»
- [Employment Hero Payroll]()