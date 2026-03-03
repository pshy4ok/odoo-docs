> Source: https://www.odoo.com/documentation/19.0/applications/sales/crm/pipeline/lost_opportunities.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/crm/pipeline/lost_opportunities.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/crm/pipeline/lost_opportunities.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/crm/pipeline/lost_opportunities.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/crm/pipeline/lost_opportunities.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/crm/pipeline/lost_opportunities.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/crm/pipeline/lost_opportunities.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/crm/pipeline/lost_opportunities.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/crm/pipeline/lost_opportunities.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/crm/pipeline/lost_opportunities.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/crm/pipeline/lost_opportunities.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/crm/pipeline/lost_opportunities.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/crm/pipeline/lost_opportunities.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/crm/pipeline/lost_opportunities.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/crm/pipeline/lost_opportunities.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/crm/pipeline/lost_opportunities.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/crm/pipeline/lost_opportunities.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/crm/pipeline/lost_opportunities.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/crm/pipeline/lost_opportunities.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/crm/pipeline/lost_opportunities.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/crm/pipeline/lost_opportunities.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](merge_similar.html)|
- [previous](../pipeline.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Organize the pipeline](../pipeline.html)»
- [Lost opportunities]()

# Lost opportunities[](#lost-opportunities)

Not every opportunity results in a successful sale. To keep the pipeline up-to-date,*lost* opportunities need to be identified. Specifying why an opportunity was lost helps identify recurring issues, reveal coaching opportunities, and can assist with improving overall sales strategy.

Note

[ Merging lost opportunities](merge_similar.html)with active ones will pull them back into the pipeline.

## Mark an opportunity as lost[](#mark-an-opportunity-as-lost)

To mark an opportunity as lost, first open the CRM app, and then select an opportunity from the pipeline by clicking on its corresponding Kanban card. Doing so reveals that opportunity’s detail form.

Then, click Lost, located at the top of the opportunity’s detail form.

This opens the Mark Lost pop-up window. From the Lost Reason drop-down menu, choose an existing lost reason. If no applicable reason is available, then create a new one by entering it into the Lost Reason field, and then clicking Create.

Additional notes and comments can be added below the lost reason in the designated Closing Note field.

Tip

 Neither the Lost Reason field, nor the Closing Note field, on the Mark Lost pop-up window are required. However, it is recommended to include this information for the sake of traceability, accountability, and reporting purposes.

When all the desired information has been entered in the Mark Lost pop-up window, click Mark as Lost.

After clicking Mark as Lost, a red Lost banner is added to the upper-right corner of the opportunity.

Note

 To mark an* inactive*(archived) opportunity as lost, set the Probability field to` 0` percent.

## Create/edit lost reasons[](#create-edit-lost-reasons)

To create a new lost reason, or edit an existing one, navigate to CRM app ‣ Configuration ‣ Lost Reasons.

To edit an existing lost reason, click the reason to be edited to highlight it. From here, change the selected lost reason by editing the Description field.

To create a new lost reason, click New in the upper-left corner of the Lost Reasons page. Then, type the new lost reason in the Description field.

## View lost opportunities[](#view-lost-opportunities)

To retrieve lost opportunities, go CRM app ‣ Sales ‣ My Pipeline, then click on the search bar at the top of the page, and then remove all of the default filters.

Open the Filters drop-down menu by clicking the**(dropdown)icon to the right of the search bar to open the drop-down menu containing Filters,Group By, and Favorites options, designated into respective columns.

Select the Lost option from the Filters section. Upon selecting Lost, only the opportunities marked as` Lost` appear on the Pipeline page.

### Sort opportunities by lost reason[](#sort-opportunities-by-lost-reason)

To filter opportunities by a specific lost reason, click the**(dropdown)icon to the right of the search bar again to open the drop-down menu. In addition to the Lost filter, under the Filters column, click Add Custom Filter, which opens an Add Custom Filter pop-up window.

On the Add Custom Filter pop-up window, click in the first field and type` Lost Reason` in the search bar, or scroll to search through the list to locate it. Then, click into the next field, and select=from the drop-down menu. Click into the third field, and then select a lost reason from the drop-down menu. Finally, click Add.

Tip

 To view results for more than one lost reason, select the operator is in in the second field of the custom filter in the Add Custom Filter pop-up window. Choosing this operator makes it possible to choose multiple lost reasons in the third field.

## Restore lost opportunities[](#restore-lost-opportunities)

To restore a lost opportunity, open the CRM app to reveal the Pipeline dashboard. Or, navigate to CRM app ‣ Sales ‣ My Pipeline. From here, click the**(dropdown)icon to the right of the search bar to open the drop-down menu that contains Filters,Group By, and Favorites columns.

Under the Filters column, select Lost. Doing so reveals all the lost opportunities on the Pipeline page.

Tip

 To see all opportunities in the database, remove the default My Pipeline filter from the search bar.

From the lost opportunity’s detail form, click Restore in the upper-left corner. Doing so removes the red Lost banner from the opportunity form, signifying the opportunity has been restored.

### Restore multiple opportunities at once[](#restore-multiple-opportunities-at-once)

To restore multiple opportunities at once, open the dashboard mega menu by clicking the**(dropdown)icon (to the right of the search bar) and select the default Lost option located under the left-side Filters column.

Next, select the list view option, represented by the**(list)icon in the upper-right corner. Doing so places all the opportunities from the Pipeline page in a list view. With the list view chosen, select the checkbox to the left of each opportunity to be restored.

Once the desired opportunities have been selected, click the** Actions drop-down menu at the top of the Pipeline page. From the**(Actions)drop-down menu, select Unarchive.

Doing so removes those selected opportunities from the Pipeline page because they no longer fit the Lost filter criteria. Delete the Lost filter from the search bar to reveal these newly-restored opportunities.

## Manage lost leads[](#manage-lost-leads)

If* Leads* are enabled on a database, then they can be marked as* lost* in the same manner as opportunities. Leads use the same[ lost reasons](#crm-lost-reasons)as opportunities.

Note

 To enable leads, navigate to CRM app ‣ Configuration ‣ Settings and check the Leads checkbox. This adds a new Leads menu to the header menu bar at the top of the page.

### Mark a lead as lost[](#mark-a-lead-as-lost)

To mark a lead as lost, navigate to CRM app ‣ Leads, and select a lead from the list. Doing so reveals that lead’s detail form. Then, click Lost, located at the top of the lead’s detail form.

This opens the Mark Lost pop-up window. From the Lost Reason drop-down menu, choose an existing lost reason. If no applicable reason is available, then create a new one by entering it into the Lost Reason field, and selecting Create.

Additional notes and comments can be added below the lost reason designated in the Closing Note field.

When all the desired information has been entered in the Mark Lost pop-up window, click Mark as Lost.

### Restore lost leads[](#restore-lost-leads)

To restore a lost lead, navigate to CRM app ‣ Leads, and then click the**(dropdown)icon to the right of the search bar to open the drop-down menu that contains the Filters,Group By, and Favorites columns.

Under the Filters column, select Lost. Doing so reveals all the lost leads on the Leads page.

Then, click on the desired lost lead to restore, which opens that lead’s detail form.

From the lost lead’s detail form, click Restore in the upper-left corner. Doing so removes the red Lost banner from the lead form, signifying the lead has been restored.

### Restore multiple leads at once[](#restore-multiple-leads-at-once)

To restore multiple leads at once, navigate to CRM app ‣ Leads, open the Filters drop-down menu, and select the Lost option. Select the checkbox to the left of each lead to be restored.

Once the desired leads have been selected, click the**(Actions)drop-down menu at the top of the Leads page. From the**(Actions)drop-down menu, select Unarchive.

Doing so removes those selected leads from the Leads page because they no longer fit the Lost filter criteria. Delete the Lost filter from the search bar to reveal these newly-restored leads.

See also

[ Pipeline Analysis](../performance/win_loss.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/crm/pipeline/lost_opportunities.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](merge_similar.html)|
- [previous](../pipeline.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Organize the pipeline](../pipeline.html)»
- [Lost opportunities]()