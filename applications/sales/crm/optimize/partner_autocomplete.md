> Source: https://www.odoo.com/documentation/19.0/applications/sales/crm/optimize/partner_autocomplete.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/sales/crm/optimize/partner_autocomplete.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/sales/crm/optimize/partner_autocomplete.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/sales/crm/optimize/partner_autocomplete.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/sales/crm/optimize/partner_autocomplete.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/sales/crm/optimize/partner_autocomplete.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/sales/crm/optimize/partner_autocomplete.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/sales/crm/optimize/partner_autocomplete.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/sales/crm/optimize/partner_autocomplete.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/sales/crm/optimize/partner_autocomplete.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/sales/crm/optimize/partner_autocomplete.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/sales/crm/optimize/partner_autocomplete.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/sales/crm/optimize/partner_autocomplete.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/sales/crm/optimize/partner_autocomplete.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/sales/crm/optimize/partner_autocomplete.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/sales/crm/optimize/partner_autocomplete.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/sales/crm/optimize/partner_autocomplete.html)

- [Master](https://www.odoo.com/documentation/master/applications/sales/crm/optimize/partner_autocomplete.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/sales/crm/optimize/partner_autocomplete.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/sales/crm/optimize/partner_autocomplete.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/sales/crm/optimize/partner_autocomplete.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](gamification.html)|
- [previous](../optimize.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Optimize your Day-to-Day work](../optimize.html)»
- [Enrich contacts with partner autocomplete]()

# Enrich contacts with partner autocomplete[](#enrich-contacts-with-partner-autocomplete)

*Partner autocomplete* enriches the contacts database with corporate data. In any module, enter the new company name into the Customer field (`partner_id` technical field), and select one of the companies suggested in the drop-down menu. Instantly get valuable company information full of hard-to-find data for a desired company.

Important

 A company** cannot** already be manually entered in the* Contacts* application prior to enriching it with data.

The information provided by partner autocomplete can include general information about the business (including full business name and logo),Phone number,Email,Tax ID, address and UNSPSC activities as Tags.

Important

 When getting a company’s contact information make sure to be aware of the latest EU regulations. For more information about General Data Protection Regulation refer to:[Odoo GDPR](http://odoo.com/gdpr). In Odoo, individual contact information cannot be searched for with the partner autocomplete feature.

## Configuration[](#configuration)

Go to Settings app ‣ Contacts section. Then, activate the Partner Autocomplete feature, by ticking the checkbox beside it, and clicking Save.

## Enrich contacts with corporate data[](#enrich-contacts-with-corporate-data)

From any module, as the user is typing in the name of a new company contact, Odoo reveals a large drop-down menu of potential match suggestions. If any are selected, the contact is then populated with corporate data related to that specific selection.

For example, after typing` Odoo`, the following information populates:

Tip

 Partner Autocomplete also works if a VAT number is entered instead of company name.

## Pricing[](#pricing)

*Partner Autocomplete* is an* In-App Purchase (IAP)*service, which requires prepaid credits to be used. Each request consumes one credit.

To buy credits, go to Settings app ‣ Contacts section. Then, locate either the Partner Autocomplete feature and click Buy credits, or locate the Odoo IAP feature and click View My Services. From the resulting page, select a desired package.

Note

 If the database runs out of credits, the only information populated when clicking on the suggested company will be the website link and the logo.

Learn about our[ Privacy Policy](https://iap.odoo.com/privacy).

Note

 Enterprise Odoo users with a valid subscription get free credits to test IAP features before deciding to purchase more credits for the database. This includes demo/training databases, educational databases, and one-app-free databases.

See also

[ In-app purchases (IAP)](../../../essentials/in_app_purchase.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/sales/crm/optimize/partner_autocomplete.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](gamification.html)|
- [previous](../optimize.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Sales](../../../sales.html)»
- [CRM](../../crm.html)»
- [Optimize your Day-to-Day work](../optimize.html)»
- [Enrich contacts with partner autocomplete]()