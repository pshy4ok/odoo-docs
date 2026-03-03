> Source: https://www.odoo.com/documentation/19.0/applications/marketing/marketing_automation/target_audience.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/marketing/marketing_automation/target_audience.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/marketing/marketing_automation/target_audience.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/marketing/marketing_automation/target_audience.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/marketing/marketing_automation/target_audience.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/marketing/marketing_automation/target_audience.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/marketing/marketing_automation/target_audience.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/marketing/marketing_automation/target_audience.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/marketing/marketing_automation/target_audience.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/marketing/marketing_automation/target_audience.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/marketing/marketing_automation/target_audience.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/marketing/marketing_automation/target_audience.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/marketing/marketing_automation/target_audience.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/marketing/marketing_automation/target_audience.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/marketing/marketing_automation/target_audience.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/marketing/marketing_automation/target_audience.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/marketing/marketing_automation/target_audience.html)

- [Master](https://www.odoo.com/documentation/master/applications/marketing/marketing_automation/target_audience.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/marketing/marketing_automation/target_audience.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/marketing/marketing_automation/target_audience.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/marketing/marketing_automation/target_audience.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](workflow_activities.html)|
- [previous](../marketing_automation.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Marketing](../../marketing.html)»
- [Marketing Automation](../marketing_automation.html)»
- [Audience targeting]()

# Audience targeting[](#audience-targeting)

The Target and Filter fields on the campaign form, also referred to as the* domain*, contain the parameters used to define the target audience for the campaign’s reach (i.e., the unique contact records in the database, and imported list, etc.).

- 

Target: specifies the type of records available for use in the campaign, such as Lead/Opportunity,Event Registration,Contact, The assigned records model determines the fields that are available throughout the campaign, including the fields available in the Filter section, and in dynamic placeholders.

- 

Save as Favorite Filter: saves the current Filter for future use with the current Target model, and can be managed from the Marketing Automation app ‣ Configuration ‣ Favorite Filters menu.

- 

Unicity based on: specifies the Target model field where duplicates should be avoided. Traditionally, the Email field is used, but any available field can be used.

- 

Filter: contains an interactive form with configurable logic to further refine the targeting parameters under the chosen Target model. See more details in the[ Defining filters](#marketing-automation-defining-filters)section.

- 

Include archived: allows or disallows the inclusion of archived records in the target audience.

Tip

 A Responsible user can be assigned to the campaign by activating[ Developer mode (debug mode)](../../general/developer_mode.html#developer-mode).

Note

 Each activity in a campaign’s workflow can target a subset of the target audience; see the[ Campaign workflow activities](workflow_activities.html)documentation for more information.

## Defining filters[](#defining-filters)

The default campaign Filter configuration is set to Match all records, indicating that the campaign is targeting** all** records of the Target model.

To refine the Filter rules of a campaign, click the➕ Add condition button to reveal a new row with configurable rule parameters. See the[ Search, filter, and group records](../../essentials/search.html#search-custom-filters)documentation for more information on how to create filter rules.

At the bottom of the filter rules is a# record(s)button, which indicates the total number of records targeted by this domain. Select the# record(s)button to open a Selected records pop-up window, in which the targeted records can be viewed.

Tip

 Activate[ Developer mode (debug mode)](../../general/developer_mode.html#developer-mode)to reveal each field’s technical name and data type, as well as the# Code editor text area below the filter rules, to view and edit the domain manually.

Example

 To target all leads and opportunities from the* CRM* app that are in the* New* stage, and have an expected revenue greater than $1,000, the following should be entered:

- 

Target:`Lead/Opportunity`

- 

 Unicity based on:`Email(Lead/Opportunity)`

- 

Filter:Match all 🔽 (down arrow)of the following rules:

  - 

Stage is in New

  - 

 Expected Revenue>`1,000`

  - 

 any 🔽 (down arrow)of:

    - 

Type=Lead

    - 

 Type=Opportunity

 With the above configuration, the campaign targets 157 record(s).

See also

- 

[ Domain developer documentation](../../../developer/reference/backend/orm.html#reference-orm-domains)

- 

[Campaign workflow activities](workflow_activities.html)

- 

[Testing/running campaigns](testing_running.html)

- 

[Campaign metrics](understanding_metrics.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/marketing/marketing_automation/target_audience.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](workflow_activities.html)|
- [previous](../marketing_automation.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Marketing](../../marketing.html)»
- [Marketing Automation](../marketing_automation.html)»
- [Audience targeting]()