> Source: https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)

- [Master](https://www.odoo.com/documentation/master/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../subcontracting.html)|
- [previous](shop_floor_overview.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Shop Floor](../shop_floor.html)»
- [Shop Floor time tracking]()

# Shop Floor time tracking[](#shop-floor-time-tracking)

By signing in to the Odoo* Shop Floor* module as* operators*, employees are able to track the amount of time they spend working on each work order.

Odoo tracks the time it takes to complete each work order, as well as the time each operator spends on each work order.

## Operator sign in[](#operator-sign-in)

To sign in to the* Shop Floor* module as an operator, sign in to the Odoo database, and open the Shop Floor module. The employee profile that is signed in to the database is automatically signed in as an operator.

All active operators are listed in the operator panel on the left side of the module. The panel can be opened or collapsed by clicking the show/hide panel (white square with black column on left side)button, located in the top-left corner of the module.

To sign in to* Shop Floor* as a different employee, click the+ Add Operator button at the bottom of the panel. Doing so opens the Select Employee pop-up window, which lists every employee that is able to sign in to the module.

Click on a specific employee to sign in using their profile. If no PIN code is required to sign in as that employee, the profile will be signed in automatically.

If a PIN code is required, a Password?pop-up window appears, showing a number pad, from which the code can be entered. Enter the code using the number pad, and click Confirm to sign in to the* Shop Floor* module.

Note

 A PIN code can be set for each employee, which must be entered each time they sign in to the* Shop Floor* module, check in or out in the* Kiosk Mode* of the* Attendances* application, or sign in as a cashier in the* Point of Sale* application.

To set an employee PIN, navigate to the Employees app, and select a specific employee. At the bottom of the employee’s form, click on the HR Settings tab, and enter a numerical code in the PIN Code field.

Once an employee is signed in to the module, their name appears in the operator panel, along with every other employee that has signed in. While the panel can list multiple employees, only one employee can be active at any given time, on a single instance of the* Shop Floor* module.

Click on an employee’s name to make their profile active. The active employee appears highlighted in blue, while employees that are signed in, but not active, have their names faded out.

To sign out a specific employee from the module, click the X (remove)button next to their name, in the operator panel.

## Track work order duration[](#track-work-order-duration)

To track time spent working on a work order, begin by selecting the employee working on it from the operator panel.

Next, navigate to the page for the work center where the work order is scheduled to be carried out. This can be done by selecting the work center from the top navigation in the* Shop Floor* module, or by clicking the name of the work center on the card for the manufacturing order (MO) that the work order is a part of.

On the page for the work center, find the card for the work order. Once work begins, click the header of the work order card to start timing the duration it takes to complete. This duration is displayed by a timer on the header of the work order card, which tracks the collective time spent working on the work order, by all employees.

In addition, the reference number of the work order appears in the operator panel, under the name of the employee working on it, along with a second timer, which tracks the amount of time the employee has spent on the work order individually. This timer only reflects work done during the current session, even if the employee has previously worked on the work order.

Employees are able to work on multiple work orders simultaneously, and track their time for each. The reference number for each work order being worked on appears below the employee’s name, along with a timer.

To pause the timer on the work order card, and remove the work order from below the employee’s name on the operator panel, click the header a second time.

Once the work order is completed, click the Mark as Done button at the bottom of the work order card, which causes the card to fade away. If the timer is still active, it stops once the card disappears completely.

## View work order duration[](#view-work-order-duration)

To view the duration of a work order, navigate to Manufacturing app ‣ Operations ‣ Manufacturing Orders, and select an MO.

To view and select MOs that have been completed and marked as* Done*, remove the To Do filter from the Search…bar, by clicking on the X (close)button on the right side of the filter.

On the page for the MO, click on the Work Orders tab to see a list of all work orders included in the MO. The time it took to complete each work order is displayed in the Real Duration column of the tab.

The* Real Duration* represents the total time spent working on the work order by all workers who worked on it. It includes time tracked in the* Shop Floor* module, as well as time tracked on the Work Orders tab of the MO itself.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/inventory_and_mrp/manufacturing/shop_floor/shop_floor_tracking.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../subcontracting.html)|
- [previous](shop_floor_overview.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Supply Chain](../../../inventory_and_mrp.html)»
- [Manufacturing](../../manufacturing.html)»
- [Shop Floor](../shop_floor.html)»
- [Shop Floor time tracking]()