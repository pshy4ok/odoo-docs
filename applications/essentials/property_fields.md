> Source: https://www.odoo.com/documentation/19.0/applications/essentials/property_fields.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/essentials/property_fields.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/essentials/property_fields.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/essentials/property_fields.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/essentials/property_fields.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/essentials/property_fields.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/essentials/property_fields.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/essentials/property_fields.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/essentials/property_fields.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/essentials/property_fields.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/essentials/property_fields.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/essentials/property_fields.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/essentials/property_fields.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/essentials/property_fields.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/essentials/property_fields.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/essentials/property_fields.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/essentials/property_fields.html)

- [Master](https://www.odoo.com/documentation/master/applications/essentials/property_fields.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/essentials/property_fields.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/essentials/property_fields.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/essentials/property_fields.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](../finance.html)|
- [previous](keyboard_shortcuts.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Odoo essentials](../essentials.html)»
- [Property fields]()

# Property fields[](#property-fields)

Property fields, or properties, enable the customization of a[ form](../studio/views.html#studio-views-general-form)view by adding various[ field types](#property-field-add). These fields allow information storage and management by adding values.

Property vs. regular fields

 Properties act as pseudo-fields; they behave like regular fields but are not saved as columns in the database. They also rely on a defined[ parent record](#property-fields-properties-apps).

Example

 Adding a property to a* task* inserts a field in* all tasks* within the* same project* while other projects’ tasks remain unaffected.

## Add property fields[](#add-property-fields)

To add a first property field to a[ form view](../studio/views.html#studio-views-general-form), click the**(Actions) icon, then select** Edit Properties.

In the popover, enter the property’s Label, choose a Field Type, and then configure the field based on the selected type:
 | 

Field type
 | 

 Use
 | 

 Options
 | 

[ Text](../studio/fields.html#studio-fields-simple-fields-text)
 | 

Short text on a single line
 | 

 Enter a Default Value if desired.
 | 

[Multiline Text](../studio/fields.html#studio-fields-simple-fields-multiline-text)
 | 

Full text on multiple lines
 | 

 Enter a Default Value if desired.
 | 

[HTML](../studio/fields.html#studio-fields-simple-fields-html)
 | 

HTML field
 | 

 Enter a Default Value if desired.
 | 

[Checkbox](../studio/fields.html#studio-fields-simple-fields-checkbox)
 | 

Checked or unchecked status
 | 

 Choose the Default State.
 | 

[Integer](../studio/fields.html#studio-fields-simple-fields-integer)
 | 

Integer numbers (positive, negative, or zero, without a decimal)
 | 

Enter a Default Value if desired.
 | 

[Decimal](../studio/fields.html#studio-fields-simple-fields-decimal)
 | 

Decimal numbers (positive, negative, or zero, with a decimal)
 | 

Enter a Default Value if desired.
 | 

[Monetary](../studio/fields.html#studio-fields-simple-fields-monetary)
 | 

Selection of a (cost) currency
 | 

 Enter a Default Value if desired.
 | 

[Date](../studio/fields.html#studio-fields-simple-fields-date)
 | 

Selection of a date on a calendar
 | 

 Select a Default Value if desired.
 | 

[Date & Time](../studio/fields.html#studio-fields-simple-fields-date-time)
 | 

Selection of a date on a calendar and a time on a clock
 | 

 Select a Default Value if desired.
 | 

[Selection](../studio/fields.html#studio-fields-simple-fields-selection)
 | 

Selection of a value from a group of predefined values
 | 

 Add a selectable option by clicking** Add a Value and entering the Option Name.

If desired, set an option as default by clicking the**(Select Default) button.

Reorder the options by dragging and dropping them using the**(drag handle) button.

Delete an option by clicking the**(Remove Property) button.
 | 

[Tags](../studio/fields.html#studio-fields-relational-fields-tags)
 | 

Selection of multiple values in the form of tags
 | 

 Enter a Tag name and press` Enter` to save it.

Change a tag’s color by clicking it and selecting another one.
 | 

[Many2one](../studio/fields.html#studio-fields-relational-fields-many2one)
 | 

Selection of a single record from another model
 | 

 Enter the Model name. Configure its[ Domain](search.html#search-custom-filters)to filter records if needed.

Select a Default Value if desired.
 | 

[Many2many](../studio/fields.html#studio-fields-relational-fields-many2many)
 | 

Selection of multiple records from another model
 | 

 Enter the Model name. Configure its[ Domain](search.html#search-custom-filters)to filter records if needed.

Select a Default Value if desired.
 | 

Separator
 | 

 Group several properties under a foldable label
 | 

 Note

- 

 Enter a Suffix to add a contextual description after a field’s value. For example, to indicate the cost per kilometer, use the Monetary field and name it** Cost**, then enter** per km** as the Suffix field. The property then displays the following:**Cost**[added value]**per km**.

- 

Enable Display in Cards to select whether to display the property in the Kanban, List, or Calendar views’ cards for every field.

- 

Enable AI to add[ AI fields](../productivity/ai/fields.html#ai-add-a-new-field-properties)to the property. Write a Prompt and/or type`/field` to insert dynamic values.

- 

To add another property, click** Add a Property at the bottom of the form.

Tip

- 

 To edit an existing property, hover the cursor over the property:

  - 

Click the**(pencil) button to open a popover and modify the property. In the popover, click the**(up) or**(down) chevron to move a property upwards or downwards.

  - 

Click** Delete, then Delete to permanently remove it.

  - 

Use the**(drag handle) icon to drag and drop the property to reorder or regroup.

- 

Click outside the popover to save the added property.

## Properties across apps[](#properties-across-apps)

Property fields can be defined in the[ form view](../studio/views.html#studio-views-general-form)of multiple models. Once set, the property is shared by all records that are linked to the same* parent*.
 | 

App
 | 

 Model
 | 

 Parent
 | 

 Accounting
 | 

[ Asset/Revenue Recognition](../finance/accounting/vendor_bills/assets.html#create-assets-entry)

[Loan](../finance/accounting/bank/loans.html)
 | 

[Asset model](../finance/accounting/vendor_bills/assets.html#assets-asset-model)

[Journal](../finance/accounting/get_started/cheat_sheet.html#cheat-sheet-journals)
 | 

Appraisals
 | 

[ Employee Appraisal](../hr/appraisals/schedule_appraisals.html#appraisals-manual)
 | 

[Department](../hr/employees/departments.html#employee-create-departments)
 | 

Approvals
 | 

 Approval Request
 | 

 Category
 | 

 CRM
 | 

[ Lead/Opportunity](../sales/crm/acquire_leads/email_manual.html)
 | 

[Sales team](../sales/crm/pipeline/manage_sales_teams.html#crm-sales-team-dashboard)
 | 

Employees
 | 

[ Employee](../hr/employees/new_employee.html#employees-general-info)
 | 

[Company](../hr/employees/new_employee.html#employees-general-info)
 | 

Events
 | 

[ Event Registration](../marketing/events/registration_desk.html)
 | 

[Event](../marketing/events/create_events.html#events-new-event)
 | 

Fleet
 | 

[ Vehicle](../hr/fleet/new_vehicle.html)
 | 

[Vehicle model](../hr/fleet/models.html#fleet-add-model)
 | 

Frontdesk
 | 

[ Frontdesk Visitors](../hr/frontdesk/visitors.html#frontdesk-list)
 | 

[Station](../hr/frontdesk.html#frontdesk-stations)
 | 

Helpdesk
 | 

[ Ticket](../services/helpdesk.html#helpdesk-follow)
 | 

[Helpdesk team](../services/helpdesk.html#helpdesk-create-team)
 | 

Inventory
 | 

[ Lot/Serial](../inventory_and_mrp/inventory/product_management/product_tracking/lots.html#inventory-product-management-edit-lot)

[Transfer](../inventory_and_mrp/inventory/shipping_receiving/picking_methods/wave.html)

[Batch Transfer](../inventory_and_mrp/inventory/shipping_receiving/picking_methods/batch.html#inventory-misc-batch-picking)
 | 

[Product variant](../inventory_and_mrp/manufacturing/advanced_configuration/product_variants.html#product-variants-add-product-variants)

[Operation type](../inventory_and_mrp/inventory/product_management/product_tracking/serial_numbers.html#inventory-product-management-operation-type-setting)

[Operation type](../inventory_and_mrp/inventory/product_management/product_tracking/serial_numbers.html#inventory-product-management-operation-type-setting)
 | 

Knowledge
 | 

[ Knowledge Article](../productivity/knowledge.html#knowledge-articles-editing-create-article)
 | 

[Parent article](../productivity/knowledge.html#knowledge-articles-editing-create-article)
 | 

Maintenance
 | 

[ Maintenance Equipment](../inventory_and_mrp/maintenance/add_new_equipment.html#maintenance-equipment-management-add-new-equipment)
 | 

[Equipment category](../inventory_and_mrp/maintenance/add_new_equipment.html#maintenance-equipment-management-add-new-equipment)
 | 

Meeting Rooms
 | 

 Room
 | 

 Office
 | 

 Payroll
 | 

[ Employee](../hr/employees/new_employee.html#employees-general-info)

[Payslip](../hr/payroll/payslips.html#payroll-new-payslip)
 | 

[Company](../hr/employees/new_employee.html#employees-general-info)

[Structure](../hr/payroll/salaries.html#payroll-structure-types)
 | 

Planning
 | 

[ Shift](../services/planning.html#planning-roles)
 | 

[Role](../services/planning.html#planning-roles)
 | 

Project/Field Service
 | 

[ Task](../services/project/tasks/task_creation.html#task-creation-task-configuration)
 | 

[Project](../services/project/project_management.html#project-management-configuration)
 | 

Recruitment
 | 

[ Applicant](../hr/recruitment/add-new-applicants.html#recruitment-quick-add-applicant)

[Job Position](../hr/recruitment/new_job.html#recruitment-new-job-position-edit)

Candidate
 | 

[ Job position](../hr/recruitment/new_job.html#job-position-create-job-position)

[Company](../general/companies.html#general-companies-company)

[Company](../general/companies.html#general-companies-company)
 | 

Repairs
 | 

[ Repair order](../inventory_and_mrp/repairs/repair_orders.html#repairs-repair-orders-repair)
 | 

[Company](../general/companies.html#general-companies-company)
 | 

Sales/ etc.
 | 

Product
 | 

 Category

 Note

 The following models do not depend on any* parent* and apply to all records:

- 

[Contact Form](contacts.html)in the Contacts app

- 

[ Mailing List Contacts](../marketing/email_marketing/mailing_lists.html#marketing-mailing-list-contacts)in the Email Marketing app
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/essentials/property_fields.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](../finance.html)|
- [previous](keyboard_shortcuts.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Odoo essentials](../essentials.html)»
- [Property fields]()