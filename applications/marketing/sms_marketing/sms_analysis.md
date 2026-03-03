> Source: https://www.odoo.com/documentation/19.0/applications/marketing/sms_marketing/sms_analysis.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/marketing/sms_marketing/sms_analysis.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/marketing/sms_marketing/sms_analysis.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/marketing/sms_marketing/sms_analysis.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/marketing/sms_marketing/sms_analysis.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/marketing/sms_marketing/sms_analysis.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/marketing/sms_marketing/sms_analysis.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/marketing/sms_marketing/sms_analysis.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/marketing/sms_marketing/sms_analysis.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/marketing/sms_marketing/sms_analysis.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/marketing/sms_marketing/sms_analysis.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/marketing/sms_marketing/sms_analysis.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/marketing/sms_marketing/sms_analysis.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/marketing/sms_marketing/sms_analysis.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/marketing/sms_marketing/sms_analysis.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/marketing/sms_marketing/sms_analysis.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/marketing/sms_marketing/sms_analysis.html)

- [Master](https://www.odoo.com/documentation/master/applications/marketing/sms_marketing/sms_analysis.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/marketing/sms_marketing/sms_analysis.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/marketing/sms_marketing/sms_analysis.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/marketing/sms_marketing/sms_analysis.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](marketing_campaigns.html)|
- [previous](create_sms.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Marketing](../../marketing.html)»
- [SMS Marketing](../sms_marketing.html)»
- [SMS analysis]()

# SMS analysis[](#sms-analysis)

On the Reporting page (accessible via the Reporting option in the header menu), there are options to apply different combinations of Filters and Measures to view metrics in a number of different layouts (e.g.Graph,List, and Cohort views.)

Each Reporting metric view option allows for more extensive performance analysis of SMS mailings.

For example, while in the default Graph view,SMS data is visualized as different graphs and charts, which can be sorted and grouped in various ways (e.g.Measures drop down menu).

Tip

 SMS messages can be sent using automation rules in Odoo. Odoo* Studio* is required to use automation rules.

To install Odoo* Studio*, go to the Apps application. Then, using the Search…bar, search for` studio`.

If it is not already installed, click Install.

Adding the* Studio* application upgrades the subscription status to* Custom*, which increases the cost. Consult[ support](https://www.odoo.com/contactus), or reach out to the database’s customer success manager, with any questions on making the change.

To use automation rules, navigate in[ developer mode](../../general/developer_mode.html#developer-mode), to Settings app ‣ Technical menu ‣ Automation section ‣ Automation Rules. Then, click New to create a new rule.

Enter a name for the automation rule, and select a Model to implement this rule on.

Based on the selection for the Trigger, additional fields will populate below. Set the Trigger to one of the following options:

Values Updated

- 

 User is set

- 

 State is set to

- 

 On archived

- 

 On unarchived

 Timing Conditions

- 

 Based on date field

- 

 After creation

- 

 After last update

 Custom

- 

 On save

- 

 On deletion

- 

 On UI change

 External

- 

 On webhook

 Other options may appear based on the Model selected. For example if the Calendar Event model is selected, then the following options appear in addition to those above:

Email Events

- 

 On incoming message

- 

 On outgoing message

 Under the Before Update Domain field, set a condition to be met before updating the record. Click Edit Domain to set record parameters.

Under the Actions To Do tab, select Add an action. Next, in the resulting Create Actions pop-up window, select Send SMS, and set the Allowed Groups.Allowed Groups are the access rights groups that are allowed to execute this rule. Leave the field empty to allow all groups. See this documentation:[Create and modify groups](../../general/users/access_rights.html#access-rights-groups).

Next, set the SMS Template and choose whether the SMS message should be logged as a note, by making a selection in the drop-down menu:Send SMS as. Click Save and Close to save the changes to this new action.

Add any necessary notes under the Notes tab. Finally, navigate away from the completed automation rule, or manually save (by clicking the☁️ (cloud)icon), to implement the change.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/marketing/sms_marketing/sms_analysis.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](marketing_campaigns.html)|
- [previous](create_sms.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Marketing](../../marketing.html)»
- [SMS Marketing](../sms_marketing.html)»
- [SMS analysis]()