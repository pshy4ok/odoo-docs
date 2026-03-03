> Source: https://www.odoo.com/documentation/19.0/applications/finance/fiscal_localizations.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/fiscal_localizations.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/fiscal_localizations.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/fiscal_localizations.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/fiscal_localizations.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/fiscal_localizations.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/fiscal_localizations.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/fiscal_localizations.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/fiscal_localizations.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/fiscal_localizations.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/fiscal_localizations.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/fiscal_localizations.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/fiscal_localizations.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/fiscal_localizations.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/fiscal_localizations.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/fiscal_localizations.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/fiscal_localizations.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/fiscal_localizations.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/fiscal_localizations.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/fiscal_localizations.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/fiscal_localizations.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](fiscal_localizations/argentina.html)|
- [previous](payment_providers/inperson_payments.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Finance](../finance.html)»
- [Fiscal localizations]()

# Fiscal localizations[](#fiscal-localizations)

Fiscal localizations are country-specific modules that allow you to be compliant with a country’s fiscal requirements. Most of these modules are related to the Accounting app, but they can also be necessary for other apps such as Point of Sale, eCommerce, etc., depending on a country’s fiscal requirements.

See also

[ Payroll localizations](../hr/payroll/payroll_localizations.html)are documented separately.

## Configuration[](#configuration)

Odoo should automatically install the fiscal localization’s core modules based on the company’s country when the related app is installed. The rest can be manually[ installed](../general/apps_modules.html#general-install). Refer to the[ list of countries](#fiscal-localizations-countries-list)to view the currently supported countries and access their specific documentation.

Note

 Each company in a multi-company environment can use different fiscal localization modules.

Verify the right package of modules is installed by going to Accounting ‣ Configuration ‣ Settings and checking the Package field under the Fiscal Localization section. Select another one if necessary.

Warning

 Selecting another package is only possible if no entry has been posted.

These packages require fine-tuning the chart of accounts, activating the taxes to be used, configuring the country-specific statements and certifications, and sometimes more.

## List of countries[](#list-of-countries)

Fiscal localization modules are available for the countries listed below.

Note

 New countries are frequently added to this list and Odoo keeps expanding and improving existing localizations and the related documentation.

- 

Algeria

- 

[ Argentina](fiscal_localizations/argentina.html)

- 

[Australia](fiscal_localizations/australia.html)

- 

[Austria](fiscal_localizations/austria.html)

- 

Bangladesh

- 

[ Belgium](fiscal_localizations/belgium.html)

- 

Benin

- 

 Bolivia

- 

[ Brazil](fiscal_localizations/brazil.html)

- 

Burkina Faso

- 

 Bulgaria

- 

 Cameroon

- 

[ Canada](fiscal_localizations/canada.html)

- 

Central African Republic

- 

 Chad

- 

[ Chile](fiscal_localizations/chile.html)

- 

China

- 

[ Colombia](fiscal_localizations/colombia.html)

- 

Comoros

- 

 Congo

- 

 Costa Rica

- 

 Croatia

- 

 Cyprus

- 

 Czech Republic

- 

 Democratic Republic of the Congo

- 

[ Denmark](fiscal_localizations/denmark.html)

- 

Dominican Republic

- 

[ Ecuador](fiscal_localizations/ecuador.html)

- 

[Egypt](fiscal_localizations/egypt.html)

- 

Equatorial Guinea

- 

 Estonia

- 

 Ethiopia

- 

 Finland

- 

[ France](fiscal_localizations/france.html)

- 

Gabon

- 

[ Germany](fiscal_localizations/germany.html)

- 

Guinea

- 

 Greece

- 

[ Guatemala](fiscal_localizations/guatemala.html)

- 

Guinea-Bissau

- 

 Honduras

- 

[ Hong Kong](fiscal_localizations/hong_kong.html)

- 

Hungary

- 

[ India](fiscal_localizations/india.html)

- 

[Indonesia](fiscal_localizations/indonesia.html)

- 

[Italy](fiscal_localizations/italy.html)

- 

Ivory Coast

- 

 Japan

- 

[ Jordan](fiscal_localizations/jordan.html)

- 

Kazakhstan

- 

[ Kenya](fiscal_localizations/kenya.html)

- 

Kuwait

- 

 Latvia

- 

 Lithuania

- 

[ Luxembourg](fiscal_localizations/luxembourg.html)

- 

Mali

- 

 Malta

- 

 Mauritius

- 

[ Malaysia](fiscal_localizations/malaysia.html)

- 

[Mexico](fiscal_localizations/mexico.html)

- 

Mongolia

- 

 Morocco

- 

 Mozambique

- 

[ Netherlands](fiscal_localizations/netherlands.html)

- 

[New Zealand](fiscal_localizations/new_zealand.html)

- 

Niger

- 

 Nigeria

- 

 Norway

- 

[ Oman](fiscal_localizations/oman.html)

- 

Pakistan

- 

 Panama

- 

[ Peru](fiscal_localizations/peru.html)

- 

[Philippines](fiscal_localizations/philippines.html)

- 

Poland

- 

 Portugal

- 

 Qatar

- 

[ Romania](fiscal_localizations/romania.html)

- 

Rwanda

- 

[ Saudi Arabia](fiscal_localizations/saudi_arabia.html)

- 

Senegal

- 

 Serbia

- 

[ Singapore](fiscal_localizations/singapore.html)

- 

Slovakia

- 

 Slovenia

- 

 South Africa

- 

[ Spain](fiscal_localizations/spain.html)

- 

Sweden

- 

[ Switzerland](fiscal_localizations/switzerland.html)

- 

Taiwan

- 

 Tanzania

- 

[ Thailand](fiscal_localizations/thailand.html)

- 

Tunisia

- 

[ Türkiye](fiscal_localizations/turkiye.html)

- 

Uganda

- 

 Ukraine

- 

[ United Arab Emirates](fiscal_localizations/united_arab_emirates.html)

- 

[United Kingdom](fiscal_localizations/united_kingdom.html)

- 

[United States of America](fiscal_localizations/united_states.html)

- 

[Uruguay](fiscal_localizations/uruguay.html)

- 

Venezuela

- 

[ Vietnam](fiscal_localizations/vietnam.html)

- 

Zambia

- [ Argentina](fiscal_localizations/argentina.html)
- [Australia](fiscal_localizations/australia.html)
- [Austria](fiscal_localizations/austria.html)
- [Belgium](fiscal_localizations/belgium.html)
- [Brazil](fiscal_localizations/brazil.html)
- [Canada](fiscal_localizations/canada.html)
- [Chile](fiscal_localizations/chile.html)
- [Colombia](fiscal_localizations/colombia.html)
- [Denmark](fiscal_localizations/denmark.html)
- [Ecuador](fiscal_localizations/ecuador.html)
- [Egypt](fiscal_localizations/egypt.html)
- [France](fiscal_localizations/france.html)
- [Germany](fiscal_localizations/germany.html)
- [Guatemala](fiscal_localizations/guatemala.html)
- [Hong Kong](fiscal_localizations/hong_kong.html)
- [India](fiscal_localizations/india.html)
- [Indonesia](fiscal_localizations/indonesia.html)
- [Italy](fiscal_localizations/italy.html)
- [Jordan](fiscal_localizations/jordan.html)
- [Kenya](fiscal_localizations/kenya.html)
- [Luxembourg](fiscal_localizations/luxembourg.html)
- [Malaysia](fiscal_localizations/malaysia.html)
- [Mexico](fiscal_localizations/mexico.html)
- [Netherlands](fiscal_localizations/netherlands.html)
- [New Zealand](fiscal_localizations/new_zealand.html)
- [Oman](fiscal_localizations/oman.html)
- [Peru](fiscal_localizations/peru.html)
- [Philippines](fiscal_localizations/philippines.html)
- [Romania](fiscal_localizations/romania.html)
- [Saudi Arabia](fiscal_localizations/saudi_arabia.html)
- [Singapore](fiscal_localizations/singapore.html)
- [Spain](fiscal_localizations/spain.html)
- [Switzerland](fiscal_localizations/switzerland.html)
- [Thailand](fiscal_localizations/thailand.html)
- [Türkiye](fiscal_localizations/turkiye.html)
- [United Arab Emirates](fiscal_localizations/united_arab_emirates.html)
- [United Kingdom](fiscal_localizations/united_kingdom.html)
- [United States](fiscal_localizations/united_states.html)
- [Uruguay](fiscal_localizations/uruguay.html)
- [Vietnam](fiscal_localizations/vietnam.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/fiscal_localizations.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](fiscal_localizations/argentina.html)|
- [previous](payment_providers/inperson_payments.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Finance](../finance.html)»
- [Fiscal localizations]()