> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/maintenance/add_new_equipment.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/maintenance/add_new_equipment.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/maintenance/add_new_equipment.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/maintenance/add_new_equipment.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](maintenance_calendar.html)|
- [previous](../maintenance.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Supply Chain](../../inventory_and_mrp.html)»
- [Maintenance](../maintenance.html)»
- [Add new equipment]()

# Add new equipment[](#add-new-equipment)

In Odoo,*equipment* refers to any item that is used in everyday operations, including the manufacturing of products. This can mean a piece of machinery on a production line, a tool that is used in different locations, or a computer in an office space. Equipment registered in Odoo can be owned by the company that uses the Odoo database, or by a third party, such as a vendor in the case of equipment rentals.

Using Odoo* Maintenance*, it is possible to track individual pieces of equipment, along with information about their maintenance requirements. To add a new piece of equipment, navigate to the Maintenance module, select Equipments ‣ Machines & Tools ‣ Create, and configure the equipment as follows:

- 

Equipment Name: the product name of the piece of equipment

- 

 Equipment Category: the category that the equipment belongs to; for example, computers, machinery, tools, etc.; new categories can be created by navigating to Configuration ‣ Equipment Categories and clicking Create

- 

 Company: the company that owns the equipment; again, this can be the company that uses the Odoo database, or a third-party company

- 

 Used By: specify if the equipment is used by a specific employee, department, or both; select Other to specify both an employee and a department

- 

 Maintenance Team: the team responsible for servicing the equipment; new teams can be created by navigating to Configuration ‣ Maintenance Teams and selecting Create; the members of each team can also be assigned from this page

- 

 Technician: the person responsible for servicing the equipment; this can be used to assign a specific individual in the event that no maintenance team is assigned or when a specific member of the assigned team should always be responsible for the equipment; any person added to Odoo as a user can be assigned as a technician

- 

 Used in location: the location where the equipment is used; this is a simple text field that can be used to specify locations that are not work centers, like an office, for example

- 

 Work Center: if the equipment is used at a work center, specify it here; equipment can also be assigned to a work center by navigating to Maintenance ‣ Equipments ‣ Work Centers, selecting a work center or creating a new one using the Create button, and clicking the Equipment tab on the work center form

##  Include additional product information[](#include-additional-product-information)

The Product Information tab at the bottom of the page can be used to provide further details about the piece of equipment:

- 

Vendor: the vendor that the equipment was purchased from

- 

 Vendor Reference: the reference code assigned to the vendor

- 

 Model: the specific model of the piece of equipment

- 

 Serial Number: the unique serial number of the equipment

- 

 Effective Date: the date that the equipment became available for use; this is used to calculate the MTBF

- 

 Cost: the amount the equipment was purchased for

- 

 Warranty Expiration Date: the date on which the equipment’s warranty will expire

##  Add maintenance details[](#add-maintenance-details)

The Maintenance tab at the bottom of the page provides information about the failure frequency of the piece of equipment:

- 

Expected Mean Time Between Failure: the average number of days the equipment is expected to operate between failures. This number can be configured manually.

- 

Mean Time Between Failure: the average number of days the equipment operates between failures. This number is calculated automatically based on previous failures, and cannot be configured manually.

- 

Estimated Next Failure: the estimated date the equipment may experience its next failure. This date is calculated automatically based on the data in the Mean Time Between Failure and Latest Failure fields, and cannot be configured manually.

- 

Latest Failure: the most recent date on which the equipment failed. This date is based on the creation date of the equipment’s most recent maintenance request, and cannot be configured manually.

- 

Mean Time To Repair: the average number of days needed to repair the equipment. This number is calculated automatically based on the duration of previous maintenance requests, and cannot be configured manually.

Tip

 To see any open maintenance requests for a piece of equipment, go to the page for the equipment, and click the Maintenance smart button at the top of the page.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/maintenance/add_new_equipment.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](maintenance_calendar.html)|
- [previous](../maintenance.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Supply Chain](../../inventory_and_mrp.html)»
- [Maintenance](../maintenance.html)»
- [Add new equipment]()