> Source: https://www.odoo.com/documentation/19.0/applications/studio/automated_actions.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/studio/automated_actions.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/studio/automated_actions.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/studio/automated_actions.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/studio/automated_actions.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/studio/automated_actions.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/studio/automated_actions.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/studio/automated_actions.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/studio/automated_actions.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/studio/automated_actions.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/studio/automated_actions.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/studio/automated_actions.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/studio/automated_actions.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/studio/automated_actions.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/studio/automated_actions.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/studio/automated_actions.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/studio/automated_actions.html)

- [Master](https://www.odoo.com/documentation/master/applications/studio/automated_actions.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/studio/automated_actions.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/studio/automated_actions.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/studio/automated_actions.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](automated_actions/webhooks.html)|
- [previous](models_modules_apps.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Studio](../studio.html)»
- [Automation rules]()

# Automation rules[](#automation-rules)

Automation rules allow the execution of one or more predefined actions in response to a specific trigger, e.g., create an activity when a field is set to a specific value, or archive a record 7 days after its last update.

When creating an automation rule, it is possible to[ add conditions that must be met](#studio-automated-actions-conditions)for the automation rule to run, e.g., the opportunity must be assigned to a specific salesperson, or the state of the record must not be Draft.

To create an automation rule with** Odoo Studio**:

- 

[Open Studio](../studio.html#studio-access)and click Automations, then New.

- 

Give the automation rule a clear, meaningful name that identifies its purpose.

- 

Select the[ Trigger](#studio-automated-actions-trigger)and, if necessary, fill in the fields that appear on the screen based on the chosen trigger.

- 

Click[ Add an action](#studio-automated-actions-action)in the Actions To Do tab.

- 

Select the Type of action and complete the relevant fields based on the chosen action.

- 

Click Save & Close or, to define additional actions,Save & New.

Example

 To ensure follow-up on less satisfied clients, this automation rule creates an activity 3 months after a sales order is created for clients with a satisfaction percentage lower than 30%.

Tip

- 

 Use the Notes tab to document the purpose and functioning of automation rules. This makes rules easier to maintain and facilitates collaboration between users.

- 

To modify the[ model](models_modules_apps.html)targeted by the automation rule, switch models before clicking Automations in Studio, or[ activate developer mode](../general/developer_mode.html#developer-mode), create or edit an automation rule, and select the Model in the Automation Rules form.

- 

Automation rules can be created from any kanban stage by clicking the**(Settings)icon that appears when hovering over the kanban stage name, then selecting Automations. In this case, the Trigger is set to Stage is set to by default, but it can be changed if necessary.

## Trigger[](#trigger)

The Trigger is used to define what kind of event needs to occur for the automation rule to run. The available triggers depend on the[ model](models_modules_apps.html). Five trigger categories are available overall:

- 

[Values Updated](#studio-automated-actions-trigger-values-updated)

- 

[Email Events](#studio-automated-actions-trigger-email-events)

- 

[Timing Conditions](#studio-automated-actions-trigger-timing-conditions)

- 

[Custom](#studio-automated-actions-trigger-custom)

- 

[External](#studio-automated-actions-trigger-external)

### Adding conditions[](#adding-conditions)

Domain filters allow you to determine the records an automation rule should target or exclude. Efficient filtering enhances overall performance as it avoids unnecessary processing on records that are not impacted by the rule.

Tip

[ Activate developer mode](../general/developer_mode.html#developer-mode)before creating an automation rule to have the most flexibility in adding domain filters.

Depending on the trigger chosen, it is possible to define one or more conditions a record must meet* before* and/or* after* a trigger occurs.

- 

The Before Update Domain defines the conditions a record must meet* before* the trigger event occurs, e.g., the record must have` Type=Customer Invoice` and` Status=Posted`.

With developer mode activated, click Edit Domain, if available, then New Rule.

- 

The Apply on domain defines the conditions a record must meet* after* the trigger event occurs, e.g., the customer invoice must have` Payment Status=Partially Paid`.

With developer mode activated, click Edit Domain then New Rule.

Tip

 If developer mode is not activated, to define an Apply on domain, click** Add condition. Complete or delete the suggested condition. To add a condition, click New Rule.

When a[ trigger](#studio-automated-actions-trigger)occurs, e.g., the payment status of a posted customer invoice is updated, the automation rule checks the defined conditions and only executes the[ action](#studio-automated-actions-action)if the record matches those conditions.

Example

 If the automated action should be executed when an email address is set for the first time (in contrast to modifying an email address) on an existing contact that is an individual rather than a company, use` Email is not set` and` Is a Company is not set` as the Before Update Domain and` Email is set` as the Apply on domain.

Note

 The Before Update Domain is not checked upon the creation of a record.

### Values Updated[](#values-updated)

Trigger automated actions when specific changes happen in the database. The triggers available in this category depend on the model and are based on common changes, such as adding a specific tag (e.g., to a task) or setting a field’s value (e.g., setting the User field).

Select the trigger, then select a value if required.

### Email Events[](#email-events)

Trigger automated actions upon receiving or sending emails.

### Timing Conditions[](#timing-conditions)

Trigger automated actions at a point in time relative to a date field or to the creation or update of a record. The following triggers are available:

- 

Based on date field: The action is triggered a defined period of time* before or after* the date of the selected date field, e.g., 30 days before the contract end date.

- 

After creation: The action is triggered a defined period of time after a record is created and saved.

- 

After last update: The action is triggered a defined period of time after an existing record is edited and saved.

To configure a Timing Conditions trigger, with[ developer mode activated](../general/developer_mode.html#developer-mode):

- 

Select the appropriate Trigger from the Timing Conditions category. If you select the Based on date field trigger, select the relevant date field.

- 

Configure the Delay to determine the* execution date time* of the action(s). To do so, enter the number of Minutes,Hours,Days, or Months after which the action should be triggered. If you selected the Based on date field trigger, the action can be triggered After or Before the selected date field.

- 

Optionally,[add conditions](#studio-automated-actions-conditions)that the record must meet before and/or after the rule is triggered.

- 

Click** Save manually.

- 

Click** Scheduled action to open the Automation Rules: check and execute scheduled action.

Note

 This scheduled action checks for execution date times that have been reached since its previous run, and executes the related action(s), if relevant. By default, the scheduled action is set to Execute Every 4 hours, which is generally sufficient for delays such as 3 months after the order date or 7 days after the last update.

If any automation rule has a time-based trigger with a delay of less than the equivalent of 40 hours, e.g., 3 hours before the event start date time, the frequency of the scheduled action is automatically increased, e.g., to Execute Every 18 minutes. This allows the action to be executed closer to its scheduled execution date time.

- 

Click Run manually at the top left.

Warning

 This step is critical to prevent the rule from running retroactively on historical records. Running the scheduled action manually initializes the timestamp of its* last run* in the automation rule, which is a key element of the rule’s[ execution logic](#studio-automated-actions-trigger-timing-conditions-logic).

- 

Click the automation rule name in the breadcrumbs to return to the automation rule setup.

- 

Add the[ action(s) to be executed](#studio-automated-actions-action)then, when all actions have been defined, click** Save manually.

The action is executed the first time the Automation Rules: check and execute scheduled action runs after the execution date time is reached, and when the conditions are met.

#### Execution logic[](#execution-logic)

When using a time-based trigger, an action is only executed when the execution date time falls* between* the last run of the scheduled action and the current run (whether scheduled or run manually), i.e.:

**last run –> execution date and time –> current run**

 Note

 Running the Automation Rules: check and execute scheduled action manually does not necessarily result in a rule’s action being executed. When testing an automation rule with a time-based trigger, ensure that this sequence is true, then check if the action has been executed.

Example

 On the morning of October 15, you create an automation rule that triggers the sending of an email 30 days before the Contract end date; contracts end at 11:59 pm on their contract end date. During the creating of the rule, the Automation Rules: check and execute scheduled action was run manually at 11:00 am and is set to run every four hours thereafter.

This new automation rule will apply for contracts whose end date is at least 30 days* after* the creation of the rule, i.e., an end date of November 14 or later.

For a contract with an end date of November 14, the execution date time of the action is 11:59 pm on October 15. The action will therefore be executed the first time the Automation Rules: check and execute scheduled action runs after that date and time has passed, i.e.,:

- 

last run of the scheduled action: 11:00 pm on October 15

- 

 execution date time: 11:59 pm on October 15

- 

 current run of the scheduled action: 3:00 am on October 16

###  Custom[](#custom)

Trigger automated actions:

- 

On create: when a record is saved for the first time.

- 

On create and edit: when a record is saved for the first time and any subsequent time.

- 

On deletion: when a record is deleted.

- 

On UI change: when a field’s value is changed on the[ Form view](views.html#studio-views-general-form), even before the record is saved.

For the On create and edit and On UI change triggers, you** must** then select the field(s) to be used to trigger the automation rule in the When updating field.

Warning

 If no field is selected in the When updating field, the automated action may be executed multiple times per record.

Optionally, you can also define additional conditions to be met to trigger the automation rule in the Apply on field.

Note

 The On UI change trigger can only be used with the[ Execute Code](#studio-automated-actions-action-execute-code)action and only works when a modification is made manually. The action is not executed if the field is changed through another automation rule.

### External[](#external)

Trigger automated actions based on a specific event in an external system or application using a[ webhook](automated_actions/webhooks.html).

After the webhook is configured in Odoo, where the webhook’s URL is generated and the target record defined, it needs to be implemented in the external system.

Warning

 It is* highly recommended* to consult with a developer, solution architect, or another technical role when deciding to use webhooks and throughout the implementation process. If not properly configured, webhooks may disrupt the Odoo database and can take time to revert.

Note

 It is also possible to set up an automated action that[ sends data to a external system’s webhook](#studio-automated-actions-action-webhook)when an event occurs in your Odoo database.

See also

[ Webhook documentation](automated_actions/webhooks.html)

## Actions[](#actions)

Once you have defined the automation rule’s[ trigger](#studio-automated-actions-trigger), click Add an action in the Actions To Do tab to define the action(s) to be executed.

Tip

- 

 If no explicit name is entered, the name of the action will be automatically generated based on the action you define; the name can be updated at any time.

- 

You can define multiple actions for the same automation rule. By default, actions are executed in the order in which they were defined.

This means, for example, that if you define an Update record action and then a Send email action where the email references the field that was updated, the email uses the updated values. However, if the Send email action is defined before the Update record action, the email uses the values set* before* the record is updated.

To change the order of defined actions, click the**(drag handle)icon beside an action and drag it to the desired position.

### Update Record[](#update-record)

This action is used to update one of the record’s (related) fields. The following options are available:

- 

Update: updates the selected field with the specified value.

- 

Update with AI: updates the selected field dynamically based on the AI prompt provided. This option requires the** Odoo AI** app to be installed.

- 

Sequence: update the selected field with a defined sequence.

- 

Compute: updates the selected field dynamically using Python code.

To define the action:

- 

With the Update,Update with AI,Sequence or Compute option selected, as relevant, select or search for the field to be updated or computed. If needed, click the**(right arrow)next to the field name to access the list of related fields.

- 

Provide the relevant information based on the option selected.

#### Update[](#update)

Select or enter the updated value for the field.

If a[ many2many field](fields.html#studio-fields-relational-fields-many2many)is being updated, choose whether the field must be updated by Adding,Removing, or Setting it to the selected value or by Clearing it.

Example

 If you want the automated action to remove a tag from the customer record, set the Update field to Customer > Tags, select by Removing, then select the tag to be removed.

#### Update with AI[](#update-with-ai)

Enter a prompt to instruct Odoo AI how to update the field. Type`/`to open the AI prompt tools; use Field Selector to tell Odoo AI which related fields to check for context, and Records Selector to provide possible values for the updated field.

Example

 If you want the automation rule to update the Assignees field of a newly created task based on the employees’ expertise, you can write a prompt to instruct Odoo AI to check the Display Name field of the task for the context, then to assign the most suitable employee.

#### Sequence[](#sequence)

Select an existing sequence or, to create a new sequence:

- 

Click Search more, then click New.

- 

In the window that opens, enter the Name of the sequence.

- 

In the Sequence tab, configure the sequence:

  - 

Prefix: characters added* before* the next number in the sequence.

  - 

Suffix: characters added* after* the next number in the sequence.

  - 

Sequence Size: determines the number of digits in every number in the sequence. If needed, leading zeros are added before the number to achieve the indicated sequence size, e.g., for a sequence size of` 5`, the first number in the sequence is` 00001`.

  - 

Step: determines the increments between the numbers in the sequence.

  - 

Next Number: the next number that will be used in the sequence, without leading zeros.

Tip

  - 

 Use dynamic placeholders like`%(year)s` or`%(month)s` as a Prefix and/or Suffix to create sequences with elements like current year, month, etc. Possible placeholders are shown at the bottom of the window.

  - 

To use sub-sequences, e.g., to have the sequence restart each year or each month, enable Use subsequences per date_range, then Add a line for each date range and indicate the Next Number for the range.

- 

Click Save.

Example

 If you want the automated action to create a sequential customer reference each time a new customer is created, set the Sequence field to Reference, then, in the dropdown, click Search more. Click New to create a new sequence.

In the example, each new customer receives a sequential reference with the prefix`#-REF-%(year)s-`, where`%(year)s` is the current year including the century, and the suffix`/CL`, e.g.,`#-REF-2025-00001/CL`,`#-REF-2025-00002/CL`, etc.

#### Compute[](#compute)

Enter the code to be used for computing the field’s value.

Example

 If you want the automation rule to compute a custom[ datetime field](fields.html#studio-fields-simple-fields-date-time),Escalated on, when a task’s priority is set to` Very high`(three stars), you can define the trigger Priority is set to to` Very High` and define the Update Record action as follows:

### Create Record and Duplicate Record[](#create-record-and-duplicate-record)

These actions are used to create a new or duplicated record on any model.

To define the action:

- 

With Create Record or Duplicate Record selected as the Type of action, as relevant, select the required model in the Record to Create field; the field contains the current model by default.

- 

Specify a Name for the record, or, if the action duplicates a record, indicate the record being duplicated in the Duplicate from field.

- 

If the new or duplicated record is being created on another model, select a field in the Link Field field to link the record that triggered the creation of the new or duplicated record.

Tip

 The Link Field dropdown menu only contains[ one2many fields](fields.html#studio-fields-relational-fields-one2many)existing on the current model that are linked to a[ many2one field](fields.html#studio-fields-relational-fields-many2one)on the target model.

Example

 If you want the automation rule to duplicate a project, e.g. a project template with predefined tasks, when an opportunity is set to` Won`, add a custom` Related opportunity`[ many2one field](fields.html#studio-fields-relational-fields-many2one)field on the* Project* model and a custom` Related project`[ one2many field](fields.html#studio-fields-relational-fields-one2many)field on the* Lead* model, then provide the following details about the record being duplicated:

Tip

 You can create another automation rule with[ Update Record](#studio-automated-actions-action-update-record)actions to update the fields of the new or duplicated record if necessary. For example, you can use a Create Record action to create a new project task and then assign it to a specific user using an Update Record action.

### Create Activity[](#create-activity)

This action is used to schedule a new activity linked to the record.

To define the action:

- 

With Create Activity selected as the Type of action, select the appropriate Activity Type from the dropdown menu.

- 

Enter a Title.

- 

Indicate by when the activity should be completed by specifying a number of Days,Weeks, or Months in the Due Date In field.

- 

Select a User type:

  - 

To always assign the activity to the same user, select Specific User, then add the user in the Responsible field.

  - 

To target a user linked to the record dynamically, select Dynamic User (based on record). If needed, change the User Field by clicking on the placeholder field name then selecting or searching for the user field in the list that appears. Clicking the**(right arrow)next to the field name allows you to access related fields if needed.

- 

Optionally, add a Note to provide more information about the activity.

Example

 After a proposition is sent to a opportunity with a high expected revenue, you want to create an activity for the salesperson’s team leader to call the potential client to increase the chances of closing the deal.

To do so, set the Activity Type to Call and the User Type to Dynamic User (based on record). Click on the placeholder field and select Sales Team, then click the**(right arrow)and select Team Leader.

### Send Email and Send SMS[](#send-email-and-send-sms)

These actions are used to send an email or a text message to a contact linked to a specific record.

To define the action:

- 

With Send Email or Send SMS selected as the Type of action, as relevant, select or create an Email Template or SMS Template.

- 

In the Send Email As or Send SMS As field, choose how you want to send the email or text message.

For an email, select:

  - 

Email: to send the message as an email to the recipients of the Email Template.

  - 

Message: to post the message on the record and notify the record’s followers.

  - 

Note: to send the message as an internal note visible to internal users in the chatter.

For a text message, select:

  - 

SMS (without note): to send the message as a text message to the recipients of the SMS template.

  - 

SMS (with note): to send the message as a text message to the recipients of the SMS template and post it as an internal note in the chatter.

  - 

Note only: to only post the message as an internal note in the chatter.

### Send WhatsApp[](#send-whatsapp)

Important

 To automate the sending of WhatsApp messages, one or more[ WhatsApp templates](../productivity/whatsapp.html#productivity-whatsapp-templates)must be created.

This action is used to send a WhatsApp message to a contact linked to a specific record.

With Send WhatsApp selected as the Type of action, select the appropriate WhatsApp Template from the dropdown menu.

### Add Followers and Remove Followers[](#add-followers-and-remove-followers)

This action is used to subscribe/unsubscribe existing contacts as followers of the record.

With Add Followers or Remove Followers selected as the Type of action, as relevant, select a Followers Type:

- 

To always add/remove the same contact(s), select Specific Followers then select the contact(s) from the dropdown menu. Multiple contacts can be added/removed.

- 

To add/remove a contact linked to the record dynamically, select Dynamic Followers. If needed, change the Followers Field by clicking on the placeholder field name then selecting or searching for the partner field in the list that appears. Clicking the**(right arrow)next to the field name allows you to access related fields if needed.

Example

 To keep customers informed of progress on a project, this automated action adds the relevant customer as a follower when a project task is set to` In progress`.

### Execute Code[](#execute-code)

Important

 For automation rules that require the execution of[ custom code](#studio-automated-actions-action-execute-code), note that maintenance of custom code is not included in the* Standard* or* Custom* pricing plans and incurs[ additional fees](../../legal/terms/enterprise.html#charges-standard).

This action is used to execute Python code. You can write your code into the Code tab using the following variables:

- 

`env`: environment on which the action is triggered

- 

` model`: model of the record on which the action is triggered; is a void recordset

- 

` record`: record on which the action is triggered; may be void

- 

` records`: recordset of all records on which the action is triggered in multi-mode; this may be left empty

- 

` time`,`datetime`,`dateutil`,`timezone`: useful Python libraries

- 

` float_compare`: utility function to compare floats based on specific precision

- 

` log(message,level='info')`: logging function to record debug information in ir.logging table

- 

`_logger.info(message)`: logger to emit messages in server logs

- 

` UserError`: exception class for raising user-facing warning messages

- 

` Command`: x2many commands namespace

- 

` action={...}`: to return an action

 Tip

 The available variables are described both in the Code and Help tabs.

See also

[ Odoo’s ORM capabilities](../../developer/reference/backend/orm.html)

### Send Webhook Notification[](#send-webhook-notification)

This action is used to send a` POST` API request with the values of the selected Fields to the webhook URL specified in the URL field.

The Sample Payload provides a preview of the data included in the request using a random record’s data or dummy data if no record is available.

Note

 It is also possible to set up an automated action that[ uses a webhook to receive data from an external system](automated_actions/webhooks.html)when a predefined event occurs in that system.

### Multi Actions[](#multi-actions)

This action is used to trigger multiple actions (linked to the current model) at the same time.

To define the actions:

- 

With Multi Actions selected as the Type of action, click Add an action.

- 

In the Add: Child Actions pop-up:

  - 

select one or more existing actions and click Select; or

  - 

 click New, define the action to be executed, then click Save & Close or, to create additional actions,Save & New.

- 

Repeat as many times as needed.

- [Webhooks](automated_actions/webhooks.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/studio/automated_actions.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](automated_actions/webhooks.html)|
- [previous](models_modules_apps.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Studio](../studio.html)»
- [Automation rules]()