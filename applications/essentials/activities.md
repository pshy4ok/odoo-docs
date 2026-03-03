> Source: https://www.odoo.com/documentation/19.0/applications/essentials/activities.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/essentials/activities.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/essentials/activities.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/essentials/activities.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/essentials/activities.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/essentials/activities.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/essentials/activities.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/essentials/activities.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/essentials/activities.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/essentials/activities.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/essentials/activities.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/essentials/activities.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/essentials/activities.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/essentials/activities.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/essentials/activities.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/essentials/activities.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/essentials/activities.html)

- [Master](https://www.odoo.com/documentation/master/applications/essentials/activities.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/essentials/activities.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/essentials/activities.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/essentials/activities.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](reporting.html)|
- [previous](stages.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Odoo essentials](../essentials.html)»
- [Activities]()

# Activities[](#activities)

*Activities* are follow-up tasks tied to a record in an Odoo database.

The icon used to display activities varies, depending on the[ activity type](#activities-types):

- 

**(clock)icon: the default activities icon.

- 

**(phone)icon: a phone call is scheduled.

- 

**(envelope)icon: an email is scheduled.

- 

**(check)icon: a “to-do” is scheduled.

- 

**(users)icon: a meeting is scheduled.

- 

**(upload)icon: a document is scheduled to be uploaded.

- 

**(request signature)icon: a signature request is scheduled.

## Schedule activities[](#schedule-activities)

Activities can be scheduled on any page of the database that contains a[ chatter](#activities-chatter)thread,[Kanban view](#activities-kanban),[list view](#activities-list), or[ activities view](#activities-activity)of an application.

### Chatter[](#chatter)

Activities can be created from the chatter on any record.

To schedule a new activity, click the Activity button, located at the top of the chatter. In the Schedule Activity pop-up window that appears,[fill out the Schedule Activity form](#activities-form).

### Kanban view[](#kanban-view)

Activities can also be created from the**(Kanban)view.

To do so, click on the**(clock)icon located at the bottom of an individual record.

Click+ Schedule An Activity, then proceed to[ fill out the Schedule Activity form](#activities-form).

Note

 If a record already has a scheduled activity, the**(clock)icon is replaced by the icon that represents the existing scheduled activity. Click on the activity type’s icon to schedule another activity.

### List view[](#list-view)

Activities can also be created from a**(list)view.

If the Activities column is hidden, reveal it using the**(settings adjust)icon in the far-right of the top row.

Then, click on the**(clock)icon for the record the activity is being added to, and click+ Schedule an activity. Proceed to[ fill out the Schedule Activity form](#activities-form)that appears.

Note

 If a record already has a scheduled activity, the**(clock)icon is replaced by the icon that represents the existing scheduled activity. Click on the activity type’s icon to schedule another activity.

### Activity view[](#activity-view)

Most applications in Odoo have an* Activity* view available. If available, a**(clock)icon is visible in the top-right corner of the main menu bar, amongst the other view option icons.

To open the activity view, click the**(clock)icon.

In this view, all the available activities are listed in the columns, while the horizontal entries represent all the individual records.

Activities that appear green have a due date in the future, activities that appear orange are due today, while activities appearing red are overdue.

Colored bars in each column represent records for specific activity types, and display a number indicating how many activities are scheduled for that type.

If multiple activity types are scheduled for a record, a number appears in the box, indicating the total number of scheduled activities.

Note

 Activity colors, and their relation to an activity’s due date, are consistent throughout Odoo, regardless of the activity type, or the view.

To schedule an activity for a record, hover over the corresponding field. Click the**(plus)icon, and then[ fill out the Schedule Activity form](#activities-form).

### Schedule Activity form[](#schedule-activity-form)

Activities can be scheduled from many different places, such as from the[ chatter](#activities-chatter)of a record, or from one of multiple views in an application, when available: the[ Kanban view](#activities-kanban),[list view](#activities-list), or[ activity view](#activities-activity).

First, select an activity type:

- 

**To-Do

- 

** Email

- 

** Call

- 

** Meeting

- 

 Do Stuff

- 

** Document

- 

** Signature

- 

** Grant Approval

 Then, enter the following information:

- 

**Summary**: enter a short title for the activity, such as` Discuss Proposal`.

- 

Due Date: using the calendar popover, select the activity’s deadline.

- 

Assigned to: by default, the current user populates this field. To assign a different user to the activity, select them from the drop-down menu.

- 

Log a note: add any additional information for the activity in this field.

Click Save to schedule the activity, and add the activity to the chatter under Planned Activities. Click Mark Done to add the details of the activity to the chatter under Today.

#### Schedule a meeting[](#schedule-a-meeting)

If** Meeting is selected as the activity type, enter the information as instructed above, then click Schedule. This opens the user’s calendar to add and schedule the activity.

Click on the desired date and time for the activity, and a New Event pop-up window appears. The summary from the* Schedule Activity* pop-up window populates the Title field.

Enter the information in the New Event pop-up window, then click Save & Close to schedule it. Once scheduled, the activity is added to the chatter under the Planned Activities section.

## All scheduled activities[](#all-scheduled-activities)

To view a consolidated list of activities, organized by application, click the**(clock)icon in the header menu, located in the top-right corner.

If any activities are scheduled, the number of activities appears in a red bubble on the**(clock)icon.

All activities for each application are further divided into subsections, indicating where in the application the activity is to be completed. Each sub-section lists the number of scheduled activities that are Late, due Today, and scheduled in the Future.

Example

 In the** Time Off** application, one activity is scheduled to be done in the* All Time Off* requests dashboard, and six activities are scheduled to be done in the* Allocations* dashboard.

These requests appear in two separate lists in the all activities drop-down menu: one labeled` Time Off` and one labeled` Time Off Allocation`.

Tip

 The option to[ Request a Document](../productivity/documents.html#documents-request)is available at the bottom of the list of all scheduled activities.

## Activity types[](#activity-types)

To view the currently configured types of activities in the database, navigate to Settings app ‣ Discuss section ‣ Activities setting ‣ Activity Types.

Doing so reveals the Activity Types page, where the existing activity types are found.

Tip

 Individual applications have a list of* Activity Types* dedicated to that application. For example, to view and edit the activities available for the** CRM** application, go to CRM app ‣ Configuration ‣ Activity Types.

### Edit activity types[](#edit-activity-types)

To edit an existing[ activity type](#activities-types), click on the activity type, and the activity type form loads.

Make any desired changes to the activity type form. The form automatically saves, but it can be saved manually at any time by clicking the Save Manually option, represented by a**(cloud upload)icon, located in the top-left corner of the page.

### Create new activity types[](#create-new-activity-types)

To create a new[ activity type](#activities-types), click New from the Activity Types page, and a blank activity type form loads. Enter a Name for the activity type at the top of the form, then enter the following information on the form.

#### Activity Settings section[](#activity-settings-section)

- 

Action: Using the drop-down menu, select an action associated with this new activity type. Some actions trigger specific behaviors after an activity is scheduled, such as:

  - 

Upload Document: If selected, a link to upload a document is automatically added to the planned activity in the chatter.

  - 

Call or Meeting: If selected, users have the option to open their calendar to select a date and time for the activity.

  - 

Request Signature: If selected, a link to open a signature request pop-up window is automatically added to the planned activity in the chatter. This requires the Odoo** Sign** application to be installed.

Note

 Available activity types vary based on the installed applications in the database.

- 

Folder: Select a specific[ folder](../productivity/documents.html#documents-folders)to save a document to. This field** only** appears if Upload Document is selected for the Action.

- 

Default User: Select a user from the drop-down menu to automatically assign this activity to the selected user when this activity type is scheduled. If this field is left blank, the activity is assigned to the user who creates the activity.

- 

Default Summary: enter a note to include whenever this activity type is created.

Note

 The information in the Default User and Default Summary fields are included when an activity is created. However, they can be altered before the activity is scheduled or saved.

- 

Keep Done: Tick this checkbox to keep activities that have been marked as` Done` visible in the[ activity view](#activities-activity).

- 

Default Note: enter any notes to appear with the activity.

#### Next Activity section[](#next-activity-section)

It is possible to have another activity either suggested or triggered. To do so, configure the Next Activity section.

- 

Chaining Type: select either Suggest Next Activity or Trigger Next Activity from the drop-down menu. Depending on the selected option, either the Suggest or Trigger field is displayed.

Note

 The Chaining Type field does** not** appear if Upload Document is selected for the Action.

- 

Suggest/Trigger: depending on what is selected for the Chaining Type, this field either displays Suggest or Trigger. Using the drop-down menu, select the activity to recommend or schedule as a follow-up task to the activity type.

- 

Schedule: configure when the next activity is suggested or triggered.

First, enter a numerical value indicating when the activity is suggested or triggered.

Next to this field, a Days field is visible. Click Days, the default option, to reveal a drop-down menu. Select the desired time-frame option from the list. The options are Days,Weeks, or Months.

Lastly, using the drop-down menu, select whether the activity is scheduled or triggered either after previous activity deadline or after completion date.

See also

- 

[ Discuss](../productivity/discuss.html)

- 

[Use channels for team communication](../productivity/discuss/team_communication.html)

- 

[CRM activities and activity plans](../sales/crm/optimize/utilize_activities.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/essentials/activities.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](reporting.html)|
- [previous](stages.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Odoo essentials](../essentials.html)»
- [Activities]()