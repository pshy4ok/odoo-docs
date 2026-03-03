> Source: https://www.odoo.com/documentation/19.0/applications/services/helpdesk/advanced/track_and_bill.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/helpdesk/advanced/track_and_bill.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/helpdesk/advanced/track_and_bill.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/helpdesk/advanced/track_and_bill.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/helpdesk/advanced/track_and_bill.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/helpdesk/advanced/track_and_bill.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/helpdesk/advanced/track_and_bill.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/helpdesk/advanced/track_and_bill.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/helpdesk/advanced/track_and_bill.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/helpdesk/advanced/track_and_bill.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/helpdesk/advanced/track_and_bill.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/helpdesk/advanced/track_and_bill.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/helpdesk/advanced/track_and_bill.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/helpdesk/advanced/track_and_bill.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/helpdesk/advanced/track_and_bill.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/helpdesk/advanced/track_and_bill.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/helpdesk/advanced/track_and_bill.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/helpdesk/advanced/track_and_bill.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/helpdesk/advanced/track_and_bill.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/helpdesk/advanced/track_and_bill.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/helpdesk/advanced/track_and_bill.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../../productivity.html)|
- [previous](close_tickets.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Helpdesk](../../helpdesk.html)»
- [Advanced](../advanced.html)»
- [Track and bill time]()

# Track and bill time[](#track-and-bill-time)

Odoo** Helpdesk** provides teams with the ability to track the amount of hours spent working on a ticket, and to bill a customer for that time. Through integrations with the** Sales**,**Timesheets**,**Project** and** Accounting** applications, customers can be charged once the work is completed, or before it has even begun.

Danger

 Since the* Track & Bill Time* features require integration with other applications, enabling them may result in the installation of additional modules or applications.

Installing a new application on a* One-App-Free* database triggers a 15-day trial. At the end of the trial, if a paid subscription has not been added to the database, it will no longer be active or accessible.

## Configure track and bill time features[](#configure-track-and-bill-time-features)

Before a customer can be invoiced for support services, the* Track & Bill Time* features** must** be enabled on each** Helpdesk** team individually.

### Enable track and bill time on a helpdesk team[](#enable-track-and-bill-time-on-a-helpdesk-team)

To view and enable the* Track & Bill Time* features on a** Helpdesk** team, first navigate to Helpdesk app ‣ Configuration ‣ Helpdesk Teams. Then, select a team from the list, or create a[ new one](../../helpdesk.html). This reveals a team’s settings page.

On the team’s settings page, scroll to the Track & Bill Time section. Check the boxes labeled Timesheets and Time Billing.

After the Timesheets box is checked, a new field appears, labeled Project.

Note

 If this is the first time this feature has been enabled on this database, the page may need to be manually saved and refreshed before the Project field appears.

The project selected in this field represents where all the timesheets for this team’s tickets are recorded. Click into the Project drop-down menu to select a project.

To create a new project where the timesheets are recorded, click into the Project drop-down menu, type a name for the project, and then click Create from the drop-down menu beneath.

#### Configure service products[](#configure-service-products)

When the Time Billing feature is enabled, a new product is created in the** Sales** app called* Service on Timesheets*. This product can be found under Sales app‣ Products ‣ Products. Then, search for` Service on Timesheets` in the search bar. This is the product that is used when invoicing for* post-paid support services*** after** they have been completed.

Select Service on Timesheets from the product page. This reveals the product detail form. The product is configured with the Product Type set to Service and the Invoicing Policy set to Based on Timesheets. Make any necessary changes to the product record, such as the Cost or Sales Price.

In order to invoice for support services** before** the work has been completed (also known as* prepaid support services*), a separate product with a different invoicing policy must be created.

To create a new service product, go to Sales app ‣ Products ‣ Products, and click New. This reveals a blank product detail form.

On the new product form, add a Product Name, and set the Product Type to Service. Then, set the Invoicing Policy to Prepaid/Fixed Price. This means an invoice can be generated and payment can be received for this product before any timesheets entries have been recorded for these services.

Finally, set the Sales Price, and confirm that the unit of measure is set to Hours.

## Invoice prepaid support services[](#invoice-prepaid-support-services)

When support services are billed on a fixed price, an invoice can be created before any work is completed on the issue. In this case, a service product with the Invoicing Policy set to* Prepaid/Fixed Price* is used, like[ the section above](#helpdesk-configure-service-products).

### Create a sales order with prepaid product[](#create-a-sales-order-with-prepaid-product)

To invoice a customer for prepaid support services, first create a sales order (SO) with the support services product. To do this, go to Sales app ‣ Orders ‣ Quotations. Then, click New to reveal a blank quotation form.

Then, fill out the quotation form with the customer information.

Go to the Order Lines tab of the quotation and click Add a product. Then, select the* prepaid services product* when[ configuring the service product](#helpdesk-configure-service-products). Update the Quantity field with the number of hours.

After updating any other necessary information,Confirm the quotation. This converts the quotation into an SO.

### Create and send an invoice for prepaid services[](#create-and-send-an-invoice-for-prepaid-services)

After the SO has been confirmed, click the Create Invoice button. This opens a Create invoice(s)pop-up window.

If no down payment is collected, the Create Invoice type can remain as Regular Invoice. If a[ down payment](../../../sales/sales/invoicing/down_payment.html)is collected, choose between either Down payment (percentage)or Down payment (fixed amount).

When the necessary information has been entered, click Create Draft.

The invoice can then be sent to the customer for payment.

### Create helpdesk ticket for prepaid services[](#create-helpdesk-ticket-for-prepaid-services)

To create a** Helpdesk** ticket for prepaid services, navigate to Helpdesk and click the Tickets button to reveal a specific team’s pipeline. Click New to create a new ticket.

On the blank ticket form, create a ticket Title, and enter the Customer information.

When the customer name is added, the Sales Order Item field automatically populates with the most recent prepaid sales order item that has time remaining.

### Track hours on helpdesk ticket[](#track-hours-on-helpdesk-ticket)

Time spent working on a** Helpdesk** ticket is tracked on the** Timesheets** tab on the specific ticket.

On the ticket detail form, click on the Timesheets tab and click Add a line. Choose an Employee, add a Description of the task, and enter the number of Hours Spent.

As new lines are added to Timesheets tab, the Remaining Hours on SO field, at the bottom-right of the tab, is automatically updated.

Note

 If the number of hours on the Timesheets tab exceeds the number of hours sold, the Remaining Hours of SO turns red.

As hours are added to the Timesheets tab, they are automatically updated in the Delivered field on the SO, as well.

## Invoice post-paid support services[](#invoice-post-paid-support-services)

When support services are billed based on the amount of time spent on an issue, an invoice cannot be created before the total number of hours required to solve the problem have been entered on a timesheet. In this case, a service product with the Invoicing Policy set to Based on Timesheets is used, like the one that is automatically created after[ the Time Billing](#helpdesk-configure-service-products)feature is enabled.

### Create a sales order with a time-tracked product[](#create-a-sales-order-with-a-time-tracked-product)

To invoice a customer for post-paid support services, first create a SO with the* Service on Timesheets* product. To do this, go to Sales app ‣ Orders ‣ Quotations. Then, click New to reveal a blank quotation form.

Fill out the quotation with the customer information.

On the Order Lines tab, click Add a product. Select the Service on Timesheets product. After updating any other necessary information,Confirm the quotation.

Important

 Unlike with the prepaid services quotation, Odoo does** not** allow an invoice to be created at this time. Since services were** not** performed, nothing was delivered, so there is nothing to invoice.

### Create a helpdesk ticket for time-tracked services[](#create-a-helpdesk-ticket-for-time-tracked-services)

To record a timesheet entry for time-tracked services, go to the Helpdesk app, and select the appropriate team for which these services apply.

If there is already an existing ticket for this issue, select it from the Kanban view. This opens the ticket details form. If there is no existing ticket for this customer issue, click New to create a new ticket and enter the necessary customer information on the blank ticket details form.

After selecting or creating a ticket, go to the Sales Order Item drop-down menu. Select the SO created in the previous step.

### Track support hours on a ticket[](#track-support-hours-on-a-ticket)

In order to create an invoice for a product based on timesheets, hours need to be tracked and recorded. At this point, the service is considered* delivered*. To record hours for this support service, click on the Timesheets tab of the ticket.

Click Add a Line to record a new entry. Select an Employee from the drop-down menu, and record the time spent in the Hours Spent column.

Repeat these steps until all timesheet entries have been recorded.

### Create an invoice for hours tracked on a ticket[](#create-an-invoice-for-hours-tracked-on-a-ticket)

If no new timesheets are needed, then create an invoice and send it to the customer.

To do this, return to the SO by clicking on the Sales Order smart button at the top of the ticket.

Before creating the invoice, confirm that the number in the Delivered column matches the total number of Hours Spent listed in the Timesheets tab on the ticket.

Then, click Create Invoice. This opens a Create invoice(s)pop-up window.

If no down payment is collected, the Create Invoice type can remain as Regular Invoice. If a down payment is collected, choose between either Down payment (percentage)or Down payment (fixed amount).

Important

 Use the Timesheets Period field if this invoice should** only** include timesheets from a certain time period. If this field is left blank,**all** applicable timesheets that have not yet been invoiced are included.

When the necessary information has been entered, click Create Draft. The invoice can then be reviewed, edited, and sent to the customer for payment.

See also

- 

[ Units of measure](../../../inventory_and_mrp/inventory/product_management/configure/uom.html)

- 

[Down payments](../../../sales/sales/invoicing/down_payment.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/helpdesk/advanced/track_and_bill.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../../productivity.html)|
- [previous](close_tickets.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Helpdesk](../../helpdesk.html)»
- [Advanced](../advanced.html)»
- [Track and bill time]()