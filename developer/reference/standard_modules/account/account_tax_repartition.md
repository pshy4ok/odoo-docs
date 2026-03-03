> Source: https://www.odoo.com/documentation/19.0/developer/reference/standard_modules/account/account_tax_repartition.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/standard_modules/account/account_tax_repartition.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/standard_modules/account/account_tax_repartition.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/standard_modules/account/account_tax_repartition.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/standard_modules/account/account_tax_repartition.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/standard_modules/account/account_tax_repartition.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/standard_modules/account/account_tax_repartition.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/standard_modules/account/account_tax_repartition.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/standard_modules/account/account_tax_repartition.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/standard_modules/account/account_tax_repartition.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/standard_modules/account/account_tax_repartition.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/standard_modules/account/account_tax_repartition.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/standard_modules/account/account_tax_repartition.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/standard_modules/account/account_tax_repartition.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/standard_modules/account/account_tax_repartition.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/standard_modules/account/account_tax_repartition.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/standard_modules/account/account_tax_repartition.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/standard_modules/account/account_tax_repartition.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/standard_modules/account/account_tax_repartition.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/standard_modules/account/account_tax_repartition.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/standard_modules/account/account_tax_repartition.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../payment.html)|
- [previous](account_tax.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Tax Repartitions]()

# Tax Repartitions[](#tax-repartitions)

## Original definition from` account`[](#original-definition-from-account)
*model* odoo.addons.account.models.account_tax.AccountTaxRepartitionLine(*env:Environment*,*ids:[tuple](https://docs.python.org/3/library/stdtypes.html#tuple)[IdType,...]*,*prefetch_ids:Reversible[IdType]*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/account/models/account_tax.py#L5004)[](#odoo.addons.account.models.account_tax.AccountTaxRepartitionLine)_name*=account.tax.repartition.line*[](#odoo.addons.account.models.account_tax.AccountTaxRepartitionLine._name)factor_percent*:[float](https://docs.python.org/3/library/functions.html#float)*[](#odoo.addons.account.models.account_tax.AccountTaxRepartitionLine.factor_percent)Required

 Name

%
Default

 100

 Factor to apply on the account move lines generated from this distribution line, in percents
 repartition_type*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_tax.AccountTaxRepartitionLine.repartition_type)Required

 Name

 Based On
 Selection

` base`: Base` tax`: of tax
 Default

 tax

 Base on which the factor will be applied.
document_type*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_tax.AccountTaxRepartitionLine.document_type)Required

 Name

 Related to
 Selection

` invoice`: Invoice` refund`: Refund
 account_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_tax.AccountTaxRepartitionLine.account_id)Name

 Account
 Comodel

[ account.account](account_account.html#model-account-account)

Account on which to post the tax amount
 tax_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_tax.AccountTaxRepartitionLine.tax_id)Name

 Tax
 Comodel

[ account.tax](account_tax.html#model-account-tax)
tag_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.account_tax.AccountTaxRepartitionLine.tag_ids)Name

 Tax Grids
 Comodel

[ account.account.tag](account_account_tag.html#model-account-account-tag)
use_in_tax_closing*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_tax.AccountTaxRepartitionLine.use_in_tax_closing)Name

 Tax Closing Entry
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/standard_modules/account/account_tax_repartition.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../payment.html)|
- [previous](account_tax.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Tax Repartitions]()