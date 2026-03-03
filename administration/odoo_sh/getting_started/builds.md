> Source: https://www.odoo.com/documentation/19.0/administration/odoo_sh/getting_started/builds.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/administration/odoo_sh/getting_started/builds.html)
- [ES](https://www.odoo.com/documentation/19.0/es/administration/odoo_sh/getting_started/builds.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/administration/odoo_sh/getting_started/builds.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/administration/odoo_sh/getting_started/builds.html)
- [ID](https://www.odoo.com/documentation/19.0/id/administration/odoo_sh/getting_started/builds.html)
- [IT](https://www.odoo.com/documentation/19.0/it/administration/odoo_sh/getting_started/builds.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/administration/odoo_sh/getting_started/builds.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/administration/odoo_sh/getting_started/builds.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/administration/odoo_sh/getting_started/builds.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/administration/odoo_sh/getting_started/builds.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/administration/odoo_sh/getting_started/builds.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/administration/odoo_sh/getting_started/builds.html)
- [TH](https://www.odoo.com/documentation/19.0/th/administration/odoo_sh/getting_started/builds.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/administration/odoo_sh/getting_started/builds.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/administration/odoo_sh/getting_started/builds.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/administration/odoo_sh/getting_started/builds.html)

- [Master](https://www.odoo.com/documentation/master/administration/odoo_sh/getting_started/builds.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/administration/odoo_sh/getting_started/builds.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/administration/odoo_sh/getting_started/builds.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/administration/odoo_sh/getting_started/builds.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](settings.html)|
- [previous](branches.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Database management](../../../administration.html)»
- [Odoo.sh](../../odoo_sh.html)»
- [Getting started](../getting_started.html)»
- [Builds]()

# Builds[](#builds)

In Odoo.sh, a build is a database loaded by an Odoo server ([odoo/odoo](https://github.com/odoo/odoo)and[ odoo/enterprise](https://github.com/odoo/enterprise)) running on a specific revision of your project repository in a containerized environment. Its purpose is to test the proper behavior of the server, the database, and the features associated with that revision.

## Overview[](#overview)

In the Builds view, a row represents a branch, and a cell within that row represents a build of that branch.

Most builds are created after pushes to your GitHub repository branches. They can also be created through other operations, such as importing a database on Odoo.sh or requesting a rebuild for a branch in your project.

Builds can have three possible statuses:

- 

A build is considered** successful** if no errors or warnings occur during its creation. Successful builds are highlighted in** green**.

- 

A build is considered** almost successful** if warnings occur, but there are no errors. Almost successful builds are highlighted in** yellow**.

- 

A build is considered** failed** if errors occur during its creation. Failed builds are highlighted in** red**.

Note

 Builds do not always create a database from scratch. For instance, when pushing a change on the production branch, the created build starts the server with your new revision and tries to load the current production database on it.

## Stages[](#stages)

### Production[](#production)

The first build of a production branch creates a database from scratch. If this build is successful, this database will become the production database of your project.

From then on, pushes to the production branch will create new builds that attempt to load the database using a server running the new revision.

If the build is successful or almost successful, the production database will run with this build and its associated revision.

If the build fails to load or update the database, the previous successful build is reused to load the database. In that case, the database continues to run using the previous successful revision.

Note

 The build used to run the production database is always the first in the builds list. If a build fails, it is placed after the build currently running the production database.

### Staging[](#staging)

Staging builds duplicate the production database and attempt to load this copy using the revisions of the staging branches.

Each time you push a new revision to a staging branch, the resulting build uses a fresh copy of the production database. Databases are not reused between builds of the same branch. This ensures that:

- 

Staging builds use databases that closely match the current production state, so your tests are not performed on outdated data.

- 

You can freely experiment within a staging database. When you want to start over with a new copy of the production database, you can request a rebuild.

However, this also means that if you make configuration changes in a staging database and do not apply them in production, those changes will not be present in the next build of the same staging branch.

### Development[](#development)

Development builds create new databases, load the demo data, and run the unit tests.

A build will be considered failed if tests fail during installation, as they are designed to raise errors when something is wrong.

If all tests pass and no errors occur, the build is considered successful.

Note

 Depending on the list of modules to install and test, a development build can take up to one hour to be ready. This is due to the large number of tests included in the default Odoo module suite.

## Features[](#features)

The production branch always appears first. Other branches are ordered by the time of their last created build. The stage highlighted in purple corresponds to the stage selected in the Branches menu.

Tip

 You can filter branches using the search bar.

For each branch, you can:

- 

Access the latest build’s database by clicking Connect.

- 

Jump to the branch’s code by clicking Github.

- 

Create a new build by clicking Rebuild. It uses the latest revision of the branch (it is not available if a build is already in progress for that branch).

For each build, you can:

- 

View the revision changes by clicking the**(GitHub) icon.

- 

Access the build’s database as the administrator by clicking Connect or as another user by clicking the**(More Actions) button next to Connect and selecting Connect as.

- 

Access the same tools as in the branches view by clicking the**(More Actions) button next to Connect and selecting Logs,Web Shell,Editor,Outgoing e-mails(for the staging and development stages),Monitoring, and Download DB dump(for the production and staging stages).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/administration/odoo_sh/getting_started/builds.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](settings.html)|
- [previous](branches.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Database management](../../../administration.html)»
- [Odoo.sh](../../odoo_sh.html)»
- [Getting started](../getting_started.html)»
- [Builds]()