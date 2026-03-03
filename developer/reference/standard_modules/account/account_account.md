> Source: https://www.odoo.com/documentation/19.0/developer/reference/standard_modules/account/account_account.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/standard_modules/account/account_account.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/standard_modules/account/account_account.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/standard_modules/account/account_account.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/standard_modules/account/account_account.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/standard_modules/account/account_account.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/standard_modules/account/account_account.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/standard_modules/account/account_account.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/standard_modules/account/account_account.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/standard_modules/account/account_account.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/standard_modules/account/account_account.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/standard_modules/account/account_account.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/standard_modules/account/account_account.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/standard_modules/account/account_account.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/standard_modules/account/account_account.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/standard_modules/account/account_account.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/standard_modules/account/account_account.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/standard_modules/account/account_account.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/standard_modules/account/account_account.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/standard_modules/account/account_account.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/standard_modules/account/account_account.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_fiscal_position.html)|
- [previous](account_account_tag.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Account]()

# Account[](#account)

## Original definition from` account`[](#original-definition-from-account)
*model* odoo.addons.account.models.account_account.AccountAccount(*env:Environment*,*ids:[tuple](https://docs.python.org/3/library/stdtypes.html#tuple)[IdType,...]*,*prefetch_ids:Reversible[IdType]*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/account/models/account_account.py#L19)[](#odoo.addons.account.models.account_account.AccountAccount)_name*=account.account*[](#odoo.addons.account.models.account_account.AccountAccount._name)name*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_account.AccountAccount.name)Required

 Name

 Account Name
 currency_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_account.AccountAccount.currency_id)Name

 Account Currency
 Comodel

 res.currency
 Possible_values

[ odoo/addons/base/data/res_currency_data.xml](https://github.com/odoo/odoo/blob/19.0/odoo/addons/base/data/res_currency_data.xml)

Forces all journal items in this account to have a specific currency (i.e. bank journals). If no currency is set, entries can use any currency.
code*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_account.AccountAccount.code)Name

 Code
 Store

 this field is there only for technical reasons
 account_type*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_account.AccountAccount.account_type)Required

 Name

 Type
 Selection

` asset_receivable`: Receivable` asset_cash`: Bank and Cash` asset_current`: Current Assets` asset_non_current`: Non-current Assets` asset_prepayments`: Prepayments` asset_fixed`: Fixed Assets` liability_payable`: Payable` liability_credit_card`: Credit Card` liability_current`: Current Liabilities` liability_non_current`: Non-current Liabilities` equity`: Equity` equity_unaffected`: Current Year Earnings` income`: Income` income_other`: Other Income` expense`: Expenses` expense_other`: Other Expenses` expense_depreciation`: Depreciation` expense_direct_cost`: Cost of Revenue` off_balance`: Off-Balance Sheet

 Account Type is used for information purpose, to generate country-specific legal reports, and set the rules to close a fiscal year and generate opening entries.
reconcile*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_account.AccountAccount.reconcile)Name

 Allow Reconciliation

 Check this box if this account allows invoices & payments matching of journal items.
note*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_account.AccountAccount.note)Name

 Internal Notes
 tax_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.account_account.AccountAccount.tax_ids)Name

 Default Taxes
 Comodel

[ account.tax](account_tax.html#model-account-tax)
tag_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.account_account.AccountAccount.tag_ids)Name

 Tags
 Comodel

[ account.account.tag](account_account_tag.html#model-account-account-tag)

Optional tags you may want to assign for custom reporting
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/standard_modules/account/account_account.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_fiscal_position.html)|
- [previous](account_account_tag.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Account]()