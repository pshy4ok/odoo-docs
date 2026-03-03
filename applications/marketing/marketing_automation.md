> Source: https://www.odoo.com/documentation/19.0/applications/marketing/marketing_automation.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/marketing/marketing_automation.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/marketing/marketing_automation.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/marketing/marketing_automation.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/marketing/marketing_automation.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/marketing/marketing_automation.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/marketing/marketing_automation.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/marketing/marketing_automation.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/marketing/marketing_automation.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/marketing/marketing_automation.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/marketing/marketing_automation.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/marketing/marketing_automation.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/marketing/marketing_automation.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/marketing/marketing_automation.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/marketing/marketing_automation.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/marketing/marketing_automation.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/marketing/marketing_automation.html)

- [Master](https://www.odoo.com/documentation/master/applications/marketing/marketing_automation.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/marketing/marketing_automation.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/marketing/marketing_automation.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/marketing/marketing_automation.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](marketing_automation/target_audience.html)|
- [previous](email_marketing/analyze_metrics.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Marketing](../marketing.html)»
- [Marketing Automation]()

# Marketing Automation[](#marketing-automation)

Use the Odoo** Marketing Automation** application to create dynamic campaigns with actions that automatically occur within a defined duration, such as sending a series of timed mass emails or engaging with leads based on their interactions with marketing campaigns.

While the application is designed to be user-friendly for creating, launching, and reviewing marketing campaigns, it also provides advanced features to automate repetitive tasks throughout the database.

Get started by creating a[ new campaign from scratch](#marketing-automation-campaigns)or start with a[ campaign template](#marketing-automation-campaign-templates).

See also

- 

[ Odoo Tutorials: Marketing](https://www.odoo.com/slides/marketing-27)

- 

[Magic Sheet - Marketing Automation [PDF]](https://drive.google.com/drive/folders/1MMMGcYIG1tm160jC2JaXVc_D5b6x3cJd)
[

#### Audience targeting

 Configure the target audience for a campaign.
](marketing_automation/target_audience.html)[

#### Workflow activities

 Define the activities that occur within a campaign.
](marketing_automation/workflow_activities.html)[

#### Testing/running campaigns

 Launch a test or run a campaign.
](marketing_automation/testing_running.html)[

#### Campaign metrics

 Review the metrics of a campaign.
](marketing_automation/understanding_metrics.html)

## Configuration[](#configuration)

To begin, make sure the** Marketing Automation** application is[ installed](../general/apps_modules.html#general-install).

Important

 Installing the** Marketing Automation** application also installs the[ Email Marketing](email_marketing.html)app, as most features of Odoo** Marketing Automation** are dependent on that specific application.

Additionally, install the[ CRM](../sales/crm.html)and[ SMS Marketing](sms_marketing.html)applications to access* all* of the features available in** Marketing Automation**.

The following documentation assumes that all three of these dependent applications are installed on the database.

## Campaigns[](#campaigns)

A* campaign* refers to a workflow of activities that are automatically executed to a target audience, based on predefined filters, triggers, and durations of activities.

A new campaign can be created from scratch or from a[ template](#marketing-automation-campaign-templates).

To create a campaign, navigate to the Marketing Automation application and click the New button to reveal a new campaign form.

### Campaign templates[](#campaign-templates)

Odoo provides six campaign templates to help users get started. The campaign template cards** only** display when there are no existing campaigns in the database. Once a campaign has been created, the template cards on the* Campaigns* dashboard are replaced with a Kanban view of the existing campaigns.

To get started with a template, navigate to the Marketing Automation application, from the main Odoo dashboard, to open the Campaigns dashboard, which displays six[ campaign template](marketing_automation/campaign_templates.html)cards:

- **Tag Hot Contacts
 Send a welcome email to contacts and tag them if they click it.

- **Welcome Flow
 Send a welcome email to new subscribers, remove the address that bounced.

- **[Double Opt-in](marketing_automation/campaign_templates/double_optin.html)
Send an email to new recipients to confirm their consent.

- **Commercial prospection
 Send a free catalog and follow-up according to reactions.

- **Schedule Calls
 If a lead is created for existing contact, schedule a call with their salesperson.

- **Prioritize Hot leads
 Send an email to new leads and assign them a high priority if they open it.

These templates are designed to be used as starting points for creating new campaigns. Click one of the template cards to open the campaign form.

Tip

 To display the campaign template cards again after a campaign has been created, type the name of a campaign that does** not** exist in the database into the search bar, then press Enter.

For example, searching for` empty` displays the campaign template cards again, as long as there is not a campaign with the name “empty” in the database.

## Targets and filters[](#targets-and-filters)

On the campaign form, the Target and Filter section, also referred to as the domain, contains the fields used to define the target audience for the campaign’s reach (i.e., the unique contact records in the database).

The target audience specifies the type of records available for use in the campaign, such as* Lead/Opportunity*,*Event Registration*,*Contact*, and more.

### Records[](#records)

The contacts in the system that fit the specified criteria for a campaign are referred to as* records*.

The number of records that are displayed next to the campaign Filter represent the total number of records the campaign is targeting.

### Participants[](#participants)

The records that are engaged by the campaign are referred to as* participants*.

The number of participants engaged in a test run are shown in the* Tests* smart button, which displays on the top of the campaign form after a test has been run.

The number of participants engaged in a running, or stopped, campaign are shown in the* Participants* smart button at the top of the campaign form.

See also

[ Audience targeting](marketing_automation/target_audience.html)

## Workflow[](#workflow)

A* workflow* consists of an activity, many activities, or a sequence of activities organized in a campaign. A campaign’s workflow is defined in the Workflow section of the campaign form.

### Activities[](#activities)

*Activities* are the methods of communication or server actions, organized in a workflow, that are executed within a campaign. Once running, each activity displays the number of participants that are engaged by the activity as* Success* and* Rejected* counts.

To create one of the following activities, click Add new activity in the Workflow section of the campaign form:

- 

[Email](marketing_automation/workflow_activities.html#marketing-automation-email-activity-type): an email that is sent to the target audience.

- 

[Server action](marketing_automation/workflow_activities.html#marketing-automation-sa-activity-type): an internal action within the database that is executed.

- 

[SMS](marketing_automation/workflow_activities.html#marketing-automation-sms-activity-type): a text message that is sent to the target audience.

See also

[ Campaign workflow activities](marketing_automation/workflow_activities.html)

## Testing and running[](#testing-and-running)

Once a campaign has been created, it can be tested to ensure the workflow is functioning as expected, to check for errors, and correct any mistakes before it reaches its target audience.

After testing, the campaign can be launched to start engaging the target audience. The campaign can also be launched* without* testing, if the user is confident in the workflow.

See also

[ Testing/running campaigns](marketing_automation/testing_running.html)

## Reporting[](#reporting)

A range of reporting metrics are available to measure the success of each campaign. Navigate to Marketing Automation app ‣ Reporting to access the following menu options:

- 

Link Tracker: displays the metrics of links to track the number of clicks.

- 

Traces: displays the results of all activities from all campaigns.

- 

Participants: displays an overview of the participants of all campaigns.

Additionally, each activity within the workflow of a campaign displays its engagement metrics.

See also

[ Campaign metrics](marketing_automation/understanding_metrics.html)

- [Audience targeting](marketing_automation/target_audience.html)
- [Campaign workflow activities](marketing_automation/workflow_activities.html)
- [Testing/running campaigns](marketing_automation/testing_running.html)
- [Campaign metrics](marketing_automation/understanding_metrics.html)
- [Campaign templates](#)
  - [Double Opt-in](marketing_automation/campaign_templates/double_optin.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/marketing/marketing_automation.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](marketing_automation/target_audience.html)|
- [previous](email_marketing/analyze_metrics.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Marketing](../marketing.html)»
- [Marketing Automation]()