> Source: https://www.odoo.com/documentation/19.0/developer/reference/standard_modules/payment/payment_method.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/standard_modules/payment/payment_method.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/standard_modules/payment/payment_method.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/standard_modules/payment/payment_method.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/standard_modules/payment/payment_method.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/standard_modules/payment/payment_method.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/standard_modules/payment/payment_method.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/standard_modules/payment/payment_method.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/standard_modules/payment/payment_method.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/standard_modules/payment/payment_method.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/standard_modules/payment/payment_method.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/standard_modules/payment/payment_method.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/standard_modules/payment/payment_method.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/standard_modules/payment/payment_method.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/standard_modules/payment/payment_method.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/standard_modules/payment/payment_method.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/standard_modules/payment/payment_method.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/standard_modules/payment/payment_method.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/standard_modules/payment/payment_method.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/standard_modules/payment/payment_method.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/standard_modules/payment/payment_method.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](payment_provider.html)|
- [previous](../payment.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Payment](../payment.html)»
- [Payment Method]()

# Payment Method[](#payment-method)
*class* odoo.addons.payment.models.payment_method.PaymentMethod[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_method.py#L11)[](#odoo.addons.payment.models.payment_method.PaymentMethod)_get_compatible_payment_methods(*provider_ids*,*partner_id*,*currency_id=None*,*force_tokenization=False*,*is_express_checkout=False*,*report=None*,***kwargs*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_method.py#L230)[](#odoo.addons.payment.models.payment_method.PaymentMethod._get_compatible_payment_methods)

Search and return the payment methods matching the compatibility criteria.

The compatibility criteria are that payment methods must: be supported by at least one of the providers; support the country of the partner if it exists; be primary payment methods (not a brand). If provided, the optional keyword arguments further refine the criteria.
Parameters
- 

** provider_ids**([*list*](https://docs.python.org/3/library/stdtypes.html#list)) – The list of providers by which the payment methods must be at least partially supported to be considered compatible, as a list of` payment.provider` ids.

- 

**partner_id**([*int*](https://docs.python.org/3/library/functions.html#int)) – The partner making the payment, as a` res.partner` id.

- 

**currency_id**([*int*](https://docs.python.org/3/library/functions.html#int)) – The payment currency, if known beforehand, as a` res.currency` id.

- 

**force_tokenization**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – Whether only payment methods supporting tokenization can be matched.

- 

**is_express_checkout**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – Whether the payment is made through express checkout.

- 

**report**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The report in which each provider’s availability status and reason must be logged.

- 

**kwargs**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – Optional data. This parameter is not used here.
Returns

 The compatible payment methods.
Return type

 payment.method
_get_from_code(*code*,*mapping=None*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_method.py#L327)[](#odoo.addons.payment.models.payment_method.PaymentMethod._get_from_code)

Get the payment method corresponding to the given provider-specific code.

If a mapping is given, the search uses the generic payment method code that corresponds to the given provider-specific code.
Parameters
- 

** code**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The provider-specific code of the payment method to get.

- 

**mapping**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – A non-exhaustive mapping of generic payment method codes to provider-specific codes.
Returns

 The corresponding payment method, if any.
Return type

 payment.method
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/standard_modules/payment/payment_method.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](payment_provider.html)|
- [previous](../payment.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Payment](../payment.html)»
- [Payment Method]()