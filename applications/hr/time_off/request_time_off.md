> Source: https://www.odoo.com/documentation/19.0/applications/hr/time_off/request_time_off.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/time_off/request_time_off.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/time_off/request_time_off.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/time_off/request_time_off.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/time_off/request_time_off.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/time_off/request_time_off.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/time_off/request_time_off.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/time_off/request_time_off.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/time_off/request_time_off.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/time_off/request_time_off.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/time_off/request_time_off.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/time_off/request_time_off.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/time_off/request_time_off.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/time_off/request_time_off.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/time_off/request_time_off.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/time_off/request_time_off.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/time_off/request_time_off.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/time_off/request_time_off.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/time_off/request_time_off.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/time_off/request_time_off.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/time_off/request_time_off.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](my_time.html)|
- [previous](allocations.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Time off](../time_off.html)»
- [Request time off]()

# Request time off[](#request-time-off)

When employees wish to take time off, they first submit a time off request through the** Time Off** application. Once their request has been submitted, it is then reviewed by either the employee’s manager or their time off officer (depending on who the employee’s[ time off approver is](../employees/new_employee.html#employees-approvers)).

Note

 If the time off type the employee is requesting[ does not require approval](../time_off.html#time-off-time-off-requests), the time off is automatically approved, and does not need to be reviewed.

## Submit time off request[](#submit-time-off-request)

To request time off, click the New button in the top-left corner of the** Time Off** app dashboard, and a New Time Off pop-up form loads.

Fill out the[ fields on the form](#time-off-fields), and then click Save & Close to submit the request.

Tip

 Requesting time off can be done either form the main** Time Off** app dashboard, or by navigating to Time Off ‣ My Time ‣ My Time Off, and clicking New.

### Time off fields[](#time-off-fields)

Enter the following information on the New Time Off request form:

- 

Time Off Type: Using the drop-down menu, select the type of time off being requested.

- 

Dates: Enter the dates that the time off falls under. There are two fields to populate: the start and end dates. Click on either date field and a popover calendar appears.

Click on the start date, then click on the end date. The selected start and end dates are circled, and the dates between them are highlighted (if applicable).

If only requesting time off for a single day, click on the start date, then click the same date again for the end date.

When the correct dates are selected, click the Apply button.

The selected dates now populate the two portions of the Dates field.

If the selected Time Off Type is configured to have the time off taken in hours, the following two fields also appear:

  - 

Half Day: If the time off request is for a half day, tick this checkbox. When this is selected, the second date field disappears, and is replaced with a drop-down menu. From that drop-down menu, select either Morning or Afternoon to indicate which half of the day is being requested off.

  - 

Custom Hours: If the time off requested is not a whole or half day, tick this checkbox. If selected, a From and To field appears beneath this option. Using the drop-down menu, select the start and end time for the time off request.

- 

Requested (Days/Hours): This field updates automatically once the Date section is completed. If the Date section is modified, this section automatically updates to reflect the total time off requested. This field is in either hours or days, depending on how the selected[ Time Off Type](../time_off.html#time-off-time-off-types)is configured.

- 

Description: Enter a description for the time off request. This should include any details that managers and approvers may need to approve the request.

- 

Supporting Document: This field** only** appears if the[ Time Off Type](../time_off.html#time-off-time-off-types)selected allows for the attachment of documents. Click the** Attach File button, and a file explorer window appears.

Navigate to the desired files that should be attached, select them, then click The Open button. The files then appear on the time off request form. Multiple documents can be attached, if necessary.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/time_off/request_time_off.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](my_time.html)|
- [previous](allocations.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Time off](../time_off.html)»
- [Request time off]()