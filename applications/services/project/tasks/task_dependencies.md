> Source: https://www.odoo.com/documentation/19.0/applications/services/project/tasks/task_dependencies.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/project/tasks/task_dependencies.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/project/tasks/task_dependencies.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/project/tasks/task_dependencies.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/project/tasks/task_dependencies.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/project/tasks/task_dependencies.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/project/tasks/task_dependencies.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/project/tasks/task_dependencies.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/project/tasks/task_dependencies.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/project/tasks/task_dependencies.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/project/tasks/task_dependencies.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/project/tasks/task_dependencies.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/project/tasks/task_dependencies.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/project/tasks/task_dependencies.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/project/tasks/task_dependencies.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/project/tasks/task_dependencies.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/project/tasks/task_dependencies.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/project/tasks/task_dependencies.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/project/tasks/task_dependencies.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/project/tasks/task_dependencies.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/project/tasks/task_dependencies.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../timesheets.html)|
- [previous](sub-tasks.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Project](../../project.html)»
- [Task management](../tasks.html)»
- [Task dependencies]()

# Task dependencies[](#task-dependencies)

Odoo Project allows you to break down projects into tasks and establish relationships between those tasks to determine the order in which they are executed. Task dependencies ensure that certain tasks begin only after the preceding tasks are completed.

To use task dependencies in a project, go to Project, click the**(vertical ellipsis) icon on one of your projects, and click on Settings. Click on the Settings. Click on the Settings tab, look for Tasks Management and make sure Task Dependencies is enabled.

## Set task dependencies[](#set-task-dependencies)

Task dependencies can be created from the task form or the project’s Gantt view by linking the successor task (i.e., the task blocked by other tasks) to its predecessor task(s) (i.e., the tasks blocking the successor task).

To create task dependencies from the task form, access the desired task and, in the Blocked by tab, click Add a line. Click View to access the predecessor task. To access the successor tasks from the predecessor task, click the Blocked Tasks smart button.

To create a task dependency from the Gantt view, hover your mouse over the predecessor task, then click one of the dots that appear around it. Drag and drop the dot onto the successor task. An arrow appears, indicating the dependency from the predecessor task to the successor.

Odoo automatically manages task progress based on their dependency. Successor tasks are assigned the Waiting status and cannot be moved to In Progress until their predecessor task(s) are marked as Approved,Cancelled, or Done.

## Remove dependencies[](#remove-dependencies)

To remove a task dependency, proceed as follows:

- 

From the task form, go to the** Blocked by** tab and click the**(times) button.

- 

From the Gantt view, click the red**(times) button that appears at the center of the arrow when you hover your mouse over it.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/project/tasks/task_dependencies.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../timesheets.html)|
- [previous](sub-tasks.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Project](../../project.html)»
- [Task management](../tasks.html)»
- [Task dependencies]()