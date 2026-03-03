> Source: https://www.odoo.com/documentation/19.0/applications/studio/views.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/studio/views.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/studio/views.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/studio/views.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/studio/views.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/studio/views.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/studio/views.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/studio/views.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/studio/views.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/studio/views.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/studio/views.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/studio/views.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/studio/views.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/studio/views.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/studio/views.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/studio/views.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/studio/views.html)

- [Master](https://www.odoo.com/documentation/master/applications/studio/views.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/studio/views.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/studio/views.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/studio/views.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](models_modules_apps.html)|
- [previous](fields.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Studio](../studio.html)»
- [Views]()

# Views[](#views)

Views are the interface that allows displaying the data contained in a[ model](models_modules_apps.html). One model can have several views, which are simply different ways to show the same data. In Studio, views are organized into four categories:[general](#studio-views-general),[multiple records](#studio-views-multiple-records),[timeline](#studio-views-timeline), and[ reporting](#studio-views-reporting).

Tip

- 

 To change the default view of a model,[access Studio](../studio.html#studio-access), go to Views, click the**(ellipsis) icon next to the desired view, and click Set as Default.

- 

You can modify views using the built-in XML editor: Activate the[ Developer mode](../general/developer_mode.html#developer-mode), go to the view you want to edit, select the View tab, and click</> XML.

Important

 If you are editing a view using the XML editor, avoid making changes directly to standard and inherited views, as these would be reset and lost during updates or module upgrades. Always make sure you select the right Studio inherited views: When you modify a view in Studio by dragging and dropping a new field, for example, a specific Studio inherited view and its corresponding XPath, which defines the modified part of the view, are automatically generated.

## General views[](#general-views)

Note

 The settings described below are found under the view’s View tab unless specified otherwise.

### Form[](#form)

The Form** view is used when creating and editing records, such as contacts, sales orders, products, etc.

- 

To structure a form, drag and drop the Tabs and Columns element found under the+ Add tab.

- 

To prevent users from creating, editing, deleting or duplicating records, untick Can Create,Can Edit,Can Delete or Can Duplicate.

- 

To add a button, click Add a button at the top of the form, enter a Label, and select the button’s action:

  - 

Run a Server Action: select the[ server action](../../developer/reference/backend/actions.html#reference-actions-server)to be executed from the dropdown list;

  - 

Call a method: specify an existing Python method already defined in Odoo.

- 

To change a button’s label or style, click the button and edit its Label or Class(either` btn-primary` for a* primary* button or` btn-secondary` for a* secondary* button) in the Properties tab.

Tip

* Primary* buttons represent the main action(s) the user can take in a specific view, e.g.,Send a request for quotation, and are more visually prominent.*Secondary* buttons offer alternative or less common actions, e.g.,Print or Preview a request for quotation, and are less visually prominent. By default, a new button is styled as a secondary button.

- 

To add a smart button, click the**(plus) icon in the top-right corner of the form. Enter a Label, choose an Icon, and select a[ related field](fields.html#studio-fields-relational-fields-related-field).

Example

###  Activity[](#activity)

The Activity** view is used to schedule and have an overview of activities (emails, calls, etc.) linked to records.

Note

 This view can only be modified within Studio by editing the XML code.

Example

###  Search[](#search)

The Search** view is added on top of other views to filter, group, and search records.

- 

To add custom Filters and structure them using Separators, go to the+ Add tab and drag and drop them under Filters.

- 

To add an existing field under the search dropdown menu, go to the+ Add tab and drag and drop it under Autocompletion Fields.

Example

##  Multiple records views[](#multiple-records-views)

Note

 The settings described below are found under the view’s View tab unless specified otherwise.

### Kanban[](#kanban)

The Kanban** view is often used to support business flows by moving records across stages or as an alternative way to display records inside* cards*.

Note

 If the Kanban view exists, it is used by default to display data on mobile devices instead of the[ List view](#studio-views-multiple-records-list).

- 

To prevent users from creating new records, untick Can Create.

- 

To create records directly within the view, in a minimalistic form, enable Quick Create.

- 

To set a default grouping for records, select a field under Default Group By.

Example

###  List[](#list)

The List** view is used to overview many records at once, look for records, and edit simple records.

- 

To prevent users from creating, editing, deleting or duplicating records, untick Can Create,Can Edit,Can Delete, or Can Duplicate.

- 

To create and edit records directly within the view, select either Add record at the bottom,Add record on top or Open form view under When Creating Record.

Note

 This prevents users from opening records in[ Form view](#studio-views-general-form)from the List view.

- 

To edit several records at once, tick Enable Mass Editing.

- 

To change the way records are sorted by default, select a field under Sort By.

- 

To set a default grouping for records, select a field under Default Group By.

- 

To add a button, click Add a button at the top of the list, enter a Label, and select the button’s action:

  - 

Run a Server Action: select the[ server action](../../developer/reference/backend/actions.html#reference-actions-server)to be executed from the dropdown list;

  - 

Call a method: specify an existing Python method already defined in Odoo.

The widths of columns in a List** view are computed automatically to provide the optimal user experience. However, it is also possible to set a fixed column width per field. To do so, click on the relevant column to open the field’s** Properties tab, then enter the desired number of pixels in the Column Width (px)field.

Tip

 To add a**(drag handle) icon to reorder records manually, add an[ Integer field](fields.html#studio-fields-simple-fields-integer)with the Handle widget.

Example

###  Map[](#map)

The Map** view is used to display records on a map. For example, it is used in the Field Service app to plan an itinerary between different tasks.

Note

 A[ Many2One field](fields.html#studio-fields-relational-fields-many2one)linked to the* Contact* model is required to activate the view, as the contact address is used to position records on the map.

- 

To select which kind of contact should be used on the map, select it under Contact Field.

- 

To hide the name or the address of the record, tick Hide Name or Hide Address.

- 

To add information from other fields, select them under Additional Fields.

- 

To have a route suggested between the different records, tick Enable Routing and select which field should be used to sort records for the routing.

Example

##  Timeline views[](#timeline-views)

Note

- 

 When you first activate one of the timeline views, you need to select which[ Date](fields.html#studio-fields-simple-fields-date)or[ Date & Time](fields.html#studio-fields-simple-fields-date-time)fields on your model should be used to define when the records start and stop in order to display them on the view. You can modify the Start Date Field and Stop Date Field after activating the view.

- 

The settings described below are found under the view’s View tab unless specified otherwise.

### Calendar[](#calendar)

The Calendar** view is used to overview and manage records inside a calendar.

- 

To create records directly within the view instead of opening the[ Form view](#studio-views-general-form), enable Quick Create.

Note

 This only works on specific models that can be* quick-created* using only a* name*. However, most models do not support quick creation and open the Form view to fill in the required fields.

- 

To color records on the calendar, select a field under Color. All the records sharing the same value for that field are displayed using the same color.

Note

 As the number of colors is limited, the same color can end up being assigned to different values.

- 

To display events lasting the whole day at the top of the calendar, select a[ Checkbox field](fields.html#studio-fields-simple-fields-checkbox)that specifies if the event lasts the whole day.

- 

To choose the default time scale used to display events, select Day,Week,Month, or Year under Default Display Mode.

Note

 You can also use a Delay Field to display the duration of the event in hours by selecting a[ Decimal](fields.html#studio-fields-simple-fields-decimal)or[ Integer](fields.html#studio-fields-simple-fields-integer)field on the model which specifies the duration of the event. However, if you set an End Date Field, the Delay Field will not be taken into account.

Example

###  Cohort[](#cohort)

The Cohort** view is used to examine the life cycle of records over a time period. For example, it is used in the Subscriptions app to view the subscriptions’ retention rate.

- 

To display a measure (i.e., the aggregated value of a given field) by default on the view, select a Measure Field.

- 

To choose which time interval is used by default to group results, select Day,Week,Month, or Year under Interval.

- 

To change the cohort Mode, select either Retention the percentage of records staying over a period of time, it starts at 100% and decreases with time or Churn the percentage of records moving out over a period of time - it starts at 0% and increases with time.

- 

To change the way the Timeline(i.e., the columns) progresses, select either Forward(from 0 to +15) or Backward(from -15 to 0). For most purposes, the Forward timeline is used.

Example

###  Gantt[](#gantt)

The Gantt** view is used to forecast and examine the overall progress of records. Records are represented by a bar under a time scale.

- 

To prevent users from creating or editing records, untick Can Create or Can Edit.

- 

To fill cells in gray whenever a record should not be created there (e.g., on weekends for employees), tick Display Unavailability.

Note

 The underlying model must support this feature, and support for it cannot be added using Studio. It is supported for the Project, Time Off, Planning, and Manufacturing apps.

- 

To show a total row at the bottom, tick Display Total row.

- 

To collapse multiple records in a single row, tick Collapse First Level.

- 

To choose which way records are grouped by default on rows (e.g., per employee or project), select a field under Default Group by.

- 

To define a default time scale to view records, select Day,Week,Month, or Year under Default Scale.

- 

To color records on the view, select a field under Color. All the records sharing the same value for that field are displayed using the same color.

Note

 As the number of colors is limited, the same color can be assigned to different values.

- 

To specify with which degree of precision each time scale should be divided by, select Quarter Hour,Half Hour, or Hour under Day Precision,Half Day or Day under Week Precision, and Month Precision.

Example

##  Reporting views[](#reporting-views)

Note

 The settings described below are found under the view’s View tab unless specified otherwise.

### Pivot[](#pivot)

The Pivot** view is used to explore and analyze the data contained in records in an interactive manner. It is especially useful to aggregate numeric data, create categories, and drill down the data by expanding and collapsing different levels of data.

- 

To access all records whose data is aggregated under a cell, tick Access records from cell.

- 

To divide the data into different categories, select field(s) under Column grouping,Row grouping - First level, or Row grouping - Second level.

- 

To add different types of data to be measured using the view, select a field under Measures.

- 

To display a count of records that made up the aggregated data in a cell, tick Display count.

Example

###  Graph[](#graph)

The Graph** view is used to showcase data from records in a bar, line, or pie chart.

- 

To change the default chart, select Bar,Line, or Pie under Type.

- 

To choose a default data dimension (category), select a field under First dimension and, if needed, another under Second dimension.

- 

To select a default type of data to be measured using the view, select a field under Measure.

- 

*For Bar and Line charts only*: To sort the different data categories by their value, select Ascending(from lowest to highest value) or Descending(from highest to lowest) under Sorting.

- 

*For Bar and Pie charts only*: To access all records whose data is aggregated under a data category on the chart, tick Access records from graph.

- 

*For Bar charts only*: When using two data dimensions (categories), display the two columns on top of each other by default by ticking Stacked graph.

Example
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/studio/views.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](models_modules_apps.html)|
- [previous](fields.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Studio](../studio.html)»
- [Views]()