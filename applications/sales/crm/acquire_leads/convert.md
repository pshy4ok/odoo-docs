> Source: https://www.odoo.com/documentation/19.0/applications/sales/crm/acquire_leads/convert.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/crm/acquire_leads/convert.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/crm/acquire_leads/convert.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/crm/acquire_leads/convert.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/crm/acquire_leads/convert.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/crm/acquire_leads/convert.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/crm/acquire_leads/convert.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/crm/acquire_leads/convert.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/crm/acquire_leads/convert.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/crm/acquire_leads/convert.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/crm/acquire_leads/convert.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/crm/acquire_leads/convert.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/crm/acquire_leads/convert.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/crm/acquire_leads/convert.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/crm/acquire_leads/convert.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/crm/acquire_leads/convert.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/crm/acquire_leads/convert.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/crm/acquire_leads/convert.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/crm/acquire_leads/convert.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/crm/acquire_leads/convert.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/crm/acquire_leads/convert.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](opportunities_form.html)|
- [previous](../acquire_leads.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Acquire leads](../acquire_leads.html)»
- [Convert leads into opportunities]()

# Convert leads into opportunities[](#convert-leads-into-opportunities)

When moving opportunities through the* CRM* pipeline,*Leads* act as a qualifying step before a formal opportunity is created. Enabling* Leads* provides additional time to review an opportunity’s potential and gauge its viability before it’s assigned to a salesperson.

## Configuration[](#configuration)

To activate the* Leads* setting, navigate to CRM app ‣ Configuration ‣ Settings and check the box labeled,Leads. Then, click Save.

Activating this feature adds the Leads menu option to the header bar located along the top of the screen.

Once the* Leads* setting has been activated, it applies to all sales teams by default. To turn off leads for a specific team, navigate to CRM app ‣ Configuration ‣ Sales Teams. Then, select a team from the list to open that team’s configuration page. Clear the Leads checkbox, located beneath the Sales Team field, then click :icon:`fa-cloud-upload` Save.

## Convert a lead into an opportunity[](#convert-a-lead-into-an-opportunity)

To convert a lead into an* opportunity*, navigate to CRM app ‣ Leads, and click on a lead from the list to open it.

Warning

 Attempting to convert a lead with a 100% probability into an opportunity will result in an error message.

Click the Convert to Opportunity button, located at the top-left of the page.

This opens a* Convert to opportunity* pop-up. Here, select the Convert to opportunity option in the Conversion Action field.

Then, select a Salesperson and a Sales Team to which the opportunity should be assigned. Neither field is required, but if a selection is made in the Salesperson field, the Sales Team is automatically populated based on the assignee’s assigned team.

If the lead has already been assigned to a salesperson or a team, these fields automatically populate with that information.

Under the Customer heading, choose from the following options:

- 

Create a new customer: Choose this option to use the information in the lead to create a new customer record.

- 

Link to an existing customer: Choose this option, then select a customer from the drop-down menu to link this opportunity to.

Lastly, when all configurations are complete, click Create Opportunity.

To view the newly created opportunity, navigate to CRM app ‣ My Pipeline.

### Merging similar leads and opportunities[](#merging-similar-leads-and-opportunities)

If a Similar Leads smart button appears at the top of the page for the lead, a similar lead or opportunity already exists in the database. Before converting the current lead, click the smart button to check if the leads should be merged.

To merge this lead with an existing similar lead or opportunity, click the Convert to Opportunity button and select Merge with existing opportunities in the Conversion Action field. This generates a list of the similar leads/opportunities to be merged.

When merging, Odoo gives priority to whichever lead/opportunity was created in the system first, merging the information into the first created lead/opportunity. The resulting record is an opportunity.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/crm/acquire_leads/convert.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](opportunities_form.html)|
- [previous](../acquire_leads.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Acquire leads](../acquire_leads.html)»
- [Convert leads into opportunities]()