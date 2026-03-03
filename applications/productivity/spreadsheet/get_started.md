> Source: https://www.odoo.com/documentation/19.0/applications/productivity/spreadsheet/get_started.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/spreadsheet/get_started.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/spreadsheet/get_started.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/spreadsheet/get_started.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/spreadsheet/get_started.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/spreadsheet/get_started.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/spreadsheet/get_started.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/spreadsheet/get_started.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/spreadsheet/get_started.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/spreadsheet/get_started.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/spreadsheet/get_started.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/spreadsheet/get_started.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/spreadsheet/get_started.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/spreadsheet/get_started.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/spreadsheet/get_started.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/spreadsheet/get_started.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/spreadsheet/get_started.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/spreadsheet/get_started.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/spreadsheet/get_started.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/spreadsheet/get_started.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/spreadsheet/get_started.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](insert.html)|
- [previous](../spreadsheet.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Spreadsheet](../spreadsheet.html)»
- [Get started]()
62 123 A A

#  Get started[](#get-started)

## Create a new spreadsheet[](#create-a-new-spreadsheet)

To create a new spreadsheet:

- 

Open Odoo Documents and navigate to the section or folder in which the spreadsheet should be created.

- 

Click New and select Spreadsheet.

Tip

 Alternatively, from the** All folder, click New and select Spreadsheet, then select in which Folder the spreadsheet should be created.

- 

Click Blank spreadsheet or, to create a new spreadsheet using an existing[ template](#spreadsheet-get-started-templates), select the relevant template.

- 

Click Create.

- 

Click on` Untitled spreadsheet` at the top of the screen to edit the name of the spreadsheet.

Tip

 It is also possible to create a new spreadsheet by:

- 

clicking File ‣New from the menu bar of an open spreadsheet; or

- 

[ inserting a list, pivot table, or chart from another Odoo app](insert.html)into a new spreadsheet directly from the app in question.

In these cases, the new spreadsheet is saved in Odoo Documents in the** My Drive personal folder.

### Templates[](#templates)

Spreadsheet templates allow you to quickly create spreadsheets without starting from scratch. For example, you could create a template for a monthly budget report or a quarterly sales commission report.

Note

 Templates are available to all users on the database.

#### Create a template[](#create-a-template)

Any spreadsheet can be saved as a template.

To create a template:

- 

Open the relevant spreadsheet or[ create a new one](#spreadsheet-get-started-create-spreadsheet).

- 

From the menu bar, click File ‣Save as template. Modify the default Template Name if needed and click Confirm.

Important

 Once a spreadsheet is saved as a template, any further changes to the open spreadsheet are saved only in that spreadsheet. To make changes to the template, you need to[ edit the template](#spreadsheet-get-started-templates-manage).

You can also create a template by[ making a copy of an existing template and editing it](#spreadsheet-get-started-templates-manage).

#### Use templates[](#use-templates)

To create a new spreadsheet using a template, open the Documents app and click New ‣ Spreadsheet. Select the relevant template and click Create.

Alternatively, go to Documents ‣ Configuration ‣ Spreadsheet Templates then, on the line of the relevant template, click** New spreadsheet.

Note

 By default, the new spreadsheet inherits the name of the template, which is shown at the top of the screen. To rename the spreadsheet, click the name and edit it.

#### Manage and edit templates[](#manage-and-edit-templates)

Manage templates by going to Documents ‣ Configuration ‣ Spreadsheet Templates. Remove the My Templates[ filter](../../essentials/search.html#search-preconfigured-filters)to view all templates in the database.

Various actions are possible:

- 

Copy an existing template by clicking** Make a copy at the right of the screen. The new template appears at the bottom of the list. Click the Name to edit it.

- 

Edit an existing template (including one you just copied) by clicking** Edit, then making the required changes. Modifications are automatically saved.

- 

Delete a template by ticking the checkbox next to it, clicking** Actions, then Delete.

## Upload files[](#upload-files)

Files in`.xlsx` or`.csv` format can be uploaded into Odoo Documents and opened with Odoo Spreadsheet. To do so:

- 

Open Odoo Documents and navigate to the section or folder where the spreadsheet should be saved.

- 

Click New and select Upload.

- 

Select the relevant`.xlsx` or`.csv` file and click Open.

- 

Click on the uploaded file.

- 

By default, the original file is deleted when it is opened with Odoo Spreadsheet. To preserve the original file in the same folder in Odoo Documents, disable Send source file to trash.

- 

Click Open with Odoo Spreadsheet.

The file can now be fully edited in Odoo Spreadsheet.

## Manage spreadsheets[](#manage-spreadsheets)

Users with Editor rights to a specific spreadsheet have various options for managing the spreadsheet via the File menu:

- 

Make a copy: creates a duplicate of the current spreadsheet with the same[ regional settings](#spreadsheet-get-started-manage-spreadsheets-locale)(or locale).

- 

**Share: allows you to configure access rights to the spreadsheet and Share it with specific users or copy a shareable link. For a spreadsheet containing dynamic Odoo data that needs to be shared with a user who does not have the appropriate access rights to the data, it is possible to Freeze and share the spreadsheet.

See also

[ Access and sharing](share_collaborate.html#spreadsheet-collaboration-access-sharing)

- 

**Download: downloads the spreadsheet in`.xlsx` format.

Important

 When you download a spreadsheet in`.xlsx` format, any spreadsheet formulas that retrieve Odoo data from your database, e.g., via an[ inserted list](insert.html)or via other[ Odoo-specific functions](work_with_data/functions.html), are converted to the values they would have returned at the moment the spreadsheet was downloaded.

Tip

 Users with Viewer rights can also download a spreadsheet in`.xlsx` format.

- 

**Print: prints a copy of the spreadsheet on a connected printer.

- 

Save as template: allows the current spreadsheet to be used as a[ template](#spreadsheet-get-started-templates)for future spreadsheets.

- 

**Move to trash: moves the spreadsheet to the trash folder of the Documents app

 Tip

 Items in the trash folder are permanently deleted after 30 days.

- 

Add to dashboard:[converts](#spreadsheet-get-started-convert-to-dashboard)the current spreadsheet into an[ Odoo dashboard](../dashboards.html).

- 

See version history: provides read-only[ access to previous versions](#spreadsheet-get-started-manage-spreadsheets-versioning)of the current spreadsheet, which can be named and restored if needed.

- 

Settings: allows you to view and change the[ locale](#spreadsheet-get-started-manage-spreadsheets-locale)of the current spreadsheet.

### Version history[](#version-history)

Odoo Spreadsheet automatically saves versions of spreadsheets as changes are made, allowing users with Editor rights to browse and restore previous versions.

To access the version history of a spreadsheet, click File ‣See version history from the menu bar. Saved versions appear in a panel on the right of the spreadsheet. The name of the user who made the change is shown, as well as the date and time of the change.

The following actions are possible:

- 

**View an earlier version** in read-only format by clicking on the relevant version.

- 

**Restore an earlier version** by clicking**(vertical ellipsis)then Restore this version.

- 

**Copy an earlier version** by clicking**(vertical ellipsis)then Make a copy. A copy of the version opens as a new spreadsheet.

- 

**Create named versions** by clicking on the date and time of the relevant version and entering the desired name. The date and time of the version are then displayed below the new name.

Tip

 When viewing an earlier, read-only version of a spreadsheet, the following actions are still possible:

- 

Search the spreadsheet by clicking Edit ‣**Find and replace or using the shortcut` Ctrl`+`H`.

- 

Copy an individual cell or selected area by clicking Edit ‣**Copy or using the shortcut` Ctrl`+`C`.

### Regional settings[](#regional-settings)

To ensure data is displayed consistently for all users, the regional settings (or locale) of a spreadsheet, are managed at spreadsheet level. This locale affects the following settings and formats:

- 

thousand and decimal separators

- 

 date and time formats

- 

 first day of the week

 By default, a new spreadsheet inherits the regional settings of the user who created it. For example, any spreadsheets created by a user whose language is set to French (BE) / Français (BE)will follow Belgian French conventions.

A spreadsheet’s locale can be viewed and changed at any time by a user with Editor rights. To view the locale of a spreadsheet, click File ‣Settings from the menu bar. The Spreadsheet settings panel opens on the right of the spreadsheet. To change the locale, select the appropriate locale from the dropdown.

Tip

 When you open a spreadsheet that has a different locale to that of your user profile, a blue**(globe)icon appears at the top right of the spreadsheet. Hovering over the icon reveals a warning message that indicates the spreadsheet locale and highlights formats that differ.

If no**(globe)icon is shown, this means the spreadsheet’s locale is the same as that of your user profile.

### Convert a spreadsheet into a dashboard[](#convert-a-spreadsheet-into-a-dashboard)

A user with the appropriate[ access rights](../../general/users/access_rights.html#access-rights-groups)can convert an Odoo spreadsheet into a dashboard that is then accessible via[ Odoo Dashboards](../dashboards.html). To do so:

- 

Click File ‣Add to dashboard from the menu bar.

- 

Enter the Dashboard Name.

- 

Select the relevant Dashboard Section from the dropdown or, to create a new dashboard section, type the name of the new section, then click Create.

- 

If necessary, modify the Access Groups to determine which[ user groups](../dashboards.html#dashboards-access-and-sharing)can access the dashboard.

- 

Click Create.

Tip

- 

 By default, the first tab of the spreadsheet serves as the front end of the dashboard.

- 

It is also possible to convert a spreadsheet to a dashboard from within the[ Dashboard configuration settings](../dashboards.html#dashboards-configuration), by directly adding the spreadsheet to an existing or new dashboard section.

- 

After a spreadsheet has been converted to a dashboard, it is deleted from Odoo Documents. Any subsequent[ modifications](../dashboards/build_and_customize_dashboards.html#build-and-customize-dashboards-customize)need to be made via Odoo Dashboards.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/spreadsheet/get_started.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](insert.html)|
- [previous](../spreadsheet.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Spreadsheet](../spreadsheet.html)»
- [Get started]()