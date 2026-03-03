> Source: https://www.odoo.com/documentation/19.0/applications/productivity/appointments/create-opps.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/appointments/create-opps.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/appointments/create-opps.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/appointments/create-opps.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/appointments/create-opps.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/appointments/create-opps.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/appointments/create-opps.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/appointments/create-opps.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/appointments/create-opps.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/appointments/create-opps.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/appointments/create-opps.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/appointments/create-opps.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/appointments/create-opps.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/appointments/create-opps.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/appointments/create-opps.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/appointments/create-opps.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/appointments/create-opps.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/appointments/create-opps.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/appointments/create-opps.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/appointments/create-opps.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/appointments/create-opps.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../discuss.html)|
- [previous](../appointments.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Appointments](../appointments.html)»
- [Create opportunities from appointments]()

# Create opportunities from appointments[](#create-opportunities-from-appointments)

When creating a new appointment type in the** Appointments** application, users have the option to create new* opportunities* with information from new bookings. This option captures information from scheduled appointments and creates opportunities in the** CRM** app.

Important

 This option is only available if the** CRM** application is installed on the database.

## Configuration[](#configuration)

Navigate to the** Appointments** app dashboard. Click New to[ create a new appointment type](../appointments.html). To edit an existing appointment type, click** Action at the far-right of the appointment line, to open the drop-down menu, then click** Edit.

On the appointment type record, click the Options tab, and tick the Create Opportunities checkbox.

### Add questions[](#add-questions)

The Questions tab allows users to[ add questions](../appointments.html#appointments-questions)to the appointment booking page. When customers are booking an appointment slot, they are prompted to answer these questions. The information provided by customers is available in the[ new opportunity](#appointments-new-opp). Adding questions to the appointment type is optional. However, the additional information captured by the questions can be useful later in the sales pipeline.

Example

 A furniture company creates a new appointment type for sales demos. Customers reserve time with salespeople to discuss their furniture and design needs. However, because the time is limited to only thirty minute increments, salespeople do not have the time to show all of the available furniture styles in every call. They add questions to the appointment type to prompt customers to provide additional information about the products and services they are interested in. Not only does this help when preparing for the demo, it also provides clarity further along in the sales process.

## Viewing the new opportunity[](#viewing-the-new-opportunity)

To view opportunities created from appointments, navigate to the CRM app dashboard. If necessary, remove any filters from the search bar. Then, click the Kanban card for the appropriate opportunity to open it.

The contact information from the appointment is added to the opportunity record. The answers the customer provided to the optional questions are included in the Internal Notes tab. The scheduled appointment is listed in the* Chatter* of the record, and can be edited from there.

Note

 If an opportunity is created from a[ resource based](../appointments.html#appointments-resources)appointment type, the user who created the appointment type is listed as the Salesperson for the opportunity. If it is created from a user based appointment, the user the appointment is scheduled with is assigned as the Salesperson.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/appointments/create-opps.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../discuss.html)|
- [previous](../appointments.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Appointments](../appointments.html)»
- [Create opportunities from appointments]()