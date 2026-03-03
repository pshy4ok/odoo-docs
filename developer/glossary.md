> Source: https://www.odoo.com/documentation/19.0/developer/glossary.html

---

[docs](../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/glossary.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/glossary.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/glossary.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/glossary.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/glossary.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/glossary.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/glossary.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/glossary.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/glossary.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/glossary.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/glossary.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/glossary.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/glossary.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/glossary.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/glossary.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/glossary.html)

- [Master](https://www.odoo.com/documentation/master/developer/glossary.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/glossary.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/glossary.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/glossary.html)

### Navigation

- [ index](../genindex.html)
- [modules](../py-modindex.html)|
- [Odoo 19.0 documentation](../index.html)»
- [Glossary]()

# Glossary[](#glossary)
external id[](#term-external-id)external identifier[](#term-external-identifier)external identifiers[](#term-external-identifiers)

string identifier stored in` ir.model.data`, can be used to refer to a record regardless of its database identifier during data imports or export/import roundtrips.

External identifiers are in the form`* module*.*id*`(e.g.`account.invoice_graph`). From within a module, the`* module*.`prefix can be left out.

Sometimes referred to as “xml id” or` xml_id` as XML-based[ Data Files](reference/backend/data.html#reference-data)make extensive use of them.
format string[](#term-format-string)

inspired by[ jinja variables](http://jinja.pocoo.org/docs/dev/templates/#variables), format strings allow more easily mixing literal content and computed content (expressions): content between`{{`and`}}`is interpreted as an expression and evaluated, other content is interpreted as literal strings and displayed as-is
 GIS[](#term-GIS)Geographic Information System[](#term-Geographic-Information-System)

any computer system or subsystem to capture, store, manipulate, analyze, manage or present spatial and geographical data.
minified[](#term-minified)minification[](#term-minification)

process of removing extraneous/non-necessary sections of files (comments, whitespace) and possibly recompiling them using equivalent but shorter structures ([ternary operator](http://en.wikipedia.org/wiki/%3F:)instead of` if/else`) in order to reduce network traffic
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/glossary.rst)

### Navigation

- [ index](../genindex.html)
- [modules](../py-modindex.html)|
- [Odoo 19.0 documentation](../index.html)»
- [Glossary]()