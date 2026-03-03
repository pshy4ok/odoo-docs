> Source: https://www.odoo.com/documentation/19.0/applications/services/timesheets/time_off.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/timesheets/time_off.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/timesheets/time_off.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/timesheets/time_off.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/timesheets/time_off.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/timesheets/time_off.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/timesheets/time_off.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/timesheets/time_off.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/timesheets/time_off.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/timesheets/time_off.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/timesheets/time_off.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/timesheets/time_off.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/timesheets/time_off.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/timesheets/time_off.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/timesheets/time_off.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/timesheets/time_off.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/timesheets/time_off.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/timesheets/time_off.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/timesheets/time_off.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/timesheets/time_off.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/timesheets/time_off.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../planning.html)|
- [previous](billing_rates.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Timesheets](../timesheets.html)»
- [Time off entries]()

# Time off entries[](#time-off-entries)

Odoo automatically generates timesheet entries on projects and tasks once a time off request is approved. This streamlines timesheet validation by ensuring approved time off is accurately reflected in timesheets.

## Configuration[](#configuration)

First, activate the[ developer mode](../../general/developer_mode.html#developer-mode), then open the** Timesheets** app, and navigate to Configuration ‣ Settings. Scroll to the Time Off section and enable the Time Off checkbox. Enabling this option creates timesheet entries for validated time off requests and public holidays.

Once enabled, two fields appear:Project and Task. The default selection for Project is Internal, and the default selection for Task is Time Off. These inform Odoo where to log the time off requests, which project, and task. These can be modified, if desired, using the drop-down menu.

Note

 The available options presented vary based on the installed applications.

Tip

 Time off categories without validation requirements create timesheet records instantly. Requests requiring validation creates timesheet entries* after* the time off request is approved.

To check if a time off type requires approval, check the Approvals section of the[ time off type form](../../hr/time_off.html#time-off-time-off-requests).

## Workflow[](#workflow)

Once the employee has[ requested time off](../../hr/time_off/request_time_off.html), and the request has been validated, if necessary, the time is automatically logged on the** Timesheets** app, under the respective project and task.

To view the logged entry, open the** Timesheets** app and navigate to the relevant time period. The time off appears in the corresponding field, according to the[ configuration](#timesheets-config).

To view the timesheet entry details, click the**(magnifying glass)icon that appears when hovering over the entry, and the detailed timesheet information appears.

Example

 An employee is attending internal training the week of December 15-19, 2025, and logs their time in the** Timesheets** app under the` Internal` project, with a task of` Training`. On December 19, 2025, the employee is home sick, and requests the day off in the** Time Off** app.

The time off type they request is* Sick Time off*, which is configured to** not** require validation. The employee’s time off request is automatically approved, and is logged in the** Timesheets** app, under the` Internal` project, and the` Time Off` task.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/timesheets/time_off.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../planning.html)|
- [previous](billing_rates.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Timesheets](../timesheets.html)»
- [Time off entries]()