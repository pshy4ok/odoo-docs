> Source: https://www.odoo.com/documentation/19.0/developer/reference/standard_modules/account/account_report.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/standard_modules/account/account_report.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/standard_modules/account/account_report.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/standard_modules/account/account_report.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/standard_modules/account/account_report.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/standard_modules/account/account_report.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/standard_modules/account/account_report.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/standard_modules/account/account_report.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/standard_modules/account/account_report.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/standard_modules/account/account_report.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/standard_modules/account/account_report.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/standard_modules/account/account_report.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/standard_modules/account/account_report.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/standard_modules/account/account_report.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/standard_modules/account/account_report.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/standard_modules/account/account_report.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/standard_modules/account/account_report.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/standard_modules/account/account_report.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/standard_modules/account/account_report.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/standard_modules/account/account_report.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/standard_modules/account/account_report.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_report_line.html)|
- [previous](account_group.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Report]()

# Report[](#report)

## Original definition from` account`[](#original-definition-from-account)
*model* odoo.addons.account.models.account_report.AccountReport(*env:Environment*,*ids:[tuple](https://docs.python.org/3/library/stdtypes.html#tuple)[IdType,...]*,*prefetch_ids:Reversible[IdType]*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/account/models/account_report.py#L44)[](#odoo.addons.account.models.account_report.AccountReport)_name*=account.report*[](#odoo.addons.account.models.account_report.AccountReport._name)name*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_report.AccountReport.name)Required

 Name

 Name
 line_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.account_report.AccountReport.line_ids)Name

 Lines
 Comodel

[ account.report.line](account_report_line.html#model-account-report-line)
column_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.account_report.AccountReport.column_ids)Name

 Columns
 Comodel

 account.report.column
 root_report_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_report.AccountReport.root_report_id)Name

 Root Report
 Comodel

[ account.report](#model-account-report)

The report this report is a variant of.
country_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_report.AccountReport.country_id)Name

 Country
 Comodel

 res.country
 Possible_values

[ odoo/addons/base/data/res_country_data.xml](https://github.com/odoo/odoo/blob/19.0/odoo/addons/base/data/res_country_data.xml)
only_tax_exigible*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.only_tax_exigible)Name

 Only Tax Exigible Lines
 availability_condition*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_report.AccountReport.availability_condition)Name

 Availability
 Selection

` country`: Country Matches` coa`: Chart of Accounts Matches` always`: Always
 load_more_limit*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_report.AccountReport.load_more_limit)Name

 Load More Limit
 search_bar*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.search_bar)Name

 Search Bar
 default_opening_date_filter*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_report.AccountReport.default_opening_date_filter)Name

 Default Opening
 Selection

` this_year`: This Year` this_quarter`: This Quarter` this_month`: This Month` today`: Today` previous_month`: Last Month` previous_quarter`: Last Quarter` previous_year`: Last Year` this_return_period`: This Return Period` previous_return_period`: Last Return Period
 filter_multi_company*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_report.AccountReport.filter_multi_company)Name

 Multi-Company
 Selection

` selector`: Use Company Selector` tax_units`: Use Tax Units
 filter_date_range*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.filter_date_range)Name

 Date Range
 filter_show_draft*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.filter_show_draft)Name

 Draft Entries
 filter_unreconciled*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.filter_unreconciled)Name

 Unreconciled Entries
 filter_unfold_all*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.filter_unfold_all)Name

 Unfold All
 filter_period_comparison*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.filter_period_comparison)Name

 Period Comparison
 filter_growth_comparison*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.filter_growth_comparison)Name

 Growth Comparison
 filter_journals*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.filter_journals)Name

 Journals
 filter_analytic*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.filter_analytic)Name

 Analytic Filter
 filter_hierarchy*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_report.AccountReport.filter_hierarchy)Name

 Account Groups
 Selection

` by_default`: Enabled by Default` optional`: Optional` never`: Never
 filter_account_type*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_report.AccountReport.filter_account_type)Name

 Account Types
 Selection

` both`: Payable and receivable` payable`: Payable` receivable`: Receivable` disabled`: Disabled
 filter_partner*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.filter_partner)Name

 Partners
 allow_foreign_vat*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReport.allow_foreign_vat)Name

 Allow Foreign VAT
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/standard_modules/account/account_report.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_report_line.html)|
- [previous](account_group.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Report]()