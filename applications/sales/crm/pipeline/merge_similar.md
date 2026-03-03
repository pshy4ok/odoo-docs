> Source: https://www.odoo.com/documentation/19.0/applications/sales/crm/pipeline/merge_similar.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/crm/pipeline/merge_similar.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/crm/pipeline/merge_similar.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/crm/pipeline/merge_similar.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/crm/pipeline/merge_similar.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/crm/pipeline/merge_similar.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/crm/pipeline/merge_similar.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/crm/pipeline/merge_similar.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/crm/pipeline/merge_similar.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/crm/pipeline/merge_similar.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/crm/pipeline/merge_similar.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/crm/pipeline/merge_similar.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/crm/pipeline/merge_similar.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/crm/pipeline/merge_similar.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/crm/pipeline/merge_similar.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/crm/pipeline/merge_similar.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/crm/pipeline/merge_similar.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/crm/pipeline/merge_similar.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/crm/pipeline/merge_similar.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/crm/pipeline/merge_similar.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/crm/pipeline/merge_similar.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](manage_sales_teams.html)|
- [previous](lost_opportunities.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Organize the pipeline](../pipeline.html)»
- [Merge similar leads and opportunities]()

# Merge similar leads and opportunities[](#merge-similar-leads-and-opportunities)

Odoo automatically detects similar* leads* and* opportunities* within the* CRM* app. Identifying these duplicated records allows them to be merged without losing any information in the process. Not only does this help keep the* pipeline* organized, but it also prevents customers from being contacted by more than one salesperson.

Note

 When merging opportunities, no information is lost. Data from the other opportunity is logged in the chatter, and the information fields, for reference.

## Identify similar leads and opportunities[](#identify-similar-leads-and-opportunities)

Similar leads and opportunities are identified by comparing the* email address* and* phone number* of the associated contact. If a similar lead/opportunity is found, a* Similar Leads* smart button appears at the top of the lead (or opportunity) record.

### Comparing similar leads and opportunities[](#comparing-similar-leads-and-opportunities)

To compare the details of similar leads/opportunities, navigate to CRM app ‣ Pipeline or CRM app ‣ Leads. Open a lead or opportunity, and click the Similar Leads smart button. Doing so opens a Kanban view that only displays similar leads/opportunities. Click on a card to view the details for the lead/opportunity, and confirm if they should be merged.

## Merging similar leads and opportunities[](#merging-similar-leads-and-opportunities)

Important

 When merging, Odoo gives priority to whichever lead/opportunity was created in the system first, merging the information into the first created lead/opportunity. However, if a lead and an opportunity are being merged, the resulting record is referred to as an opportunity, regardless of which record was created first.

After confirming that the leads/opportunities should be merged, return to the Kanban view using the breadcrumb link, or by clicking the Similar Leads smart button. Click the**(list)icon to change to list view.

Check the box on the left of the page for the leads/opportunities to be merged. Then, click the** Actions icon at the top of the page, to reveal a drop-down menu. From that drop-down menu, select the Merge option to merge the selected opportunities or leads.

When Merge is selected from the** Actions drop-down menu, a Merge pop-up modal appears. In that pop-up modal, under the Assign opportunities to heading, select a Salesperson and Sales Team from the appropriate drop-down menus.

Below those fields, the leads/opportunities to merge are listed, along with their related information. To merge those selected leads/opportunities, click Merge.

Danger

 Merging is an irreversible action. Do** not** merge leads/opportunities unless absolutely certain they should be combined.

## When leads/opportunities should not be merged[](#when-leads-opportunities-should-not-be-merged)

There may be instances where a similar lead or opportunity is identified, but should* not* be merged. These circumstances vary, based on the processes of the sales team and organization. Some potential scenarios are listed below.

### Lost leads[](#lost-leads)

If a lead/opportunity has been marked as[ lost](lost_opportunities.html), it can still be merged with an active lead or opportunity. The resulting lead/opportunity is marked active, and added to the pipeline.

### Different contact within an organization[](#different-contact-within-an-organization)

Leads/opportunities from the same organization, but with different points of contact, may not have the same needs. In this case, it is beneficial to* not* merge these records, though assigning the same salesperson, or sales team, can prevent duplicated work and miscommunication.

### Existing duplicates with more than one salesperson[](#existing-duplicates-with-more-than-one-salesperson)

If more than one lead/opportunity exists in the database, there may be multiple salespeople assigned to them, who are actively working on them independently. While these leads/opportunities may need to be managed separately, it is recommended that any affected salespeople be tagged in an internal note for visibility.

### Contact information is similar but not exact[](#contact-information-is-similar-but-not-exact)

Similar leads and opportunities are identified by comparing the email addresses and phone numbers of the associated contacts. However, if the email address is* similar*, but not* exact*, they may need to remain independent.

Example

 Three different leads were added to the pipeline and assigned to different salespeople. They were identified as* Similar Leads* due to the email addresses of the contacts.

Two of the leads appear to come from the same individual,`Robin`, and have identical email addresses. These leads should be merged.

The third lead has the same email domain, but the address is different, as is the contact name. While this lead is most likely from the same organization, it is from a different contact, and should** not** be merged.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/crm/pipeline/merge_similar.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](manage_sales_teams.html)|
- [previous](lost_opportunities.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Organize the pipeline](../pipeline.html)»
- [Merge similar leads and opportunities]()