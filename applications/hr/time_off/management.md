> Source: https://www.odoo.com/documentation/19.0/applications/hr/time_off/management.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/time_off/management.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/time_off/management.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/time_off/management.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/time_off/management.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/time_off/management.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/time_off/management.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/time_off/management.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/time_off/management.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/time_off/management.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/time_off/management.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/time_off/management.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/time_off/management.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/time_off/management.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/time_off/management.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/time_off/management.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/time_off/management.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/time_off/management.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/time_off/management.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/time_off/management.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/time_off/management.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](reporting.html)|
- [previous](my_time.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Time off](../time_off.html)»
- [Management]()

# Management[](#management)

Time off and allocation requests undergo an approval process before being granted. Requests either need one or two approvals, if any, depending on how the specific type of time off is configured. All these configurations can be found under the* Management* section of the** Time Off** application.

Only users who can[ approve allocation and time off requests](../employees/new_employee.html#employees-work-info-tab)see the Management section in the** Time Off** application.

## Manage time off[](#manage-time-off)

To view time off requests that need approval, navigate to Time Off app ‣ Management ‣ Time Off. Doing so reveals the All Time Off page.

The only time off requests that are visible on this page belong to employees the user either has Time Off Officer or Administrator access rights for in the** Time Off** application.

The default filter on the All Time Off page is** Waiting For Me. This filter only presents time off requests that need to be approved for current employees on the user’s team, with a status of either To Approve or Second Approval.

On the left side of the All Time Off page, there are various grouping options that can be used to narrow down the presented time off requests, located beneath the Status and Department headings.

Since only time off requests that need to be approved are shown, the only Status options are All,To Approve, and Second Approval.

The various departments the user is a member of, and manages employees under, also appear on the left side of the page, under Departments.

Note

 If no requests fall under one of the status options or departments, that status or department is** not** visible on the left-side menu.

To only display time off requests for specific departments, click on the Department on the left-hand side of the page. Only requests within the selected department are then presented.

The status column displays the status of each request, with the status highlighted in a specific color.

The To Approve and Second Approval requests are highlighted in yellow, and are the only ones that appear in the list by default.

If the** Waiting For Me filter is removed, all statuses appear.

Approved requests are highlighted in green,To Submit(drafts) requests are highlighted in blue, and the Refused requests are highlighted in gray.

To approve a time off request, click the** Approve button at the end of the line.

To validate a time off request that has already been approved, and is waiting on a second approval, click the** Validate button at the end of the line.

To refuse a request, click the** Refuse button at the far end of the line.

For more details, click anywhere on the time off request line (except for the** Approve,**Validate icon, and** Refuse buttons). Doing so loads that specific time off request form. Depending on the rights of the user, changes can be made.

To modify the request, make any desired changes to the form. All changes are automatically saved.

It is also possible to approve, validate, or refuse the request from this form. Click the Approve button to approve, the Validate button to validate, or the Refuse button to refuse the request.

## Manage allocations[](#manage-allocations)

To view allocations that need approval, navigate to Time Off app ‣ Management ‣ Allocations. Doing so reveals the Allocations page.

The user is only presented with allocations for employees they have either Time Off Officer or Administrator access rights for in the** Time Off** application.

The default filters configured on the Allocations page are First Approval and My Team. These default filters only present employees that the user manages and are awaiting their first approval. Approved and refused allocation requests are not shown.

The left side of the Allocations page has various grouping options to narrow down the presented allocation requests.

The Status options are:All,To Approve,Refused, and Approved. Click on a specific Status to view only requests with that specific status.

To view all allocation requests, regardless of status, click All under the Status heading.

It is also possible to display allocation requests by department. Click on the desired Department on the left side of the Allocations page, to only present allocations for that specific department.

Note

 The groupings on the left side** only** present allocation requests that fall under the default filters of My Team and Active Employee, if those default filters are not removed from the Search…bar. Only the statuses for allocation requests that fall under those filters are presented on the left side.

For example, if there are no requests with a status of To Submit, that status option does not appear in the left-hand side of the Allocations page.

All departments for the user’s employees appear in the list. If there are no allocation requests that fall under that department matching the preconfigured filters, the list is blank.

It is always possible to remove any of the preconfigured filters, by clicking the**(remove)icon on the specific filter to remove it.

The status column displays the status of each request, with the status highlighted in a specific color. The To Approve requests are highlighted in yellow, and if the default First Approval filter is removed, the Approved requests are highlighted in green, and the Refused requests are highlighted in gray.

To approve an allocation request, click the** Approve button at the end of the line. To refuse a request, click the** Refuse button.

If more details are needed, click anywhere on the allocation request line (except for the** Approve or** Refuse buttons) to view the specific request in detail, via the allocation request form.

Depending on the rights of the user, changes can be made to the allocation request form that appears. To modify the request, make any desired changes to the form. All changes are automatically saved.

It is also possible to approve or refuse the request from this form. Click the Approve button to approve, or the Refuse button to refuse the request.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/time_off/management.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](reporting.html)|
- [previous](my_time.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Time off](../time_off.html)»
- [Management]()