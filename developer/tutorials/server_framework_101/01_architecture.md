> Source: https://www.odoo.com/documentation/19.0/developer/tutorials/server_framework_101/01_architecture.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/tutorials/server_framework_101/01_architecture.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/tutorials/server_framework_101/01_architecture.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/tutorials/server_framework_101/01_architecture.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/tutorials/server_framework_101/01_architecture.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/tutorials/server_framework_101/01_architecture.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/tutorials/server_framework_101/01_architecture.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/tutorials/server_framework_101/01_architecture.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/tutorials/server_framework_101/01_architecture.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/tutorials/server_framework_101/01_architecture.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/tutorials/server_framework_101/01_architecture.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/tutorials/server_framework_101/01_architecture.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/tutorials/server_framework_101/01_architecture.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/tutorials/server_framework_101/01_architecture.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/tutorials/server_framework_101/01_architecture.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/tutorials/server_framework_101/01_architecture.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/tutorials/server_framework_101/01_architecture.html)

- [Master](https://www.odoo.com/documentation/master/developer/tutorials/server_framework_101/01_architecture.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/tutorials/server_framework_101/01_architecture.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/tutorials/server_framework_101/01_architecture.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/tutorials/server_framework_101/01_architecture.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](02_newapp.html)|
- [previous](../server_framework_101.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Server framework 101](../server_framework_101.html)»
- [Chapter 1: Architecture Overview]()

# Chapter 1: Architecture Overview[](#chapter-1-architecture-overview)

## Multitier application[](#multitier-application)

Odoo follows a[ multitier architecture](https://en.wikipedia.org/wiki/Multitier_architecture), meaning that the presentation, the business logic and the data storage are separated. More specifically, it uses a three-tier architecture (image from Wikipedia):

The presentation tier is a combination of HTML5, JavaScript and CSS. The logic tier is exclusively written in Python, while the data tier only supports PostgreSQL as an RDBMS.

Depending on the scope of your module, Odoo development can be done in any of these tiers. Therefore, before going any further, it may be a good idea to refresh your memory if you don’t have an intermediate level in these topics.

In order to go through this tutorial, you will need a very basic knowledge of HTML and an intermediate level of Python. Advanced topics will require more knowledge in the other subjects. There are plenty of tutorials freely accessible, so we cannot recommend one over another since it depends on your background.

For reference this is the official[ Python tutorial](https://docs.python.org/3.7/tutorial/).

Note

 Since version 15.0, Odoo is actively transitioning to using its own in-house developed[ OWL framework](https://odoo.github.io/owl/)as part of its presentation tier. The legacy JavaScript framework is still supported but will be deprecated over time. This will be discussed further in advanced topics.

## Odoo modules[](#odoo-modules)

Both server and client extensions are packaged as* modules* which are optionally loaded in a* database*. A module is a collection of functions and data that target a single purpose.

Odoo modules can either add brand new business logic to an Odoo system or alter and extend existing business logic. One module can be created to add your country’s accounting rules to Odoo’s generic accounting support, while a different module can add support for real-time visualisation of a bus fleet.

Everything in Odoo starts and ends with modules.

Terminology: developers group their business features in Odoo* modules*. The main user-facing modules are flagged and exposed as* Apps*, but a majority of the modules aren’t Apps.*Modules* may also be referred to as* addons* and the directories where the Odoo server finds them form the` addons_path`.

### Composition of a module[](#composition-of-a-module)

An Odoo module** can** contain a number of elements:
[Business objects](../../reference/backend/orm.html#reference-orm)

A business object (e.g. an invoice) is declared as a Python class. The fields defined in these classes are automatically mapped to database columns thanks to the ORM layer.
[Object views](../../reference/user_interface/view_architectures.html)

Define UI display
[ Data files](../../reference/backend/data.html#reference-data)

XML or CSV files declaring the model data:

- 

[views](../../reference/user_interface/view_architectures.html)or[ reports](../../reference/backend/reports.html#reference-reports),

- 

configuration data (modules parametrization,[security rules](../../reference/backend/security.html#reference-security)),

- 

demonstration data

- 

 and more
[ Web controllers](../../reference/backend/http.html#reference-controllers)

Handle requests from web browsers
 Static web data

 Images, CSS or JavaScript files used by the web interface or website

 None of these elements are mandatory. Some modules may only add data files (e.g. country-specific accounting configuration), while others may only add business objects. During this training, we will create business objects, object views and data files.

### Module structure[](#module-structure)

Each module is a directory within a* module directory*. Module directories are specified by using the[`--addons-path`](../../reference/cli.html#cmdoption-odoo-bin-addons-path)option.

An Odoo module is declared by its[ manifest](../../reference/backend/module.html#reference-module-manifest).

When an Odoo module includes business objects (i.e. Python files), they are organized as a[ Python package](https://docs.python.org/3/tutorial/modules.html#packages)with a`__init__.py` file. This file contains import instructions for various Python files in the module.

Here is a simplified module directory:

```
module
├── models
│   ├── *.py
│   └── __init__.py
├── data
│   └── *.xml
├── __init__.py
└── __manifest__.py

```

## Odoo Editions[](#odoo-editions)

Odoo is available in[ two versions](https://www.odoo.com/page/editions): Odoo Enterprise (licensed & shared sources) and Odoo Community (open-source). In addition to services such as support or upgrades, the Enterprise version provides extra functionalities to Odoo. From a technical point-of-view, these functionalities are simply new modules installed on top of the modules provided by the Community version.

Ready to start? It is now time to[ write your own application](02_newapp.html)!
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/tutorials/server_framework_101/01_architecture.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](02_newapp.html)|
- [previous](../server_framework_101.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Tutorials](../../tutorials.html)»
- [Server framework 101](../server_framework_101.html)»
- [Chapter 1: Architecture Overview]()