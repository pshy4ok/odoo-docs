> Source: https://www.odoo.com/documentation/19.0/applications/productivity/dashboards/build_and_customize_dashboards.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/dashboards/build_and_customize_dashboards.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/dashboards/build_and_customize_dashboards.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/dashboards/build_and_customize_dashboards.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](my_dashboard.html)|
- [previous](../dashboards.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Dashboards](../dashboards.html)»
- [Build and customize dashboards]()
62 123 A A

#  Build and customize dashboards[](#build-and-customize-dashboards)

In addition to consulting[ standard dashboards](../dashboards.html#dashboards-standard), users with the appropriate[ access rights](../dashboards.html#dashboards-access-and-sharing-customize-configure-build)can[ build custom dashboards from scratch](#build-and-customize-dashboards-build)or[ customize existing dashboards](#build-and-customize-dashboards-customize)to respond to specific business needs.

## Build a dashboard[](#build-a-dashboard)

In its most simple terms, building a dashboard involves[ inserting Odoo data into a spreadsheet](../spreadsheet/insert.html)then[ converting that spreadsheet into a dashboard](../spreadsheet/get_started.html#spreadsheet-get-started-convert-to-dashboard).

However, to build a dashboard that delivers relevant and valuable insights, it is important to consider the process in terms of three key stages:[preparation](#build-and-customize-dashboards-build-preparation),[data insertion and manipulation](#build-and-customize-dashboards-build-insertion-manipulation), and[ data visualization](#build-and-customize-dashboards-build-visualization).

### Preparation[](#preparation)

This stage involves:

- 

defining the purpose of the dashboard, in other words, the business questions it needs to answer, and deciding what data would answer those questions;

- 

determining where to find the relevant Odoo data and deciding which[ type of view](../../studio/views.html)(i.e., list, pivot table, or chart) is most suited for the data analysis needed;

- 

preparing the Odoo data by refining the views to focus on the most relevant information, e.g., by using[ search filters](../../essentials/search.html), by making only certain list fields visible, or by deciding which dimensions and measures a pivot table should use;

- 

sourcing any other information needed to support the dashboard.

### Data insertion and manipulation[](#data-insertion-and-manipulation)

This stage involves:

- 

[inserting the prepared lists, pivot tables or charts](../spreadsheet/insert.html)into the spreadsheet you will use to build your dashboard;

- 

manipulating the data, if needed, to be able to draw the necessary insights. This may involve performing calculations or creating custom metrics using[ standard or Odoo-specific functions and formulas](../spreadsheet/work_with_data/functions.html), referencing data from various sources within the spreadsheet, or[ converting static pivot tables to dynamic pivot tables](../spreadsheet/work_with_data/dynamic_pivot_tables.html).

### Data visualization[](#data-visualization)

This stage involves:

- 

presenting the data on at least the first sheet of your spreadsheet (i.e., the sheet that will serve as the front end of your dashboard) in a clear, visual, and meaningful way so it is easy to interpret. Concretely, this means deciding on the layout and order of elements such as tables and charts, as well as using tools and techniques to guide the user, such as clear and descriptive headings, text formatting and colors, carefully chosen chart types, and conditional formatting to highlight specific data visually;

- 

[inserting clickable links](../spreadsheet/insert.html#spreadsheet-insert-clickable-links), if relevant, to provide access to Odoo menu items, URLs, or other sheets within the same spreadsheet if these should also be accessible from the front end of your dashboard;

- 

[creating global filters](../spreadsheet/work_with_data/global_filters.html)to allow users to tailor the view to their needs;

- 

[converting the spreadsheet into a dashboard](../spreadsheet/get_started.html#spreadsheet-get-started-convert-to-dashboard), determining whether to add the dashboard to an existing or new dashboard section, and[ managing access rights to the dashboard](../dashboards.html#dashboards-access-and-sharing-manage-view-access).

Tip

- 

 Use standard dashboards as inspiration for how to best present and visualize data. For example, for charts,[open the underlying spreadsheet](#build-and-customize-dashboards-customize-open-spreadsheet)of a standard dashboard, hover over a chart and click the**(menu)icon, then** Edit to see the chart properties on the right side of the screen.

- 

The possibility to link to other sheets within the same spreadsheet allows the creation of a multi-page dashboard, with users able to navigate between pages thanks to clickable links. Global filters apply across all pages of a dashboard.

See also

[ Odoo Tutorial: Dashboard from scratch](https://www.odoo.com/slides/slide/dashboard-from-scratch-8957)

## Customize a dashboard[](#customize-a-dashboard)

A dashboard can be customized by[ opening its underlying spreadsheet](#build-and-customize-dashboards-customize-open-spreadsheet), i.e., the Odoo spreadsheet from which the dashboard has been created, and[ making any desired changes](#dashboards-customize-dashboard-edit-spreadsheet).

### Open the underlying spreadsheet[](#open-the-underlying-spreadsheet)

Important

 When customizing a[ standard dashboard](../dashboards.html#dashboards-standard), it is highly recommended to[ duplicate the dashboard](#build-and-customize-dashboards-customize-duplicate-dashboard)and make any changes on the underlying spreadsheet of the duplicated version. Standard dashboards are reinstalled at each Odoo version upgrade, meaning any customizations on the original version are lost.

To open a dashboard’s underlying spreadsheet:

- 

In the Dashboards app, go to Configuration ‣ Dashboards.

- 

Open the relevant dashboard section, then, on the line of the relevant dashboard, click** Edit.

Tip

- 

 To temporarily unpublish a dashboard while you make changes, disable Is Published* before* editing the dashboard, making note to republish it when the customization has been finalized.

- 

Users who do not have the appropriate[ access rights](../dashboards.html#dashboards-access-and-sharing-customize-configure-build)to customize a dashboard can still access a read-only version of the dashboard’s underlying spreadsheet.

- 

With[ developer mode](../../general/developer_mode.html#developer-mode)activated, click on the**(Edit)icon beside the name of a dashboard in the left panel to open its underlying spreadsheet.

The spreadsheet that opens typically consists of at least two sheets:

- 

**The first sheet** always serves as the front end of your dashboard, and contains the tables and charts used to structure and visualize the data.

- 

**The second and any subsequent sheets** typically contain data used for the calculation of key metrics shown on the first sheet.

Note

 The[ data sources](../spreadsheet/insert.html#spreadsheet-insert-data-sources)that maintain the connection between the spreadsheet and the relevant models in your database can be viewed by clicking Data on the spreadsheet’s menu bar. These data sources are identified by their respective**(pivot table),**(list)or**(chart)icon, followed by their ID and name, e.g.,***(#1) Sales Analysis by Product*.

For[ standard dashboards](../dashboards.html#dashboards-standard), while the data sources are still active and visible in the Data menu, the corresponding lists and pivot tables have been removed from the spreadsheet for better performance and a neater appearance.

#### Duplicate a dashboard[](#duplicate-a-dashboard)

To duplicate a dashboard:

- 

In the Dashboards app, go to Configuration ‣ Dashboards.

- 

Open the relevant dashboard section, then, on the line of the dashboard you want to duplicate, click** Edit.

- 

In the spreadsheet that opens, click File ‣Make a copy.

- 

Rename the duplicated dashboard by clicking the name of the spreadsheet at the top left of the screen and editing as needed.

Tip

- 

 To return to the overview of the dashboard section, click the name of the original dashboard at the top left of the page, then the name of the dashboard section.

- 

After duplicating a dashboard, delete the original dashboard by clicking the**(trash)icon or rename it by clicking on the name then editing it.

### Add, edit, or remove dashboard elements[](#add-edit-or-remove-dashboard-elements)

Dashboards can be customized in various ways, such as by:

- 

adding new tables and charts based on previously inserted or[ newly inserted Odoo data](#dashboards-customize-dashboard-edit-spreadsheet-new-odoo-data). This requires a similar approach to[ building a dashboard from scratch](#build-and-customize-dashboards-build);

- 

[adding new global filters](../spreadsheet/work_with_data/global_filters.html)or editing or deleting existing ones;

- 

[adding or editing clickable links](../spreadsheet/insert.html#spreadsheet-insert-clickable-links)to Odoo menus, URLs, or to other sheets within the same spreadsheet.

Tip

- 

 The first tab of the spreadsheet serves as the front end of the dashboard. Any tables or charts that should be visible on the final dashboard need to be added to this sheet.

- 

Dashboard elements that are no longer needed can be deleted from the spreadsheet. If, after deleting a dashboard element, a[ data source](../spreadsheet/insert.html#spreadsheet-insert-data-sources)is no longer being used in the spreadsheet, this is indicated by a**(warning)icon in the Data menu.

#### Insert new Odoo data[](#insert-new-odoo-data)

New Odoo data, such as lists, pivot tables, or charts, can be inserted into a dashboard, starting from the relevant list view, pivot view, or graph view. Concretely, a list or pivot table is inserted into a new sheet in the dashboard’s underlying spreadsheet; a chart is inserted on the first sheet of the spreadsheet.

To insert new data:

- 

With the relevant list view, pivot view or graph view open in your database, proceed as follows:

  - 

For a list view, click the**(Actions)icon beside the name of the view, then Spreadsheet –>**Insert list in spreadsheet.

  - 

For a pivot or graph view, click Insert in Spreadsheet at the top left of the view.

- 

In the window that opens, edit the name if needed. For a list, edit the number of records, i.e., rows to be inserted, if needed.

- 

Click the Dashboards tab then select in which dashboard the list, pivot table, or chart should be inserted.

The dashboard’s underlying spreadsheet opens, with the new data inserted either on a new sheet (list or pivot table) or on the first sheet (chart).

See also

[ Inserting Odoo data into a spreadsheet](../spreadsheet/insert.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/dashboards/build_and_customize_dashboards.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](my_dashboard.html)|
- [previous](../dashboards.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Dashboards](../dashboards.html)»
- [Build and customize dashboards]()