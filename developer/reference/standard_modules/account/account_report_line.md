> Source: https://www.odoo.com/documentation/19.0/developer/reference/standard_modules/account/account_report_line.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/standard_modules/account/account_report_line.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/standard_modules/account/account_report_line.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/standard_modules/account/account_report_line.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/standard_modules/account/account_report_line.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/standard_modules/account/account_report_line.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/standard_modules/account/account_report_line.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/standard_modules/account/account_report_line.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/standard_modules/account/account_report_line.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/standard_modules/account/account_report_line.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/standard_modules/account/account_report_line.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/standard_modules/account/account_report_line.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/standard_modules/account/account_report_line.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/standard_modules/account/account_report_line.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/standard_modules/account/account_report_line.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/standard_modules/account/account_report_line.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/standard_modules/account/account_report_line.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/standard_modules/account/account_report_line.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/standard_modules/account/account_report_line.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/standard_modules/account/account_report_line.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/standard_modules/account/account_report_line.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_tax.html)|
- [previous](account_report.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Report Line]()

# Report Line[](#report-line)

## Original definition from` account`[](#original-definition-from-account)
*model* odoo.addons.account.models.account_report.AccountReportLine(*env:Environment*,*ids:[tuple](https://docs.python.org/3/library/stdtypes.html#tuple)[IdType,...]*,*prefetch_ids:Reversible[IdType]*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/account/models/account_report.py#L349)[](#odoo.addons.account.models.account_report.AccountReportLine)_name*=account.report.line*[](#odoo.addons.account.models.account_report.AccountReportLine._name)name*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_report.AccountReportLine.name)Required

 Name

 Name
 expression_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.account_report.AccountReportLine.expression_ids)Name

 Expressions
 Comodel

 account.report.expression
 report_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_report.AccountReportLine.report_id)Required

 Name

 Parent Report
 Comodel

[ account.report](account_report.html#model-account-report)
hierarchy_level*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_report.AccountReportLine.hierarchy_level)Required

 Name

 Level
 parent_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_report.AccountReportLine.parent_id)Name

 Parent Line
 Comodel

[ account.report.line](#model-account-report-line)
children_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.account_report.AccountReportLine.children_ids)Name

 Child Lines
 Comodel

[ account.report.line](#model-account-report-line)
foldable*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReportLine.foldable)Name

 Foldable

 By default, we always unfold the lines that can be. If this is checked, the line won’t be unfolded by default, and a folding button will be displayed.
print_on_new_page*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReportLine.print_on_new_page)Name

 Print On New Page

 When checked this line and everything after it will be printed on a new page.
action_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_report.AccountReportLine.action_id)Name

 Action
 Comodel

 ir.actions.actions

 Setting this field will turn the line into a link, executing the action when clicked.
hide_if_zero*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_report.AccountReportLine.hide_if_zero)Name

 Hide if Zero

 This line and its children will be hidden when all of their columns are 0.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/standard_modules/account/account_report_line.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_tax.html)|
- [previous](account_report.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Report Line]()