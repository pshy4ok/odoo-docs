> Source: https://www.odoo.com/documentation/19.0/administration/on_premise/community_to_enterprise.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/administration/on_premise/community_to_enterprise.html)
- [ES](https://www.odoo.com/documentation/19.0/es/administration/on_premise/community_to_enterprise.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/administration/on_premise/community_to_enterprise.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/administration/on_premise/community_to_enterprise.html)
- [ID](https://www.odoo.com/documentation/19.0/id/administration/on_premise/community_to_enterprise.html)
- [IT](https://www.odoo.com/documentation/19.0/it/administration/on_premise/community_to_enterprise.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/administration/on_premise/community_to_enterprise.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/administration/on_premise/community_to_enterprise.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/administration/on_premise/community_to_enterprise.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/administration/on_premise/community_to_enterprise.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/administration/on_premise/community_to_enterprise.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/administration/on_premise/community_to_enterprise.html)
- [TH](https://www.odoo.com/documentation/19.0/th/administration/on_premise/community_to_enterprise.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/administration/on_premise/community_to_enterprise.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/administration/on_premise/community_to_enterprise.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/administration/on_premise/community_to_enterprise.html)

- [Master](https://www.odoo.com/documentation/master/administration/on_premise/community_to_enterprise.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/administration/on_premise/community_to_enterprise.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/administration/on_premise/community_to_enterprise.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/administration/on_premise/community_to_enterprise.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](../upgrade.html)|
- [previous](geo_ip.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Database management](../../administration.html)»
- [On-premise](../on_premise.html)»
- [Switch from Community to Enterprise]()

# Switch from Community to Enterprise[](#switch-from-community-to-enterprise)

Depending on your current installation, there are multiple ways to upgrade your community version. In any case the basic guidelines are:

- 

Backup your community database

- 

 Shutdown your server

- 

 Install the web_enterprise module

- 

 Restart your server

- 

 Enter your Odoo Enterprise Subscription code

##  On Linux, using an installer[](#on-linux-using-an-installer)

- 

Backup your community database

- 

 Stop the odoo service

```
$ sudo service odoo stop

```

- 

Install the enterprise .deb (it should install over the community package)

```
$ sudo dpkg -i <path_to_enterprise_deb>

```

- 

Update your database to the enterprise packages using

```
$ python3 /usr/bin/odoo-bin -d <database_name> -i web_enterprise --stop-after-init

```

- 

You should be able to connect to your Odoo Enterprise instance using your usual mean of identification. You can then link your database with your Odoo Enterprise Subscription by entering the code you received by e-mail in the form input

##  On Linux, using the source code[](#on-linux-using-the-source-code)

There are many ways to launch your server when using sources, and you probably have your own favourite. You may need to adapt sections to your usual workflow.

- 

Shutdown your server

- 

 Backup your community database

- 

 Update the`--addons-path` parameter of your launch command (see[ Source install](source.html))

- 

Install the web_enterprise module by using

```
$ -d <database_name> -i web_enterprise --stop-after-init

```

Depending on the size of your database, this may take some time.

- 

Restart your server with the updated addons path of point 3. You should be able to connect to your instance. You can then link your database with your Odoo Enterprise Subscription by entering the code you received by e-mail in the form input

##  On Windows[](#on-windows)

- 

Backup your community database

- 

 Uninstall Odoo Community (using the Uninstall executable in the installation folder) - PostgreSQL will remain installed

- 

 Launch the Odoo Enterprise Installer and follow the steps normally. When choosing the installation path, you can set the folder of the Community installation (this folder still contains the PostgreSQL installation). Uncheck` Start Odoo` at the end of the installation

- 

 Using a command window, update your Odoo Database using this command (from the Odoo installation path, in the server subfolder)

```
$ ..\python\python.exe odoo-bin -d <database_name> -i web_enterprise --stop-after-init

```

- 

No need to manually launch the server, the service is running. You should be able to connect to your Odoo Enterprise instance using your usual mean of identification. You can then link your database with your Odoo Enterprise Subscription by entering the code you received by e-mail in the form input
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/administration/on_premise/community_to_enterprise.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](../upgrade.html)|
- [previous](geo_ip.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [Database management](../../administration.html)»
- [On-premise](../on_premise.html)»
- [Switch from Community to Enterprise]()