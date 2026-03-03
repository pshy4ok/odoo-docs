> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../barcode.html)|
- [previous](edi.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Advanced](../advanced.html)»
- [Purchase & Vendor analysis dashboard]()

# Purchase & Vendor analysis dashboard[](#purchase-vendor-analysis-dashboard)

The* Purchase & Vendor analysis* dashboard, available in the[ Odoo Dashboards](../../../productivity/dashboards.html)app, offers various metrics to evaluate purchasing performance and vendor reliability.

The dashboard tracks financial data like total and average purchase amounts and the number of purchase orders. It also provides KPIs for supplier performance, such as the average time to receive products and the percentage of quantities received on time. This makes it possible to rank vendors and optimize procurement strategy accordingly.

To access the* Purchase & Vendor analysis* dashboard, go to the** Dashboards** app, then, in the left panel, navigate to the Logistics section and click the name of the dashboard. The dashboard opens in the main view.

See also

- 

[ Using Odoo dashboards](../../../productivity/dashboards.html#dashboards-use-dashboards)

- 

[Customizing Odoo dashboards](../../../productivity/dashboards/build_and_customize_dashboards.html#build-and-customize-dashboards-customize)

Note

 The[ access rights](../../../productivity/dashboards.html#dashboards-access-and-sharing)for Odoo dashboards are based on user groups, and are managed within the Dashboards app. By default, the Purchase & Vendor analysis dashboard is only visible to, and can only be accessed by, users with admin access to the** Inventory** app.

## Navigate the dashboard[](#navigate-the-dashboard)

Tip

- 

 By default, this dashboard shows data for All time. To show data for a specific period, click** All time above the dashboard and select or define the appropriate period.

- 

For a more precise analysis, filter the dashboard by vendor via the search bar.

Eight cards at the top of the dashboard show the following information:

- 

Purchased value: indicates the total value of purchases during the selected period.

- 

Average order value: indicates the average purchase amount per order during the selected period.

- 

Number of orders: indicates the number of purchase orders during the selected period.

- 

Quantity ordered: indicates the quantity of products ordered during the selected period.

- 

Days to receive: indicates the average number of days between the order and receipt of purchased products (i.e., between the order deadline of the purchase order and the expected arrival of the purchase order line).

Note

 The expected arrival date is not impacted by a change to the scheduled date on the receipt.

- 

Days to Confirm: indicates the average number of days before a purchase order is confirmed (i.e., between the creation date of the RFQ and the confirmation date of the purchase order).

- 

Supplier service level: indicates the quantity received versus the quantity purchased, as a percentage.

Note

 This KPI is impacted by purchases with future expected receipts.

- 

On time deliveries: indicates the percentage of products received on time (based on the expected arrival date on purchase order lines)

The following charts are available:

- 

Purchase Value by confirmation date: shows the total value of confirmed purchases by date.

- 

% On time deliveries by vendor: shows the percentage of products received on time, by vendor (based on expected arrival on purchase order lines.)

- 

Top vendors by amount: shows the ranking of vendors by total value of purchase orders and number of purchase orders.

- 

Top vendors by lead time in days: shows the average number of days required to receive purchased products, by vendor (Order deadline purchase order-Expected arrival purchase order line).

Note

 The expected arrival date is not impacted by a change to the scheduled date on the receipt.

- 

Average product purchased cost by confirmation week: shows the average unit cost of products purchased, by week in which the purchase order is confirmed.

- 

Top purchase orders by value: lists the ten purchase orders with the highest total value, in descending order.

- 

Top 10 late receipts: lists the ten receipts with the longest delay after the expected receipt date.

- 

Top purchased products: lists the ten products with the highest total purchase amount, in descending order.

- 

Purchase Orders by Buyer: shows the percentage of purchases by buyer.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/purchase/advanced/purchase_dashboard.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../../barcode.html)|
- [previous](edi.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Advanced](../advanced.html)»
- [Purchase & Vendor analysis dashboard]()