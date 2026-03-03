> Source: https://www.odoo.com/documentation/19.0/applications/services/field_service/worksheets.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/field_service/worksheets.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/field_service/worksheets.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/field_service/worksheets.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/field_service/worksheets.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/field_service/worksheets.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/field_service/worksheets.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/field_service/worksheets.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/field_service/worksheets.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/field_service/worksheets.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/field_service/worksheets.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/field_service/worksheets.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/field_service/worksheets.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/field_service/worksheets.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/field_service/worksheets.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/field_service/worksheets.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/field_service/worksheets.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/field_service/worksheets.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/field_service/worksheets.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/field_service/worksheets.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/field_service/worksheets.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../helpdesk.html)|
- [previous](planning_itinerary.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Field Service](../field_service.html)»
- [Worksheets]()

# Worksheets[](#worksheets)

**Worksheets** help your field service workers perform and report their on-site tasks. They can feature various information, such as instructions, to-do lists, etc. You can also format your worksheet using checkboxes, bullet points, blank fields to fill in, HTML, and add files, images, links, and more.

It is common for businesses to have their workers perform the same type of field service repeatedly. Making custom** worksheet templates** eliminates the need to recreate the same worksheet each time you plan a similar field service task.

## Configuration[](#configuration)

To use worksheets in Field Service, go to Field Service ‣ Configuration ‣ Settings, enable the Worksheets feature, and click Save.

Warning

 Worksheet templates are designed using** Studio**. Enabling the Worksheets feature automatically installs the** Studio** app, which may impact your price plan.

### Create a worksheet template[](#create-a-worksheet-template)

To create your** worksheet templates**, go to Field Service ‣ Configuration ‣ Worksheet Templates. Click New and give your worksheet template a name. Manually save, then click Design Template to open** Studio** and customize your worksheet template.

In Studio, drag and drop the desired fields from the left column into your worksheet on the right. To rearrange the fields on the worksheet, drag and drop them in the desired order. Click a field to customize its[ properties](../../studio/fields.html#studio-fields-properties).

When your worksheet template is complete, click Close in the top right corner of the page to leave** Studio**.

See also

[ Fields and widgets in Studio](../../studio/fields.html)

## Add a worksheet template to a field service task[](#add-a-worksheet-template-to-a-field-service-task)

Go to your field service task, select a Worksheet Template, and click Save.

By default, the Default Worksheet template is selected. To define another default worksheet template, click the➔(Internal link) icon that appears when you hover your mouse over the Project field on the task form.

Then, in the Settings tab, scroll down to the Field service section and select the Worksheet Template you want to set up as default.

## Use worksheets on site[](#use-worksheets-on-site)

To complete the worksheet on site, access the task and click the Worksheet smart button.

Note

- 

 As soon as you save a worksheet, the label of the Worksheet smart button on the task changes to Worksheet Complete instead, even if some fields are left blank.

- 

Any field defined as Required has to be filled for a worksheet to be saved.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/field_service/worksheets.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../helpdesk.html)|
- [previous](planning_itinerary.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Field Service](../field_service.html)»
- [Worksheets]()