> Source: https://www.odoo.com/documentation/19.0/developer/reference/upgrades/upgrade_utils.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/upgrades/upgrade_utils.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/upgrades/upgrade_utils.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/upgrades/upgrade_utils.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/upgrades/upgrade_utils.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/upgrades/upgrade_utils.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/upgrades/upgrade_utils.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/upgrades/upgrade_utils.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/upgrades/upgrade_utils.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/upgrades/upgrade_utils.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/upgrades/upgrade_utils.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/upgrades/upgrade_utils.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/upgrades/upgrade_utils.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/upgrades/upgrade_utils.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/upgrades/upgrade_utils.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/upgrades/upgrade_utils.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/upgrades/upgrade_utils.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/upgrades/upgrade_utils.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/upgrades/upgrade_utils.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/upgrades/upgrade_utils.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/upgrades/upgrade_utils.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../external_api.html)|
- [previous](upgrade_scripts.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [Upgrades](../upgrades.html)»
- [Upgrade utils]()

# Upgrade utils[](#upgrade-utils)

[Upgrade utils](https://github.com/odoo/upgrade-util/)is a library that contains helper functions to facilitate the writing of upgrade scripts. This library, used by Odoo for the upgrade scripts of standard modules, provides reliability and helps speed up the upgrade process:

- 

The helper functions help make sure the data is consistent in the database.

- 

It takes care of indirect references of the updated records.

- 

Allows calling functions and avoid writing code, saving time and reducing development risks.

- 

Helpers allow to focus on what is important for the upgrade and not think of details.

## Installation[](#installation)

Clone the[ Upgrade utils repository](https://github.com/odoo/upgrade-util/)locally and start` odoo` with the` src` directory prepended to the`--upgrade-path` option.

```
$ ./odoo-bin --upgrade-path=/path/to/upgrade-util/src,/path/to/other/upgrade/script/directory [...]

```

On platforms where you do not manage Odoo yourself, you can install this library via` pip`:

```
$ python3 -m pip install git+https://github.com/odoo/upgrade-util@master

```

On[ Odoo.sh](https://www.odoo.sh/)it is recommended to add it to the` requirements.txt` of the custom repository. For this, add the following line inside the file:

```
odoo_upgrade @ git+https://github.com/odoo/upgrade-util@master

```

## Using upgrade utils[](#using-upgrade-utils)

Once installed, the following packages are available for the upgrade scripts:

- 

`odoo.upgrade.util`: the helper itself.

- 

[`odoo.upgrade.testing`](#module-odoo.upgrade.testing): base TestCase classes.

To use it in upgrade scripts, simply import it:

```
from odoo.upgrade import util

def migrate(cr, version):
   # Rest of the script

```

Now, the helper functions are available to be called through` util`.

## Util functions[](#util-functions)

Upgrade utils provides many useful functions to ease the upgrade process. Here, we describe some of the most useful ones. Refer to the[ util folder](https://github.com/odoo/upgrade-util/tree/master/src/util)for the comprehensive declaration of helper functions.

Note

 The` cr` parameter in util functions always refers to the database cursor. Pass the one received as a parameter in[` migrate()`](upgrade_scripts.html#migrate). Not all functions need this parameter.

### Modules[](#module-odoo.upgrade.util.modules)

Utility functions for module-level operations.

In most cases module operations (rename, merge, remove, …) should be performed in a` base` script. The reason is that once the` base` module is upgraded, all the information regarding modules should be already set in the DB for the upgrade process to function correctly. The command line option`--pre-upgrade-scripts`(available from Odoo 16) allows to run upgrade scripts* before* loading base. This is the recommended way to perform module operations after a major upgrade.
modules_installed(*cr*,**modules*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L115)[](#odoo.upgrade.util.modules.modules_installed)

Return whether* all* given modules are installed.
Parameters

** modules**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – names of the modules to check
 Return type

[ bool](https://docs.python.org/3/library/functions.html#bool)

Note

 In the context of upgrades a module is considered as installed if it is marked for upgrade, or for installation; even if they are not yet fully installed.
module_installed(*cr*,*module*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L140)[](#odoo.upgrade.util.modules.module_installed)

Return whether a module is installed.
Parameters

** module**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the module to check
 Return type

[ bool](https://docs.python.org/3/library/functions.html#bool)

See[` modules_installed()`](#odoo.upgrade.util.modules.modules_installed).
uninstall_module(*cr*,*module*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L152)[](#odoo.upgrade.util.modules.uninstall_module)

Uninstall and remove all records owned by a module.
Parameters

** module**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the module to uninstall
 uninstall_theme(*cr*,*theme*,*base_theme=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L282)[](#odoo.upgrade.util.modules.uninstall_theme)

Uninstall a theme module and remove it from websites.
Parameters
- 

** theme**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the theme module to uninstall

- 

** base_theme**([*str*](https://docs.python.org/3/library/stdtypes.html#str)*or*[* None*](https://docs.python.org/3/library/constants.html#None)) – if not` None`, unload first this base theme

 Warning

 This function can only be used in` post-`scripts of` website` module as it relies on the ORM.

See[` remove_theme()`](#odoo.upgrade.util.modules.remove_theme)and[` uninstall_module()`](#odoo.upgrade.util.modules.uninstall_module).
remove_module(*cr*,*module*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L319)[](#odoo.upgrade.util.modules.remove_module)

Completely remove a module.

This operation is equivalent to uninstall and removal of* all* references to the module - no trace of it is left in the database.
Parameters

** module**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the module to remove

 Warning

 Since this function removes* all* data associated to the module. Ensure to reassign records before calling this function.
remove_theme(*cr*,*theme*,*base_theme=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L349)[](#odoo.upgrade.util.modules.remove_theme)

Uninstall a theme module.

Warning

 This function can only be used in` post-`scripts.

See[` remove_module()`](#odoo.upgrade.util.modules.remove_module)and[` uninstall_theme()`](#odoo.upgrade.util.modules.uninstall_theme).
rename_module(*cr*,*old*,*new*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L387)[](#odoo.upgrade.util.modules.rename_module)

Rename a module and all references to it.
Parameters
- 

** old**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – current name of the module to rename

- 

** new**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – new name of the module to rename
 merge_module(*cr*,*old*,*into*,*update_dependers=True*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L427)[](#odoo.upgrade.util.modules.merge_module)

Merge a module into another.

This function moves all references and records from the source module to the destination module.

Warning

 This functions does not remove any record, but it removes xml_ids from the source module with a conflicting name in the destination module.
Parameters
- 

** old**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the module to be merged

- 

** into**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the module to merge into

- 

** update_dependers**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether the dependencies of modules that depend on` old` are updated
 force_install_module(*cr*,*module*,*if_installed=None*,*reason='it has been explicitly asked for'*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L584)[](#odoo.upgrade.util.modules.force_install_module)

Force the ORM to install a module.
Parameters
- 

** module**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the module to install

- 

** if_installed**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*) or*[* None*](https://docs.python.org/3/library/constants.html#None)) – only force the install when these modules are already installed
 Return str

 the* new* state of the module
 force_upgrade_of_fresh_module(*cr*,*module*,*init=True*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L1027)[](#odoo.upgrade.util.modules.force_upgrade_of_fresh_module)

Force the execution of upgrade scripts for a module that is being installed.

Standard Odoo doesn’t run upgrade scripts when a module is being installed. This makes sense because, technically speaking, the module is not being upgraded. Still, it happens that a (new) module needs to perform some operations for it to be correctly installed, like grabbing data from another module. This is common when a module is functionally* split* into several ones.
Parameters
- 

** module**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the module for which to force the execution of upgrade scripts

- 

** init**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to set the module to be in* init* mode

 Being in init mode has the side effect of not respecting noupdate flags, in XML file nor in` ir_model_data`.
move_model(*cr*,*model*,*from_module*,*to_module*,*move_data=False*,*keep=()*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/modules.py#L1171)[](#odoo.upgrade.util.modules.move_model)

Move a model from one module to another.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the model to move

- 

** from_module**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the module where the model is originally defined

- 

** to_module**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the destination module where the model is to be moved

- 

** move_data**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to also update` ir_model_data` for records of the model

- 

** keep**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of XML ids to keep - not move

 This function can be called for moving overrides of a model to another module. As it cannot distinguish between source model or inherited model, it raises an exception if the destination module isn’t installed.

### Models[](#module-odoo.upgrade.util.models)

Utility functions for modifying models.

Model operations are best done in` pre-`script of the involved modules.
remove_model(*cr*,*model*,*drop_table=True*,*ignore_m2m=()*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/models.py#L63)[](#odoo.upgrade.util.models.remove_model)

Remove a model and its references from the database.

Some required indirect references to the model are replaced by the* unknown model*- an empty model that serves as placeholder for gone models.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the model to remove

- 

** drop_table**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to drop the table of this model

- 

** ignore_m2m**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*) or*[* str*](https://docs.python.org/3/library/stdtypes.html#str)) – list of m2m tables to ignore - not removed, use`"*"`to ignore (keep) all m2m tables
 delete_model(*cr*,*model*,*drop_table=True*,*ignore_m2m=()*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/models.py#L63)[](#odoo.upgrade.util.models.delete_model)

Remove a model and its references from the database.

Some required indirect references to the model are replaced by the* unknown model*- an empty model that serves as placeholder for gone models.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the model to remove

- 

** drop_table**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to drop the table of this model

- 

** ignore_m2m**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*) or*[* str*](https://docs.python.org/3/library/stdtypes.html#str)) – list of m2m tables to ignore - not removed, use`"*"`to ignore (keep) all m2m tables
 rename_model(*cr*,*old*,*new*,*rename_table=True*,*ignored_m2ms='ALL_BEFORE_18_1'*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/models.py#L309)[](#odoo.upgrade.util.models.rename_model)

Rename a model.

Updates all references to the model name in the DB.

If table rename is requested, from saas~18.1+, m2m table are updated too, unless ignored. In older versions, m2m tables are skipped unless an empty list is passed.
Parameters
- 

** old**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – current model name

- 

** new**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – new model name

- 

** rename_table**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to also rename the table of the model

- 

** ignored_m2ms**– m2m tables to skip. Defaults to`"ALL_BEFORE_18_1"`, which skips all in Odoo 18 or below, none in saa~18.1+. For all versions, if the value is not the default, skip only the specified m2m tables.
merge_model(*cr*,*source*,*target*,*drop_table=True*,*fields_mapping=None*,*ignore_m2m=()*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/models.py#L449)[](#odoo.upgrade.util.models.merge_model)

Merge a model into another one.

This function moves all the references from` source` model into` target` model and* removes*` source` model and its references. By default, only the fields with the same name in both models are moved from source to target, optionally a mapping with differently named fields can be provided.

Warning

 This function does not move the records from` source` model to` target` model.
Parameters
- 

** source**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the model to be merged

- 

** target**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the destination model to merge into

- 

** drop_table**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to drop the table of the source model

- 

** fields_mapping**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*or*[* None*](https://docs.python.org/3/library/constants.html#None)) – mapping of field names from source to target model, when` None` only fields with same name are moved

- 

** ignore_m2m**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*) or*[* str*](https://docs.python.org/3/library/stdtypes.html#str)) – list of m2m tables ignored to remove from source model.
remove_inherit_from_model(*cr*,*model*,*inherit*,*keep=()*,*skip_inherit=()*,*with_inherit_parents=True*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/models.py#L591)[](#odoo.upgrade.util.models.remove_inherit_from_model)

Remove` inherit` from` model`.

This function removes all fields inherited via` inherit` from a` model` and all its descendant models. All fields from the inherit, including those from its parent models are also removed, unless` with_inherit_parents` mode is unset. In such case only fields from` inherit` are removed, excluding fields in its parents. Fields listed in` keep` are never removed. If some descendants from` model` are listed in` skip_inherit` they will keep the fields from` inherit`.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the model from which to remove the inherit

- 

** inherit**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the inherited model (or mixin) to remove

- 

** keep**([*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – tuple with field names to keep

- 

** skip_inherit**([*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of descendant models of` model` to not process

- 

** with_inherit_parents**(*boolean*) – if unset, remove fields coming from` inherit` only, keeping all fields from its parents

###  Fields[](#module-odoo.upgrade.util.fields)

Utility functions for modifying model fields.

Field operations are best done in` pre-`script of the involved modules. In some cases a preliminary operation could be done in pre and finished in post. A common example is to remove a field in pre- keeping its column, later used in post when the column is finally dropped.
remove_field(*cr*,*model*,*fieldname*,*cascade=False*,*drop_column=True*,*skip_inherit=()*,*keep_as_attachments=False*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L193)[](#odoo.upgrade.util.fields.remove_field)

Remove a field and its references from the database.

This function also removes the field from inheriting models, unless exceptions are specified in` skip_inherit`. When the field is stored we can choose to not drop the column.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – model name of the field to remove

- 

** fieldname**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the field to remove

- 

** cascade**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether the field column(s) are removed in` CASCADE` mode

- 

** drop_column**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether the field’s column is dropped

- 

** skip_inherit**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*) or*[* str*](https://docs.python.org/3/library/stdtypes.html#str)) – list of inheriting models to skip the removal of the field, use`"*"`to skip all

- 

** keep_as_attachments**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – for binary fields, whether the data should be kept as attachments
 make_field_non_stored(*cr*,*model*,*field*,*selectable=False*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L447)[](#odoo.upgrade.util.fields.make_field_non_stored)

Convert field to non-stored.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – model name of the field to convert

- 

** fieldname**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the field to convert

- 

** selectable**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether the field is still selectable, if True custom` ir.filters` are not updated
 move_field_to_module(*cr*,*model*,*fieldname*,*old_module*,*new_module*,*skip_inherit=()*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L488)[](#odoo.upgrade.util.fields.move_field_to_module)

Move a field from one module to another.

This functions updates all references to a specific field, switching from the source module to the destination module. It avoid data removal after the registry is fully loaded. The field in inheriting models are also moved unless skipped.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the owner model of the field to move

- 

** fieldname**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the field to move

- 

** old_module**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – source module name from which the field is moved

- 

** new_module**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – target module name into which the field is moved

- 

** skip_inherit**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*) or*[* str*](https://docs.python.org/3/library/stdtypes.html#str)) – list of inheriting models for which the field is not to be moved, use`"*"`to skip all
 rename_field(*cr*,*model*,*old*,*new*,*update_references=True*,*domain_adapter=None*,*skip_inherit=()*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L529)[](#odoo.upgrade.util.fields.rename_field)

Rename a field and its references from` old` to` new` on the given` model`.

The field is updated in all inheriting models, except for models specified in` skip_inherit`.

This functions also updates references, indirect or direct ones, including filters, server actions, related fields, emails, dashboards, domains, and many more. See[` update_field_usage()`](#odoo.upgrade.util.fields.update_field_usage)

For the update of domains a special adapter function can be used. The default adapter just replaces` old` by` new` in each domain leaf. Refer to[` adapt_domains()`](#odoo.upgrade.util.domains.adapt_domains)for information about domain adapters.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – model name of the field to rename

- 

** old**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – current name of the field to rename

- 

** new**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – new name of the field to rename

- 

** update_references**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to update all references

- 

** domain_adapter**(*function*) – adapter to use for domains, see[` adapt_domains()`](#odoo.upgrade.util.domains.adapt_domains)

- 

**skip_inherit**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*) or*[* str*](https://docs.python.org/3/library/stdtypes.html#str)) – models to skip when renaming the field in inheriting models, use`"*"`to skip all
 invert_boolean_field(*cr*,*model*,*old*,*new*,*skip_inherit=()*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L699)[](#odoo.upgrade.util.fields.invert_boolean_field)

Rename a boolean field and invert its value.
convert_m2o_field_to_m2m(*cr*,*model*,*field*,*new_name=None*,*m2m_table=None*,*col1=None*,*col2=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L783)[](#odoo.upgrade.util.fields.convert_m2o_field_to_m2m)

Convert a Many2one field to a Many2many.

It creates the relation table and fill it.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – model name of the field to convert

- 

** field**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – current name of the field to convert

- 

** new_name**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – new name of the field to convert. If not provide, it’s` field` with a trailing “s”.

- 

**m2m_table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the relation table. Automatically generated if not provided.

- 

**col1**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the column referencing` model`.

- 

**col2**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the column referencing the target of` field`.
m2o2m2m(*cr*,*model*,*field*,*new_name=None*,*m2m_table=None*,*col1=None*,*col2=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L783)[](#odoo.upgrade.util.fields.m2o2m2m)

Convert a Many2one field to a Many2many.

It creates the relation table and fill it.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – model name of the field to convert

- 

** field**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – current name of the field to convert

- 

** new_name**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – new name of the field to convert. If not provide, it’s` field` with a trailing “s”.

- 

**m2m_table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the relation table. Automatically generated if not provided.

- 

**col1**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the column referencing` model`.

- 

**col2**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the column referencing the target of` field`.
change_field_selection_values(*cr*,*model*,*field*,*mapping*,*skip_inherit=()*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L1150)[](#odoo.upgrade.util.fields.change_field_selection_values)

Replace references of values of a selection field.

This function replaces all references to selection values according to a mapping. Domains are also updated.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – model name of the selection field to update

- 

** field**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the selection field to update

- 

** mapping**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – selection values to update, key values are replaced by their corresponding values in the mapping

- 

** skip_inherit**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*) or*[* str*](https://docs.python.org/3/library/stdtypes.html#str)) – list of inheriting models to skip in the update of the selection values, use`"*"`to skip all
 update_field_usage(*cr*,*model*,*old*,*new*,*domain_adapter=None*,*skip_inherit=()*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/fields.py#L1312)[](#odoo.upgrade.util.fields.update_field_usage)

Replace all references to the field` old` by` new` in different places.
Search in:
- 

ir_filters

- 

 ir_exports_line

- 

 ir_act_server

- 

 mail_alias

- 

 ir_ui_view_custom (dashboard)

- 

domains (using` domain_adapter`)

- 

related fields

 This function can be used to replace the usage of a field by another. Domains are updated using the` domain_adapter`. By default the domain adapter just replaces` old` by` new` in domain leaves. See[` adapt_domains()`](#odoo.upgrade.util.domains.adapt_domains)for more information about domain adapters.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – model name of the field

- 

** old**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – source name of the field to replace

- 

** new**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – target name of the field to set

- 

** domain_adapter**(*function*) – adapter to use for domains, see[` adapt_domains()`](#odoo.upgrade.util.domains.adapt_domains)

- 

**skip_inherit**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*) or*[* str*](https://docs.python.org/3/library/stdtypes.html#str)) – models to skip when renaming the field in inheriting models, use`"*"`to skip all

###  Records[](#module-odoo.upgrade.util.records)

Utility functions for record-level operations.
remove_view(*cr*,*xml_id=None*,*view_id=None*,*silent=False*,*key=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L69)[](#odoo.upgrade.util.records.remove_view)

Remove a view and all its descendants.

This function recursively deletes the given view and its inherited views, as long as they are part of a module. It will fail as soon as a custom view exists anywhere in the hierarchy. It also removes multi-website COWed views.
Parameters
- 

** xml_id**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – optional, the xml_id of the view to remove

- 

** view_id**([*int*](https://docs.python.org/3/library/functions.html#int)) – optional, the ID of the view to remove

- 

** silent**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to show in the logs disabled custom views

- 

** key**([*str*](https://docs.python.org/3/library/stdtypes.html#str)*or*[* None*](https://docs.python.org/3/library/constants.html#None)) – key used to detect multi-website COWed views, if` None` then set to` xml_id` if provided, otherwise set to the xml_id referencing the view with ID` view_id` if any

 Warning

 Either` xml_id` or` view_id` must be set. Specifying both will raise an error.
edit_view(*cr*,*xmlid=None*,*view_id=None*,*skip_if_not_noupdate=True*,*active='auto'*)[[source]](https://github.com/odoo/upgrade-util/blob/master/../../../../usr/lib/python3.12/contextlib.py#L181)[](#odoo.upgrade.util.records.edit_view)

Context manager to edit a view’s arch.

This function returns a context manager that may yield a parsed arch of a view as an[ etree Element](https://lxml.de/tutorial.html#the-element-class). Any changes done in the returned object will be written back to the database upon exit of the context manager, updating also the translated versions of the arch. Since the function may not yield, use[` skippable_cm()`](#odoo.upgrade.util.misc.skippable_cm)to avoid errors.

```
with util.skippable_cm(), util.edit_view(cr, "xml.id") as arch:
    arch.attrib["string"] = "My Form"

```

To select the target view to edit use either` xmlid` or` view_id`, not both.

When the view is identified by` view_id`, the arch is always yielded if the view exists, with disregard to any` noupdate` flag it may have associated. When` xmlid` is set, if the view` noupdate` flag is` False` then the arch will not be yielded* unless*` skip_if_not_noupdate` is set to` False`. If` noupdate` is` True`, the view will be yielded for edit.

If the` active` argument is` True` or` False`, the` active` flag of the view will be set accordingly.

Note

 If` active` is “auto” (default value), the view will be activated if selected via` xmlid` and left untouched if selected via` view_id`.
Parameters
- 

** xmlid**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – optional, xml_id of the view edit

- 

** view_id**([*int*](https://docs.python.org/3/library/functions.html#int)) – optional, ID of the view to edit

- 

** skip_if_not_noupdate**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to force the edit of views requested via` xmlid` parameter even if they are flagged as` noupdate=True`, ignored if` view_id` is set

- 

** active**([*bool*](https://docs.python.org/3/library/functions.html#bool)*or*[* None*](https://docs.python.org/3/library/constants.html#None)*or**"auto"*) – active flag value to set. Unchanged when` None`.
Returns

 a context manager that yields the parsed arch, upon exit the context manager writes back the changes.
remove_record(*cr*,*name*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L344)[](#odoo.upgrade.util.records.remove_record)

Remove a record and its references corresponding to the given[ xml_id](../../glossary.html#term-external-identifier).
Parameters

** name**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – record xml_id, under the format` module.name`
 is_changed(*cr*,*xmlid*,*interval='1 minute'*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L574)[](#odoo.upgrade.util.records.is_changed)

Return whether a record was changed.

This function checks if a record was changed before the current upgrade start time. See` upgrade-util/src/base/0.0.0/pre-00-upgrade-start.py`

 This utility will return a false positive on xmlids of records that match the following conditions:

- 

Have been updated in an upgrade preceding the current one

- 

 Have not been updated in the current upgrade

 If the` xmlid` doesn’t exist in the DB this function returns` None`.
Parameters
- 

** xmlid**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) –`xmlid` of the record to check

- 

** interval**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – SQL interval, a record is considered as changed if` write_date>create_date+interval`
 Return type

[ bool](https://docs.python.org/3/library/functions.html#bool)or[ None](https://docs.python.org/3/library/constants.html#None)
if_unchanged(*cr*,*xmlid*,*callback*,*interval='1 minute'*,***kwargs*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L618)[](#odoo.upgrade.util.records.if_unchanged)

Run` callback` if a record is unchanged.

This function will run a` callback` when the referred record is unchanged. The` xmlid` and any extra parameter, but not` interval`, will be passed to the` callback`. In case the record was changed it will be marked as` noupdate=True`. See also[` is_changed()`](#odoo.upgrade.util.records.is_changed)and[` force_noupdate()`](#odoo.upgrade.util.records.force_noupdate).

This function is useful to take an action* only* when a record hasn’t been updated, a common example is to force an update from XML even if the record was` noupdate=True`

```
util.if_unchanged(cr, "mymodule.myrecord", util.update_record_from_xml)

```

Parameters
- 

** xmlid**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – xml_id of the record to check

- 

** callback**(*function*) – callback to execute in case the record was* not* changed, all extra parameters to this function are passed to the callback

- 

** interval**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – interval after` create_date` on which a record is considered as _changed_, see` is_changed()`
rename_xmlid(*cr*,*old*,*new*,*noupdate=None*,*on_collision='fail'*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L737)[](#odoo.upgrade.util.records.rename_xmlid)

Rename an[ external identifier](../../glossary.html#term-external-identifier)(`xml_id`) of a record.

A rename cannot happen when the target name already exists on the database. In such cases there are two options to control how this function behaves:

- 

`fail`: raise an exception and prevent renaming

- 

` merge`: rename the external identifier, remove the old one, and* replace* references. See[` replace_record_references_batch()`](#odoo.upgrade.util.records.replace_record_references_batch)

Note

 This function does not remove records, it only updates xml_ids.
Parameters
- 

** old**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – current xml_id of the record, under the format` module.name`

- 

** new**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – new xml_id of the record, under the format` module.name`

- 

** noupdate**([*bool*](https://docs.python.org/3/library/functions.html#bool)*or*[* None*](https://docs.python.org/3/library/constants.html#None)) – value to set on the` noupdate` flag of the xml_id, ignored if` None`

- 

** on_collision**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – how to proceed if the xml_id already exists, the options are` merge` or` fail`(default)
Returns

 the ID of the record referenced by the* new* xml_id,`None` when the record doesn’t exist
 Return type

[ int](https://docs.python.org/3/library/functions.html#int)or[ None](https://docs.python.org/3/library/constants.html#None)
ref(*cr*,*xmlid*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L859)[](#odoo.upgrade.util.records.ref)

Return the id corresponding to the given[ xml_id](../../glossary.html#term-external-identifier).
Parameters

** xml_id**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – record xml_id, under the format` module.name`
 Returns

 ID of the referenced record,`None` if not found.
Return type

[ int](https://docs.python.org/3/library/functions.html#int)or[ None](https://docs.python.org/3/library/constants.html#None)
force_noupdate(*cr*,*xmlid*,*noupdate=True*,*warn=False*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L886)[](#odoo.upgrade.util.records.force_noupdate)

Update the` noupdate` flag of a record.
Parameters
- 

** xmlid**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – record xml_id, under the format` module.name`

- 

** noupdate**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – value to set on the` noupdate` flag

- 

** warn**– whether to output a warning in the logs when the flag was switched from` True` to` False`
 ensure_xmlid_match_record(*cr*,*xmlid*,*model*,*values*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L914)[](#odoo.upgrade.util.records.ensure_xmlid_match_record)

Ensure an xml_id references a record with specific values.

This function ensures the record pointed by an xml_id matches the values for the fields specified in the` values` parameter. When the xmlid exist but it points to a record that doesn’t match the values, the xmlid is updated to point to a record that matches the values if one is found. If the xmlid doesn’t exist, it is created with the found record. When no matching record is found, nothing is done. In all cases the referenced record, after a possible update, of the xml_id is returned.
Parameters
- 

** xmlid**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – record xml_id, under the format` module.name`

- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – model name of the record

- 

** values**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) –

mapping of field names to values the record must fulfill

 Example

```
values = {"id": 123}
values = {"name": "INV/2024/0001", "company_id": 1}

```

Returns

 the ID of the matched record,`None` if no record found
 Return type

[ int](https://docs.python.org/3/library/functions.html#int)or[ None](https://docs.python.org/3/library/constants.html#None)

Tip

 This function is useful when migrating in-database records into a custom module, to create the xml_ids before the module is updated and avoid duplication.
update_record_from_xml(*cr*,*xmlid*,*reset_write_metadata=True*,*force_create=AUTO*,*from_module=None*,*reset_translations=()*,*ensure_references=False*,*fields=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L1010)[](#odoo.upgrade.util.records.update_record_from_xml)

Update a record based on its definition in the[ Data Files](../backend/data.html).

This function ignores the` noupdate` flag on the record. It searches in all XML files from the manifest of the module in the xmlid, or the` from_module` parameter if set, for a matching definition. When found, it forces the ORM to update the record as in the specs in the data file.

Optionally this function can reset the translations of some fields.
Parameters
- 

** xmlid**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – record xml_id, under the format` module.name`

- 

** reset_write_metadata**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to update the` write_date` of the record

- 

** force_create**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether the record is created if it does not exist.`True` by default, unless` fields` is not None.

- 

**from_module**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the module from which to update the record, necessary only when the specs are in a different module than the one in the xml_id

- 

** reset_translations**([*set*](https://docs.python.org/3/library/stdtypes.html#set)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – field names whose translations get reset

- 

** ensure_references**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether referred records via` ref` XML attributes should also be updated.

- 

**fields**([*set*](https://docs.python.org/3/library/stdtypes.html#set)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*) or*[* None*](https://docs.python.org/3/library/constants.html#None)) – optional list of fields to include in the XML declaration. If set, all other fields will be ignored. When set, record won’t be created if missing.

Warning

 This functions uses the ORM, therefore it can only be used after** all** models referenced in the data specs of the record are already** loaded**. In practice this means that this function should be used in` post-`or` end-`scripts.

Note

 The standard behavior of ORM is to create the record if it doesn’t exist, including its xml_id. That will happen on this function as well, unless` force_create` is set to` False`.
delete_unused(*cr*,**xmlids*,***kwargs*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L1268)[](#odoo.upgrade.util.records.delete_unused)

Remove unused records.

This function will remove records pointed by` xmlids` only if they are not referenced from any table. For hierarchical records (like product categories), it verifies if the children marked as cascade removal are also not referenced. In which case the record and its children are all removed.

Note

 The records that cannot be removed are set as` noupdate=True`.
Parameters
- 

** xmlids**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of xml_ids to check for removal

- 

** deactivate**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to deactivate records that cannot be removed because they are referenced,`False` by default

- 

** keep_xmlids**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to keep the xml_ids of records that cannot be removed. By default` True` for versions up to 18.0,`False` from` saas~18.1` on.

- 

**include_m2m**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*) or*[* str*](https://docs.python.org/3/library/stdtypes.html#str)) – list of m2m tables to include in the search.`"*"`for all.
Returns

 list of ids of removed records, if any
 Return type

[ list](https://docs.python.org/3/library/stdtypes.html#list)([int](https://docs.python.org/3/library/functions.html#int))
replace_record_references_batch(*cr*,*id_mapping*,*model_src*,*model_dst=None*,*replace_xmlid=True*,*ignores=()*,*parent_field='parent_id'*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L1450)[](#odoo.upgrade.util.records.replace_record_references_batch)

Replace all references to records.

This functions replaces* all* references, direct or indirect to records of` model_src` by the corresponding records in the mapping. If the target model of the mapping is not the same as the source one, then` model_dst` parameter must be set.
Parameters
- 

** id_mapping**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*(*[*int*](https://docs.python.org/3/library/functions.html#int)*,*[*int*](https://docs.python.org/3/library/functions.html#int)*)*) – mapping of IDs to replace, key value is replaced by the mapped value

- 

** model_src**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the source model of the records to replace

- 

** model_dst**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the target model of the records to replace, if` None` the target is assumed the same as the source

- 

** replace_xmlid**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to replace the references in xml_ids pointing to the source records

- 

** ignores**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of** table** names to skip when updating the referenced values
 Paream str parent_field

 when the target and source model are the same, and the model table has` parent_path` column, this field will be used to update it.
replace_in_all_jsonb_values(*cr*,*table*,*column*,*old*,*new*,*extra_filter=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/records.py#L1814)[](#odoo.upgrade.util.records.replace_in_all_jsonb_values)

Replace values in JSONB columns.

This function replaces` old` by` new` in JSONB values. It is useful for replacing values in* all* translations of translated fields.
Parameters
- 

** table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – table name where the values are to be replaced

- 

** column**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – column name where the values are to be replaced

- 

** old**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – original value to replace, can be a simple term (str) or a Postgres regular expression wrapped by[` PGRegexp`](#odoo.upgrade.util.pg.PGRegexp)

- 

**new**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – new value to set, can be a simple term or a expression using`<number>`notation to refer to* captured groups* if` old` is a regexp expression

- 

** extra_filter**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – extra` WHERE` compatible clause to filter the values to update, must use the` t` alias for the table, it can also include`{parallel_filter}`to execute the query in parallel, see[` explode_execute()`](#odoo.upgrade.util.pg.explode_execute)

### ORM[](#module-odoo.upgrade.util.orm)

Utility functions to perform operations via the ORM.

The functions on this module allow to use the ORM safely during upgrades. They enhance or patch the ORM such that it can handle high volumes of data in a performant way. In some cases totally different alternatives to the ORM’s own functions are provided. The functions on this module work along the ORM of* all* supported versions.
env(*cr*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/orm.py#L56)[](#odoo.upgrade.util.orm.env)

Create a new environment.

Warning

 This function does* not* empty the cache maintained on the cursor for superuser with an empty environment. A call to` invalidate_cache` may be necessary every time data is modified directly in the database.
Returns

 the new environment
 Return type

[` Environment`](../backend/orm.html#odoo.api.Environment)
recompute_fields(*cr*,*model*,*fields*,*ids=None*,*logger=<Logger odoo.upgrade.util.orm(WARNING)>*,*chunk_size=256*,*strategy='auto'*,*query=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/orm.py#L253)[](#odoo.upgrade.util.orm.recompute_fields)

Recompute field values.

This function will recompute fields of a model restricted to a set of records - or all. The re-computation is not done on all records at the same time. It is split in batches (chunks). This avoids performance issues, and, in the worse cases, failures due to` MemoryError`. After each chunk is processed the data is sent back to the database according to one of the following strategies:

- 

*flush*: use the` flush` method of the ORM

- 

* commit*:`commit` the cursor - also flush

- 

* auto*: pick the best alternative between the two above given the number of records to compute and the presence of tracked fields.

The* commit* strategy is less prone to cause a` MemoryError` for a huge volume of data.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the model to recompute

- 

** fields**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of the name of the fields to recompute

- 

** ids**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*int*](https://docs.python.org/3/library/functions.html#int)*) or*[* None*](https://docs.python.org/3/library/constants.html#None)) – list of the IDs of the records to recompute, when` None` recompute* all* records, unless` query` is also set (see below)

- 

**logger**([`logging.Logger`](https://docs.python.org/3/library/logging.html#logging.Logger)) – logger used to report the progress

- 

** chunk_size**([*int*](https://docs.python.org/3/library/functions.html#int)) – number of records per chunk - used to split the processing

- 

** strategy**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – strategy used to process the re-computation

- 

** query**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – query to get the IDs of records to recompute, it is an error to set both` ids` and` query`. Note that the processing will always happen in ascending order. If that is unwanted, you must use` ids` instead.
*class* iter_browse(*model*,**args*,***kw*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/orm.py#L332)[](#odoo.upgrade.util.orm.iter_browse)

Iterate over recordsets.

The` callable` object returned by this class can be used as an iterator that loads records by chunks (into a` recordset`). After each chunk is exhausted their data is sent back to the database - flushed or committed - and a new chunk is loaded.

This class allows to run code like:

```
for record in env['my.model'].browse(ids):
    record.field1 = val

env['my.model'].browse(ids)._compute_field2()
env['my.model'].create(values)

```

in a performant way while also avoiding` MemoryError`, even when` ids` or` values` have millions of entries. The alternative using this class would be:

Example

```
MyModel = util.env(cr)['my.model']
for record in util.iter_browse(MyModel, ids):
    record.field1 = val

util.iter_browse(MyModel, ids)._compute_field2()
util.iter_browse(MyModel, ids).create(values)

```

Parameters
- 

** model**(`odoo.model.Model`) – the model to iterate

- 

** ids**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*int*](https://docs.python.org/3/library/functions.html#int)*)*) – list of IDs of the records to iterate

- 

** chunk_size**([*int*](https://docs.python.org/3/library/functions.html#int)) – number of records to load in each iteration chunk,`200` by default

- 

** yield_chunks**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – when iterating, yield records in chunks of` chunk_size` instead of one by one. Default is` False`

- 

** logger**([`logging.Logger`](https://docs.python.org/3/library/logging.html#logging.Logger)) – logger used to report the progress, by default`_logger`

- 

** strategy**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – whether to` flush` or` commit` on each chunk, default is` flush`
 Returns

 the object returned by this class can be used to iterate, or call any model method, safely on millions of records.

See also[` env()`](#odoo.upgrade.util.orm.env)
create(*values*,***kw*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/orm.py#L450)[](#odoo.upgrade.util.orm.iter_browse.create)

Create records.

An alternative to the default` create` method of the ORM that is safe to use to create millions of records.
Parameters
- 

** values**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*dict*](https://docs.python.org/3/library/stdtypes.html#dict)*)*) – list of values of the records to create

- 

** multi**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to use the multi version of` create`, by default is` True` from Odoo 12 and above
 normalize_domain(*domain*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/domains.py#L62)[](#odoo.upgrade.util.domains.normalize_domain)

Return a normalized version of the domain.

The normalized version have all implicit ‘&’ operators explicit. One property of normalized domain expressions is that they can be easily combined together as if they were single domain components.
adapt_domains(*cr*,*model*,*old*,*new*,*adapter=None*,*skip_inherit=()*,*force_adapt=False*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/domains.py#L403)[](#odoo.upgrade.util.domains.adapt_domains)

Replace` old` by` new` in domains using` model` and inheriting models.

`adapter` is a callback function to adapt leaves. Adapter functions must take three arguments and return a[ domain](reference/orm/domains)that substitutes the original leaf. The arguments are:

- 

`leaf`: a domain leaf which is a` tuple` of the form`(left,op,right)`

- 

`in_or`: a boolean, when` True` it means the leaf is part of an OR (`"|"`) domain, otherwise it is part of an AND (`"&"`) domain

- 

` negated`: a boolean, when` True` it means that the leaf is negated (`"!"`)

Example

```
def adapter(leaf, in_or, negated):
    left, op, right = leaf
    ok, ko = (1, 2) if not negated else (2, 1)
    if op == "="
        return [(left, "=", ok)]
    elif op == "!=":
        return [(left, "=", ko)]
    return [leaf]

```

`adapter` is called only on leaves that use the` old` field of` model` as** last** part of the` left` part of leaves, unless` force_adapt` is` True`. In the latter case the adapter is called if the field appears anywhere in the path, useful for relational fields only.

The domains returned by an adapter do not need to have the` old` field replaced by` new` in the` left` part of the input leaf. The replace will be done anyway to the whole domain returned by the adapter. The usual purpose of the` adapter` is to modify the operator and the` right` part of the input leaf. When` adapter` is not set only the replacement takes place.

Example

 When replacing`"field1"`by`"field2"`, the following happens:

- 

`("foo.bar.baz.field1","=",1)`gets adapted* only* if the record pointed to by` foo.bar.baz` is of the requested` model`.

- 

`("foo.field1.baz","=",1)`is* not* adapted* even* if` foo` points to` model`, unless` force_adapt` is` True`, because` field1` is not the last part of` left` in this leaf.

Note

 This function will replace domains in all* standard* domain fields. Including filters, dashboards, and standard fields known to represent a domain.
Parameters
- 

** model**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the model for which to adapt the domains

- 

** old**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the field to be adapted

- 

** new**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the field that should replace` old`

- 

** adapter**(*function*) – adapter for leaves

- 

** skip_inherit**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of inheriting model names to don’t adapt (skip)

- 

**force_adapt**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – when` True`, run the` adapter` on all leaves having` new` in` left` part of the leaf (path), useful when deleting a field (in which case` new` is ignored).

### SQL[](#module-odoo.upgrade.util.pg)

Utility functions for interacting with PostgreSQL.
*class* PGRegexp[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L57)[](#odoo.upgrade.util.pg.PGRegexp)

Wrapper for semantic meaning of parameters: this string is a Postgres regular expression.

See[` replace_in_all_jsonb_values()`](#odoo.upgrade.util.records.replace_in_all_jsonb_values)
*class* SQLStr[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L65)[](#odoo.upgrade.util.pg.SQLStr)

Wrapper for semantic meaning of parameters: this string is a valid SQL snippet.

See[` format_query()`](#odoo.upgrade.util.pg.format_query)
parallel_execute(*cr*,*queries*,*logger=<Logger odoo.upgrade.util.pg(WARNING)>*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L156)[](#odoo.upgrade.util.pg.parallel_execute)

Execute queries in parallel.

Example

```
util.parallel_execute(cr, [util.format_query(cr, "REINDEX TABLE {}", t) for t in tables])

```

Tip

 If looking to speedup a single query, see[` explode_execute()`](#odoo.upgrade.util.pg.explode_execute).
Parameters
- 

** queries**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of queries to execute concurrently

- 

** logger**([*Logger*](https://docs.python.org/3/library/logging.html#logging.Logger)) – logger used to report the progress
 Returns

 the sum of` cr.rowcount` for each query run
 Return type

[ int](https://docs.python.org/3/library/functions.html#int)

Warning

- 

 Due to the nature of` cr.rowcount`, the return value of this function may represent an underestimate of the real number of affected records. For instance, when some records are deleted/updated as a result of an` ondelete` clause, they won’t be taken into account.

- 

As a side effect, the cursor will be committed.

Note

 If a concurrency issue occurs, the* failing* queries will be retried sequentially.
format_query(*cr*,*query*,**args*,***kwargs*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L192)[](#odoo.upgrade.util.pg.format_query)

Safely format a query.

The` str` arguments to this function are assumed to be SQL identifiers. They are wrapped in double quotes before being expanded using[` str.format()`](https://docs.python.org/3/library/stdtypes.html#str.format). Any other[ psycopg2.sql.Composable](https://www.psycopg.org/docs/sql.html#psycopg2.sql.Composable)are also allowed. This includes[` ColumnList`](#odoo.upgrade.util.pg.ColumnList), see also[` get_columns()`](#odoo.upgrade.util.pg.get_columns)

Example

```
>>> util.format_query(cr, "SELECT {0} FROM {table}", "id", table="res_users")
SELECT "id" FROM "res_users"

```

Parameters

** query**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – query to format, can use brackets`{}`as in` str.format()`
explode_execute(*cr*,*query*,*table*,*alias=None*,*bucket_size=10000*,*logger=<Logger odoo.upgrade.util.pg(WARNING)>*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L386)[](#odoo.upgrade.util.pg.explode_execute)

Execute a query in parallel.

The query is split by buckets of ids, then processed in parallel by workers. If the query does not include the special`{parallel_filter}`value, it is added to the last` WHERE` clause, possibly also adding it if none found. When the query already has the filter nothing is done. The filter always expands to the splitting strategy. The split is done into buckets where no more than` bucket_size` IDs are updated on each individual query.

Example

```
util.explode_execute(
    cr,
    '''
    UPDATE res_users u
       SET active = False
     WHERE (u.login LIKE 'dummy' OR u.login = 'bob')
       AND {parallel_filter}
    ''',
    table="res_users"
    alias="u",
)

```

Parameters
- 

** query**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – the query to execute.

- 

**table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the* main* table of the query, used to split the processing

- 

** alias**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – alias used for the main table in the query

- 

** bucket_size**([*int*](https://docs.python.org/3/library/functions.html#int)) – size of the buckets of ids to split the processing

- 

** logger**([`logging.Logger`](https://docs.python.org/3/library/logging.html#logging.Logger)) – logger used to report the progress
 Returns

 the sum of` cr.rowcount` for each query run
 Return type

[ int](https://docs.python.org/3/library/functions.html#int)

Warning

 It’s up to the caller to ensure the queries do not update the same records in different buckets. It is advised to never use this function for` DELETE` queries on tables with self references due to the potential` ON DELETE` effects. For more details see[` parallel_execute()`](#odoo.upgrade.util.pg.parallel_execute).
column_exists(*cr*,*table*,*column*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L581)[](#odoo.upgrade.util.pg.column_exists)

Return whether a column exists.
Parameters
- 

** table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – table to check

- 

** column**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – column to check
 Return type

[ bool](https://docs.python.org/3/library/functions.html#bool)
column_type(*cr*,*table*,*column*,*sized=False*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L592)[](#odoo.upgrade.util.pg.column_type)

Return the type of a column, if it exists.
Parameters
- 

** table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – table to check

- 

** column**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – column to check
 Return type

 SQL type of the column
 create_column(*cr*,*table*,*column*,*definition*,***kwargs*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L634)[](#odoo.upgrade.util.pg.create_column)

Create a column.

This function will create the column only if it* doesn’t* exist. It will log an error if the existing column has different type. If` fk_table` is set, it will ensure the foreign key is setup, updating if necessary, with the right` on_delete_action` if any is set.
Parameters
- 

** table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – table of the new column

- 

** column**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the new column

- 

** definition**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – column type of the new column

- 

** default**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – default value to set on the new column

- 

** fk_table**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – if the new column if a foreign key, name of the foreign table

- 

** on_delete_action**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) –`ON DELETE` clause, default` NO ACTION`, only valid if the column is a foreign key.
Returns

 whether the column was created
 Return type

[ bool](https://docs.python.org/3/library/functions.html#bool)
copy_column(*cr*,*table*,*column*,*new_name=AUTO*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L701)[](#odoo.upgrade.util.pg.copy_column)

Copy a column.

This function copies a column if it exists. It raises an error otherwise.
Parameters
- 

** table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – table of the column

- 

** column**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the column

- 

** new_name**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the new column, if not passed the original column name will be used with suffix`_upg_copy`.
Returns

 new column name
 Return type

[ str](https://docs.python.org/3/library/stdtypes.html#str)
alter_column_type(*cr*,*table*,*column*,*type*,*using=None*,*where=None*,*logger=<Logger odoo.upgrade.util.pg(WARNING)>*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L758)[](#odoo.upgrade.util.pg.alter_column_type)

Alter the type of a column.

Do it efficiently using a temporary column and parallel UPDATE queries.
Parameters
- 

** table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the affected table.

- 

**column**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the column to alter type.

- 

**type**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – new type of the column.

- 

**using**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – SQL expression that define how to convert the value to the new type. The`{0}`placeholder will be replaced by the column name.

- 

**where**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – used to restrict the values converted via` using`.

- 

**logger**([`logging.Logger`](https://docs.python.org/3/library/logging.html#logging.Logger)) – logger used to report the progress.
remove_constraint(*cr*,*table*,*name*,*cascade=False*,*warn=True*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L860)[](#odoo.upgrade.util.pg.remove_constraint)

Remove a table constraint.

This function removes the constraint` name` from` table`. It also removes records from` ir_model_constraint` and its xml_ids. It logs not found constraints.

Note

 If there is no constraint` name`, this function will attempt to remove`{table}_{name}`, the latter is the default name the ORM uses for constraints created from`_sql_constraints`.
Parameters
- 

** table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – table from where to remove the constraint

- 

** name**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the constraint to remove

- 

** cascade**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – cascade the constraint removal

- 

** warn**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – use warning level when logging not found constraints, otherwise use info level
 Returns

 whether the constraint was removed
 Return type

[ bool](https://docs.python.org/3/library/functions.html#bool)
*class* ColumnList(*list_=()*,*quoted=()*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1110)[](#odoo.upgrade.util.pg.ColumnList)

Encapsulate a list of elements that represent column names.

The resulting object can be rendered as string with leading/trailing comma or an alias.
Parameters
- 

** list**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of column names

- 

** quoted**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of quoted column names, it must correspond with the` list_`parameter

 Example

```
>>> columns = ColumnList(["id", "field_Yx"], ["id", '"field_Yx"'])

```

```
>>> list(columns)
['id', '"field_Yx"']

```

```
>>> columns.using(alias="t").as_string(cr._cnx)
'"t"."id", "t"."field_Yx"'

```

```
>>> columns.using(leading_comma=True).as_string(cr._cnx)
', "id", "field_Yx"'

```

```
>>> util.format_query(cr, "SELECT {} t.name FROM table t", columns.using(alias="t", trailing_comma=True))
'SELECT "t"."id", "t"."field_Yx", t.name FROM table t'

```

```
>>> columns = ColumnList.from_unquoted(cr, ["foo", "BAR"])

```

```
>>> list(columns)
['"foo"', '"BAR"']

```

```
>>> list(columns.iter_unquoted())
['foo', 'BAR']

```

Note

 This class is better used via[` get_columns()`](#odoo.upgrade.util.pg.get_columns)
*classmethod* from_unquoted(*cr*,*list_*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1168)[](#odoo.upgrade.util.pg.ColumnList.from_unquoted)

Build a ColumnList from a list of column names that may need quoting.
Parameters

** list**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of unquoted column names
 using(*leading_comma=KEEP_CURRENT*,*trailing_comma=KEEP_CURRENT*,*alias=KEEP_CURRENT*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1178)[](#odoo.upgrade.util.pg.ColumnList.using)

Set up parameters to render this list as a string.
Parameters
- 

** leading_comma**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to render a leading comma in front of this list

- 

** trailing_comma**([*bool*](https://docs.python.org/3/library/functions.html#bool)) – whether to render a trailing comma

- 

** alias**([*str*](https://docs.python.org/3/library/stdtypes.html#str)*or*[* None*](https://docs.python.org/3/library/constants.html#None)) – alias of the table of the columns, no alias is added if set to` None`
 Returns

 a copy of the list with the parameters set
 Return type

[` ColumnList`](#odoo.upgrade.util.pg.ColumnList)
iter_unquoted()[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1217)[](#odoo.upgrade.util.pg.ColumnList.iter_unquoted)

Iterate over the raw column names, non quoted.

This is useful if the quoting is done outside this object. Also to get access to raw column names as in Postgres catalog.
Returns

 an iterator for the raw column names
 get_columns(*cr*,*table*,*ignore=('id',)*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1229)[](#odoo.upgrade.util.pg.get_columns)

Return a list of columns in a table.
Parameters
- 

** table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – table name whose columns are retrieved

- 

** ignore**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of column names to ignore in the returning list
 Returns

 a list of column names present in the table
 Return type

[` ColumnList`](#odoo.upgrade.util.pg.ColumnList)
get_common_columns(*cr*,*table1*,*table2*,*ignore=('id',)*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1254)[](#odoo.upgrade.util.pg.get_common_columns)

Return a list of columns present in both tables.
Parameters
- 

** table1**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – first table name whose columns are retrieved

- 

** table2**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – second table name whose columns are retrieved

- 

** ignore**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – list of column names to ignore in the returning list
 Returns

 a list of column names present in both tables
 Return type

[` ColumnList`](#odoo.upgrade.util.pg.ColumnList)
rename_table(*cr*,*old_table*,*new_table*,*remove_constraints=True*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1287)[](#odoo.upgrade.util.pg.rename_table)

Rename a table.

This function renames the table` old_table` into` new_table`, as well as its primary key (and sequence), indexes, and foreign keys.
Parameters
- 

** old_table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – name of the table to rename

- 

** new_table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – new name of the table
 Para bool remove_constraints

 whether to remove the table constraints
 create_m2m(*cr*,*m2m*,*fk1*,*fk2*,*col1=None*,*col2=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1433)[](#odoo.upgrade.util.pg.create_m2m)

Ensure a m2m table exists or is created.

This function creates the table associated to a m2m field. If the table already exists,`fixup_m2m()`is run on it. The table name can be generated automatically, applying the same logic of the ORM. In order to do so, use the value “auto” for the` m2m` parameter.
Parameters
- 

** m2m**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – table name to create, if` AUTO` it is auto-generated

- 

** fk1**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – first foreign key table name

- 

** fk2**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – second foreign key table name

- 

** col1**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – column referencing` fk1`, defaults to`"{fk1}_id"`

- 

**col2**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – column referencing` fk2`, defaults to`"{fk2}_id"`
Returns

 the name of the table just created/fixed-up
 Return type

[ str](https://docs.python.org/3/library/stdtypes.html#str)
*class* named_cursor(*cr*,*itersize=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1771)[](#odoo.upgrade.util.pg.named_cursor)

Server side cursor.

This class wraps a psycopg2 server-side cursor. It adds convenient methods like` dictfetchmany` and` dictfetchall`. It should be used as a context manager.

Server-side cursors are useful to fetch huge amounts of data from the DB by chunks while at the same time keep using the main upgrade cursor.
Parameters

** itersize**([*int*](https://docs.python.org/3/library/functions.html#int)) – determines the number of rows fetched from PG at once.
bulk_update_table(*cr*,*table*,*columns*,*mapping*,*key_col='id'*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1876)[](#odoo.upgrade.util.pg.bulk_update_table)

Update table based on mapping.

Each` mapping` entry defines the new values for the specified` columns` for the row(s) whose` key_col` value matches the key.

Example

```
# single column update
util.bulk_update_table(cr, "res_users", "active", {42: False, 27: True})

# multi-column update
util.bulk_update_table(
    cr,
    "res_users",
    ["active", "password"],
    {
        "admin": [True, "1234"],
        "demo": [True, "5678"],
    },
    key_col="login",
)

```

Parameters
- 

** table**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – table to update.

- 

**columns**([*str*](https://docs.python.org/3/library/stdtypes.html#str)*|*[*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*str*](https://docs.python.org/3/library/stdtypes.html#str)*)*) – columns spec for the update. It could be a single column name or a list of column names. The` mapping` must match the spec.

- 

**mapping**([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – values to set, which must match the spec in` columns`, following the** same** order

- 

** key_col**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – column used as key to get the values from` mapping` during the update.

Warning

 The values in the mapping will be casted to the type of the target column. This function is designed to update scalar values, avoid setting arrays or json data via the mapping.
*class* query_ids(*cr*,*query*,*itersize=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/pg.py#L1949)[](#odoo.upgrade.util.pg.query_ids)

Iterator over ids returned by a query.

This allows iteration over a potentially huge number of ids without exhausting memory.
Parameters
- 

** query**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – the query that returns the ids. It can be DML, e.g.`UPDATE table WHERE...RETURNING id`.

- 

**itersize**([*int*](https://docs.python.org/3/library/functions.html#int)) – determines the number of rows fetched from PG at once, see[` named_cursor()`](#odoo.upgrade.util.pg.named_cursor).

### Misc[](#module-odoo.upgrade.util.misc)

Miscellaneous standalone functions.
version_gte(*version*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/misc.py#L91)[](#odoo.upgrade.util.misc.version_gte)

Return whether currently running Odoo version is greater or equal to` version`.

This function is useful for conditional execution in an upgrade script that applies to multiple versions, e.g.`0.0.0` scripts.
Parameters

** version**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – Odoo version, must follow the format`[saas~]X.Y` where` X` is the major Odoo version,`saas~`is necessary only when` Y` is nonzero
 Return type

[ bool](https://docs.python.org/3/library/functions.html#bool)
version_between(*a*,*b*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/misc.py#L107)[](#odoo.upgrade.util.misc.version_between)

Return whether currently running Odoo version is in the range`[a,b]`.

See also[` version_gte()`](#odoo.upgrade.util.misc.version_gte)

Note

 The bounds are inclusive.
Parameters
- 

** a**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – Odoo version, lower bound

- 

** b**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – Odoo version, upper bound
 Return type

[ bool](https://docs.python.org/3/library/functions.html#bool)
expand_braces(*s*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/misc.py#L172)[](#odoo.upgrade.util.misc.expand_braces)

Expand braces in the input.

Example

```
>>> util.expand_braces("a_{this,that}_b")
['a_this_b', 'a_that_b']

```

Parameters

** s**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – string to expand, must contain precisely one pair of braces.
Returns

 expanded input
 import_script(*path*,*name=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/misc.py#L213)[](#odoo.upgrade.util.misc.import_script)

Import an upgrade script.

This function allows to import functions from other upgrade scripts into the current one.

Example

 In` mymodule/15.0.1.0/pre-migrate.py`

```
def my_util(cr):
    # do stuff

```

In` myothermodule/16.0.1.0/post-migrate.py`

```
from odoo.upgrade import util

script = util.import_script("mymodule/15.0.1.0/pre-migrate.py")

def migrate(cr, version):
    script.my_util(cr)  # reuse the function

```

This function returns a Python` module`.

```
>>> util.import_script("base/0.0.0/end-moved0.py", name="my-moved0")
<module 'my-moved0' from '/home/odoo/src/upgrade-util/src/base/0.0.0/end-moved0.py'>

```

Parameters
- 

** path**([*str*](https://docs.python.org/3/library/stdtypes.html#str)) –

relative path to the script to import in the form`$module/$version/$script-name`

 Note

 The script must be available in the upgrade path.

- 

**name**([*str*](https://docs.python.org/3/library/stdtypes.html#str)*or*[* None*](https://docs.python.org/3/library/constants.html#None)) – name to assign to the returned module, take the name from the imported file if` None`
 Returns

 a module created from the imported upgrade script
 skippable_cm()[[source]](https://github.com/odoo/upgrade-util/blob/master/../../../../usr/lib/python3.12/contextlib.py#L280)[](#odoo.upgrade.util.misc.skippable_cm)

Return a context manager to allow another context manager to not yield.

See[` edit_view()`](#odoo.upgrade.util.records.edit_view)for an example usage.
chunks(*iterable*,*size*,*fmt=None*)[[source]](https://github.com/odoo/upgrade-util/blob/master/src/util/misc.py#L306)[](#odoo.upgrade.util.misc.chunks)

Split` iterable` into chunks of` size` and wrap each chunk using` fmt` function.

This function is useful for splitting huge input data into smaller chunks that can be processed independently.

Example

```
>>> list(chunks(range(10), 4, fmt=tuple))
[(0, 1, 2, 3), (4, 5, 6, 7), (8, 9)]
>>> ' '.join(chunks('abcdefghijklm', 3))
'abc def ghi jkl m'

```

Parameters
- 

** iterable**(*iterable*) – iterable object to split

- 

** size**([*int*](https://docs.python.org/3/library/functions.html#int)) – chunk size

- 

** fmt**(*function*) – function to apply to each chunk, when` None` is passed` fmt` becomes`"".join` if` iterable` is a string, otherwise` iter`
 Returns

 a generator that iterates over the result of` fmt` applied to each chunk

##  Testing upgrade scripts[](#module-odoo.upgrade.testing)

There are two main classes used testing during the upgrade.

- 

[`UpgradeCase`](#odoo.upgrade.testing.UpgradeCase)for testing upgrade scripts,

- 

[`UpgradeCase`](#odoo.upgrade.testing.UpgradeCase)for testing invariants across versions.

Subclasses must implement:

- 

For` UpgradeCase`:

  - 

`prepare` method: prepare data before upgrade,

  - 

`check` method: check data was correctly upgraded.

- 

For` IntegrityCase`:

  - 

`invariant` method: compute an invariant to check.

Put your test classes in a` tests` Python module (folder) in any of the folders containing the upgrade scripts of your modules. The script containing your tests must have a` test_`prefix. The` tests` module must contain an`__init__.py` file to be detected by Odoo.

Example directory structure:

```
myupgrades/
└── mymodule1/
    ├── 18.0.1.1.2/
    │   └── pre-myupgrade.py
    └── tests/
        ├── __init__.py
        └── test_myupgrade.py

```

Note

 The tests in the example above will be loaded only if` mymodule1` is being** upgraded.**

### Running Upgrade Tests[](#running-upgrade-tests)

After receiving an upgraded database with all standard Odoo modules already upgraded to their target version, you can test the upgrade of custom modules by following a three-step process:

- 

Prepare the test data

```
$ ~/odoo/$version/odoo-bin -d DB --test-tags=$prepare_test_tag \
  --upgrade-path=~/upgrade-util/src,~/myupgrades \
  --addons=~/odoo/$version/addons,~/enterprise/$version,~/mymodules --stop

```

- 

Upgrade the modules

```
$ ~/odoo/$version/odoo-bin -d DB -u mymodule1,mymodule2 \
  --upgrade-path=~/upgrade-util/src,~/myupgrades \
  --addons=~/odoo/$version/addons,~/enterprise/$version,~/mymodules --stop

```

- 

Check the upgraded data

```
$ ~/odoo/$version/odoo-bin -d DB --test-tags=$check_test_tag \
  --upgrade-path=~/upgrade-util/src,~/myupgrades \
  --addons=~/odoo/$version/addons,~/enterprise/$version,~/mymodules --stop

```

The example above assumes that`$version` is the target version of your upgrade (e.g.`18.0`),`DB` is the name of your database, and` mymodule1,mymodule2` are the modules you want to upgrade. The directory structure assumes that`~/odoo/$version` and`~/enterprise/$version` contain the Community and Enterprise source code for the target Odoo version, respectively.`~/mymodules` contains the code of your custom modules (`mymodule1`, …),`~/myupgrades` contains your custom upgrade scripts, and`~/upgrade-util` contains the[ upgrade utils](https://github.com/odoo/upgrade-util/)repo.

The variables`$prepare_test_tag` and`$check_test_tag` must be set according to:
 | 

Variable
 | 

` UpgradeCase`
 | 

` IntegrityCase`
 | 

`$prepare_test_tag`
 | 

` upgrade.test_prepare`
 | 

` integrity_case.test_prepare`
 | 

`$check_test_tag`
 | 

` upgrade.test_check`
 | 

` integrity_test.test_check`

 Note

` upgrade.test_prepare` also runs` IntegrityCase` tests, so you can prepare data for both` UpgradeCase` and` IntegrityCase` tests with only this tag.

Warning

 Do** not** run any` prepare` method of an` UpgradeCase` before sending your database for a** production** upgrade to[ upgrade.odoo.com](https://upgrade.odoo.com). Doing so may risk your upgrade being blocked and marked as failed.

### API documentation[](#api-documentation)
parametrize(*argvalues*)[[source]](https://github.com/odoo/odoo/blob/19.0/../upgrade-util/src/testing.py#L151)[](#odoo.upgrade.testing.parametrize)

Parametrize a test function.

Decorator for upgrade test functions to parametrize and generate multiple tests from it. The new test functions are injected in the containing class. Inspired by the[ parameterized](https://pypi.org/project/parameterized/)package.

Example

```
@parametrize([(1, 2), (2, 4), (-1, -2), (0, 0)])
def test_double(self, input, expected):
    self.assertEqual(input * 2, expected)

```

This will generate four test methods:`test_double__0`,`test_double__1`,`test_double__2`, and` test_double__3`, each with different argument values.
Parameters

** argvalues**([*list*](https://docs.python.org/3/library/stdtypes.html#list)*(*[*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple)*)*) – Arguments for each test case. Each tuple will be unpacked and passed as arguments to the test function.
change_version(*version_str*)[[source]](https://github.com/odoo/odoo/blob/19.0/../upgrade-util/src/testing.py#L489)[](#odoo.upgrade.testing.change_version)

Class decorator to specify the version on which a test is relevant.

Using`@change_version(version)`indicates:

- 

`test_prepare` will only run if the current Odoo version is in the range`[next_major_version-1,version)`.

- 

`test_check` will only run if the current Odoo version is in the range`[version,next_major_version)`.

`next_major_version` is the next major version after` version`, e.g. for` saas~17.2` it is` 18.0`.

Note

 Do not use this decorator if your upgrade is in the same major version. Otherwise, your tests will not run.
*class* UpgradeCase(*methodName='runTest'*)[[source]](https://github.com/odoo/odoo/blob/19.0/../upgrade-util/src/testing.py#L545)[](#odoo.upgrade.testing.UpgradeCase)

Test case to verify the upgrade flow.

Override:

- 

`prepare` to set up data,

- 

`check` to assert expectations after the upgrade.

The ORM can be used in these methods to perform the functional flow under test. The return value of` prepare` is persisted and passed as an argument to` check`. It must be JSON-serializable.

Note

 Since` prepare` injects or modifies data, this type of test is intended** only for development**. Use it to test upgrade scripts while developing them.**Do not** run these tests for a production upgrade. To verify that upgrades preserved important invariants in production, use` IntegrityCase` tests instead.

Example

```
from odoo.upgrade.testing import UpgradeCase, change_version

class DeactivateBobUsers(UpgradeCase):

    def prepare(self):
        u = self.env["res.users"].create({"login": "bob", "name": "Bob"})
        return u.id  # will be passed to check

    def check(self, uid):  # uid is the value returned by prepare
        self.env.cr.execute(
            "SELECT * FROM res_users WHERE id=%s AND NOT active", [uid]
        )
        self.assertEqual(self.env.cr.rowcount, 1)

```

*class* IntegrityCase(*methodName='runTest'*)[[source]](https://github.com/odoo/odoo/blob/19.0/../upgrade-util/src/testing.py#L596)[](#odoo.upgrade.testing.IntegrityCase)

Test case for validating upgrade invariants.

Override:

- 

`invariant` to return a JSON-serializable value representing the invariant to check.

The` invariant` method is called both before and after the upgrade, and the results are compared. If there is any difference the test fails.

Example

```
from odoo.upgrade.testing import IntegrityCase

class NoNewUsers(IntegrityCase):
    def invariant(self):
        return self.env["res.users"].search_count([])

```

[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/upgrades/upgrade_utils.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../external_api.html)|
- [previous](upgrade_scripts.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [Upgrades](../upgrades.html)»
- [Upgrade utils]()