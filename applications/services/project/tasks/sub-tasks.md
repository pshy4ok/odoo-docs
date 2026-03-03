> Source: https://www.odoo.com/documentation/19.0/applications/services/project/tasks/sub-tasks.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/project/tasks/sub-tasks.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/project/tasks/sub-tasks.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/project/tasks/sub-tasks.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/project/tasks/sub-tasks.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/project/tasks/sub-tasks.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/project/tasks/sub-tasks.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/project/tasks/sub-tasks.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/project/tasks/sub-tasks.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/project/tasks/sub-tasks.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/project/tasks/sub-tasks.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/project/tasks/sub-tasks.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/project/tasks/sub-tasks.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/project/tasks/sub-tasks.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/project/tasks/sub-tasks.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/project/tasks/sub-tasks.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/project/tasks/sub-tasks.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/project/tasks/sub-tasks.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/project/tasks/sub-tasks.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/project/tasks/sub-tasks.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/project/tasks/sub-tasks.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](task_dependencies.html)|
- [previous](recurring_tasks.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Project](../../project.html)»
- [Task management](../tasks.html)»
- [Sub-tasks]()

# Sub-tasks[](#sub-tasks)

When handling project tasks, you can often benefit from splitting the workload into smaller** sub-tasks**, making it easier to track progress and manage the work.

Odoo’s sub-task feature is particularly useful in some of the following cases:

- 

The task workload is too big to handle in one record.

- 

There’s a clear sequence of steps to follow.

- 

Some parts of the workload fall under the scope of different projects and/or assignees.

The original task to which sub-tasks are linked is referred to as the** parent task**. The sub-tasks of the parent task are known as** child tasks**.

## Creating sub-tasks[](#creating-sub-tasks)

To create a sub-task:

- 

Open the Project app, then go into your desired project.

- 

Click the task where you want to add the sub-task, then click the Sub-tasks tab.

- 

Click Add a line, then fill in the Title.

- 

Click the**(save) icon to save the task manually.

Tip

 You can edit several fields of a sub-task directly from the parent task’s sub-task tab without opening the individual sub-task. By default, those are:Title,Priority,Status, and Assignees. Use the**(sliders) icon to add or remove fields.

Once the new sub-task is created, the following changes occur in the parent task:

- 

A** smart button** displays the total number of sub-tasks, as well as the number of closed (**done** or** canceled**) sub-tasks. Click the smart button to access the list of the sub-tasks.

- 

The Allocated time displays the amount of time allocated to the parent task, as well as time allocated to the sub-tasks. This can be used to ensure that the time allocated to sub-tasks does not exceed time allocated to the parent task.

- 

The Timesheets tab includes a breakdown of time spent on the parent task as well as sub-tasks.

Click View to open the sub-task you created. The sub-task form is identical to the[ task form](task_creation.html#task-creation-task-configuration).

Tip

- 

 A** smart button** allows to navigate back to the Parent task.

- 

The Sub-tasks tab allows for further creation of sub-tasks.

- 

Selecting a Project will trigger this sub-task to be displayed in the Kanban view of the selected project.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/project/tasks/sub-tasks.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](task_dependencies.html)|
- [previous](recurring_tasks.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Project](../../project.html)»
- [Task management](../tasks.html)»
- [Sub-tasks]()