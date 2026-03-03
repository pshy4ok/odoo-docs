> Source: https://www.odoo.com/documentation/19.0/applications/sales/crm/track_leads/resellers.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/crm/track_leads/resellers.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/crm/track_leads/resellers.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/crm/track_leads/resellers.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/crm/track_leads/resellers.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/crm/track_leads/resellers.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/crm/track_leads/resellers.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/crm/track_leads/resellers.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/crm/track_leads/resellers.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/crm/track_leads/resellers.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/crm/track_leads/resellers.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/crm/track_leads/resellers.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/crm/track_leads/resellers.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/crm/track_leads/resellers.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/crm/track_leads/resellers.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/crm/track_leads/resellers.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/crm/track_leads/resellers.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/crm/track_leads/resellers.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/crm/track_leads/resellers.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/crm/track_leads/resellers.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/crm/track_leads/resellers.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](marketing_attribution.html)|
- [previous](quality_leads_report.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Assign and track leads](../track_leads.html)»
- [Resellers]()

# Resellers[](#resellers)

Within Odoo’s** CRM** app, leads can be forwarded to resellers (or partners). Leads can be manually assigned, or automatically assigned, based on the resellers’ designated* level* and location.

## Configuration[](#configuration)

To utilize the reseller features, the* Resellers* module first needs to be installed. Navigate to the Apps application, and remove the Apps filter from the Search…bar. Then, search for` Resellers`.

Click Install on the Resellers module card that appears. Doing so installs the module, and returns to the main Odoo dashboard.

After the module is installed, navigate to the CRM app. Under the Configuration menu is a new section, titled Members, with three options beneath it:Levels,Partner Activations, and Commission Plans.

## Levels[](#levels)

Partner* levels* are used to differentiate between various resellers. To view the levels, navigate to CRM app ‣ Configuration ‣ Levels.

On the Levels page that appears, there are three default levels:

- 

Gold

- 

 Silver

- 

 Bronze

 New levels can be added, as needed, by clicking New, and filling out the resulting level form.

Existing levels can also be edited and renamed, if desired, as well. To modify a level, select it from the list, and proceed to make any desired changes from the level form page that appears.

Level Weight is used to decide the probability a partner to be assigned a lead or opportunity. On the level form, assign a numerical value (greater than zero) to the Level Weight field. If the weight is zero, no leads are assigned.

Tip

* Level Weight* can be assigned on an individual contact record. The weight assigned on the individual record overwrites the default weight assigned on the level configuration form.

## Partner activations[](#partner-activations)

Partner* activations* are used to identify the status of a partner. Activations are assigned on an individual contact record, and can be used to group or filter the* Partnership Analysis* report (CRM app ‣ Reporting ‣ Partnerships).

To view the partner levels, navigate to CRM app ‣ Configuration ‣ Partner Activations.

Three activation types are created by default in the** CRM** app:

- 

Fully Operational

- 

 Ramp-up

- 

 First Contact

 New partner activations can be added, as needed, by clicking New, and entering a Name on the new line that appears. Then, select the desired status in the Active column.

Existing partner activations can also be edited and renamed, if desired. To rename a status, click the Name field of a desired level, and enter a new name.

To change the active status of an activation, slide the toggle in the Active column of the desired activation to the* inactive* position.

## Partner assignments[](#partner-assignments)

After[ levels](#crm-partner-levels)and[ partner activations](#crm-partner-activations)configured.

To update an individual partner record, navigate to CRM app ‣ Sales ‣ Customers, and click the Kanban card for the desired partner to open the customer record.

On the customer record, click the Partner Assignment tab.

Click the Partner Level field, and select an option from the drop-down menu to assign a level. Click the Activation field, and select a partner activation type from the drop-down list, if desired. Then, click the Level Weight field to assign a different level weight, if necessary.

## Publish partners[](#publish-partners)

With the Odoo** Website** and** Resellers** apps installed, a new webpage (`/partners`) is created to display a list of all active partners from the** CRM** app.

Next, return to CRM app ‣ Sales ‣ Customers, and click the Kanban card for a partner. From that partner’s contact form, click the Go to Website smart button at the top of the page to open that partner’s webpage.

Next, click Edit at the top-right of the partner’s webpage, and use the[ building blocks](../../../websites/website/web_design/building_blocks.html)to add any additional design elements, or information about the partner.

Tip

 A company summary is a useful addition to this page.

After making any necessary changes to the page, click Save. At the top of the page, slide the Unpublished toggle to the active,Published position, if needed.

Repeat these steps for all partners.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/crm/track_leads/resellers.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](marketing_attribution.html)|
- [previous](quality_leads_report.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Assign and track leads](../track_leads.html)»
- [Resellers]()