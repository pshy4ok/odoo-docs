> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](subcontracting_resupply.html)|
- [previous](subcontracting_basic.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Subcontracting](../subcontracting.html)»
- [Basic subcontracting lead times]()

# Basic subcontracting lead times[](#basic-subcontracting-lead-times)

In Odoo, lead times are used to predict how long it takes to complete a certain action. For example, a* delivery lead time* can be set for a purchased product, which specifies the number of days it usually takes for the product’s vendor to delivery the product to the purchasing company.

For subcontracted products specifically, delivery lead times can be configured to take into account the amount of time required for the subcontractor to manufacture a product. Doing so allows the contracting company to better predict the delivery dates of subcontracted products.

Important

 Like all lead times in Odoo, lead times for subcontracted products are only an estimate, and are based on how long actions are* expected* to take.

Unforeseen circumstances can impact the completion of these actions, which means that lead times should not be viewed as guarantees.

## Configuration[](#configuration)

When using the[ basic subcontracting](subcontracting_basic.html)workflow to manufacture a product, a company is not responsible for supplying the subcontractor with the necessary components. This means that the only factors affecting the delivery date of a product are the amount of time it takes the subcontractor to manufacture and deliver it.

By assigning a product’s subcontractor a delivery lead time that considers both of these factors, the* Expected Arrival* date displayed on purchase orders (POs) for the product more accurately reflects the amount of time required for both manufacturing and delivery.

### Product delivery lead time[](#product-delivery-lead-time)

To set a delivery lead time for a product’s subcontractor, navigate to Inventory app ‣ Products ‣ Products, and select a subcontracted product.

Then, select the Purchase tab on the product’s page. If the subcontractor has not already been added as a vendor, do so now by clicking Add a line, and selecting the subcontractor in the Vendor column.

Once the subcontractor has been added, enter the number of days it takes them to manufacture and deliver the product, in the Delivery Lead Time column.

Note

 Multiple subcontractors can be added to the Purchase tab on a product’s page, and a different Delivery Lead Time can be set for each.

## Lead time workflow[](#lead-time-workflow)

After setting a delivery lead time for a product’s vendor, create an RfQ by navigating to Purchase app ‣ Orders ‣ Purchase Orders, and clicking New.

Specify the subcontractor in the Vendor field. Then, add the product in the Products tab by clicking Add a product, selecting the product in the Product column, and adding a quantity in the Quantity column.

Once a product has been added, the Expected Arrival field on the RfQ auto-populates with a date that reflects the vendor’s delivery lead time, as specified on the product’s page.

If the date needs to be adjusted, click on the Expected Arrival field to open a calendar popover, and select the desired date. Make sure not to choose a date sooner than the one that was auto-populated, unless the subcontractor has confirmed that they are able to deliver the product by that date.

Finally, click Confirm Order on the RfQ to turn it into a PO. At this point, the subcontractor should begin manufacturing the subcontracted product, before delivering it to the contracting company.

Example

 Bike retailer* Mike’s Bikes* works with a subcontractor —*Bike Friends*— to produce units of their* Tricycle* product.

On average, Bike Friends requires three days to manufacture a tricycle, plus an additional two days to deliver it to Mike’s Bikes.

As a result, Mike’s Bikes sets a delivery lead time of five days for tricycles manufactured by Bike Friends: three days for manufacturing, plus two days for delivery.

On May 3rd, Mike’s Bikes confirms a PO to purchase one tricycle from Bike Friends.

The Expected Arrival date listed on the PO is May 8th, five days after the Confirmation Date.

Bike Friends begins manufacturing the tricycle on May 3rd — the day that the PO is confirmed — and finishes on May 6th, three days later.

The tricycle is then shipped to Mike’s Bikes the same day, and they receive it on May 8th, two days later.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/manufacturing/subcontracting/basic_subcontracting_lead_times.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](subcontracting_resupply.html)|
- [previous](subcontracting_basic.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Subcontracting](../subcontracting.html)»
- [Basic subcontracting lead times]()