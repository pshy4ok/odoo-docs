> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing/reporting/delayed.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/manufacturing/reporting/delayed.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](allocation.html)|
- [previous](../reporting.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Reporting](../reporting.html)»
- [Delays]()

# Delays[](#delays)

Odoo’s* Manufacturing* app displays* delays* in manufacturing orders through the Delayed Productions filter. If the MO’s end date exceeds its deadline, the deadline is highlighted in red to draw attention to the delay.

## Deadline calculation[](#deadline-calculation)

The MO deadline depends on how the MO was created, and is calculated as follows:

- 

**Make To Order**: the MO deadline is the* Sales Order Delivery Date*.

- 

**Replenishment**: the MO deadline is* today + Manufacturing Lead Time*.

- 

**Manually created MO**: the deadline field remains empty.

Important

 The MO* deadline* is not the same as the MO* end date*.

The end date is computed as:
\[\text{End date} = \text{Scheduled start date} +\text{Total duration of all operations}\]

## Filters[](#filters)

Several additional filters are available to help track delays:

- 

Delayed Productions: the MO’s* scheduled start date* is later than the deadline.

- 

Late: the MO’s* scheduled end date* exceeds the deadline, highlighted in red.

- 

Late Availability: one or more required components are not available before the deadline. For example, a confirmed purchase order or manufacturing order for components is scheduled to end* after* the MO deadline.

- 

Components Available: all components are available to begin production.

## Use case[](#use-case)

Consider an MO with a deadline of** September 17th**:

- 

If production on the MO starts after September 17th, it appears in the Delayed Productions filter.

- 

If required components are scheduled to arrive after September 17th, the MO appears in the Late Availability filter.

- 

If the MO has a scheduled end date after September 17th, it appears in the Late filter.

By combining these indicators, planners can quickly identify where production is at risk of missing delivery commitments.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/manufacturing/reporting/delayed.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](allocation.html)|
- [previous](../reporting.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Reporting](../reporting.html)»
- [Delays]()