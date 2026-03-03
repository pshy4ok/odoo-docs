> Source: https://www.odoo.com/documentation/19.0/administration/neutralized_database.html

---

[docs](../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/administration/neutralized_database.html)
- [ES](https://www.odoo.com/documentation/19.0/es/administration/neutralized_database.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/administration/neutralized_database.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/administration/neutralized_database.html)
- [ID](https://www.odoo.com/documentation/19.0/id/administration/neutralized_database.html)
- [IT](https://www.odoo.com/documentation/19.0/it/administration/neutralized_database.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/administration/neutralized_database.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/administration/neutralized_database.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/administration/neutralized_database.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/administration/neutralized_database.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/administration/neutralized_database.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/administration/neutralized_database.html)
- [TH](https://www.odoo.com/documentation/19.0/th/administration/neutralized_database.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/administration/neutralized_database.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/administration/neutralized_database.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/administration/neutralized_database.html)

- [Master](https://www.odoo.com/documentation/master/administration/neutralized_database.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/administration/neutralized_database.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/administration/neutralized_database.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/administration/neutralized_database.html)

### Navigation

- [ index](../genindex.html)
- [modules](../py-modindex.html)|
- [next](standard_extended_support.html)|
- [previous](upgrade.html)|
- [Odoo 19.0 documentation](../index.html)»
- [Database management](../administration.html)»
- [Neutralized database]()

# Neutralized database[](#neutralized-database)

A neutralized database is a non-production database on which several parameters are deactivated. This enables one to carry out tests without the risk of launching specific automated processes that could impact production data (e.g., sending emails to customers). Live access is removed and turned into a testing environment.

Note

** Any testing database created is a neutralized database:**

- 

testing backup databases

- 

 duplicate databases

- 

 for Odoo.sh: staging and development databases

 Important

 A database can also be neutralized when upgrading, as it is vital to do some tests before switching to a new version.

## Deactivated features[](#deactivated-features)

Here is a non-exhaustive list of the deactivated features:

- 

all planned actions (e.g., automatic invoicing of subscriptions, mass mailing, etc.)

- 

outgoing emails

- 

 bank synchronization

- 

 payment providers

- 

 delivery methods

- 

 IAP tokens

- 

 website visibility (prevent search engines from indexing your site)

Note

** A red banner at the top of the screen is displayed on the neutralized database so that it can be seen immediately.**
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/administration/neutralized_database.rst)

### Navigation

- [ index](../genindex.html)
- [modules](../py-modindex.html)|
- [next](standard_extended_support.html)|
- [previous](upgrade.html)|
- [Odoo 19.0 documentation](../index.html)»
- [Database management](../administration.html)»
- [Neutralized database]()