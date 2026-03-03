> Source: https://www.odoo.com/documentation/19.0/applications/hr/attendances/management.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/attendances/management.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/attendances/management.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/attendances/management.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/attendances/management.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/attendances/management.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/attendances/management.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/attendances/management.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/attendances/management.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/attendances/management.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/attendances/management.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/attendances/management.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/attendances/management.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/attendances/management.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/attendances/management.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/attendances/management.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/attendances/management.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/attendances/management.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/attendances/management.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/attendances/management.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/attendances/management.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](attendance_logs.html)|
- [previous](attendance_onboarding.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Attendances](../attendances.html)»
- [Work approvals and overtime]()

# Work approvals and overtime[](#work-approvals-and-overtime)

Odoo’s** Attendances** app requires management oversight in order to ensure all logged attendances are correct, especially overtime hours and incomplete shifts.

## Management dashboard[](#management-dashboard)

All attendance records that require approval, typically due to overlapping work entries or unapproved time off, are managed from a centralized management dashboard. To access this, navigate to Attendances app ‣ Management.

The Management dashboard only displays attendance records for current employees that need to be approved, in a default list view. This is due to the two default filters in the search bar, the To Approve and Active Employees.

Each attendance record displays the following information:

- 

Employee: The name of the employee.

- 

Check In: The date and time the employee checked in.

- 

Check Out: The date and time the employee checked out.

- 

Worked Time: The number of worked hours the employee logged.

- 

Worked Extra Hours: The amount of overtime worked.

- 

Extra Hours: The total approved extra hours.

## Approvals and refusals[](#approvals-and-refusals)

Attendance records can be approved and refused directly from the[ Management dashboard](#attendances-dashboard). At the far-right of each record,**Approve and** Refuse buttons appear. Click the corresponding button to either approve or refuse the logged attendance record.

Note

 When approving or refusing attendance records from the Management dashboard, it is** not** possible to view the details of the attendance record.

### Partial approvals[](#partial-approvals)

It is possible to approve a portion of the logged Extra Hours and not the full amount. To approve only a portion of overtime, click into an attendance record to view the details.

The top half of the record displays the specific check in and check out details, including the method used. The Check In and Check Out information in the top half of the form can be modified, if needed. Click into the desired field, and make any needed changes.

The bottom half of the form contains the* Overtime Details* tab. This tab lists the overtime rules used to calculate the extra hours, along with the pay rate and status. The extra hours listed in this tab can be modified, allowing for partial overtime approval.

Click into the Extra Hours (encoded)field of the line being modified. Enter the amount of hours being approved in an` HH:MM` format, then click** Approve at the end of the line.

After editing and approving the Extra Hours (encoded)field, the status changes to Approved, and the Extra Hours field in the top half of the form updates to display the approved overtime.

Important

 Once partial overtime is approved, it is still possible to deny overtime by clicking the** icon next to the Extra Hours field in the top half of the form, or clicking** Refuse at the end of the overtime entry in the* Overtime Details* tab.

Note

 Occasionally, verifying an employee’s location when checking-in may be needed. The method the employee checked-in to work is found on the individual record, in the Mode field.

The Mode field is not modifiable, as it only logs the method the attendance record was created.

The possible options are:

- 

Kiosk: The employee physically checked in or out using a[ kiosk](kiosks.html)device. The employee was present at the kiosk to check-in.

- 

Systray: The employee checked in or out[ directly from the database](check_in_check_out.html). Depending on the IP Address displayed on the detailed attendance record, the employee’s location at the time of check-in can be determined.

- 

Manual: The record was created manually in the** Attendances** app. This is typically done by management, to add a missing record.

## Convert overtime to time off[](#convert-overtime-to-time-off)

Some companies allow for the conversion of overtime into time off. To convert all or a portion of overtime into time off, navigate to Attendances app ‣ Management. Click on the desired attendance record to view the specific attendance details.

In the* Overtime Details* tab, adjust the amount of overtime being converted to time off in the Extra Hours (encoded)field, if necessary. Next, click the checkbox in the Compensable as Time Off column, indicating the overtime should be converted to time off. Click** Approve at the end of the line, and the status changes to Approved, and the Extra Hours field in the top half of the form updates to reflect the approved overtime.

## Create attendance records[](#create-attendance-records)

When necessary, users with the required[ access rights](../employees/new_employee.html#employees-work-info-tab)are able to create attendance records manually in the** Attendances** app. Some situations requiring this is when employees forget to check in and out for shifts, as employees cannot retroactively create attendance records.

To add a missing attendance record, navigate to Attendances app ‣ Overview ‣ Dashboard. Click the New button in the upper-left corner to open a* Create* pop-up window. Enter the following information on the form, then click Save & Close:

- 

Employee: Select the employee the record is being created for. The signed-in user populates this field, by default.

- 

Check In: Using the calendar, select the check in date and time, then click Apply. By default, the current date is selected, and the time is set to` 12:00:AM`.

- 

Check Out: Using the calendar, select the check out date and time, then click Apply. By default, the following date is selected, and the time is set to` 12:00:AM`.

- 

Worked Time: This field is automatically populated with the difference from the selected Check In and Check Out times. This field** cannot** be modified.

- 

Extra Hours: This field is* not* modifiable as overtime must be[ approved](#attendances-approve-refuse). This field displays zero (`00:00`) by default.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/attendances/management.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](attendance_logs.html)|
- [previous](attendance_onboarding.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Attendances](../attendances.html)»
- [Work approvals and overtime]()