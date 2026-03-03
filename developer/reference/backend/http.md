> Source: https://www.odoo.com/documentation/19.0/developer/reference/backend/http.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/backend/http.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/backend/http.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/backend/http.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/backend/http.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/backend/http.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/backend/http.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/backend/http.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/backend/http.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/backend/http.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/backend/http.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/backend/http.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/backend/http.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/backend/http.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/backend/http.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/backend/http.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/backend/http.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/backend/http.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/backend/http.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/backend/http.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/backend/http.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](mixins.html)|
- [previous](testing.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [Server framework](../backend.html)»
- [Web Controllers]()

# Web Controllers[](#web-controllers)

## Controllers[](#controllers)

Controllers need to provide extensibility, much like[` Model`](orm.html#odoo.models.Model), but can’t use the same mechanism as the pre-requisites (a database with loaded modules) may not be available yet (e.g. no database created, or no database selected).

Controllers thus provide their own extension mechanism, separate from that of models:

Controllers are created by[ inheriting](https://docs.python.org/3/tutorial/classes.html#tut-inheritance)from` Controller`. Routes are defined through methods decorated with[` route()`](#odoo.http.route):

```
class MyController(odoo.http.Controller):
    @route('/some_url', auth='public')
    def handler(self):
        return stuff()

```

To* override* a controller,[inherit](https://docs.python.org/3/tutorial/classes.html#tut-inheritance)from its class and override relevant methods, re-exposing them if necessary:

```
class Extension(MyController):
    @route()
    def handler(self):
        do_before()
        return super(Extension, self).handler()

```

- 

decorating with[` route()`](#odoo.http.route)is necessary to keep the method (and route) visible: if the method is redefined without decorating, it will be “unpublished”

- 

the decorators of all methods are combined, if the overriding method’s decorator has no argument all previous ones will be kept, any provided argument will override previously defined ones e.g.:

```
class Restrict(MyController):
    @route(auth='user')
    def handler(self):
        return super(Restrict, self).handler()

```

will change`/some_url` from public authentication to user (requiring a log-in)

## API[](#api)

### Routing[](#routing)
@odoo.http.route(*route=None*,***routing*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L711)[](#odoo.http.route)

Decorate a controller method in order to route incoming requests matching the given URL and options to the decorated method.

Warning

 It is mandatory to re-decorate any method that is overridden in controller extensions but the arguments can be omitted. See` Controller` for more details.
Parameters
- 

** route**(*Union**[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*,**Iterable**[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*]**]*) – The paths that the decorated method is serving. Incoming HTTP request paths matching this route will be routed to this decorated method. See[ werkzeug routing documentation](http://werkzeug.pocoo.org/docs/routing/)for the format of route expressions.

- 

**type**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The type of request, either`'jsonrpc'`or`'http'`. It describes where to find the request parameters and how to serialize the response.

- 

**auth**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) –

The authentication method, one of the following:

  - 

`'user'`: The user must be authenticated and the current request will be executed using the rights of the user.

  - 

`'bearer'`: The user is authenticated using an “Authorization” request header, using the Bearer scheme with an API token. The request will be executed with the permissions of the corresponding user. If the header is missing, the request must belong to an authentication session, as for the “user” authentication method.

  - 

`'public'`: The user may or may not be authenticated. If he isn’t, the current request will be executed using the shared Public user.

  - 

`'none'`: The method is always active, even if there is no database. Mainly used by the framework and authentication modules. The request code will not have any facilities to access the current user.

- 

**methods**(*Iterable**[*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*]*) – A list of http methods (verbs) this route applies to. If not specified, all methods are allowed.

- 

**cors**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The Access-Control-Allow-Origin cors directive value.

- 

**csrf**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – Whether CSRF protection should be enabled for the route. Enabled by default for`'http'`-type requests, disabled by default for`'jsonrpc'`-type requests.

- 

**readonly**(*Union**[*[*bool*](https://docs.python.org/3/library/functions.html#bool)*,**Callable**[**[**registry**,**request**]**,*[*bool*](https://docs.python.org/3/library/functions.html#bool)*]**]*) – Whether this endpoint should open a cursor on a read-only replica instead of (by default) the primary read/write database.

- 

**handle_params_access_error**(*Callable**[**[*[*Exception*](https://docs.python.org/3/library/exceptions.html#Exception)*]**,**Response**]*) – Implement a custom behavior if an error occurred when retrieving the record from the URL parameters (access error or missing error).

- 

**captcha**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The action name of the captcha. When set the request will be validated against a captcha implementation. Upon failing these requests will return a UserError.

- 

**save_session**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – Whether it should set a session_id cookie on the http response and save dirty session on disk.`False` by default for` auth='bearer'`.`True` by default otherwise.

### Request[](#request)

The request object is automatically set on` odoo.http.request` at the start of the request.
*class* odoo.http.Request(*httprequest*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L1749)[](#odoo.http.Request)

Wrapper around the incoming HTTP request with deserialized request parameters, session utilities and request dispatching logic.
update_env(*user=None*,*context=None*,*su=None*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L1812)[](#odoo.http.Request.update_env)

Update the environment of the current request.
Parameters
- 

** user**(int or` res.users record`) – optional user/user id to change the current user

- 

** context**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – optional context dictionary to change the current context

- 

** su**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – optional boolean to change the superuser mode
 update_context(***overrides*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L1825)[](#odoo.http.Request.update_context)

Override the environment context of the current request with the values of` overrides`. To replace the entire context, please use[` update_env()`](#odoo.http.Request.update_env)instead.
csrf_token(*time_limit=None*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L1890)[](#odoo.http.Request.csrf_token)

Generates and returns a CSRF token for the current session
 Parameters

** time_limit**(*Optional**[*[*int*](https://docs.python.org/3/library/functions.html#int)*]*) – the CSRF token should only be valid for the specified duration (in second), by default 48h,`None` for the token to be valid as long as the current user’s session is.
Returns

 ASCII token string
 Return type

[ str](https://docs.python.org/3/library/stdtypes.html#str)
validate_csrf(*csrf*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L1912)[](#odoo.http.Request.validate_csrf)

Is the given csrf token valid ?
Parameters

** csrf**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The token to validate.
Returns

` True` when valid,`False` when not.
Return type

[ bool](https://docs.python.org/3/library/functions.html#bool)
default_lang()[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L1943)[](#odoo.http.Request.default_lang)

Returns default user language according to request specification
 Returns

 Preferred language if specified or ‘en_US’
Return type

[ str](https://docs.python.org/3/library/stdtypes.html#str)
get_http_params()[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L1951)[](#odoo.http.Request.get_http_params)

Extract key=value pairs from the query string and the forms present in the body (both application/x-www-form-urlencoded and multipart/form-data).
Returns

 The merged key-value pairs.
Return type

[ dict](https://docs.python.org/3/library/stdtypes.html#dict)
make_response(*data*,*headers=None*,*cookies=None*,*status=200*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2007)[](#odoo.http.Request.make_response)

Helper for non-HTML responses, or HTML responses with custom response headers or cookies.

While handlers can just return the HTML markup of a page they want to send as a string if non-HTML data is returned they need to create a complete response object, or the returned data will not be correctly interpreted by the clients.
Parameters
- 

** data**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – response body

- 

** status**([*int*](https://docs.python.org/3/library/functions.html#int)) – http status code

- 

** headers**(`[(name,value)]`) – HTTP headers to set on the response

- 

** cookies**([*collections.abc.Mapping*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Mapping)) – cookies to set on the client
 Returns

 a response object.
Return type

[` Response`](#odoo.http.Response)
make_json_response(*data*,*headers=None*,*cookies=None*,*status=200*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2030)[](#odoo.http.Request.make_json_response)

Helper for JSON responses, it json-serializes` data` and sets the Content-Type header accordingly if none is provided.
Parameters
- 

** data**– the data that will be json-serialized into the response body

- 

** status**([*int*](https://docs.python.org/3/library/functions.html#int)) – http status code

- 

** headers**(*List**[**(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*,*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)**]*) – HTTP headers to set on the response

- 

** cookies**([*collections.abc.Mapping*](https://docs.python.org/3/library/collections.abc.html#collections.abc.Mapping)) – cookies to set on the client
 Return type

[` Response`](#odoo.http.Response)
not_found(*description=None*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2049)[](#odoo.http.Request.not_found)

Shortcut for a[ HTTP 404](http://tools.ietf.org/html/rfc7231#section-6.5.4)(Not Found) response
 render(*template*,*qcontext=None*,*lazy=True*,***kw*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2071)[](#odoo.http.Request.render)

Lazy render of a QWeb template.

The actual rendering of the given template will occur at then end of the dispatching. Meanwhile, the template and/or qcontext can be altered or even replaced by a static response.
Parameters
- 

** template**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – template to render

- 

** qcontext**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – Rendering context to use

- 

** lazy**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether the template rendering should be deferred until the last possible moment

- 

** kw**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – forwarded to werkzeug’s Response object
 reroute(*path*,*query_string=None*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2089)[](#odoo.http.Request.reroute)

Rewrite the current request URL using the new path and query string. This act as a light redirection, it does not return a 3xx responses to the browser but still change the current URL.
*class* odoo.http.JsonRPCDispatcher(*request*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2497)[](#odoo.http.JsonRPCDispatcher)*classmethod* is_compatible_with(*request*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2506)[](#odoo.http.JsonRPCDispatcher.is_compatible_with)

Determine if the current request is compatible with this dispatcher.
dispatch(*endpoint*,*args*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2510)[](#odoo.http.JsonRPCDispatcher.dispatch)

[JSON-RPC 2](http://www.jsonrpc.org/specification)over HTTP.

Our implementation differs from the specification on two points:

- 

The` method` member of the JSON-RPC request payload is ignored as the HTTP path is already used to route the request to the controller.

- 

We only support parameter structures by-name, i.e. the` params` member of the JSON-RPC request payload MUST be a JSON Object and not a JSON Array.

In addition, it is possible to pass a context that replaces the session context via a special` context` argument that is removed prior to calling the endpoint.

Successful request:

```
--> {"jsonrpc": "2.0", "method": "call", "params": {"arg1": "val1" }, "id": null}

<-- {"jsonrpc": "2.0", "result": { "res1": "val1" }, "id": null}

```

Request producing a error:

```
--> {"jsonrpc": "2.0", "method": "call", "params": {"arg1": "val1" }, "id": null}

<-- {"jsonrpc": "2.0", "error": {"code": 1, "message": "End user error message.", "data": {"code": "codestring", "debug": "traceback" } }, "id": null}

```

handle_error(*exc:[Exception](https://docs.python.org/3/library/exceptions.html#Exception)*)→[collections.abc.Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2558)[](#odoo.http.JsonRPCDispatcher.handle_error)

Handle any exception that occurred while dispatching a request to a` type='jsonrpc'`route. Also handle exceptions that occurred when no route matched the request path, that no fallback page could be delivered and that the request` Content-Type` was json.
Parameters

** exc**– the exception that occurred.
Returns

 a WSGI application
* class* odoo.http.HttpDispatcher(*request*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2426)[](#odoo.http.HttpDispatcher)*classmethod* is_compatible_with(*request*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2431)[](#odoo.http.HttpDispatcher.is_compatible_with)

Determine if the current request is compatible with this dispatcher.
dispatch(*endpoint*,*args*)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2435)[](#odoo.http.HttpDispatcher.dispatch)

Perform http-related actions such as deserializing the request body and query-string and checking cors/csrf while dispatching a request to a` type='http'`route.

See` load()`method for the compatible endpoint return types.
handle_error(*exc:[Exception](https://docs.python.org/3/library/exceptions.html#Exception)*)→[collections.abc.Callable](https://docs.python.org/3/library/collections.abc.html#collections.abc.Callable)[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L2464)[](#odoo.http.HttpDispatcher.handle_error)

Handle any exception that occurred while dispatching a request to a` type='http'`route. Also handle exceptions that occurred when no route matched the request path, when no fallback page could be delivered and that the request` Content-Type` was not json.
Parameters

** exc**([*Exception*](https://docs.python.org/3/library/exceptions.html#Exception)) – the exception that occurred.
Returns

 a WSGI application

###  Response[](#response)
odoo.http.Response[[source]](https://github.com/odoo/odoo/blob/19.0/odoo/http.py#L1470)[](#odoo.http.Response)

alias of` odoo.http._Response`
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/backend/http.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](mixins.html)|
- [previous](testing.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [Server framework](../backend.html)»
- [Web Controllers]()