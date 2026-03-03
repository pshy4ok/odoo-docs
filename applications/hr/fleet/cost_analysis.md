> Source: https://www.odoo.com/documentation/19.0/applications/hr/fleet/cost_analysis.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/fleet/cost_analysis.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/fleet/cost_analysis.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/fleet/cost_analysis.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/fleet/cost_analysis.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/fleet/cost_analysis.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/fleet/cost_analysis.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/fleet/cost_analysis.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/fleet/cost_analysis.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/fleet/cost_analysis.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/fleet/cost_analysis.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/fleet/cost_analysis.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/fleet/cost_analysis.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/fleet/cost_analysis.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/fleet/cost_analysis.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/fleet/cost_analysis.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/fleet/cost_analysis.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/fleet/cost_analysis.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/fleet/cost_analysis.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/fleet/cost_analysis.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/fleet/cost_analysis.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../payroll.html)|
- [previous](accidents.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Fleet](../fleet.html)»
- [Cost analysis report]()

# Cost analysis report[](#cost-analysis-report)

The** Fleet** app allows for analysis on[ total vehicle costs](#fleet-total-costs), including both contract costs and service and repair charges. Data can be adjusted to view total costs by[ vehicle](#fleet-by-vehicle)or[ driver](#fleet-by-driver). Additionally, costs can be compared with the previous year, quarter, or month, to view changes in fleet costs over time.

## Total costs[](#total-costs)

To view the* Cost Analysis Report*, navigate to Fleet app ‣ Reporting ‣ Costs. The default report shows a bar chart of service and contract costs for the current year, organized by month.

Example

 In this report, it is possible to determine that June had the highest total costs, with almost $14,000 dollars in contract and repair costs, while January had the lowest costs, with less than $2,000 of contract costs and no repairs.

## Cost by vehicle[](#cost-by-vehicle)

Some companies want to view costs not by month, but by vehicle. This allows fleet managers to determine which vehicles cost the most to keep on the road, aiding in decision making for future purchases and repairs.

To view these metrics, open the default[ cost analysis report](#fleet-total-costs). Next, click into the search bar, and click Vehicle under the** Group By column.

Example

 From this report, it can be determined the` Toyota Corolla` with the license plate` STU-1718` cost the most, with almost $14,000 in costs for the year. Additionally, the both` Nissan Micro` vehicles and the` Ford Focus` cost the least, with under $5,000 in total costs each.

## Cost by driver[](#cost-by-driver)

Another useful metric is to determine which drivers incur the most repair costs, allowing fleet managers to determine which vehicles to assign which drivers. To view this configuration, open the default[ cost analysis report](#fleet-total-costs). Next, click into the search bar, and click Driver under the** Group By column. Finally, click the**(Pivot)icon.

The report now shows the totals for both Contract and Service costs for each driver in the database. This allows fleet managers to see which drivers incur the most repair costs.

Example

 This report shows that` Sandra Elvis` had no service costs for the year, while both` Doris Cole` and` David Armstrong` had almost $9,000 in repairs. While this does not explain why those two drivers incurred the most costs, it is possible for the fleet manager to[ investigate the service records](service.html#fleet-view-services)for those two drivers, to determine why there were such high costs for the year.

## Detailed comparison[](#detailed-comparison)

All reports in the** Fleet** app are able to compare costs from previous time periods, either year, quarter, or month. To view a detailed cost comparison between the third and fourth quarter, open the default[ cost analysis report](#fleet-total-costs), then click the**(Pivot)icon. Next, click into the search bar and click Q4 in the** Filters column, then Date: Previous Period in the** Comparison column.

The report now shows detailed contract and service costs for each vehicle, with a Variation column, showing increases or decreases in costs from the third and fourth quarter of the current year.

Example

 In this example, it can be determined that the` Ford Focus` had the greatest change in terms of lowered total costs, with a 75.25% reduction in costs. Additionally, the` Nissan Micro` with the license plate of` DEF-456` was the only vehicle with an overall increase in total costs, with an increase of 41.78%.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/fleet/cost_analysis.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../payroll.html)|
- [previous](accidents.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Fleet](../fleet.html)»
- [Cost analysis report]()