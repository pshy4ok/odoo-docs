> Source: https://www.odoo.com/documentation/19.0/applications/hr/payroll/payroll_localizations.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/payroll/payroll_localizations.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/payroll/payroll_localizations.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/payroll/payroll_localizations.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/payroll/payroll_localizations.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/payroll/payroll_localizations.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/payroll/payroll_localizations.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/payroll/payroll_localizations.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/payroll/payroll_localizations.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/payroll/payroll_localizations.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/payroll/payroll_localizations.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/payroll/payroll_localizations.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/payroll/payroll_localizations.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/payroll/payroll_localizations.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/payroll/payroll_localizations.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/payroll/payroll_localizations.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/payroll/payroll_localizations.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/payroll/payroll_localizations.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/payroll/payroll_localizations.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/payroll/payroll_localizations.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/payroll/payroll_localizations.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](payroll_localizations/australia.html)|
- [previous](work_entry_analysis.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Payroll](../payroll.html)»
- [Payroll localizations]()

# Payroll localizations[](#payroll-localizations)

*Localizations* are country-specific settings preconfigured in Odoo at the creation of the database, which account for all taxes, fees, and allowances for that particular country.

*Payroll localizations* refer to the specific process of adapting payroll systems, policies, and compliance measures to align with the specific labor laws, tax regulations, and social security requirements of a particular country or region.

This ensures that employee salaries, benefits, deductions, and contributions are processed accurately and in full compliance with local legal and financial obligations.

Localization also includes integrating country-specific payroll elements such as benefits, holidays, termination rules, and reporting requirements, helping businesses avoid legal risks while ensuring employees receive their correct compensation.

## Install localization package[](#install-localization-package)

A country-specific localization module[ must be installed](../../general/apps_modules.html#general-install)to properly configure and process payroll. To install the required module, first open the** Apps** app.

Clear out the default** Apps filter, then type the name of the desired country into the search bar. All available modules for that country are presented.

Example

 Some countries only have one localization module, while other have multiple modules. This is typically when other software is neede to process payroll, and importing and exporting data is required.

For example. when searching for** Payroll** modules for` Egypt`, the following modules appear in the search, and must be installed:`Egypt-Payroll` and` Egypt-Payroll with Accounting`.

Refer to the[ country-specific documentation](#payroll-localizations-countries-list)for a complete list of the related** Payroll** modules required for each specific country.

Tip

 To see if any localization modules have been installed on the database, navigate to Payroll app ‣ Configuration ‣ Settings. In the Settings page, if a localization module was installed, a(Country) Localization section appears.

Warning

 It is** not** recommended to alter the localization settings, unless specifically required.

Note

 Odoo can handle a multi-company configuration. This is generally done when there is a main company or office location, such as a headquarters, and there are other offices/branches around the country or globe, that fall under that main company or headquarters. In Odoo, each company, including the headquarters, must be set up as their own company/branch using the multi-company method.

Each individual company can have a different localization setting, since locations can vary anywhere in the world, where rules and laws differ.

For more information on companies, refer to the[ Companies](../../general/companies.html)documentation, which covers how to set up companies.

## List of countries[](#list-of-countries)

Payroll localization modules are available for the countries listed below.

Note

 New countries are frequently added to this list, as Odoo keeps expanding and improving existing localizations and related documentation.

- 

[Australia](payroll_localizations/australia.html)

- 

[Belgium](payroll_localizations/belgium.html)

- 

Bangladesh

- 

[ Egypt](payroll_localizations/egypt.html)

- 

[Hong Kong](payroll_localizations/hong_kong.html)

- 

[India](payroll_localizations/india.html)

- 

Indonesia

- 

[ Jordan](payroll_localizations/jordan.html)

- 

Kenya

- 

 Lithuania

- 

 Luxembourg

- 

 Malaysia

- 

[ Mexico](payroll_localizations/mexico.html)

- 

Morocco

- 

 Netherlands

- 

 Pakistan

- 

 Poland

- 

 Romania

- 

[ Saudi Arabia](payroll_localizations/saudi_arabia.html)

- 

Slovakia

- 

 Switzerland

- 

[ Türkiye](payroll_localizations/turkey.html)

- 

[United Arab Emirates](payroll_localizations/united_arab_emirates.html)

- 

[United States](payroll_localizations/united_states.html)

- [Australia](payroll_localizations/australia.html)
- [Belgium](payroll_localizations/belgium.html)
- [Egypt](payroll_localizations/egypt.html)
- [Hong Kong](payroll_localizations/hong_kong.html)
- [India](payroll_localizations/india.html)
- [Jordan](payroll_localizations/jordan.html)
- [Mexico](payroll_localizations/mexico.html)
- [Saudi Arabia](payroll_localizations/saudi_arabia.html)
- [Türkiye](payroll_localizations/turkey.html)
- [United Arab Emirates](payroll_localizations/united_arab_emirates.html)
- [United States](payroll_localizations/united_states.html)
- [Employment Hero Payroll](payroll_localizations/employment_hero.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/payroll/payroll_localizations.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](payroll_localizations/australia.html)|
- [previous](work_entry_analysis.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Payroll](../payroll.html)»
- [Payroll localizations]()