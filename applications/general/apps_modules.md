> Source: https://www.odoo.com/documentation/19.0/applications/general/apps_modules.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/apps_modules.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/apps_modules.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/apps_modules.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/apps_modules.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/apps_modules.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/apps_modules.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/apps_modules.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/apps_modules.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/apps_modules.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/apps_modules.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/apps_modules.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/apps_modules.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/apps_modules.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/apps_modules.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/apps_modules.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/apps_modules.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/apps_modules.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/apps_modules.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/apps_modules.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/apps_modules.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](users.html)|
- [previous](../general.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Apps and modules]()

# Apps and modules[](#apps-and-modules)

[Install](#general-install),[upgrade](#general-upgrade)and[ uninstall](#general-uninstall)any needed apps and modules from the Apps dashboard.

By default, an Apps filter is applied. To search for modules too, select Extra from the** Filters.

Warning

 Adding or removing apps can significantly affect other apps in the database and modify subscription costs. Consider carefully or test the changes in a staging environment before proceeding.

- 

**Administrators manage the database**: The administrator of the database is responsible for its usage, as they know best how their organization works.

- 

**Odoo apps can have dependencies**: Installing some apps and features with dependencies may also install additional apps and modules that are technically required, even if database users do not actively use them.

- 

**Duplicate the database to test apps**: Testing on a duplicate database reveals what app dependencies may be required or what database may be erased. Learn how to duplicate an[ Odoo Online database](../../administration/odoo_online.html)or an[ Odoo On-premise database](../../administration/on_premise.html).

## Install apps and modules[](#install-apps-and-modules)

From the main Odoo dashboard, open the Apps app, then click on the search bar to find the app to be installed or scroll to find it. From here, click Activate on the app’s card.

Note

 If the app or module to be installed is not listed, update the app list by activating[ developer mode](developer_mode.html#developer-mode), and then go to Apps ‣ Update Apps List, and then click Update.

## Upgrade apps and modules[](#upgrade-apps-and-modules)

With each[ new Odoo release](../../administration/standard_extended_support.html), new improvements or app features are added. Upgrade the app to use these new improvements and features.

Go to Apps and then on the app to upgrade, click the**(vertical ellipsis)icon and select Upgrade.

## Uninstall apps and modules[](#uninstall-apps-and-modules)

Danger

 Uninstalling apps also deletes their database records. Test uninstalling apps on a duplicated database before removing apps on a production database.

Note

 Some apps have dependencies, meaning that one app requires another. Therefore, uninstalling one app may uninstall multiple apps and modules.

Go to Apps and then on the app to uninstall, click the**(vertical ellipsis)icon and select Uninstall to open the Uninstall module pop-up window.

The Apps to Uninstall section lists the applications to be uninstalled.

Tip

 Select the Show All checkbox to display all module dependencies.

The Documents to Delete section lists the database records to be deleted.

To proceed with uninstalling the app, its dependencies, and all related database records, click Uninstall.

Example

 The** Restaurant** app requires the** Point of Sale** app to function, so uninstalling the** Point of Sale** app will also uninstall the** Restaurant** app, and any related records.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/apps_modules.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](users.html)|
- [previous](../general.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Apps and modules]()