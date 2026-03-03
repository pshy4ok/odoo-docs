> Source: https://www.odoo.com/documentation/19.0/administration/hosting.html

---

[docs](../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/administration/hosting.html)
- [ES](https://www.odoo.com/documentation/19.0/es/administration/hosting.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/administration/hosting.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/administration/hosting.html)
- [ID](https://www.odoo.com/documentation/19.0/id/administration/hosting.html)
- [IT](https://www.odoo.com/documentation/19.0/it/administration/hosting.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/administration/hosting.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/administration/hosting.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/administration/hosting.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/administration/hosting.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/administration/hosting.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/administration/hosting.html)
- [TH](https://www.odoo.com/documentation/19.0/th/administration/hosting.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/administration/hosting.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/administration/hosting.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/administration/hosting.html)

- [Master](https://www.odoo.com/documentation/master/administration/hosting.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/administration/hosting.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/administration/hosting.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/administration/hosting.html)

### Navigation

- [ index](../genindex.html)
- [modules](../py-modindex.html)|
- [next](odoo_online.html)|
- [previous](../administration.html)|
- [Odoo 19.0 documentation](../index.html)»
- [Database management](../administration.html)»
- [Hosting]()

# Hosting[](#hosting)

## Change hosting solution[](#change-hosting-solution)

The instructions to change the hosting type of a database depend on the current solution used and to which solution the database should be moved.

## Transferring an on-premise database[](#transferring-an-on-premise-database)

### To Odoo Online[](#to-odoo-online)

Important

- 

 Odoo Online is* not* compatible with** non-standard apps**.

- 

The database’s current version must be[ supported](standard_extended_support.html).

- 

Create a[ duplicate of the database](on_premise.html#on-premise-duplicate).

- 

In this duplicate, uninstall all** non-standard apps**.

- 

Use the database manager to grab a* dump with filestore*.

- 

[Create a support ticket](https://www.odoo.com/help-form)including the following:

  - 

your** subscription number**,

  - 

the** URL** you want to use for the database (e.g.,`company.odoo.com`), and

  - 

 the** dump** as an attachment or as a link to the file (required for 60 MB+ files).

- 

Odoo then makes sure the database is compatible before putting it online. In case of technical issues during the process, Odoo might contact you.

Note

 If you have time constraints,[create a support ticket](https://www.odoo.com/help-form)as soon as possible to schedule the transfer.

### To Odoo.sh[](#to-odoo-sh)

Follow the instructions found in[ the Import a database section](odoo_sh/getting_started/create.html#odoo-sh-create-import)of the Odoo.sh* Create a project* documentation.

## Transferring an Odoo Online database[](#transferring-an-odoo-online-database)

Important

 Odoo Online’s[ intermediary versions](standard_extended_support.html)are not supported by Odoo.sh or on-premise. Therefore, if the database to transfer is running an intermediary version, it must be upgraded first to the next[ major version](standard_extended_support.html), waiting for its release if necessary.

Example

 Transferring an online database running on Odoo 16.3 would require first upgrading it to Odoo 17.0.

Tip

 Click the**(gear) button next to the database name on the[ Odoo Online database manager](https://www.odoo.com/my/databases/)to display its version number.

Warning

 If there is an active Odoo subscription linked to the database being migrated, reach out to the Customer Service Manager or[ contact Odoo support](https://www.odoo.com/help)to complete the subscription transfer.

### To on-premise[](#to-on-premise)

- 

Download a database backup by signing in to[ the Odoo Online database manager](https://www.odoo.com/my/databases/), clicking the**(gear) button next to the database name, then selecting** Download. If the download fails due to the file being too large,[contact Odoo support](https://www.odoo.com/help).

- 

Restore the database from the database manager on your local server using the backup.

### To Odoo.sh[](#id3)

- 

Download a database backup by signing in to[ the Odoo Online database manager](https://www.odoo.com/my/databases/), clicking the**(gear) button next to the database name, then selecting** Download. If the download fails due to the file being too large,[contact Odoo support](https://www.odoo.com/help).

- 

Follow the instructions found in[ the Import a database section](odoo_sh/getting_started/create.html#odoo-sh-create-import)of the Odoo.sh* Create a project* documentation.

## Transferring an Odoo.sh database[](#transferring-an-odoo-sh-database)

### To Odoo Online[](#id6)

Important

 Odoo Online is* not* compatible with** non-standard apps**.

- 

Uninstall all** non-standard apps** in a staging build before doing it in the production build.

- 

[Create a support ticket](https://www.odoo.com/help-form)including the following:

  - 

your** subscription number**,

  - 

the** URL** you want to use for the database (e.g.,`company.odoo.com`),

  - 

which** branch** should be migrated,

  - 

in which** region** you want the database to be hosted (Americas, Europe, or Asia),

  - 

which user(s) will be the** administrator(s)**, and

  - 

** when**(and in which timezone) you want the database to be up and running.

- 

Odoo then makes sure the database is compatible before putting it online. In case of technical issues during the process, Odoo might contact you.

Note

- 

 If you have time constraints,[create a support ticket](https://www.odoo.com/help-form)as soon as possible to schedule the transfer.

- 

Select the** region** closest to most of your users to reduce latency.

- 

Future** administrator(s)**must have an Odoo.com account.

- 

The** date and time** you want the database to be up and running are helpful to organize the switch from the Odoo.sh server to the Odoo Online servers.

- 

Databases are** not reachable** during their migration.

### To on-premise[](#id9)

- 

Download a[ backup of your Odoo.sh production database](odoo_sh/getting_started/branches.html#odoo-sh-branches-tabs-backups).

- 

Restore the database from the database manager on your local server using the backup.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/administration/hosting.rst)

### Navigation

- [ index](../genindex.html)
- [modules](../py-modindex.html)|
- [next](odoo_online.html)|
- [previous](../administration.html)|
- [Odoo 19.0 documentation](../index.html)»
- [Database management](../administration.html)»
- [Hosting]()