> Source: https://www.odoo.com/documentation/19.0/applications/sales/crm/pipeline/manage_sales_teams.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/crm/pipeline/manage_sales_teams.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/crm/pipeline/manage_sales_teams.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/crm/pipeline/manage_sales_teams.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/crm/pipeline/manage_sales_teams.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/crm/pipeline/manage_sales_teams.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/crm/pipeline/manage_sales_teams.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/crm/pipeline/manage_sales_teams.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/crm/pipeline/manage_sales_teams.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/crm/pipeline/manage_sales_teams.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/crm/pipeline/manage_sales_teams.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/crm/pipeline/manage_sales_teams.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/crm/pipeline/manage_sales_teams.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/crm/pipeline/manage_sales_teams.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/crm/pipeline/manage_sales_teams.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/crm/pipeline/manage_sales_teams.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/crm/pipeline/manage_sales_teams.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/crm/pipeline/manage_sales_teams.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/crm/pipeline/manage_sales_teams.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/crm/pipeline/manage_sales_teams.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/crm/pipeline/manage_sales_teams.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../acquire_leads.html)|
- [previous](merge_similar.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Organize the pipeline](../pipeline.html)»
- [Manage sales teams]()

# Manage sales teams[](#manage-sales-teams)

The* Sales Teams* feature within Odoo’s* CRM* app allows for the creation and management of multiple sales teams, each with their own assignment rules, invoicing targets, and roster of salespeople.

## Create a sales team[](#create-a-sales-team)

To create a new sales team, go to CRM app ‣ Configuration ‣ Sales Teams, then click New.

On the blank sales team form, enter a name in the Sales Team field.

Next, select a Team Leader from the drop-down list.

Set an Email Alias to automatically generate a lead/opportunity for this sales team whenever a message is sent to that unique email address. Choose whether to accept emails from Everyone,Authenticated Partners,Followers Only, or Authenticated Employees.

Select a Company from the drop-down menu to assign this team to.

Note

 The Company field is only visible in multi-company databases, and is not required.

Note

 If the* Sales* app is installed on the database, an Invoicing Target field appears on the sales team form. This is the revenue target for the current month. The amount entered in this field is used to populate the invoicing progress bar on the[ sales team dashboard](#crm-sales-team-dashboard).

### Add sales team members[](#add-sales-team-members)

To add team members, click Add under the Members tab when editing the sales team’s configuration page. This opens a Create Sales Team Members pop-up window.

Note

 If the Rule-Based Assignment feature has** not** been enabled on the* CRM* app’s* Settings* page, clicking Add under the Members tab opens an Add: Salespersons pop-up window. Tick the checkbox to the far-left of the salesperson to be added to the team, then click Select.

Select a user from the Salesperson drop-down list to add them to the team. To prevent this salesperson from being automatically assigned leads, tick the Skip auto assignment checkbox. If this feature is activated, the salesperson can still be assigned leads manually.

The Leads (30 days)field tracks how many leads the salesperson has been assigned in the past thirty days for this team, and the maximum number of leads they should be assigned. To edit the maximum number of leads this salesperson can be assigned, enter that amount in the Leads (30 days)field.

Tip

[ Assignment rules](../track_leads/lead_scoring.html)can be configured for individual salespeople using the Domain section.

Click Save & Close when finished, or Save & New to add additional members.

## Enable multi teams[](#enable-multi-teams)

To allow salespeople to be assigned to more than one sales team, the* Multi Teams* setting needs to be enabled. First, navigate to CRM app ‣ Configuration ‣ Settings. Under the CRM section, tick the checkbox labeled Multi Teams. Then, click Save at the top-left of the page.

## Sales team dashboard[](#sales-team-dashboard)

To view the sales team dashboard, go to CRM app ‣ Sales ‣ Teams. Any team the user is a member of appears in the dashboard.

Each Kanban card gives an overview of the sales team’s open opportunities, quotations, sales orders, and expected revenue, as well as a bar graph of new opportunities per week, and an invoicing progress bar.

Click the Pipeline button to go directly to that team’s* CRM* pipeline.

Click on the**(vertical ellipsis)icon in the top-right corner of the Kanban card to open a drop-down menu. Then, to view or edit the team’s settings, click Configuration.

See also

- 

[ CRM activities and activity plans](../optimize/utilize_activities.html)

- 

[Assign leads with predictive lead scoring](../track_leads/lead_scoring.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/crm/pipeline/manage_sales_teams.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../acquire_leads.html)|
- [previous](merge_similar.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Organize the pipeline](../pipeline.html)»
- [Manage sales teams]()