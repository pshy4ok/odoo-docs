> Source: https://www.odoo.com/documentation/19.0/applications/services/project/project_management.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/project/project_management.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/project/project_management.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/project/project_management.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/project/project_management.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/project/project_management.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/project/project_management.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/project/project_management.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/project/project_management.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/project/project_management.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/project/project_management.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/project/project_management.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/project/project_management.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/project/project_management.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/project/project_management.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/project/project_management.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/project/project_management.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/project/project_management.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/project/project_management.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/project/project_management.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/project/project_management.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](project_management/project_dashboard.html)|
- [previous](../project.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Project](../project.html)»
- [Project management]()

# Project management[](#project-management)

Odoo Project uses the** Kanban** project management system. This means all projects are broken down into tasks, which are categorized on a whiteboard according to what production phase they are in.

Did you know?

The word** Kanban** comes from Japanese and refers to the “visual board” management method.

## Configuration[](#configuration)

Open the** Project** app and click Create to start a new project. Enter a Name for your project and click Create Project.

You can customize your existing** projects** from the dashboard by clicking the drop-down toggle button (⋮) on your project’s** card**.

This enables a new menu divided into four parts:

- 

View: see an overview of your project’s components, such as its Tasks,Milestones and Project Updates. Depending on which apps you have activated, more options may be available, such as Documents. All uploaded files can be found under this menu, as well as in the** Documents** app, under Projects;

- 

Reporting: analyze your project’s progress and profitability through graphics and statistics;

- 

**Color**: make a line of color appear on the left side of the card so that your project is more recognizable;

- 

Settings: you can change the following:

  - 

the Name of the project;

  - 

the Name of the tasks found under that project;

  - 

the Customer for whom the project is intended;

  - 

the Tags used for filtering;

  - 

the Company responsible for the project;

  - 

the employee designated as Project Manager;

  - 

the Planned Date of the project;

  - 

the total Allocated Hours for that project.

Additionally, you can mark the project as Favorite, allowing you to find it using the My Favorites filter on the Kanban view;

See also

[ Odoo Tutorials: Customize projects](https://www.odoo.com/slides/slide/customize-projects-3615?fullscreen=1)

Further settings are available under the Settings tab. Most of them are* only* available depending on the activated apps.

### Visibility and collaboration[](#visibility-and-collaboration)

Odoo allows you to set visibility settings for each project, enabling you to make your project available to everyone in your organization or restrict access to certain internal or external users.

To do so, go to the project’s Settings tab and choose the desired Visibility option:

- 

Invited internal users (private): Only users following the project and users with the Project Administrator[ access right](../../general/users/access_rights.html)can access the project and its tasks.

- 

All internal users: All internal users can access the project and all of its tasks.

- 

Invited portal users and all internal users (public): All internal users can access the project and all of its tasks. When following a project,[portal users](../../general/users/user_portals.html)only have access to the specific tasks they are following. This option is selected by default.

### Inviting external users[](#inviting-external-users)

To invite external users, make sure that Invited portal users and all internal users (public)is selected, then click Share Project at the top of the project’s settings. The following options are available:

- 

Copy and share the Public Link displayed at the top of the pop-up window. Anyone with this link can access the project in read mode.

- 

Or click Add a line, select a Collaborator, choose the Access Mode, and check the box to send an invitation to their email address.

There are three types of Access Mode for collaborators:

  - 

Read: Collaborators can view tasks but cannot edit them.

  - 

Edit with limited access: Collaborators can view and edit the tasks they follow.

  - 

Edit: Collaborators can view and edit all tasks.

To revoke an invited collaborator’s access, click Share Project at the top of the project’s settings, then click the**(trash)icon.

Note

 Internal users without access to the project can still access a task if the URL has been shared with them. For projects set as Invited internal users (private), they must also be a follower of the task.

## Scheduling activities[](#scheduling-activities)

You can schedule** activities**(ex.Call,Meeting, etc.) per project by clicking on the** clock** icon on a project. Doing so opens a list with already scheduled activities and allows planning** new** activities by clicking+ Schedule an activity. On the pop-up window, select the Activity Type, enter a Summary for that activity, a Due Date, and assign it to an employee. According to the Activity Type, you may have** additional options** available.

Note

 If an activity is** already** scheduled, the icon may change to a** phone**,**group of people**, or other.

## Top bar[](#top-bar)

In project management, reviewing the various records and documents related to a project is often necessary. Odoo Project’s** top bar** provides quick access to these essential resources. You can customize each project’s top bar to match its specific needs.

To set up the top bar for a project, go to the Project app, click the project’s card, then click the top bar**(sliders)button. In the bar that appears above the search bar, click the**(sliders)button to select the records you want to display, such as timesheets, sales orders, invoices, documents, dashboards, etc.

You can then click the buttons to access the related records without leaving the Project app. To return to your project tasks’ Kanban view, click the Tasks button in the top bar.

### Custom top bar buttons[](#custom-top-bar-buttons)

You can also create your own buttons to access more specific views:

- 

Click an existing top bar button to access the view.

- 

Customize the view with keywords, filters, and grouping options using the search bar.

- 

Click the**(sliders)button in the top bar and select Save View.

- 

Edit the default button name if necessary, then enable Shared if you want to share the button with other users.

- [Project dashboard](project_management/project_dashboard.html)
- [Project profitability](project_management/project_profitability.html)
- [Project milestones](project_management/project_milestones.html)
- [Project templates](project_management/project_templates.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/project/project_management.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](project_management/project_dashboard.html)|
- [previous](../project.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Project](../project.html)»
- [Project management]()