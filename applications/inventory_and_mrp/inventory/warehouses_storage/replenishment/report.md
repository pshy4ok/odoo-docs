> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](lead_times.html)|
- [previous](just_in_time.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Replenishment](../replenishment.html)»
- [Replenishment report]()

# Replenishment report[](#replenishment-report)

The* replenishment report* is an interactive dashboard that uses[ manual reordering rules](reordering_rules.html), lead times, and upcoming demands to forecast quantities of products that need restocking.

Reordering rules used on this dashboard are normal reordering rules, but the user benefits from a monitoring menu with extra options to manage suggestions for replenishment.

This enables users to anticipate future needs, keep less products on hand without the risk of running out, plan and consolidate orders.

## Navigate the replenishment report[](#navigate-the-replenishment-report)

To access the replenishment report, go to Inventory app ‣ Operations ‣ Replenishment.

Note

 Automatic reordering rules are available on this menu as well, but are hidden by default.

The fields and features unique to the replenishment dashboard are displayed below. For definitions of the other fields, go to the[ Create reordering rules section](reordering_rules.html#inventory-warehouses-storage-rr-fields).

By default, the quantity in the To Order field is the quantity required to reach the set Max Quantity. However, the To Order quantity can be adjusted by clicking on the field and changing the value. To replenish a product manually, click** Order.

Click** Snooze to temporarily deactivate the reordering rule for the set period, hiding the entry from the replenishment dashboard, when it is supposed to appear.

Tip

 Defining a Vendor allows filtering or grouping demands by the vendor. This simplifies the process of identifying products to order and can reduce shipment costs. Click the**(adjust settings)icon and select Vendor from the drop-down list to view the field on the report.

### Order to max[](#order-to-max)

If a reordering rule does not forecast the product to arrive below the minimum, the replenishment cannot be triggered, because it is seen as* unnecessary*. However, there can be instances where a product needs to be replenished even if it is not deemed* necessary*, such as when an order needs to be maximized to obtain better discounts, or to save on delivery costs.

First, select one or more products by ticking the appropriate checkbox. Then, click the Replenish button and select Order to Max. Doing so creates a request for quotation (RFQ) for the first possible replenishment date for each product for the maximum specified in the reordering rule.

### Horizon days[](#horizon-days)

*Horizon days* determine how many days ahead Odoo checks if the forecasted quantity will drop below reordering rule’s minimum. The feature is meant to help users plan replenishment in advance, by increasing the[ forecasted date](just_in_time.html#inventory-warehouses-storage-forecasted-date)on the[ replenishment report](#). Horizon days look ahead a specified number of days and trigger reordering rules as soon as the forecasted quantity falls below the minimum within that window, even if no replenishment is needed today.

Example

 Setting horizon days to` 7` ensures all manual reordering rules set to trigger within the next seven days appear on the replenishment report, allowing users to review and decide which products to order in advance.

To set horizon days, go to Inventory app ‣ Operations ‣ Replenishment, and click**** Manual in the left sidebar. In the menu that appears, set the number of Horizon days.

Example

- 

 Current date: Feb 18

- 

 On hand quantity: 10

- 

 Reordering rule: Min: 5, Max 10

- 

 Vendor lead time: 1 day

 8 units are needed for an SO on Feb 23. That means, on Feb 23, there will only be 2 units in stock.

**Without horizon days**

- 

 The demand appears on the replenishment report only on Feb 22, one day before the delivery date.

- 

Forecasted date: Feb 19 (current date + vendor lead time)

**With horizon days (4 or more days)**

- 

Odoo considers demand up to Feb 23 as relevant today (Feb 18)

- 

The need for 8 more units appears immediately in the replenishment report

- 

 Forecasted date: Feb 23 (current date + vendor lead time + horizon days)

## Replenishment information[](#replenishment-information)

In each line of the replenishment report, clicking the**(info)icon opens the Replenishment Information pop-up window, which displays the* lead times* and* forecasted date*.

For detailed information on how to use this feature for replenishment, go to the[ just-in-time](just_in_time.html)section.

### Select a warehouse[](#select-a-warehouse)

If a warehouse’s replenishment method is[ resupply from another warehouse](resupply_warehouses.html), check for available product quantities in other warehouses by opening the Replenishment Information pop-up window. Warehouses that can replenish the stock are listed under the Warehouses tab, and the Available Quantity shows the on-hand stock in each warehouse.

After selecting a sourcing warehouse, click Select Route Order button is clicked, the reordering rule will revert to its preferred route (Buy or Manufacture).

See also

[ Temporary Reordering Rules](../../../purchase/products/temporary_reordering.html#purchase-check-replenishment)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/report.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](lead_times.html)|
- [previous](just_in_time.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Replenishment](../replenishment.html)»
- [Replenishment report]()