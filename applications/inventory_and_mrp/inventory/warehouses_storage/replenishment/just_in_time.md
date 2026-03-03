> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](report.html)|
- [previous](reordering_rules.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Replenishment](../replenishment.html)»
- [Just in time logic]()

# Just in time logic[](#just-in-time-logic)

*Just-in-time logic* in Odoo minimizes storage costs by placing orders precisely to meet deadlines. This is achieved using the[ forecasted date](#inventory-warehouses-storage-forecasted-date), which determines when replenishment is necessary to avoid overstocking. For example, for a product with a 5-day total lead time and a sales order delivery date in 10 days, Odoo waits 5 days to place the order, ensuring it arrives just in time for delivery.

The forecasted date is the** earliest possible date** to receive a product if the replenishment process starts immediately. It is calculated by summing the lead times linked to the replenishment process, such as[ vendor lead times](lead_times.html#inventory-warehouses-storage-purchase-lt)and[ purchasing delays](lead_times.html#inventory-warehouses-storage-purchase-security-lt)for purchases, or[ manufacturing lead times](lead_times.html#inventory-warehouses-storage-manuf-lt)for production. This works with both automatic and manual reordering rules.

Tip

 If utilizing just-in-time logic feels risky, consider adding buffer time or[ adjusting lead times](lead_times.html)for more flexibility. While lead times and just-in-time logic provide additional control, reordering rules work perfectly fine without them. Keeping delivery dates on SOs as their* creation date* ensures purchases are immediately triggered when needed.

## Forecasted date and to order quantity[](#forecasted-date-and-to-order-quantity)

The* forecasted date* is the earliest receipt date for a product, if it is ordered right now. It is calculated by summing the lead times linked to the product’s replenishment process. The total of these lead times, added to the current date, determines when Odoo checks for demanded stock.

To view the forecasted date go to Inventory app ‣ Operations ‣ Replenishment to access the[ replenishment report](report.html), then click the**(info)icon for the desired reordering rule. The Replenishment Information pop-up window displays the Forecasted Date and various lead times.

The just-in-time logic ensures replenishment occurs only when required to meet forecasted demand, reducing the risk of overstocking.

Note

 Just-in-time logic determines the exact timing of replenishment. If you want to extend this logic to also consider near-future demand beyond the forecast date, see[ Horizon Days](report.html#inventory-warehouses-storage-horizon-days)

If the forecasted quantity falls below the minimum on the forecasted date, replenishment is triggered immediately to prevent shortages. If the quantity falls below the minimum after the forecasted date, replenishment is deferred.

The To Order quantity is defined as the total demand on the forecasted date.

By scheduling purchase orders according to combined lead times, Odoo minimizes inventory while ensuring that future demand is met on time.

Example

 A manual reordering rule is set up with no minimum or maximum quantities.

- 

Vendor lead time is 4 days, and the days to purchase is 2 days.

- 

Today’s date is October 2.

- 

These add up to 6 days, making the forecasted date, October 8.

A confirmed SO for 5 units has a delivery date of October 8th (6 days from today). This demand will appear on the replenishment report today, in the To Order field.

However, if the delivery date were later than October 8th, it would not yet appear on the report. Odoo only displays quantities to replenish when they fall within the forecasted date window, ensuring orders are placed precisely when needed.

Important

 SOs scheduled after the Forecasted Date are not included in the Forecast quantities of a reordering rule. However, they do appear in the forecasted report, since it reflects the long-term forecasted quantity. To access the forecasted report, click**(area chart)icon on the replenishment report.

See also

- 

[ Reordering Rules](reordering_rules.html)

- 

[Replenishment Report](report.html)

- 

[Lead Times](lead_times.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/just_in_time.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](report.html)|
- [previous](reordering_rules.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Replenishment](../replenishment.html)»
- [Just in time logic]()