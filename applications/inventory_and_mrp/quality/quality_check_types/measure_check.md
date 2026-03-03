> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/quality/quality_check_types/measure_check.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](picture_check.html)|
- [previous](pass_fail_check.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Quality](../../quality.html)»
- [Quality check types](../quality_check_types.html)»
- [Measure quality check]()

# Measure quality check[](#measure-quality-check)

In Odoo* Quality*, a* Measure* check is one of the quality check types that can be selected when creating a new quality check or quality control point (QCP).*Measure* checks prompt users to measure a certain aspect of a product and record the measurement in Odoo. For the quality check to pass, the recorded measurement must be within a certain* tolerance* of a* norm* value.

## Create a Measure quality check[](#create-a-measure-quality-check)

There are two distinct ways that* Measure* quality checks can be created. A single check can be manually created. Alternatively, a QCP can be configured that automatically creates checks at a predetermined interval.

This documentation only details the configuration options that are unique to* Measure* quality checks and QCPs. For a full overview of all the configuration options available when creating a single check or a QCP, see the documentation on[ quality checks](../quality_management/quality_checks.html#quality-quality-management-quality-checks)and[ quality control points](../quality_management/quality_control_points.html#quality-quality-management-quality-control-points).

### Quality check[](#quality-check)

To create a single* Measure* quality check, navigate to Quality ‣ Quality Control ‣ Quality Checks, and click New. Fill out the new quality check form as follows:

- 

In the Type drop-down field, select the Measure quality check type.

- 

In the Team drop-down field, select the quality team responsible for managing the check.

- 

In the Instructions text field of the Notes tab, enter instructions for how the picture should be taken.

### Quality control point (QCP)[](#quality-control-point-qcp)

To create a QCP that generates* Measure* quality checks automatically, navigate to Quality ‣ Quality Control ‣ Control Points, and click New. Fill out the new QCP form as follows:

- 

In the Type drop-down field, select the Measure quality check type. Doing so causes two new fields to appear:Norm and Tolerance.

  - 

Use the first text-entry field of the Norm field to record the ideal measurement that the product should conform to. Use the second text-entry field to specify the unit of measurement that should be used.

  - 

The Tolerance field features two sub-fields:from and to. Use the from field to specify the minimum acceptable measurement, and the to field to specify the maximum acceptable measurement.

- 

In the Team drop-down field, select the quality team responsible for managing the checks created by the QCP.

- 

In the Instructions text field, enter instructions for how the measurement should be taken.

## Process a Measure quality check[](#process-a-measure-quality-check)

Once created, there are multiple ways that* Measure* quality checks can be processed. If a quality check is assigned to a specific inventory, manufacturing, or work order, the check can be processed on the order itself. Alternatively, a check can be processed from the check’s page.

### From the check’s page[](#from-the-check-s-page)

To process a* Measure* quality check from the check’s page, begin by navigating to Quality ‣ Quality Control ‣ Quality Checks, and select a quality check. Follow the Instructions for how to take the measurement.

After taking the measurement, record the value in the Measure field on the quality check form. To manually pass or fail the check, click Pass or Fail at the top-left corner of the check.

Alternatively, if the quality check is assigned to a QCP for which* norm* and* tolerance* values have been specified, click Measure at the top-left corner of the check instead. Doing so automatically marks the check as* Passed* if the recorded value is within the specified* tolerance*, or* Failed* if the value is outside of it.

### On an order[](#on-an-order)

To process a* Measure* quality check on an order, select a manufacturing order or inventory order (receipt, delivery, return, etc.), for which a check is required. Manufacturing orders can be selected by navigating to Manufacturing ‣ Operations ‣ Manufacturing Orders, and clicking on an order. Inventory orders can be selected by navigating to Inventory, clicking the# To Process button on an operation card, and selecting an order.

On the selected manufacturing or inventory order, a purple Quality Checks button appears at the top of the page. Click the button to open the Quality Check pop-up window, which shows all of the quality checks required for that order.

To process a* Measure* quality check, measure the product as instructed, then enter the value in the Measure field on the pop-up window. Finally, click Validate to register the recorded value.

If the value entered is within the range specified in the Tolerance section of the QCP, the quality check passes and the pop-up window closes. The rest of the manufacturing or inventory order can then be processed as usual.

However, if the value entered is outside of the specified range, a new pop-up window appears, titled Quality Check Failed. The body of the pop-up shows a warning message that states,You measured # units and it should be between # units and # units., as well as the instructions entered in the Message If Failure tab of the QCP. At the bottom of the pop-up, two buttons appear:Correct Measure and Confirm Measure.

If the measurement was not entered correctly and should be changed, select Correct Measure. Doing so re-opens the Quality Check pop-up window. Enter the corrected measurement in the Measure field, and then click Validate to complete the check.

If the measurement was entered correctly, click Confirm Measure instead, and the quality check fails. Follow any instructions that were listed on the Quality Check Failed pop-up window.

If a quality alert must be created, click the Quality Alert button that appears at the top of the manufacturing or inventory order after the check fails. Clicking Quality Alert opens a quality alert form on a new page.

See also

 For a complete guide on how to fill out the quality alert form, view the documentation on[ quality alerts](../quality_management/quality_alerts.html).

### On a work order[](#on-a-work-order)

When configuring a QCP that is triggered during manufacturing, a specific work order can also be specified in the Work Order Operation field on the QCP form. If a work order is specified, a* Measure* quality check is created for that specific work order, rather than the manufacturing order as a whole.

*Measure* quality checks configured for work orders** must** be completed from the* Shop Floor* module. To do so, begin by navigating to Manufacturing ‣ Operations ‣ Manufacturing Orders. Select an MO that includes a work order for which a* Measure* quality check is required.

On the MO, select the Work Orders tab, and click the Open Work Order (external link icon)button on the line of the work order to be processed. On the resulting Work Orders pop-up window, click the Open Shop Floor button to open the* Shop Floor* module.

When accessed from a specific work order, the* Shop Floor* module opens to the page for the work center where the order is configured to be processed, and isolates the work order’s card, so no other cards are shown.

Process the work order’s steps until the* Measure* quality check step is reached. Click on the step to open a pop-up window that includes instructions for how the measurement should be taken. After taking the measurement, enter it in the Measure field of the pop-up window, and then click Validate.

If the measurement entered is within the range specified in the Tolerance section of the QCP, the quality check passes, and the pop-up window moves on to the next step of the work order. However, if the measurement entered is outside of the specified range, a new pop-up window appears, titled Quality Check Failed.

The body of the Quality Check Failed pop-up window shows a message that states,You measured # units and it should be between # units and # units, as well as the instructions entered in the Message If Failure tab of the QCP. At the bottom of the pop-up window, two buttons appear:Correct Measure and Confirm Measure.

If the measurement was not entered correctly, and should be changed, select Correct Measure. Doing so opens a new pop-up window, titled Quality Check. Enter the corrected measure in the Measure field, and then click Validate to complete the check and close the pop-up window.

If the measurement was entered correctly, click Confirm Measure instead, and the quality check fails. Follow any instructions that were listed on the Quality Check Failed pop-up window.

If a quality alert must be created, exit the pop-up window by clicking the X (close)button in the top-right corner.

Then, click the⋮ (three vertical dots)button on the bottom-right corner of the work order card to open the What do you want to do?pop-up window.

On the What do you want to do?pop-up window, select the Create a Quality Alert button. Doing so opens a blank quality alert form in a new Quality Alerts pop-up window.

See also

 For a complete guide on how to fill out quality alert forms, view the documentation on[ quality alerts](../quality_management/quality_alerts.html).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/quality/quality_check_types/measure_check.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](picture_check.html)|
- [previous](pass_fail_check.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Quality](../../quality.html)»
- [Quality check types](../quality_check_types.html)»
- [Measure quality check]()