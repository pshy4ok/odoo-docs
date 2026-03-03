> Source: https://www.odoo.com/documentation/19.0/developer/reference/standard_modules/account/account_fiscal_position.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/standard_modules/account/account_fiscal_position.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/standard_modules/account/account_fiscal_position.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/standard_modules/account/account_fiscal_position.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/standard_modules/account/account_fiscal_position.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/standard_modules/account/account_fiscal_position.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/standard_modules/account/account_fiscal_position.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/standard_modules/account/account_fiscal_position.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/standard_modules/account/account_fiscal_position.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/standard_modules/account/account_fiscal_position.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/standard_modules/account/account_fiscal_position.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/standard_modules/account/account_fiscal_position.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/standard_modules/account/account_fiscal_position.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/standard_modules/account/account_fiscal_position.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/standard_modules/account/account_fiscal_position.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/standard_modules/account/account_fiscal_position.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/standard_modules/account/account_fiscal_position.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/standard_modules/account/account_fiscal_position.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/standard_modules/account/account_fiscal_position.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/standard_modules/account/account_fiscal_position.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/standard_modules/account/account_fiscal_position.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_group.html)|
- [previous](account_account.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Fiscal Position]()

# Fiscal Position[](#fiscal-position)

## Original definition from` account`[](#original-definition-from-account)
*model* odoo.addons.account.models.partner.AccountFiscalPosition(*env:Environment*,*ids:[tuple](https://docs.python.org/3/library/stdtypes.html#tuple)[IdType,...]*,*prefetch_ids:Reversible[IdType]*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/account/models/partner.py#L26)[](#odoo.addons.account.models.partner.AccountFiscalPosition)_name*=account.fiscal.position*[](#odoo.addons.account.models.partner.AccountFiscalPosition._name)sequence*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.partner.AccountFiscalPosition.sequence)Name

 Sequence
 name*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.partner.AccountFiscalPosition.name)Required

 Name

 Fiscal Position
 account_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.partner.AccountFiscalPosition.account_ids)Name

 Account Mapping
 Comodel

 account.fiscal.position.account
 tax_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.partner.AccountFiscalPosition.tax_ids)Name

 Taxes
 Comodel

[ account.tax](account_tax.html#model-account-tax)
note*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.partner.AccountFiscalPosition.note)Name

 Notes

 Legal mentions that have to be printed on the invoices.
auto_apply*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.partner.AccountFiscalPosition.auto_apply)Name

 Detect Automatically

 Apply tax & account mappings on invoices automatically if the matching criterias (VAT/Country) are met.
vat_required*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.partner.AccountFiscalPosition.vat_required)Name

 VAT required

 Apply only if partner has a VAT number.
country_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.partner.AccountFiscalPosition.country_id)Name

 Country
 Comodel

 res.country
 Possible_values

[ odoo/addons/base/data/res_country_data.xml](https://github.com/odoo/odoo/blob/19.0/odoo/addons/base/data/res_country_data.xml)

Apply only if delivery country matches.
country_group_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.partner.AccountFiscalPosition.country_group_id)Name

 Country Group
 Comodel

 res.country.group

 Apply only if delivery country matches the group.
state_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.partner.AccountFiscalPosition.state_ids)Name

 Federal States
 Comodel

 res.country.state
 zip_from*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.partner.AccountFiscalPosition.zip_from)Name

 Zip Range From
 zip_to*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.partner.AccountFiscalPosition.zip_to)Name

 Zip Range To
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/standard_modules/account/account_fiscal_position.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_group.html)|
- [previous](account_account.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Fiscal Position]()