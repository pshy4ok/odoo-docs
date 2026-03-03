> Source: https://www.odoo.com/documentation/19.0/applications/hr/appraisals/appraisal_analysis.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/appraisals/appraisal_analysis.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/appraisals/appraisal_analysis.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/appraisals/appraisal_analysis.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/appraisals/appraisal_analysis.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/appraisals/appraisal_analysis.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/appraisals/appraisal_analysis.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/appraisals/appraisal_analysis.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/appraisals/appraisal_analysis.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/appraisals/appraisal_analysis.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/appraisals/appraisal_analysis.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/appraisals/appraisal_analysis.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/appraisals/appraisal_analysis.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/appraisals/appraisal_analysis.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/appraisals/appraisal_analysis.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/appraisals/appraisal_analysis.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/appraisals/appraisal_analysis.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/appraisals/appraisal_analysis.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/appraisals/appraisal_analysis.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/appraisals/appraisal_analysis.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/appraisals/appraisal_analysis.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](skills_evolution.html)|
- [previous](goals.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Appraisals](../appraisals.html)»
- [Appraisal analysis]()

# Appraisal analysis[](#appraisal-analysis)

The** Appraisals** app has the ability to report on all the appraisals in the system, including past, present, and future appraisals, and their respective statuses. This report helps managers track scheduled appraisals, and identify any overdue or unconfirmed ones.

To access the* Appraisal Analysis* report, navigate to Appraisals app ‣ Reporting ‣ Appraisal Analysis.

On the Appraisal Analysis page, a report loads, displaying all the appraisals in the database, in a default graph chart. Appraisals are grouped by Month, then Department.

## View by status[](#view-by-status)

Another way to view the* Appraisal Analysis* report is in the Gantt view, which provides visual information on the appraisal’s status.

Navigate to Appraisals app ‣ Reporting ‣ Appraisal Analysis, and click the**(Gantt)icon in the upper-right corner. The report displays the current year, grouped by department, with the current month highlighted.

Each entry is highlighted in a different color to represent their status:
 | 

Color
 | 

 Status
 | 

 Meaning
 | 

 Yellow
 | 

 Done
 | 

 The appraisal was completed.
 | 

Orange
 | 

 Appraisal Sent
 | 

 The appraisal was confirmed, but not completed.
 | 

Red
 | 

 Cancelled
 | 

 The appraisal was cancelled.
 | 

Gray
 | 

 To Start
 | 

 The appraisal was scheduled, but not confirmed.

Note

 Appraisals are scheduled automatically (appear in gray), according to their respective[ Appraisals plans](schedule_appraisals.html#appraisals-appraisal-plan).

To change the period of time that is presented, adjust the date settings in the top-left corner of the report by clicking the** From: (date) to (date)to reveal a drop-down menu of options. The options to display are Today,This week,This month,This quarter, and This year.

Additionally, a range of dates can be entered in the From and To fields at the bottom of the list, then click Apply.

At any point, click the**(Focus Today)button to have the report include today’s date in the view.

To view the details of any appraisal, click on any appraisal. A pop-over window appears, displaying the due date for the appraisal. To view more details, click the View button, and further details appear in an Open pop-up window.

The report can have other[ filters](../../essentials/search.html#search-filters)and[ groupings](../../essentials/search.html#search-group)set in the search bar at the top.

## Group by status[](#group-by-status)

When a company has a large number of employees, the default Appraisal Analysis report may display too much information to view at one time. In this scenario, viewing the data by status can be beneficial.

First, clear any filters or groups from the search bar. Next, click the**(Toggle Search Panel)icon in the far-right of the search bar. Click Status in the** Group By column. Click away from the drop-down menu to close it.

All the appraisals are now organized by status, in the following order:Cancelled,Done,To Start, and Appraisal Sent.

This view shows which appraisals need to be completed, and when, as well as which appraisals still need to be confirmed.

## Use case: view only the user’s appraisals[](#use-case-view-only-the-user-s-appraisals)

When viewing the Appraisal Analysis report, it can save time to only view the appraisals the signed-in user is responsible for, and hide the rest.

To only view this data, click the**(Toggle Search Panel)icon in the far-right of the search bar, revealing a drop-down menu.

Note

 It is not necessary to remove the default** Department grouping. If it remains active, the results are grouped by department. If it is removed, the results appear in a list, alphabetically.

Click Add Custom Filter at the bottom of the** Filters column, and a Add Custom Filter pop-up window appears.

Click into the first field, and a pop-over appears with a variety of options. Click the**(right arrow)icon after the word Employee, then scroll down and click on Manager. Next, set the middle field to=(equal). Last, click the third field and select the desired user from the list. When all the fields are set, click Add.

Now, the only appraisals that appear are the appraisals that the selected user is responsible for, instead of viewing* all* the appraisals.

This report can also be[ grouped by status](#appraisals-group-status).

See also

- 

[ Odoo essentials reporting](../../essentials/reporting.html)

- 

[Search, filter, and group records](../../essentials/search.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/appraisals/appraisal_analysis.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](skills_evolution.html)|
- [previous](goals.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Appraisals](../appraisals.html)»
- [Appraisal analysis]()