> Source: https://www.odoo.com/documentation/19.0/applications/essentials/stages.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/essentials/stages.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/essentials/stages.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/essentials/stages.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/essentials/stages.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/essentials/stages.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/essentials/stages.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/essentials/stages.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/essentials/stages.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/essentials/stages.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/essentials/stages.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/essentials/stages.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/essentials/stages.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/essentials/stages.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/essentials/stages.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/essentials/stages.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/essentials/stages.html)

- [Master](https://www.odoo.com/documentation/master/applications/essentials/stages.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/essentials/stages.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/essentials/stages.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/essentials/stages.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](activities.html)|
- [previous](../essentials.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Odoo essentials](../essentials.html)»
- [Stages]()

# Stages[](#stages)

*Stages* are used to organize an app’s pipeline and track the progress of configured items, from now on are referred to as cards.

In apps these cards represent specific items, for example, in the** Helpdesk** app, stages track tickets. Stages are customizable, and can be renamed to fit the needs of each team.

## Create or modify stages[](#create-or-modify-stages)

Important

[ Developer mode](../general/developer_mode.html#developer-mode)**must** be activated to access the stages menu. To activate developer mode, go to Settings app ‣ General Settings ‣ Developer Tools, and click Activate the developer mode.

To view or modify stages, go to the desired app and go to Configuration ‣ Stages.

The default list view on the Stages page displays the stages currently available in the app. They are listed in the order they appear in the pipeline.

To change the order of the stages, click the**(draggable)icon, to the left of the stage name, and drag it to the desired place on the list.

Tip

 Change the stage order on the Kanban view of a team’s pipeline by dragging and dropping individual columns.

To create a new stage, click the New button at the top-left of the stage list. Doing so reveals a blank stage form.

Choose a Name for the new stage.

### Rotting lead detection[](#rotting-lead-detection)

Note

 The* Days to rot* feature is only available to apps that use stages, for instance,**CRM** and** Heldesk** apps. This feature is automatically disabled by setting it to zero.

The* Days to rot* feature provides proactive notification when a specific card within that stage requires attention. When a card passes the defined rotting threshold, it becomes highlighted in red and the stage displays the total number of cards currently rotting.

To enable this feature, the Kanban view must be active. Navigate to the desired app and click on the**(Kanban)icon.

To set the threshold for a stage, click on the**(Settings)icon for the relevant stage and select Edit from the drop-down menu. A configuration window will appear.

In the Days to rot field, enter the number of days that marks the threshold before action is needed. Click Save to apply the configuration.

## Progress bar[](#progress-bar)

The progress bar is visible above each stage, displaying the percentage breakdown of every status type for all the cards within that stage. Each status type has an assigned color that appears within the bar.

The specific definition of these statuses changes depending on the app. For example, in the** Helpdesk** app, the progress bar for a stage consists of the In progress,Ready, and Blocked statuses by default.

To see a detailed count, hover over a representative color, which activates a notification detailing the number of cards in the stage of that specific status.

Clicking a status color filters the stage to show only cards with that status. The card count for the selected status appears next to the progress bar.

## Add email and SMS templates to stages[](#add-email-and-sms-templates-to-stages)

When an Email Template is added to a stage, a preconfigured email is automatically sent to the customer when a ticket reaches that specific stage in the pipeline. Likewise, adding an SMS Template triggers a preconfigured SMS text message to send to the customer.

Important

 SMS text messaging is an[ In-App Purchase (IAP)](in_app_purchase.html)service that requires prepaid credits to work. Refer to[ SMS Pricing FAQ](https://iap-services.odoo.com/iap/sms/pricing)for additional information.

To select an existing email template, select it from the Email Template field. After choosing a template, click on the**(right arrow)icon to the right of the field to edit the chosen template.

To create a new template from this form, click the field, and enter a title for the new template. Then, select Create and edit from the drop-down menu that appears, and complete the form details.

Follow the same steps to select, edit, or create an SMS Template.

See also

[ Email templates](../general/companies/email_template.html)

## Fold a stage[](#fold-a-stage)

By default, stages are unfolded in the Kanban view. If there is a Won or Closed stage, it is folded by default.

Cards in an unfolded stage are visible in the pipeline under the stage name, and are considered* open*.

Stages can be configured to be folded in the Kanban view of the pipeline page.

The name of the folded stages are still visible, but the cards in the stage are hidden from view.

To fold a stage, tick the Folded in Kanban checkbox on the Stages form.

Warning

 Cards that reach a* folded* stage are considered* closed*. Closing a card before the work is completed can result in reporting and communication issues. This setting should** only** be enabled for stages that are considered* closing* stages.

### Temporarily fold a stage[](#temporarily-fold-a-stage)

Stages can be temporarily folded in the Kanban view of the pipeline, as well.

View a specific team’s pipeline by navigating to the desired app, and clicking the team’s Kanban card.

Hover the cursor at the top of the desired stage to fold temporarily, then click the**(gear)icon that appears, and select Fold from the drop-down menu.

Important

 Manually folding a stage from the Kanban view is temporary and does** not** close the cards in the stage.

## Assign stages to a team[](#assign-stages-to-a-team)

Make a selection in the Teams field on the Stages form. More than one team may be selected, since the same stage can be assigned to multiple teams.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/essentials/stages.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](activities.html)|
- [previous](../essentials.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Odoo essentials](../essentials.html)»
- [Stages]()