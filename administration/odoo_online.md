> Source: https://www.odoo.com/documentation/19.0/administration/odoo_online.html

---

[docs](../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/administration/odoo_online.html)
- [ES](https://www.odoo.com/documentation/19.0/es/administration/odoo_online.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/administration/odoo_online.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/administration/odoo_online.html)
- [ID](https://www.odoo.com/documentation/19.0/id/administration/odoo_online.html)
- [IT](https://www.odoo.com/documentation/19.0/it/administration/odoo_online.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/administration/odoo_online.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/administration/odoo_online.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/administration/odoo_online.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/administration/odoo_online.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/administration/odoo_online.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/administration/odoo_online.html)
- [TH](https://www.odoo.com/documentation/19.0/th/administration/odoo_online.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/administration/odoo_online.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/administration/odoo_online.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/administration/odoo_online.html)

- [Master](https://www.odoo.com/documentation/master/administration/odoo_online.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/administration/odoo_online.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/administration/odoo_online.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/administration/odoo_online.html)

### Navigation

- [ index](../genindex.html)
- [modules](../py-modindex.html)|
- [next](odoo_sh.html)|
- [previous](hosting.html)|
- [Odoo 19.0 documentation](../index.html)»
- [Database management](../administration.html)»
- [Odoo Online]()

# Odoo Online[](#odoo-online)

[Odoo Online](https://www.odoo.com/trial)offers private databases hosted and managed by Odoo. Odoo Online databases can be accessed using any web browser and do not require a local installation. They can be used for long-term production or to thoroughly test Odoo, including customizations that do not require custom code.

Tip

 To quickly try out Odoo, shared[ demo databases](https://demo.odoo.com)are available for testing. No registration is required; however, each database is only available for a few hours.

Note

 Odoo Online is incompatible with custom modules or modules from the[ Odoo Apps Store](https://apps.odoo.com/apps).

## Database manager[](#database-manager)

To manage an Odoo Online database, open to the[ database manager](https://www.odoo.com/my/databases)and sign in as the database administrator.

### Domain names[](#domain-names)

[Configure a custom domain name](../applications/websites/website/configuration/domain_names.html)by selecting a database and clicking** Domain Names.

Tip

[ Register a domain name for free](../applications/websites/website/configuration/domain_names.html#domain-name-register).

### Tags[](#tags)

Add tags to identify and sort databases by selecting a database and clicking** Tags. In the dialog box, enter a tag, click the**(plus) button, and click Save.

Tip

 Search for tags in the** search bar at the top right.

### Hide[](#hide)

Permanently hide the database from the database manager by selecting it and clicking** Hide. In the dialog box, click Yes, I don’t need it anymore.

Note

 It is possible to access a hidden database through its URL.

### Manage[](#manage)

Access all other database management options by selecting it and clicking** Manage.

#### Switch plans[](#switch-plans)

Switch[ pricing plans](https://www.odoo.com/pricing)by clicking Switch under the desired plan.

#### Upgrade[](#upgrade)

Launch a[ database upgrade](upgrade.html#upgrade-request-test)by clicking Upgrade.

Note

 This option is only displayed when an upgrade is available.

#### Rename[](#rename)

Rename and change the URL of a database by clicking Rename. In the dialog box, enter a New name and click Rename.

#### Duplicate[](#duplicate)

Create a copy of the database by clicking Duplicate. In the dialog box, enter a New name and click Duplicate.

Important

- 

 By default, the For testing purposes option is enabled. It disables all external actions (emails, payments, delivery orders, etc.) on the duplicated database.

- 

Duplicates expire after 15 days.

- 

A maximum of five duplicates can be created per database. Under extraordinary circumstances, contact[ Odoo Support](https://www.odoo.com/help)to extend the limit.

#### Download a backup[](#download-a-backup)

Download a ZIP file containing a database backup by clicking Download Backup.

Note

- 

 Databases are backed up daily as per the[ Odoo Cloud Hosting SLA](https://www.odoo.com/cloud-sla).

- 

If the Download Backup option is disabled, it means the database is too large to be downloaded using the database manager. Contact[ Odoo Support](https://www.odoo.com/help)to request an alternative download solution.

#### View admin activity logs[](#view-admin-activity-logs)

View the logs of all actions taken by Odoo employees or the database administrator on the database by clicking View Admin Activity Logs.

Note

 Actions taken by Odoo employees are typically the result of requests submitted to Odoo support, done within the context of a quick start project, or necessary to maintain the database.

#### Transfer ownership[](#transfer-ownership)

Create a support ticket to request a database ownership transfer by clicking Transfer Ownership.

#### Delete[](#delete)

Delete the database and close its related subscription by clicking Delete. In the dialog box, click Delete.

Danger

 All the database’s data will be deleted instaneously for all users and** cannot be restored**. It is recommended to[ download a backup](#odoo-online-download)before deleting a database.

Note

 After deletion, the database’s name becomes available to anyone.

## Web services[](#web-services)

To retrieve a list of all databases displayed under the[ database manager](https://www.odoo.com/my/databases)programmatically, call the` list` method of the` odoo.database` model via an[ external JSON-2 API](../developer/reference/external_api.html)call.

Example

```
import requests

APIKEY = "your_apikey"

requests.post(
    "https://www.odoo.com/json/2/odoo.database/list",
    headers={
        "Authorization": f"bearer {APIKEY}",
        "X-Odoo-Database": "openerp",
    }
    json={},
)

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/administration/odoo_online.rst)

### Navigation

- [ index](../genindex.html)
- [modules](../py-modindex.html)|
- [next](odoo_sh.html)|
- [previous](hosting.html)|
- [Odoo 19.0 documentation](../index.html)»
- [Database management](../administration.html)»
- [Odoo Online]()