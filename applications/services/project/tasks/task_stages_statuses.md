> Source: https://www.odoo.com/documentation/19.0/applications/services/project/tasks/task_stages_statuses.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/project/tasks/task_stages_statuses.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/project/tasks/task_stages_statuses.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/project/tasks/task_stages_statuses.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/project/tasks/task_stages_statuses.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/project/tasks/task_stages_statuses.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/project/tasks/task_stages_statuses.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/project/tasks/task_stages_statuses.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/project/tasks/task_stages_statuses.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/project/tasks/task_stages_statuses.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/project/tasks/task_stages_statuses.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/project/tasks/task_stages_statuses.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/project/tasks/task_stages_statuses.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/project/tasks/task_stages_statuses.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/project/tasks/task_stages_statuses.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/project/tasks/task_stages_statuses.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/project/tasks/task_stages_statuses.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/project/tasks/task_stages_statuses.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/project/tasks/task_stages_statuses.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/project/tasks/task_stages_statuses.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/project/tasks/task_stages_statuses.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](task_creation.html)|
- [previous](../tasks.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Project](../../project.html)»
- [Task management](../tasks.html)»
- [Task stages and statuses]()

# Task stages and statuses[](#task-stages-and-statuses)

## Task stages[](#task-stages)

Task stages are displayed as columns in the project’s Kanban view, and allow you to update the progress of its tasks with a drag-and-drop. In most projects, the stages will be akin to** New**,**In progress**,**Backlog**, etc.

By default, task stages are project-specific but can be shared across multiple projects that follow the same workflow.

### Creating task stages[](#creating-task-stages)

Odoo Project doesn’t provide default stages but instead allows you to create custom stages tailored to your specific business needs. You are prompted to do so immediately after[ creating a new project](../project_management.html#project-management-configuration).

To create a stage, type its name into the Stage…field, then click Add.

Tip

 Click See examples to find ideas for stage names applicable to your line of business.

### Editing task stages[](#editing-task-stages)

To edit the task stage, click the**(cog) icon next to its name. From there, click one of the following:

- 

Fold: to hide the task stage and all of the tasks in this stage from the Kanban view.

- 

Edit:

  - 

Name: to change the name of the stage.

  - 

SMS/Email Template: to automatically send an email or SMS notification to the customer when a task reaches this stage.

  - 

Folded in Kanban: to hide the task stage and all of the tasks in this stage from the Kanban view.

  - 

Projects: to share this task stage between several projects.

  - 

Automations: to create[ custom rules that trigger automatic actions](../../../studio/automated_actions.html)(e.g., creating activities, adding followers, or sending webhook notifications). Note that this will activate Studio in your database, which may impact your pricing plan.

- 

Delete: to delete this stage.

- 

Archive/Unarchive all: to archive or unarchive all of the tasks in this stage.

## Task statuses[](#task-statuses)

Task statuses are used to track the status of tasks within the Kanban stage, as well as to close the task when it’s done or canceled. Unlike Kanban stages, they cannot be customized; five task statuses exist in Odoo and are used as follows:

- 

In Progress: this is the default state of all tasks, meaning that work required for the task to move to the next Kanban stage is ongoing.

- 

Changes Requested: to highlight that changes, either requested by the customer or internally, are needed before the task is moved to the next Kanban stage.

- 

Approved: to highlight that the task is ready to be moved to the next stage.

- 

Canceled: to cancel the task.

- 

Done: to close the task once it’s been completed.

Note

- 

 The Changes Requested and Approved task statuses are cleared as soon as the task is moved to another Kanban stage. The task status reverts to the default In Progress status so that Changes Requested or Approved status can be applied again once the necessary work has been completed in this Kanban stage.

- 

The Done and Canceled statuses are independent from the Kanban stage. Once a task is marked as Done or Canceled, it is closed. If needed, it can be reopened by changing its status.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/project/tasks/task_stages_statuses.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](task_creation.html)|
- [previous](../tasks.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Project](../../project.html)»
- [Task management](../tasks.html)»
- [Task stages and statuses]()