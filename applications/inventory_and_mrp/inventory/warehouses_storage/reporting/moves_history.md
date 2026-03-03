> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](dashboards.html)|
- [previous](locations.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Reporting](../reporting.html)»
- [Moves history report]()

# Moves history report[](#moves-history-report)

The* Moves History* report in Odoo* Inventory* provides a detailed record of product movements (containing past and current locations), lot numbers, and reasons for movement. Reports can be generated for any time frame, making this report essential for analyzing stock levels, monitoring inventory turnover, and identifying any discrepancies in inventory.

Note

 The reporting feature is only accessible to users with[ admin access](../../../../general/users/access_rights.html).

To access the moves history report, go to Inventory app ‣ Reporting ‣ Moves History.

## Navigate the report[](#navigate-the-report)

In the report, the columns represent:

- 

Date: calendar date and time of the stock move.

- 

Reference: description of the reason for the stock move or quantity change, such as a receipt number (e.g.`WH/IN/00012`).

- 

Product: name of the product involved in the move.

- 

Lot/Serial Number: specifies the lot or serial number of the tracked product being moved.

- 

From: source location of the moved product.

- 

To: destination location of the moved product.

- 

Quantity: number of products moved.

- 

Unit: unit of measure of the products moved.

- 

Status: indicates the move status, which can be Done,Available(ready for action), or Partially Available(insufficient quantities to complete the operation).

### Search options[](#search-options)

Use the following search options to customize the Moves History report to display relevant information

 The Filters section allows users to search among pre-made and custom filters to find specific stock records.

- 

To Do: show stock move records that are in progress. This includes lines with a Status column value of Available or Partially Available.

- 

Done: completed stock moves, with a Status of Done.

- 

Incoming: displays move records from vendor locations.

- 

Outgoing: displays move records to customer locations, including customer returns.

- 

Internal: displays move records from one internal location to another.

- 

Manufacturing: shows records where products were produced from the virtual, production[ location](../inventory_management/use_locations.html).

- 

Date: select this drop-down menu to access various date filter options and view stock moves from a specific month, quarter, or year.

- 

Last 30 Days: show records that occurred in the last thirty days.

- 

Last 3 Months: show records from the last three months.

The Group By section allows users to add pre-made and custom groupings to the search.

- 

Product: group records by product.

- 

Status: group records by the three status types:Done,Available, and Partially Available.

- 

Date: group records by Year,Quarter,Month,Week, or Day.

- 

Transfers: group records by operation number, e.g.`WH/OUT/00012`,`WH/MO/00211`.

- 

Location: group records by source location (the From column in this report).

- 

Category: group records by product category. To configure these, go to Inventory app ‣ Configuration ‣ Products: Product Categories.

- 

Batch Transfer: group records by[ batch](../../shipping_receiving/picking_methods/batch.html).

To save the current applied filters and groups, so the same information can be easily accessed after closing this page, click Save current search.

Optionally, tick the Default filter checkbox to make this current view the default filter when opening the Moves History report. Or tick the Shared checkbox to make the search option available to other users.

Lastly, click the Save button.

See also

[ Search, filter, and group records](../../../../essentials/search.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/moves_history.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](dashboards.html)|
- [previous](locations.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Reporting](../reporting.html)»
- [Moves history report]()