> Source: https://www.odoo.com/documentation/19.0/developer/reference/standard_modules/account/account_account_tag.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/standard_modules/account/account_account_tag.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/standard_modules/account/account_account_tag.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/standard_modules/account/account_account_tag.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/standard_modules/account/account_account_tag.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/standard_modules/account/account_account_tag.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/standard_modules/account/account_account_tag.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/standard_modules/account/account_account_tag.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/standard_modules/account/account_account_tag.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/standard_modules/account/account_account_tag.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/standard_modules/account/account_account_tag.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/standard_modules/account/account_account_tag.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/standard_modules/account/account_account_tag.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/standard_modules/account/account_account_tag.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/standard_modules/account/account_account_tag.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/standard_modules/account/account_account_tag.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/standard_modules/account/account_account_tag.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/standard_modules/account/account_account_tag.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/standard_modules/account/account_account_tag.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/standard_modules/account/account_account_tag.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/standard_modules/account/account_account_tag.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_account.html)|
- [previous](../account.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Account Tag]()

# Account Tag[](#account-tag)

## Original definition from` account`[](#original-definition-from-account)
*model* odoo.addons.account.models.account_account_tag.AccountAccountTag(*env:Environment*,*ids:[tuple](https://docs.python.org/3/library/stdtypes.html#tuple)[IdType,...]*,*prefetch_ids:Reversible[IdType]*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/account/models/account_account_tag.py#L7)[](#odoo.addons.account.models.account_account_tag.AccountAccountTag)_name*=account.account.tag*[](#odoo.addons.account.models.account_account_tag.AccountAccountTag._name)name*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_account_tag.AccountAccountTag.name)Required

 Name

 Tag Name
 applicability*:[str](https://docs.python.org/3/library/stdtypes.html#str)*[](#odoo.addons.account.models.account_account_tag.AccountAccountTag.applicability)Required

 Name

 Applicability
 Selection

` accounts`: Accounts` taxes`: Taxes` products`: Products
 Default

 accounts
 color*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_account_tag.AccountAccountTag.color)Name

 Color Index
 active*:[bool](https://docs.python.org/3/library/functions.html#bool)*[](#odoo.addons.account.models.account_account_tag.AccountAccountTag.active)Name

 Active
 Default

 True

 Set active to false to hide the Account Tag without removing it.
country_id*:[int](https://docs.python.org/3/library/functions.html#int)*[](#odoo.addons.account.models.account_account_tag.AccountAccountTag.country_id)Name

 Country
 Comodel

 res.country
 Possible_values

[ odoo/addons/base/data/res_country_data.xml](https://github.com/odoo/odoo/blob/19.0/odoo/addons/base/data/res_country_data.xml)

Country for which this tag is available, when applied on taxes.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/standard_modules/account/account_account_tag.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](account_account.html)|
- [previous](../account.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Accounting](../account.html)»
- [Account Tag]()