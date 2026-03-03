> Source: https://www.odoo.com/documentation/19.0/developer/reference/standard_modules/account/account_tax.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/standard_modules/account/account_tax.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/standard_modules/account/account_tax.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/standard_modules/account/account_tax.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/standard_modules/account/account_tax.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/standard_modules/account/account_tax.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/standard_modules/account/account_tax.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/standard_modules/account/account_tax.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/standard_modules/account/account_tax.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/standard_modules/account/account_tax.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/standard_modules/account/account_tax.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/standard_modules/account/account_tax.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/standard_modules/account/account_tax.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/standard_modules/account/account_tax.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/standard_modules/account/account_tax.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/standard_modules/account/account_tax.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/standard_modules/account/account_tax.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/standard_modules/account/account_tax.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/standard_modules/account/account_tax.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/standard_modules/account/account_tax.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/standard_modules/account/account_tax.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_tax_repartition.html)|
- [previous](account_report_line.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Taxes]()

# Taxes[](#taxes)

## Original definition from` account`[](#original-definition-from-account)
*model* odoo.addons.account.models.account_tax.AccountTax(*env:Environment*,*ids:[tuple](https://docs.python.org/3/library/stdtypes.html#tuple)[IdType,...]*,*prefetch_ids:Reversible[IdType]*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/account/models/account_tax.py#L71)[](#odoo.addons.account.models.account_tax.AccountTax)_name*=account.tax*[](#odoo.addons.account.models.account_tax.AccountTax._name)name*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_tax.AccountTax.name)Required

 Name

 Tax Name
 type_tax_use*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_tax.AccountTax.type_tax_use)Required

 Name

 Tax Type
 Selection

` sale`: Sales` purchase`: Purchases` none`: None
 Default

 sale

 Determines where the tax is selectable. Note: ‘None’ means a tax can’t be used by itself, however it can still be used in a group. ‘adjustment’ is used to perform tax adjustment.
tax_scope*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_tax.AccountTax.tax_scope)Name

 Tax Scope
 Selection

` service`: Services` consu`: Goods

 Restrict the use of taxes to a type of product.
amount_type*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_tax.AccountTax.amount_type)Required

 Name

 Tax Computation
 Selection

` group`: Group of Taxes` fixed`: Fixed` percent`: Percentage` division`: Percentage Tax Included
 Default

 percent

-  Group of Taxes: The tax is a set of sub taxes.
  - 

Fixed: The tax amount stays the same whatever the price.

  - Percentage: The tax amount is a % of the price:

e.g 100 * (1 + 10%) = 110 (not price included) e.g 110 / (1 + 10%) = 100 (price included)

  - Percentage Tax Included: The tax amount is a division of the price:

e.g 180 / (1 - 10%) = 200 (not price included) e.g 200 * (1 - 10%) = 180 (price included)
active*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_tax.AccountTax.active)Name

 Active
 Default

 True

 Set active to false to hide the tax without removing it.
children_tax_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.account_tax.AccountTax.children_tax_ids)Name

 Children Taxes
 Comodel

[ account.tax](#model-account-tax)
sequence*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_tax.AccountTax.sequence)Required

 Name

 Sequence
 Default

 1

 The sequence field is used to define order in which the tax lines are applied.
amount*:[float](https://docs.python.org/3/library/functions.html#float)*[](#odoo.addons.account.models.account_tax.AccountTax.amount)Required

 Name

 Amount
 Default

 0.0
 description*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_tax.AccountTax.description)Name

 Description
 price_include*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_tax.AccountTax.price_include)Name

 Price Include
 Readonly

 this field is not supposed to/cannot be set manually
 Store

 this field is there only for technical reasons

 Determines whether the price you use on the product and invoices includes this tax.
include_base_amount*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_tax.AccountTax.include_base_amount)Name

 Affect Base of Subsequent Taxes
 Default

 False

 If set, taxes with a higher sequence than this one will be affected by it, provided they accept it.
is_base_affected*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_tax.AccountTax.is_base_affected)Name

 Base Affected by Previous Taxes
 Default

 True

 If set, taxes with a lower sequence might affect this one, provided they try to do it.
analytic*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_tax.AccountTax.analytic)Name

 Include in Analytic Cost

 If set, the amount computed by this tax will be assigned to the same analytic account as the invoice line (if any)
invoice_repartition_line_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.account_tax.AccountTax.invoice_repartition_line_ids)Name

 Distribution for Invoices
 Comodel

[ account.tax.repartition.line](account_tax_repartition.html#model-account-tax-repartition-line)

Distribution when the tax is used on an invoice
 refund_repartition_line_ids*:Sequence[[odoo.orm.commands.Command](../../backend/orm.html#odoo.fields.Command)]*[](#odoo.addons.account.models.account_tax.AccountTax.refund_repartition_line_ids)Name

 Distribution for Refund Invoices
 Comodel

[ account.tax.repartition.line](account_tax_repartition.html#model-account-tax-repartition-line)

Distribution when the tax is used on a refund
 tax_group_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_tax.AccountTax.tax_group_id)Required

 Name

 Tax Group
 Comodel

 account.tax.group
 tax_exigibility*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_tax.AccountTax.tax_exigibility)Name

 Tax Exigibility
 Selection

` on_invoice`: Based on Invoice` on_payment`: Based on Payment
 Default

 on_invoice

 Based on Invoice: the tax is due as soon as the invoice is validated. Based on Payment: the tax is due as soon as the payment of the invoice is received.
cash_basis_transition_account_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_tax.AccountTax.cash_basis_transition_account_id)Name

 Cash Basis Transition Account
 Comodel

[ account.account](account_account.html#model-account-account)

Account used to transition the tax amount for cash basis taxes. It will contain the tax amount as long as the original invoice has not been reconciled ; at reconciliation, this amount cancelled on this account and put on the regular tax account.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/standard_modules/account/account_tax.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_tax_repartition.html)|
- [previous](account_report_line.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Taxes]()