> Source: https://www.odoo.com/documentation/19.0/applications/services/timesheets.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/timesheets.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/timesheets.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/timesheets.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/timesheets.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/timesheets.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/timesheets.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/timesheets.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/timesheets.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/timesheets.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/timesheets.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/timesheets.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/timesheets.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/timesheets.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/timesheets.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/timesheets.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/timesheets.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/timesheets.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/timesheets.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/timesheets.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/timesheets.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](timesheets/billing_rates.html)|
- [previous](project/tasks/task_dependencies.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Services](../services.html)»
- [Timesheets]()

# Timesheets[](#timesheets)

Odoo Timesheets lets you log, view, and validate working time across projects and employees. Timesheets enable accurate time tracking and productivity monitoring, and in the case of[ services invoiced on a time-and-material basis](../sales/sales/invoicing/time_materials.html), they are essential for invoicing clients.

Note

 Timesheets are also[ integrated into Project and Helpdesk](#timesheets-timesheets-project-helpdesk).

## Configuration[](#configuration)

### Access rights[](#access-rights)

Note

 Odoo users must be registered as[ employees](../hr/employees/new_employee.html)to log timesheets.

To define what a user can view and edit in the Timesheets application, configure their access rights. To do so, open the Settings app, go to Settings ‣ Users & Companies ‣ Users, and select the relevant user. Then, under the Services section, set the Timesheets field to one of the following:

- 

No(blank): The user cannot see the Timesheets app and cannot log time.

- 

User: own timesheets only: The user can log their own time, but cannot view anyone else’s entries.

- 

User: all timesheets: The user can log their own time and view, edit, and validate all employees’ timesheets.

- 

Administrator: The user can log their own time and view, edit, and validate all employees’ timesheets. They can also access the Timesheets Configuration menu.

See also

[ Access rights](../general/users/access_rights.html)

### Projects[](#projects)

Employees can only log time if the project itself allows it. To enable timesheets for a project, follow these steps:

- 

Go to the Project app.

- 

Click the**(vertical ellipsis) icon on the relevant project’s card and select Settings.

- 

Go to the Settings tab and scroll down to the Time management section.

- 

Enable Timesheets.

See also

[ Project configuration](project/project_management.html#project-management-configuration)

## Viewing timesheets[](#viewing-timesheets)

By default, the Timesheets app opens to the My Timesheets screen in grid view, displaying the time spent on projects, per day, in each cell; and per period, in the Time Spent column.

To change the displayed period, click on Week, then select Day or Month in the dropdown menu. Use the**(left arrow) and**(right arrow) buttons next to it to view previous or upcoming timesheets.

Click Today to return to the current day.

Tip

 Timesheets displayed in italics are suggested entries. They represent projects for which the user has not yet logged time during the selected period, but may need to, based on task assignments, deadlines, and historical timesheet data.

Hover your mouse over a cell in the grid and click the**(fa-search) icon to view and edit the entry’s details, including the Date,Project,Task,Description,Sales Order Item(if the project is billable), and Time Spent.

### Daily totals[](#daily-totals)

At the bottom of each column, the logged time is color-coded based on the[ Working Hours defined for the employee](../hr/employees/new_employee.html#employees-schedule):

- 

**Green**: Logged time matches the expected amount exactly.

- 

**Brown**: Logged time exceeds the expected amount.

- 

**Red**: Logged time is less than the expected amount.

Tip

 Hover over the purple section below the bottom line to view the overtime/undertime recorded for that specific day.

### Period totals[](#period-totals)

The value in the color-coded cell at the bottom of the Time Spent column represents the total time logged for the period:

- 

**Green**: Total time matches the expected amount for the period exactly.

- 

**Orange**: Total time exceeds the expected amount for the period.

- 

**Red**: Total time is less than the expected amount for the period.

## Logging timesheets[](#logging-timesheets)

Odoo offers multiple ways to log timesheets:

- 

[Using the timer](#timesheets-timesheets-timer)

- 

[Manually](#timesheets-timesheets-log-manually)

- 

[From Project tasks and Helpdesk tickets](#timesheets-timesheets-project-helpdesk)

### Using the timer[](#using-the-timer)

To record the time spent on a project in real time, follow these steps:

- 

Go to the Timesheets app.

- 

Click Start to launch the timer.

- 

By default, the project most frequently used in the last five timesheet entries is automatically selected. To log time for another project, type or select it in the Project field.

- 

Optionally, select a Task in the project and Describe your activity.

- 

Click Stop to stop the timer. The time spent is automatically added to the chosen timesheet.

Tip

- 

 You can also press** Enter** to start and stop the timer.

- 

To edit an entry, click the relevant cell in the grid and modify the time.

Alternatively, locate the project you want to log time for in the grid and click or press the letter displayed next to it on the keyboard to start the timer. Click or press the letter again to stop it. To add time in 15-minute increments, press Shift + [letter].

### Manually[](#manually)

To log time manually, click the cell corresponding to the relevant project and day in the grid, then enter the time spent.

If the project is not visible in the grid, click Add a line. In the popup, select the Project, change the Date if needed, and enter the Time spent. Optionally,Describe your activity and select a specific Task. For timesheets linked to billable projects, include a Sales Order Item so the logged time can be invoiced to the customer.

Click Save when finished.

### From Project tasks and Helpdesk tickets[](#from-project-tasks-and-helpdesk-tickets)

Timesheets can also be logged directly within the Project and Helpdesk apps. To do so, access the relevant task or ticket, then:

- 

Either click the Start button to start recording time on the task, then click Stop to stop the timer. In the popup, edit the Time Spent if needed, then Describe your activity and click Log Time to record the entry or Resume Timer to continue tracking time on the task or ticket.

- 

Or go to the Timesheets tab, click Add a line, and[ fill in the fields](#timesheets-timesheets-log-manually).

See also

[ Odoo Tutorials: Project and Timesheets](https://www.odoo.com/slides/project-and-timesheets-21)

- [Timesheet billing rates and leaderboard](timesheets/billing_rates.html)
- [Time off entries](timesheets/time_off.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/timesheets.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](timesheets/billing_rates.html)|
- [previous](project/tasks/task_dependencies.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Services](../services.html)»
- [Timesheets]()