> Source: https://www.odoo.com/documentation/19.0/developer/reference/standard_modules/payment/payment_token.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/standard_modules/payment/payment_token.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/standard_modules/payment/payment_token.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/standard_modules/payment/payment_token.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/standard_modules/payment/payment_token.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/standard_modules/payment/payment_token.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/standard_modules/payment/payment_token.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/standard_modules/payment/payment_token.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/standard_modules/payment/payment_token.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/standard_modules/payment/payment_token.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/standard_modules/payment/payment_token.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/standard_modules/payment/payment_token.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/standard_modules/payment/payment_token.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/standard_modules/payment/payment_token.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/standard_modules/payment/payment_token.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/standard_modules/payment/payment_token.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/standard_modules/payment/payment_token.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/standard_modules/payment/payment_token.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/standard_modules/payment/payment_token.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/standard_modules/payment/payment_token.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/standard_modules/payment/payment_token.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](payment_transaction.html)|
- [previous](payment_provider.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Payment](../payment.html)»
- [Payment Token]()

# Payment Token[](#payment-token)
*class* odoo.addons.payment.models.payment_token.PaymentToken[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_token.py#L7)[](#odoo.addons.payment.models.payment_token.PaymentToken)_get_available_tokens(*providers_ids*,*partner_id*,*is_validation=False*,***kwargs*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_token.py#L119)[](#odoo.addons.payment.models.payment_token.PaymentToken._get_available_tokens)

Return the available tokens linked to the given providers and partner.

For a module to retrieve the available tokens, it must override this method and add information in the kwargs to define the context of the request.
Parameters
- 

** providers_ids**([*list*](https://docs.python.org/3/library/stdtypes.html#list)) – The ids of the providers available for the transaction.

- 

**partner_id**([*int*](https://docs.python.org/3/library/functions.html#int)) – The id of the partner.

- 

**is_validation**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – Whether the transaction is a validation operation.

- 

**kwargs**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – Locally unused keywords arguments.
Returns

 The available tokens.
Return type

 payment.token
_build_display_name(**args*,*max_length=34*,*should_pad=True*,***kwargs*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_token.py#L144)[](#odoo.addons.payment.models.payment_token.PaymentToken._build_display_name)

Build a token name of the desired maximum length with the format`••••1234`.

The payment details are padded on the left with up to four padding characters. The padding is only added if there is enough room for it. If not, it is either reduced or not added at all. If there is not enough room for the payment details either, they are trimmed from the left.

For a module to customize the display name of a token, it must override this method and return the customized display name.

Note:`self.ensure_one()`
Parameters
- 

** args**([*list*](https://docs.python.org/3/library/stdtypes.html#list)) – The arguments passed by QWeb when calling this method.

- 

**max_length**([*int*](https://docs.python.org/3/library/functions.html#int)) – The desired maximum length of the token name. The default is` 34` to fit the largest IBANs.

- 

**should_pad**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – Whether the token should be padded.

- 

**kwargs**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – Optional data used in overrides of this method.
Returns

 The padded token name.
Return type

[ str](https://docs.python.org/3/library/stdtypes.html#str)
_get_specific_create_values(*provider_code*,*values*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_token.py#L61)[](#odoo.addons.payment.models.payment_token.PaymentToken._get_specific_create_values)

Complete the values of the` create` method with provider-specific values.

For a provider to add its own create values, it must overwrite this method and return a dict of values. Provider-specific values take precedence over those of the dict of generic create values.
Parameters
- 

** provider_code**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The code of the provider managing the token.

- 

**values**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The original create values.
Returns

 The dict of provider-specific create values.
Return type

[ dict](https://docs.python.org/3/library/stdtypes.html#dict)
_handle_archiving()[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_token.py#L107)[](#odoo.addons.payment.models.payment_token.PaymentToken._handle_archiving)

Handle the archiving of tokens.

For a module to perform additional operations when a token is archived, it must override this method.
Returns

 None
 get_linked_records_info()[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_token.py#L183)[](#odoo.addons.payment.models.payment_token.PaymentToken.get_linked_records_info)

Return a list of information about records linked to the current token.

For a module to implement payments and link documents to a token, it must override this method and add information about linked document records to the returned list.

The information must be structured as a dict with the following keys:

- 

`description`: The description of the record’s model (e.g. “Subscription”).

- 

`id`: The id of the record.

- 

`name`: The name of the record.

- 

`url`: The url to access the record.

Note:`self.ensure_one()`
Returns

 The list of information about the linked document records.
Return type

[ list](https://docs.python.org/3/library/stdtypes.html#list)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/standard_modules/payment/payment_token.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](payment_transaction.html)|
- [previous](payment_provider.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Payment](../payment.html)»
- [Payment Token]()