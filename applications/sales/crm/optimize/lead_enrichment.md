> Source: https://www.odoo.com/documentation/19.0/applications/sales/crm/optimize/lead_enrichment.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/crm/optimize/lead_enrichment.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/crm/optimize/lead_enrichment.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/crm/optimize/lead_enrichment.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/crm/optimize/lead_enrichment.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/crm/optimize/lead_enrichment.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/crm/optimize/lead_enrichment.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/crm/optimize/lead_enrichment.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/crm/optimize/lead_enrichment.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/crm/optimize/lead_enrichment.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/crm/optimize/lead_enrichment.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/crm/optimize/lead_enrichment.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/crm/optimize/lead_enrichment.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/crm/optimize/lead_enrichment.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/crm/optimize/lead_enrichment.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/crm/optimize/lead_enrichment.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/crm/optimize/lead_enrichment.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/crm/optimize/lead_enrichment.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/crm/optimize/lead_enrichment.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/crm/optimize/lead_enrichment.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/crm/optimize/lead_enrichment.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](member_partner_module.html)|
- [previous](utilize_activities.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Optimize your Day-to-Day work](../optimize.html)»
- [Lead enrichment]()

# Lead enrichment[](#lead-enrichment)

*Lead enrichment* is a service that provides business information for a contact attached to a lead. Lead enrichment is an In-App Purchase (IAP) that requires credits to use, and is available for existing leads in an Odoo database.

The information provided by lead enrichment can include general information about the business (including full business name and logo), social media accounts,Company type,Founded information,Sectors information, the number of Employees,Estimated revenue,Phone number,Timezone, and Technologies Used.

Note

 Enterprise Odoo users with a valid subscription get free credits to test IAP features before deciding to purchase more credits for the database. This includes demo/training databases, educational databases, and one-app-free databases.

Important

 The* leads* feature** must** be activated in the* CRM* settings page in order to use lead enrichment. To access the* CRM* settings, navigate to CRM app ‣ Configuration ‣ Settings. Under the CRM section activate the Leads option and click Save.

## Lead enrichment set up[](#lead-enrichment-set-up)

To set up lead enrichment in the* CRM* application, navigate to CRM app ‣ Configuration ‣ Settings. Then, under the Lead Generation section, tick the checkbox next to Lead Enrichment, and select either Enrich leads on demand only or Enrich all leads automatically. Click the Save button to activate the changes.

## Enrich leads[](#enrich-leads)

Enrichment of leads is based on the domain of the email address of the customer set on the lead. There are two different ways that a lead can be enriched:*automatically* or* manually*.

### Automatically enrich leads[](#automatically-enrich-leads)

During set up, if Enrich all leads automatically was selected on the* CRM* Settings page, then no action needs to be taken by the user to enrich the lead. A scheduled action runs automatically, every sixty minutes, and enrichment occurs on leads, after a remote database is contacted.

Tip

 To access the cron that runs for the automatic lead enrichment, activate[ developer mode](../../../general/developer_mode.html#developer-mode), and navigate to Settings app ‣ Technical menu ‣ Automation section ‣ Scheduled Actions. In the Search…bar, type in` CRM`. Click into the result labeled CRM: enrich leads (IAP), and make any necessary adjustments. In the Execute Every field, enter a value greater than, or equal to, five minutes.

Example

 The following is an example of lead enrichment data that has been autocompleted successfully:

### Manually enrich leads[](#manually-enrich-leads)

If the Enrich leads on demand only option was selected on the* CRM* Settings page, when activating Lead Enrichment, each lead that a user wishes to enrich** must** be manually enriched. This is achieved by clicking the Enrich button in the top menu of the lead.

The same information will be retrieved at the same IAP credit cost (one per enrichment). This method of enrichment is useful when every lead does not need to be enriched, or cost is an issue.

Tip

 Manually enrich leads in bulk using the* list* view. First, navigate to CRM app ‣ Leads, and click the list view button (☰ (three horizontal lines)icon). Next, tick the checkboxes for the leads that should be manually enriched. Finally, click the⚙️ Action icon, and select Enrich from the resulting drop-down menu. This can also be achieved from the* My Pipeline* page. To do so, simply open the* CRM* app, or navigate to CRM app ‣ Sales ‣ My Pipeline. Either route reveals leads and opportunities on the Pipeline page.

## Pricing[](#pricing)

Lead enrichment is an In-App Purchase (IAP) feature, and each enriched lead costs one credit.

Note

 See here for full pricing information:[Lead Generation by Odoo IAP](https://iap.odoo.com/iap/in-app-services/273).

To buy credits, navigate to CRM app ‣ Configuration ‣ Settings. In the Lead Generation section, under the Lead Enrichment feature, click on Buy Credits.

Credits and balances may also be purchased by navigating to the Settings app. In the Contacts section, under the Odoo IAP feature, click on View My Services.

See also

[ In-app purchases (IAP)](../../../essentials/in_app_purchase.html)

Important

 When collecting a company’s contact information, make sure to be aware of the latest EU regulations. For more information about General Data Protection Regulation, refer to:[Odoo GDPR](http://odoo.com/gdpr).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/crm/optimize/lead_enrichment.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](member_partner_module.html)|
- [previous](utilize_activities.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Optimize your Day-to-Day work](../optimize.html)»
- [Lead enrichment]()