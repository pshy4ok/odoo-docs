> Source: https://www.odoo.com/documentation/19.0/developer/reference/upgrades/upgrade_scripts.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/upgrades/upgrade_scripts.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/upgrades/upgrade_scripts.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/upgrades/upgrade_scripts.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/upgrades/upgrade_scripts.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/upgrades/upgrade_scripts.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/upgrades/upgrade_scripts.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/upgrades/upgrade_scripts.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/upgrades/upgrade_scripts.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/upgrades/upgrade_scripts.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/upgrades/upgrade_scripts.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/upgrades/upgrade_scripts.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/upgrades/upgrade_scripts.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/upgrades/upgrade_scripts.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/upgrades/upgrade_scripts.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/upgrades/upgrade_scripts.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/upgrades/upgrade_scripts.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/upgrades/upgrade_scripts.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/upgrades/upgrade_scripts.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/upgrades/upgrade_scripts.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/upgrades/upgrade_scripts.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](upgrade_utils.html)|
- [previous](../upgrades.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [Upgrades](../upgrades.html)»
- [Upgrade scripts]()

# Upgrade scripts[](#upgrade-scripts)

An upgrade script is a Python file containing a function called[` migrate()`](#migrate), which the upgrade process invokes during the update of a module.
migrate(*cr*,*version*)[](#migrate)Parameters
- 

** cr**(`Cursor`) – current database cursor

- 

** version**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – installed version of the module

 Typically, this function executes one or multiple SQL queries and can also access Odoo’s ORM, as well as the[ Upgrade utils](upgrade_utils.html).

## Writing upgrade scripts[](#writing-upgrade-scripts)

Upgrade scripts follow a specific tree structure with a naming convention which determines when they are executed.

The structure of an upgrade script path is`$module/migrations/$version/*pre,post,end*-*.py`, where`$module` is the module for which the script will run,`$version` is the full version of the module (including Odoo’s major version and the module’s minor version) and`{pre|post|end}-*.py` is the file that needs to be executed. The file’s name will determine the[ phase](#upgrade-scripts-phases)and order in which it is executed for that module and version.

Note

 From Odoo 13 the top-level directory for the upgrade scripts can also be named` upgrades`. This naming is preferred since it has the correct meaning:*migrate* can be confused with* moving out of Odoo*. Thus`$module/upgrades/$version/`is also valid.

Note

 Upgrade scripts are only executed when the module is being updated. Therefore, the module’s minor version set in the`$version` directory needs to be higher than the module’s installed version and equal or lower to the updated version of the module.

Example

 Directory structure of an upgrade script for a custom module named` awesome_partner` upgraded to version` 2.0` on Odoo 17.

```
awesome_partner/
|-- migrations/
|   |-- 17.0.2.0/
|   |   |-- pre-exclamation.py

```

Two upgrade scripts examples with the content of the` pre-exclamation.py`, file adding “!” at the end of partners’ names:

```
import logging

_logger = logging.getLogger(__name__)

def migrate(cr, version):
    cr.execute("UPDATE res_partner SET name = name || '!'")
    _logger.info("Updated %s partners", cr.rowcount)

```

```
import logging
from odoo.upgrade import util

_logger = logging.getLogger(__name__)

def migrate(cr, version):
    env = util.env(cr)

    partners = env["res.partner"].search([])
    for partner in partners:
        partner.name += "!"

    _logger.info("Updated %s partners", len(partners))

```

Note that in the second example, the script takes advantage of the[ Upgrade utils](upgrade_utils.html)to access the ORM. Check the documentation to find out more about this library.

## Phases of upgrade scripts[](#phases-of-upgrade-scripts)

The upgrade process consists of three phases for each version of each module:

- 

The pre-phase, before the module is loaded.

- 

The post-phase, after the module and its dependencies are loaded and updated.

- 

The end-phase, after all modules have been loaded and updated for that version.

Upgrade scripts are grouped according to the first part of their filenames into the corresponding phase. Within each phase, the files are executed according to their lexical order.

Execution order of example scripts for one module in one version

- 

` pre-10-do_something.py`

- 

` pre-20-something_else.py`

- 

` post-do_something.py`

- 

` post-something.py`

- 

` end-01-migrate.py`

- 

` end-migrate.py`
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/upgrades/upgrade_scripts.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](upgrade_utils.html)|
- [previous](../upgrades.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [Upgrades](../upgrades.html)»
- [Upgrade scripts]()