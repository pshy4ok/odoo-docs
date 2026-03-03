> Source: https://www.odoo.com/documentation/19.0/applications/services/project/project_management/project_dashboard.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/project/project_management/project_dashboard.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/project/project_management/project_dashboard.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/project/project_management/project_dashboard.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/project/project_management/project_dashboard.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/project/project_management/project_dashboard.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/project/project_management/project_dashboard.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/project/project_management/project_dashboard.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/project/project_management/project_dashboard.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/project/project_management/project_dashboard.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/project/project_management/project_dashboard.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/project/project_management/project_dashboard.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/project/project_management/project_dashboard.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/project/project_management/project_dashboard.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/project/project_management/project_dashboard.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/project/project_management/project_dashboard.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/project/project_management/project_dashboard.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/project/project_management/project_dashboard.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/project/project_management/project_dashboard.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/project/project_management/project_dashboard.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/project/project_management/project_dashboard.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](project_profitability.html)|
- [previous](../project_management.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Project](../../project.html)»
- [Project management](../project_management.html)»
- [Project dashboard]()

# Project dashboard[](#project-dashboard)

The project dashboard allows you to get a comprehensive overview of your project’s status. It displays information such as the total number of tasks, timesheets, and planned hours linked to the project, as well as detailed information about project milestones and its costs and revenues. Within the project dashboard, you can create Project updates, which allow you to take a snapshot of the project’s status at a certain point in time. As such, it is a crucial tool for effective project management and ensuring that your project stays on track.

## Using the project dashboard[](#using-the-project-dashboard)

To access the project dashboard, open the** Project** app and navigate to the applicable project. Click the**(sliders) icon to add Dashboard to the project’s[ top bar](../project_management.html#project-project-management-top-bar).

Tip

 You can also access the project dashboard by hovering over the desired project’s card, clicking the**(vertical ellipsis), and selecting Dashboard.

The left side of the dashboard displays a list of existing[ project updates](#project-project-dashboard-updates), and the right side provides[ detailed information about records linked to the project](#project-project-dashboard-smart-buttons), as well as[ milestones](#project-project-dashboard-milestones),[profitability](#project-project-dashboard-profitability), and[ budgets](#project-project-dashboard-budgets).

Note

 The information displayed on the project dashboard varies depending on the applications installed on your database. For example, you will not see information about** Timesheets**,**Planning**, or** Purchase Orders** if the corresponding applications are not installed.

### Totals smart buttons[](#totals-smart-buttons)

The following smart buttons are displayed on the top right of the project dashboard:

- 

Tasks: the number of completed (i.e.,Done or Canceled[ tasks](../tasks/task_stages_statuses.html#project-tasks-task-stages-statuses-statuses)) and all tasks, in format completed/all, as well as the entire project’s completion percentage estimation.

- 

Timesheets: the number of hours or days (depending on the** Timesheets** app configuration) allocated in the project’s** settings**. This includes all[ timesheets](../../timesheets.html), whether or not they have been validated.

- 

Planned: the number of hours that have been planned for shifts in the** Planning** app. This includes all[ planned shifts](../../planning.html), including past shifts and shifts that have not yet been published.

- 

Documents: number of[ documents](../../../productivity/documents.html)in the project’s workspace.

- 

Burndown Chart: click the smart button to access a[ report](../../../essentials/reporting.html)on the status of the project’s tasks over time.

- 

Timesheets and Planning: click the smart button to access a[ report](../../../essentials/reporting.html)on the project’s timesheets and shifts. This allows you to easily compare planned and effective hours of work on the project.

- 

**Additional fields**, such as Sales Orders,Sales Order Items,Purchase Orders, and more, represent the number of records linked to the project.

Tip

 Use the project dashboard smart buttons to update the project records easily. Click Timesheets to validate timesheets,Planned to create project planning,Documents to view and validate documents, etc.

### Milestones[](#milestones)

This section is only visible if[ milestones](project_milestones.html)have been enabled in the project you’re browsing: go to Project, click the**(vertical ellipsis) icon on one of your projects, and click on Settings. Click on the Settings tab, look for Tasks Management and make sure Milestones is enabled.

In a project’s Dashboard, click Add Milestone to create a new milestone. Click a milestone in the checklist to edit it, enable its checkbox to mark it as completed, or click the**(trash) icon to remove it.

The milestones are displayed in red if they’re past their deadline, or in green if they are ready to be marked as reached (i.e. tasks linked to the milestone that have been marked with done or canceled[ status](../tasks/task_stages_statuses.html#project-tasks-task-stages-statuses-statuses)).

### Profitability[](#profitability)

The[ profitability dashboard](project_profitability.html)provides a breakdown of project costs and revenues, which are impacted by all records linked to the project and its[ Analytic account](../../../finance/accounting/reporting/analytic_accounting.html).

Note

 The profitability report is only displayed for billable projects.

### Budgets[](#budgets)

If a budget has been set for the project, its status and related details are displayed in this section. Click Add Budget to create a new budget for the project.

Note

[ Budgets](../../../finance/accounting/reporting/budget.html)must be enabled in your database’s** Accounting** application in order for this section to be displayed.

## Project updates[](#project-updates)

Project updates allow you to take a snapshot of the project’s overall status at a given point in time, for example, during a periodic (weekly, bi-weekly, or monthly) review. This allows you to compare specific data points, note any aspects of the project that need improvement, and estimate if the project is on or off track.

To create a new project update, go to the project dashboard, click New, and fill in the following fields:

- 

Status: Choose between On Track,At Risk,Off Track,On Hold, and Done. Once the status is set, a color-coded dot is displayed on the project’s Kanban card, allowing the project manager to easily identify which projects need attention.

- 

Progress: Manually input the completion percentage based on the project’s progress.

- 

Date and Author: These fields are automatically filled in with appropriate information based on the user who created the update and the current date.

- 

Description: Use this rich-text field to gather notes. Depending on the project configuration (e.g., if the project is billable), this field may be pre-filled with current information on aspects such as profitability, budget, milestones, etc.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/project/project_management/project_dashboard.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](project_profitability.html)|
- [previous](../project_management.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Project](../../project.html)»
- [Project management](../project_management.html)»
- [Project dashboard]()