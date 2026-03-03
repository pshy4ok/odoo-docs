> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html

---

[docs](../../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.html)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../../shipping_receiving.html)|
- [previous](moves_history.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Reporting](../reporting.html)»
- [Inventory dashboards]()

# Inventory dashboards[](#inventory-dashboards)

The following dashboards, available via the[ Odoo Dashboards](../../../../productivity/dashboards.html)app, allow you to monitor and analyze core metrics related to warehouse operations and management, as well as stock management:

- 

[Warehouse Daily Operations dashboard](#inventory-dashboards-warehouse-daily-operations-dashboard): monitors task completion and scheduled activities

- 

[ Operation analysis dashboard](#inventory-dashboards-operation-analysis-dashboard): measures efficiency KPIs

- 

[ Warehouse Metrics dashboard](#inventory-dashboards-warehouse-metrics-dashboard): assesses stock value and quantity

 To access these dashboards, go to the** Dashboards** app, then, in the left panel, navigate to the Logistics section and click the name of the relevant dashboard. The dashboard opens in the main view.

Note

 The[ rights to access](../../../../productivity/dashboards.html#dashboards-access-and-sharing)Odoo dashboards are based on user groups, and are managed within the** Dashboards** app. By default, the Operation analysis and Warehouse Metrics dashboards are only visible to, and can only be accessed by, users with admin access to the** Inventory** app.

See also

- 

[ Using Odoo dashboards](../../../../productivity/dashboards.html#dashboards-use-dashboards)

- 

[Customizing Odoo dashboards](../../../../productivity/dashboards/build_and_customize_dashboards.html#build-and-customize-dashboards-customize)

## Warehouse Daily Operations dashboard[](#warehouse-daily-operations-dashboard)

The Warehouse Daily Operations dashboard provides a real-time view of critical outstanding tasks across receipts, deliveries, and internal transfers, allowing warehouse managers to prioritize work and prevent bottlenecks. It immediately identifies overdue operations, as well as transfers that have not yet been assigned to an employee. It also forecasts scheduled activity for the next 7 days.

### Navigate the dashboard[](#navigate-the-dashboard)

Three cards at the top of the dashboard show the following information:

- 

Late deliveries: indicates the number of open deliveries with a past scheduled date and/or past deadline date.

Note

 If delivery is configured using a multi-step route with push logic, the delivery is not generated until the previous operation is confirmed.

- 

Late receptions: indicates the number of open receipts with a past scheduled date and/or past deadline date.

- 

Late internal transfers: indicates the number of open internal transfers with a past scheduled date and/or past deadline date.

The following charts and tables are available:

- 

Transfers to be assigned: shows open transfers that have no responsible user assigned.

Tip

 For a more precise analysis, filter the dashboard by operation type via the search bar.

- 

Open transfers to date: shows open transfers by operation, by date.

Tip

 By default, the Transfers to be assigned and Open transfers to date charts are shown by day. To see data by Weeks,Months, or Weeks, hover over the chart and click the dropdown in the top-right corner.

- 

Open receptions to date: shows the number of open receipts per responsible user.

- 

Open late receipts: shows the ten oldest open receipts with a past scheduled date and/or deadline date, in descending order.

- 

Open internal transfers to date: shows the number of open internal transfers per responsible user.

- 

Open late internal transfers: shows the ten oldest open internal transfers with a past scheduled date and/or deadline date, in descending order.

- 

Open deliveries to date: shows the number of open deliveries per responsible user.

- 

Open late deliveries: shows the ten oldest open deliveries with a past scheduled date and/or deadline date, in descending order.

- 

Receptions next 7 days: shows the number of open receipts for the next seven days.

- 

Deliveries next 7 days: shows the number of open deliveries for the next seven days.

## Operation analysis dashboard[](#operation-analysis-dashboard)

The Operation analysis dashboard focuses on KPIs related to the efficiency and accuracy of stock movements. It helps identify areas for process improvement by showing metrics like the average time transfers are overdue, the average time between creation and validation of transfers, and the percentage of on-time transfers. It also provides insights into delivery accuracy by showing the percentage of products actually delivered versus ordered.

Tip

- 

 By default, this dashboard shows data for All time. To show data for a specific period, click** All time above the dashboard and select or define the appropriate period.

- 

For a more precise analysis, filter the dashboard by operation type via the search bar.

### Navigate the dashboard[](#id1)

Four cards at the top of the dashboard show the following information:

- 

Avg Delay: indicates the average number of days, in decimal format, that completed deliveries were overdue (i.e., the date the delivery status changed to Done minus the scheduled date for the delivery) in the selected period.

Note

 Deliveries that are completed earlier than their scheduled date contribute a negative delay value to the calculation of the KPI.

- 

Avg Lead Time: indicates the average number of days, in decimal format, between the creation and the validation of transfers.

- 

Fill rate: indicates the percentage of products delivered in relation to the total number of products ordered.

Note

 When no backorder is created, this KPI decreases.

- 

On Time Operations: indicates the percentage of transfers made on time for the selected operation (i.e., the transfer date is less than or equal to scheduled date for the transfer).

The following charts are available:

- 

Fill Rate by Demand: shows the percentage of products delivered in relation to the total number of products ordered.

Tip

 When no backorder is created, this KPI decreases.

- 

On Time rate by Demand: shows the percentage of transfers made on time by product.

- 

Internal lead time: shows the average time between the creation and the validation of transfers by operation.

- 

Moves lines count by operation: shows the total number of completed stock move lines by operation type over the selected period.

- 

Weekly Stock Moves Lines by operation: shows the total number of completed stock move lines weekly, by operation type.

- 

Transfer count by responsible and operation: shows the number of transfers by employee, detailing the type of operation.

- 

Quantity of stock adjustments by category: shows adjusted stock quantity, by product category.

- 

Qty scrapped product by category: shows the quantity of product scrapped, by product category.

## Warehouse Metrics dashboard[](#warehouse-metrics-dashboard)

The Warehouse Metrics dashboard provides a high-level view of the value and availability of stock. It enables monitoring of stock reservation levels both in quantity and value, identification of products with negative stock, and analysis of stock distribution and value across the most used locations and top products. It also tracks important details like the creation date of stock, so warehouse or purchasing managers can identify slow-moving or stagnant products and take action, such as promoting, discounting, or returning products.

Note

 The value of stock depends on the valuation method used.

Tip

 For a more precise analysis, filter the dashboard by product via the search bar.

### Navigate the dashboard[](#id2)

Three cards at the top of the dashboard show the following information:

- 

Share reserved stock Qty: indicates the quantity of stock reserved in relation to the total quantity of stock on hand, both as a percentage and number.

- 

Share reserved stock value: indicates the value of reserved stock in relation to the total value of stock on hand, both as a percentage and number.

- 

Lines with negative stock: indicates the number of inventory lines with a negative stock quantity.

The following charts are available:

- 

Available & Reserved Stock Quantity: shows the quantity of available stock (i.e., stock on hand minus reserved stock) and the quantity of reserved stock, per most-used location. At the top right of the chart, click Top Products to see this information for the top products, i.e., the products with the highest quantities.

- 

Available & Reserved Stock Value: shows the value of available stock (i.e., stock on hand minus reserved stock) and the value of reserved stock, per most-used location. At the top right of the chart, click Top Products to see this information for the top products, i.e., the products with the most total value.

- 

Ageing stock qty by product and creation date: shows, by product, the quantity of stock that has been held since its creation. To change the creation date period, hover over the chart then select the desired period from the dropdown.

Note

 For products not tracked by lot/serial number, this chart only displays the date of first receipt except if the stock went down to 0.

- 

Ageing stock value by product and creation date: shows, by product, the value of stock that has been held since its creation. To change the creation date period, hover over the chart then select the desired period from the dropdown.

- 

Top 10 products with negative stock: shows the ten products with the most negative stock. Depending on the situation, manual stock corrections may be needed for products shown here. By default, this is shown as a donut chart; click Top 10 at the top right of the chart to see this in list form.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/reporting/dashboards.rst)

### Navigation

- [ index](../../../../../genindex.html)
- [modules](../../../../../py-modindex.html)|
- [next](../../shipping_receiving.html)|
- [previous](moves_history.html)|
- [Odoo 19.0 documentation](../../../../../index.html)»
- [User Docs](../../../../../applications.html)»
- [Supply Chain](../../../../inventory_and_mrp.html)»
- [Inventory](../../../inventory.html)»
- [Warehouses and storage](../../warehouses_storage.html)»
- [Reporting](../reporting.html)»
- [Inventory dashboards]()