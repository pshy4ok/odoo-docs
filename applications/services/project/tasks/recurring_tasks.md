> Source: https://www.odoo.com/documentation/19.0/applications/services/project/tasks/recurring_tasks.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/project/tasks/recurring_tasks.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/project/tasks/recurring_tasks.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/project/tasks/recurring_tasks.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/project/tasks/recurring_tasks.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/project/tasks/recurring_tasks.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/project/tasks/recurring_tasks.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/project/tasks/recurring_tasks.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/project/tasks/recurring_tasks.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/project/tasks/recurring_tasks.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/project/tasks/recurring_tasks.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/project/tasks/recurring_tasks.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/project/tasks/recurring_tasks.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/project/tasks/recurring_tasks.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/project/tasks/recurring_tasks.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/project/tasks/recurring_tasks.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/project/tasks/recurring_tasks.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/project/tasks/recurring_tasks.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/project/tasks/recurring_tasks.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/project/tasks/recurring_tasks.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/project/tasks/recurring_tasks.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](sub-tasks.html)|
- [previous](task_creation.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Project](../../project.html)»
- [Task management](../tasks.html)»
- [Recurring tasks]()

# Recurring tasks[](#recurring-tasks)

When handling a project, the same task often needs to be performed several times: for example, weekly meetings or status reports. The** recurring tasks** feature allows you to automate the creation of those tasks.

See also

[ Odoo Tutorials: Recurring tasks](https://www.odoo.com/slides/slide/recurring-tasks-6958)

## Configuration[](#configuration)

To use task dependencies in a project, go to Project, click the**(vertical ellipsis) icon on one of your projects, and click on Settings. Click on the Settings tab, look for Tasks Management and make sure Recurring Tasks is enabled.

### Set up task recurrence[](#set-up-task-recurrence)

In an existing task, click the**(Recurrent) button next to the Deadline field. Then, configure the Repeat Every field according to your needs.

A new task in recurrence will be created once the status of the previous task is set to Done or Canceled.

The new task is created on the project dashboard with the following configuration:

- 

Stage: is set to the first stage of the project dashboard (New or equivalent);

- 

Name,Description,Project,Assignees,Customer,Tags: are copied from the original task;

- 

Deadline: is updated based on the Repeat Every field (e.g., if the task is set to repeat once a week, 7 days will be added to the deadline);

- 

Milestones,Timesheets,Chatter,Activities,Subtasks: are** not** copied from the original task.

Once a recurrence is configured, a** smart button** on the task displays the total number of existing recurrences.

### Edit or stop task recurrence[](#edit-or-stop-task-recurrence)

**To edit** the recurrence, open the last task in recurrence. Any changes made on the task will be applied to the tasks that will be created in the future.

**To stop** the recurrence, open the last task in recurrence and press the Recurrent button next to the Planned date.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/project/tasks/recurring_tasks.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](sub-tasks.html)|
- [previous](task_creation.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Project](../../project.html)»
- [Task management](../tasks.html)»
- [Recurring tasks]()