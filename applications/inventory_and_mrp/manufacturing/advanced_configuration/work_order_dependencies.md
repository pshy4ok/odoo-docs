> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../workflows.html)|
- [previous](using_work_centers.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Advanced configuration](../advanced_configuration.html)»
- [Work order dependencies]()

# Work order dependencies[](#work-order-dependencies)

When manufacturing certain products, specific operations may need to be completed before others can begin. In order to ensure operations are carried out in the correct order, Odoo* Manufacturing* features a* work order dependencies* setting. Enabling this setting allows for operations on a Bill of Materials (BoM) to be* blocked* by other operations that should occur first.

## Configuration[](#configuration)

The* work order dependencies* setting is not enabled by default. To enable it, begin by navigating to Manufacturing ‣ Configuration ‣ Settings. Then, enable the Work Orders setting, if it is not already active.

After enabling the Work Orders setting, the Work Order Dependencies setting appears below it. Enable Work Order Dependencies, then click Save to confirm the changes.

## Add dependencies to BoM[](#add-dependencies-to-bom)

Work order dependencies are configured on a product’s BoM. To do so, navigate to Manufacturing ‣ Products ‣ Bills of Materials, then select a BoM, or create a new one by clicking New.

Learn more

 For a complete guide on how to properly configure a new BoM, see the documentation on[ creating a bill of materials](../basic_setup/bill_configuration.html).

On the BoM, click on the Miscellaneous tab, then enable the Operation Dependencies checkbox. This makes a new Blocked By option available in the settings of the Operations tab.

Next, click on the Operations tab. On the top-right of the tab, click on the tab’s settings button, then enable the Blocked By checkbox. This makes a Blocked By field appear for each operation on the Operations tab.

In the line of the operation that should be blocked by another operation, click the Blocked By field, and an Open: Operations pop-up window appears. In the Blocked By drop-down field on the pop-up window, select the blocking operation that must be completed* before* the operation that is blocked.

Finally, save the BoM by clicking Save.

## Plan work orders using dependencies[](#plan-work-orders-using-dependencies)

Once work order dependencies have been configured on a BoM, Odoo* Manufacturing* is able to plan when work orders are scheduled, based on their dependencies. To plan the work orders for a manufacturing order, begin by navigating to Manufacturing ‣ Operations ‣ Manufacturing Orders.

Next, select a manufacturing order for a product with work order dependencies set on its BoM, or create a new manufacturing order by clicking New. If a new manufacturing order is created, select a BoM configured with work order dependencies from the Bill of Material drop-down field, then click Confirm.

After confirming the manufacturing order, select the Work Orders tab to view the work orders required to complete it. Any work orders that are* not* blocked by a different work order display a` Ready` tag in the Status section.

Work orders that are blocked by one or more work orders display a` Waiting for another WO` tag instead. Once the blocking work order(s) are completed, the tag updates to` Ready`.

To schedule the manufacturing order’s work orders, click the Plan button at the top of the page. After doing so, the Scheduled Start Date field for each work order on the Work Orders tab auto-fills with the scheduled start date and time. A blocked work order is scheduled at the end of the time period specified in the Expected Duration field of the work order that precedes it.

Example

 A manufacturing order is created for Product A. The manufacturing order has two operations: Cut and Assemble. Each operation has an expected duration of 60 minutes, and the Assemble operation is blocked by the Cut operation.

The Plan button for the manufacturing order is clicked at 1:30 pm, and the Cut operation is scheduled to begin immediately. Since the Cut operation has an expected duration of 60 minutes, the Assemble operation is scheduled to begin at 2:30 pm.

### Planning by workcenter[](#planning-by-workcenter)

To see a visual representation of how work orders are planned, navigate to the Work Orders Planning page by going to Manufacturing ‣ Planning ‣ Planning by Workcenter. This page shows a timeline of all the work orders scheduled for each operation.

If one work order is blocked by the completion of another, the work order that is blocked is shown as scheduled to start after the work order blocking it. In addition, an arrow connects the two work orders, leading from the blocking operation to the blocked operation.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/manufacturing/advanced_configuration/work_order_dependencies.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../workflows.html)|
- [previous](using_work_centers.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Advanced configuration](../advanced_configuration.html)»
- [Work order dependencies]()