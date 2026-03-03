> Source: https://www.odoo.com/documentation/19.0/applications/general/integrations/mail_plugins/outlook.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/integrations/mail_plugins/outlook.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/integrations/mail_plugins/outlook.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/integrations/mail_plugins/outlook.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/integrations/mail_plugins/outlook.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/integrations/mail_plugins/outlook.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/integrations/mail_plugins/outlook.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/integrations/mail_plugins/outlook.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/integrations/mail_plugins/outlook.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/integrations/mail_plugins/outlook.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/integrations/mail_plugins/outlook.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/integrations/mail_plugins/outlook.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/integrations/mail_plugins/outlook.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/integrations/mail_plugins/outlook.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/integrations/mail_plugins/outlook.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/integrations/mail_plugins/outlook.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/integrations/mail_plugins/outlook.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/integrations/mail_plugins/outlook.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/integrations/mail_plugins/outlook.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/integrations/mail_plugins/outlook.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/integrations/mail_plugins/outlook.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](gmail.html)|
- [previous](../mail_plugins.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Integrations](../../integrations.html)»
- [Mail Plugins](../mail_plugins.html)»
- [Outlook Plugin]()

# Outlook Plugin[](#outlook-plugin)

Outlook allows for third-party applications to connect in order to execute database actions from emails. Odoo has a plugin for Outlook that allows for the creation of an opportunity from the email panel.

## Configuration[](#configuration)

The Outlook[ Mail Plugin](../mail_plugins.html)needs to be configured both on Odoo and Outlook.

### Enable Mail Plugin[](#enable-mail-plugin)

First, enable the* Mail Plugin* module in the database. Go to Settings ‣ General Settings ‣ Integrations, enable Mail Plugin, and Save the configuration.

### Install the Outlook Plugin[](#install-the-outlook-plugin)

Download (Save Page As ‣ Web Page XML only) the following XML file to upload later:[https://download.odoocdn.com/plugins/outlook/manifest.xml](https://download.odoocdn.com/plugins/outlook/manifest.xml).

Next, open the Outlook mailbox, and select any email. After completing this, click on the Apps button in the upper right-side, then click Get add-ins.

Following this step, select the My add-ins tab on the left-side.

Under Custom Addins towards the bottom, click on+ Add a custom add-in, then select Add from file…

For the next step, attach the` manifest.xml` file downloaded above, and press OK. Next, read the warning and click on Install.

### Connect the database[](#connect-the-database)

Now, Outlook will be connected to the Odoo database. First, open any email in the Outlook mailbox, click on the Apps button in the upper right-side, and select Odoo Inbox Addin.

The right-side panel can now display** Company Insights**. At the bottom, click on Login.

Note

 Only a limited amount of** Company Insights**(*Lead Enrichment*) requests are available as a trial database. This feature requires[ prepaid credits](../mail_plugins.html#mail-plugins-pricing).

Tip

 If, after a short while, the panel is still empty, it is possible that the browser cookie settings prevented it from loading. Note that these settings also change if the browser is in* Incognito* mode.

To fix this issue, configure the browser to always allow cookies on Odoo’s plugin page.

For Google Chrome, change the browser cookie settings by following the guide at:[https://support.google.com/chrome/answer/95647](https://support.google.com/chrome/answer/95647)and adding` download.odoo.com` to the list of Sites that can always use cookies.

Once this is complete, the Outlook panel needs to be opened again.

Now, enter the Odoo database URL and click on Login.

Next, click on Allow to open the pop-up window.

If the user isn’t logged into the database, enter the credentials. Click on Allow to let the Outlook Plugin connect to the database.

## Using the inbox plugin[](#using-the-inbox-plugin)

To use the plugin, open any email in the Outlook mailbox, click on the Apps button in the upper right-side, and select Odoo Inbox Addin to open the panel.

Note

 The options available in the panel will vary based on the applications installed in the database.

### Create a contact[](#create-a-contact)

To create a contact record in Odoo from an email, click the**(circle plus)icon.

Note

 A contact record** must** be created before a lead/opportunity can be created.

### Create an opportunity[](#create-an-opportunity)

To create an opportunity from an email, click the**(plus)icon next to Opportunities. Doing so opens a new opportunity record in Odoo in a new tab. The subject of the email is used as the opportunity title, and the content of the email is added to the Notes tab of the opportunity.

### Create a task[](#create-a-task)

To create a task from an email, click the**(plus)icon next to Tasks. Then, enter the title of the project where the task should be created in the resulting field, and select the appropriate project from the resulting list. This opens a new task record in Odoo in a new tab. The subject of the email is used as the task title, and the content of the email is added to the Description tab.

### Create a ticket[](#create-a-ticket)

To create a task from an email, click the**(plus)icon next to Tickets. Doing so opens a new ticket record in Odoo in a new tab. The subject of the email is used as the ticket title, and the content of the email is added to the Description tab of the ticket.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/integrations/mail_plugins/outlook.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](gmail.html)|
- [previous](../mail_plugins.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [General settings](../../../general.html)»
- [Integrations](../../integrations.html)»
- [Mail Plugins](../mail_plugins.html)»
- [Outlook Plugin]()