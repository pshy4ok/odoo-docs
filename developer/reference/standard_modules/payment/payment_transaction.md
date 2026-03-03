> Source: https://www.odoo.com/documentation/19.0/developer/reference/standard_modules/payment/payment_transaction.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/standard_modules/payment/payment_transaction.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/standard_modules/payment/payment_transaction.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/standard_modules/payment/payment_transaction.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/standard_modules/payment/payment_transaction.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/standard_modules/payment/payment_transaction.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/standard_modules/payment/payment_transaction.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/standard_modules/payment/payment_transaction.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/standard_modules/payment/payment_transaction.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/standard_modules/payment/payment_transaction.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/standard_modules/payment/payment_transaction.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/standard_modules/payment/payment_transaction.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/standard_modules/payment/payment_transaction.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/standard_modules/payment/payment_transaction.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/standard_modules/payment/payment_transaction.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/standard_modules/payment/payment_transaction.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/standard_modules/payment/payment_transaction.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/standard_modules/payment/payment_transaction.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/standard_modules/payment/payment_transaction.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/standard_modules/payment/payment_transaction.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/standard_modules/payment/payment_transaction.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../cli.html)|
- [previous](payment_token.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Payment](../payment.html)»
- [Payment Transaction]()

# Payment Transaction[](#payment-transaction)
*class* odoo.addons.payment.models.payment_transaction.PaymentTransaction[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L24)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction)_apply_updates(*payment_data*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L858)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._apply_updates)

Update the transaction based on the payment data received from the provider.

The updates typically include the payment’s state, the provider reference, and the selected payment method.

This method should not be called directly; payment data should go through[`_process()`](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._process).

This method must be overridden by providers to update the transaction based on the payment data.

Note:`self.ensure_one()`from[`_process()`](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._process)
Parameters

** payment_data**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The payment data sent by the provider.
Returns

 None
_compute_reference(*provider_code*,*prefix=None*,*separator='-'*,***kwargs*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L369)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._compute_reference)

Compute a unique reference for the transaction.

The reference corresponds to the prefix if no other transaction with that prefix already exists. Otherwise, it follows the pattern`{computed_prefix}{separator}{sequence_number}`where:

- 

`{computed_prefix}`is:

  - 

The provided custom prefix, if any.

  - 

The computation result of[`_compute_reference_prefix()`](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._compute_reference_prefix)if the custom prefix is not filled, but the kwargs are.

  - 

`'tx-{datetime}'`if neither the custom prefix nor the kwargs are filled.

- 

`{separator}`is the string that separates the prefix from the sequence number.

- 

`{sequence_number}`is the next integer in the sequence of references sharing the same prefix. The sequence starts with` 1` if there is only one matching reference.

Example

- 

 Given the custom prefix`'example'`which has no match with an existing reference, the full reference will be`'example'`.

- 

Given the custom prefix`'example'`which matches the existing reference`'example'`, and the custom separator`'-'`, the full reference will be`'example-1'`.

- 

Given the kwargs`{'invoice_ids':[1,2]}`, the custom separator`'-'`and no custom prefix, the full reference will be`'INV1-INV2'`(or similar) if no existing reference has the same prefix, or`'INV1-INV2-n'`if` n` existing references have the same prefix.
Parameters
- 

** provider_code**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The code of the provider handling the transaction.

- 

**prefix**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The custom prefix used to compute the full reference.

- 

**separator**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The custom separator used to separate the prefix from the suffix.

- 

**kwargs**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – Optional values passed to[`_compute_reference_prefix()`](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._compute_reference_prefix)if no custom prefix is provided.
Returns

 The unique reference for the transaction.
Return type

[ str](https://docs.python.org/3/library/stdtypes.html#str)
_compute_reference_prefix(*separator*,***values*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L450)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._compute_reference_prefix)

Compute the reference prefix from the transaction values.

Note: This method should be called in sudo mode to give access to the documents (invoices, sales orders) referenced in the transaction values.
Parameters
- 

** separator**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The custom separator used to separate parts of the computed reference prefix.

- 

**values**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The transaction values used to compute the reference prefix.
Returns

 The computed reference prefix.
Return type

[ str](https://docs.python.org/3/library/stdtypes.html#str)
_extract_amount_data(*payment_data*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L845)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._extract_amount_data)

Extract the amount, currency and rounding precision from the payment data.

This method must be overridden by providers to parse the amount data from the payment data. If the provider returns` None`, the amount validation is skipped.
Parameters

** payment_data**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The payment data sent by the provider.
Returns

 The amount data, in the {amount: float, currency_code: str, precision_digits: int} format.
Return type

[ dict](https://docs.python.org/3/library/stdtypes.html#dict)|[None](https://docs.python.org/3/library/constants.html#None)
_extract_reference(*provider_code*,*payment_data*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L781)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._extract_reference)

Extract the transaction reference from the payment data.

This method must be overridden by providers to extract the reference from the payment data.
Parameters
- 

** provider_code**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The code of the provider handling the transaction.

- 

**payment_data**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The payment data sent by the provider.
Returns

 The transaction reference.
Return type

[ str](https://docs.python.org/3/library/stdtypes.html#str)
_extract_token_values(*payment_data*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L902)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._extract_token_values)

Extract the create values of a token from the payment data.

Providers can override this to supply their own token data based on the payment data.

Note: self.ensure_one() from :meth:`_tokenize`
 Parameters

** payment_data**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – Data sent by the provider.
Returns

 Data to create a payment token.
Return type

[ dict](https://docs.python.org/3/library/stdtypes.html#dict)
_get_specific_create_values(*provider_code*,*values*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L223)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._get_specific_create_values)

Complete the values of the` create` method with provider-specific values.

For a provider to add its own create values, it must overwrite this method and return a dict of values. Provider-specific values take precedence over those of the dict of generic create values.
Parameters
- 

** provider_code**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The code of the provider that handled the transaction.

- 

**values**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The original create values.
Returns

 The dict of provider-specific create values.
Return type

[ dict](https://docs.python.org/3/library/stdtypes.html#dict)
_get_specific_processing_values(*processing_values*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L520)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._get_specific_processing_values)

Return a dict of provider-specific values used to process the transaction.

For a provider to add its own processing values, it must overwrite this method and return a dict of provider-specific values based on the generic values returned by this method. Provider-specific values take precedence over those of the dict of generic processing values.
Parameters

** processing_values**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The generic processing values of the transaction.
Returns

 The dict of provider-specific processing values.
Return type

[ dict](https://docs.python.org/3/library/stdtypes.html#dict)
_get_specific_rendering_values(*processing_values*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L534)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._get_specific_rendering_values)

Return a dict of provider-specific values used to render the redirect form.

For a provider to add its own rendering values, it must overwrite this method and return a dict of provider-specific values based on the processing values (provider-specific processing values included).
Parameters

** processing_values**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The processing values of the transaction.
Returns

 The dict of provider-specific rendering values.
Return type

[ dict](https://docs.python.org/3/library/stdtypes.html#dict)
_process(*provider_code*,*payment_data*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L738)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._process)

Process the payment data received from the provider and update the transaction.
Parameters
- 

** provider_code**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The code of the provider handling the transaction.

- 

**payment_data**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The payment data sent by the provider.
Returns

 The updated transaction.
Return type

 payment.transaction
_search_by_reference(*provider_code*,*payment_data*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L758)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._search_by_reference)

Search the transaction based on the payment data.
Parameters
- 

** provider_code**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The code of the provider handling the transaction.

- 

**payment_data**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The payment data sent by the provider.
Returns

 The transaction, if found.
Return type

 payment.transaction
_send_api_request(*method*,*endpoint*,***,*params=None*,*data=None*,*json=None*,***kwargs*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L1124)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._send_api_request)

Send a request to the API.

This method serves as a helper to:

- 

Pass the transaction reference to the provider’s[`_send_api_request()`](payment_provider.html#odoo.addons.payment.models.payment_provider.PaymentProvider._send_api_request)method.

- 

Set the transaction’s state to` error` if the request fails, with the exception’s message as the` state_message`.

Note:`self.ensure_one()`
Parameters
- 

** method**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The HTTP method of the request.

- 

**endpoint**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The endpoint of the API to reach with the request.

- 

**params**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The query string parameters of the request.

- 

**data**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*|*[*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The body of the request.

- 

**json**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – The JSON-formatted body of the request.

- 

**kwargs**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – Provider-specific data forwarded to the specialized helper methods.
Returns

 The formatted content of the response.
Return type

[ dict](https://docs.python.org/3/library/stdtypes.html#dict)|[str](https://docs.python.org/3/library/stdtypes.html#str)
Raises

[** ValidationError**](../../backend/orm.html#odoo.exceptions.ValidationError)– If an HTTP error occurs.
_send_capture_request()[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L611)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._send_capture_request)

Request the provider handling the transaction to send a capture request.

For a provider to support authorization, it must override this method and send an API request to capture the payment.

Note:`self.ensure_one()`from`_capture()`
Returns

 None
_send_payment_request()[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L576)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._send_payment_request)

Request the provider handling the transaction to send a token payment request.

This method is exclusively used to make payments by token, which correspond to both the` online_token` and the` offline` transaction’s` operation` field.

For a provider to support tokenization, it must override this method and send an API request to make a payment.

Note:`self.ensure_one()`from`_charge_with_token()`
Returns

 None
_send_refund_request()[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L675)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._send_refund_request)

Request the provider handling the transaction to send a refund request.

For a provider to support refunds, it must override this method and send an API request to make a refund.

Note:`self.ensure_one()`from`_refund()`
Returns

 None
_send_void_request()[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L643)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._send_void_request)

Request the provider handling the transaction to send a void request.

For a provider to support authorization, it must override this method and send an API request to void the payment.

Note:`self.ensure_one()`from`_void()`
Returns

 None
_set_authorized(***,*state_message=None*,*extra_allowed_states=()*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L932)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._set_authorized)

Update the transactions’ state to` authorized`.
Parameters
- 

** state_message**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The reason for setting the transactions in the state` authorized`.

- 

**extra_allowed_states**([*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*]*) – The extra states that should be considered allowed target states for the source state ‘authorized’.
Returns

 The updated transactions.
Return type

 recordset of` payment.transaction`
_set_canceled(*state_message=None*,*extra_allowed_states=()*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L967)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._set_canceled)

Update the transactions’ state to` cancel`.
Parameters
- 

** state_message**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The reason for setting the transactions in the state` cancel`.

- 

**extra_allowed_states**([*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*]*) – The extra states that should be considered allowed target states for the source state ‘canceled’.
Returns

 The updated transactions.
Return type

 recordset of` payment.transaction`
_set_done(***,*state_message=None*,*extra_allowed_states=()*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L949)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._set_done)

Update the transactions’ state to` done`.
Parameters
- 

** state_message**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The reason for setting the transactions in the state` done`.

- 

**extra_allowed_states**([*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*]*) – The extra states that should be considered allowed target states for the source state ‘done’.
Returns

 The updated transactions.
Return type

 recordset of` payment.transaction`
_set_error(*state_message*,*extra_allowed_states=()*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L985)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._set_error)

Update the transactions’ state to` error`.
Parameters
- 

** state_message**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The reason for setting the transactions in the state` error`.

- 

**extra_allowed_states**([*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*]*) – The extra states that should be considered allowed target states for the source state ‘error’.
Returns

 The updated transactions.
Return type

 recordset of` payment.transaction`
_set_pending(***,*state_message=None*,*extra_allowed_states=()*)[[source]](https://github.com/odoo/odoo/blob/19.0/addons/payment/models/payment_transaction.py#L915)[](#odoo.addons.payment.models.payment_transaction.PaymentTransaction._set_pending)

Update the transactions’ state to` pending`.
Parameters
- 

** state_message**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The reason for setting the transactions in the state` pending`.

- 

**extra_allowed_states**([*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*]*) – The extra states that should be considered allowed target states for the source state ‘pending’.
Returns

 The updated transactions.
Return type

 recordset of` payment.transaction`
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/standard_modules/payment/payment_transaction.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../cli.html)|
- [previous](payment_token.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [Developer](../../../../developer.html)»
- [Reference](../../../reference.html)»
- [Standard modules](../../standard_modules.html)»
- [Payment](../payment.html)»
- [Payment Transaction]()