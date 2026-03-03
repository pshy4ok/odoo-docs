> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](procurement_expenses_report.html)|
- [previous](analyze.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Advanced](../advanced.html)»
- [Vendor costs report]()

# Vendor costs report[](#vendor-costs-report)

With the* Purchase* application, users can track the fluctuation of vendor costs over time. This allows users to identify the most expensive vendors, and track seasonal changes.

## Create vendor costs reports[](#create-vendor-costs-reports)

To create a vendor costs report, first navigate to Purchase app ‣ Reporting ‣ Purchase to open the Purchase Analysis dashboard. By default, the dashboard displays a line chart overview of the Untaxed Total of POs (Purchase Orders) with a Confirmation Date for the current month, or of RFQs (Requests for Quotation) with a status of* Draft*,*Sent, or *Cancelled*.

### Add filters and groups[](#add-filters-and-groups)

On the top-right, click the**(pivot)icon to switch to pivot view.

Remove any default filters from the Search…bar. Then, click the**(down)icon to open the drop-down menu that contains the Filters,Group By, and Favorites columns.

Note

 Unless otherwise specified, the report displays data from both RfQs and POs. This can be changed by selecting either Requests for Quotation or Purchase Orders under the Filters column.

Under the Filters column, select a date range to use for comparison. The report can be filtered by either Order Date or Confirmation Date. Choose one from the list, and click the**(down)icon to specify the date range, either by month, quarter, or year.

Next, under the Group by column, select Vendor. Then, select Product, which is also located in the Group By column.

Note

 Selecting Product is** not** required for this report. However, it is recommended, as it provides additional insight into the performance of individual vendors. Additional selections can be made under the Group by heading as well, including Product Category,Status, and Purchase Representative.

To ensure the report is generated correctly, make sure that Vendor is the** first** selection made under the Group By column.

Next, make a selection under the Comparison heading. These options are only available after the date range is selected under the Filters column, and vary based on that range.Previous Period adds a comparison to the previous period, such as the last month or quarter.Previous Year compares the same time period from the previous year.

Note

 While multiple time-based filters can be added at once, only one comparison can be selected at a time.

### Add measures[](#add-measures)

After selecting the Filters,Group by, and Comparison settings, click out of the drop-down menu.

By default, the report displays with the following measures:Order,Total,Untaxed Total, and Count. Click Measures at the top-left to open the drop-down list of available measures. Click Average Cost to add it to the report. Select any additional measures to add to the report, or click on any of the already selected measures to remove them, if desired.

Tip

 It is recommended to run the report with at least Average Cost,Total, or Untaxed Total selected from the Measures list. Additional measures, such as Days to Receive, can be added to provide additional insights.

## View results[](#view-results)

After all of the[ filters and measures have been selected](#purchase-vender-cost-report-filters), the report generates in the pivot view. Click Insert in Spreadsheet to add the pivot view into an editable spreadsheet format within the* Documents* app.

Important

 The Insert in Spreadsheet option is only available if the* Documents Spreadsheet* module is installed.

Note

 The vendor costs report is also available in* graph* view. Click the**(area chart)icon to change to graph view. Click the corresponding icon at the top of the report to switch to a**(bar chart),**(line chart), or**(pie chart).

See also

 To save this report as a* favorite*, see[ Favorites](../../../essentials/search.html#search-favorites).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/purchase/advanced/vendor_costs_report.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](procurement_expenses_report.html)|
- [previous](analyze.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Purchase](../../purchase.html)»
- [Advanced](../advanced.html)»
- [Vendor costs report]()