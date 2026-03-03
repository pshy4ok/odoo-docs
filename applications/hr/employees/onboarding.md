> Source: https://www.odoo.com/documentation/19.0/applications/hr/employees/onboarding.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/employees/onboarding.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/employees/onboarding.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/employees/onboarding.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/employees/onboarding.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/employees/onboarding.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/employees/onboarding.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/employees/onboarding.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/employees/onboarding.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/employees/onboarding.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/employees/onboarding.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/employees/onboarding.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/employees/onboarding.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/employees/onboarding.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/employees/onboarding.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/employees/onboarding.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/employees/onboarding.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/employees/onboarding.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/employees/onboarding.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/employees/onboarding.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/employees/onboarding.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](departments.html)|
- [previous](new_employee.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Employees](../employees.html)»
- [Onboarding]()

# Onboarding[](#onboarding)

When a new employee is hired, it is important to have an onboarding procedure that can be followed. This ensures that information, equipment, and training are provided to the employee and any other necessary steps for the business are assigned to the correct individuals.

Proper onboarding ensures that new employees are given all the information and tools needed to be successful in their roles and have a smooth transition to their new job.

Note

 Depending on the installed applications, additional steps may appear in the onboarding plan.

## View onboarding plan[](#view-onboarding-plan)

Before onboarding can begin, it is recommended to check the default onboarding plan that comes preconfigured with the** Employees** app. To view the current default plan, navigate to Employees app ‣ Configuration ‣ Onboarding / Offboarding, then click Onboarding to view the detailed onboarding plan form.

The plan form displays the following information:

- 

Plan Name: The specific name for the onboarding plan.

- 

Model: Specifies where this plan can be used. In this case, in the** Employees** app. This field cannot be modified.

- 

Department: If left blank (the default setting) this plan is available for all departments. Limit the use of the plan to a specific department by selecting the department using the drop-down menu.

- 

Activities To Create: This tab lists all the onboarding steps. Each row displays:

  - 

Activity Type: The specific activity for the step. The default options are To-Do,Email,Call,Meeting,Document, and Certifications. If the** Sign** app is installed, a Signature option is available.

  - 

Summary: A one line description of the step.

  - 

Assignment: Chooses who completes the activity, relative to the new hire:

    - 

Ask at launch: Choose the user in the Assigned To field when[ launching the onboarding plan](#employees-launch-plan).

    - 

Default user: Choose a user who always handles this activity. Defined in the Assigned to field.

    - 

Coach: Assigns the employee’s coach as defined on the employee record.

    - 

Manager: Assigns the employee’s manager as defined on the employee record.

    - 

Employee: The new hire completes the activity.

    - 

Fleet Manager: Assigns the designated** Fleet** app manager. This option is only available if the** Fleet** app is installed.

  - 

Assigned to: This field remains blank, unless Default user is selected for the Assignment field. If Default user is selected, this field is populated with the selected user.

  - 

Interval: The time when the activity is active.

  - 

Unit: The set time interval, either days,weeks, or months.

  - 

Trigger: How scheduling is determined for the activity. Options are either Before Plan Date or After Plan Date.

Example

 A laptop must be set up and registered to a new employee the day before they start work. The person who performs this step should always be the IT Manager, Abby Jones.

To configure this activity with these parameters, the Activity Type is set to To-Do, with a summary of Assign Laptop. The Assignment field is set to Default user, and the Assigned to field is set to Abby Jones. The Interval is 1, and the Unit is set to days. The Trigger is Before Plan Date.

Note

 In a multi-company database, a Company field also appears. Selecting a company for an onboarding plan restricts the plan to* only* that company.

### Onboarding plan steps[](#onboarding-plan-steps)

The default Onboarding plan includes three default steps. All steps are To-Do activities, and are scheduled for the day the onboarding plan is launched (0 days Before Plan Date).

- 

Setup IT Materials: The manager must gather and configure all IT materials.

- 

Plan Training: The manager must plan the training for the new employee.

- 

Training: The new employee must complete the training planned by the manager.

## Modify onboarding plan[](#modify-onboarding-plan)

A single onboarding plan works only if the flow works for the entire company.

Note

 If the onboarding plan is universal, add to or modify the default onboarding plan. If department-specific onboarding plans are needed,[create a new onboarding plan](#employees-create-plan)and limit the plan to a department.

To modify the default plan, first navigate to Employees app ‣ Configuration ‣ Onboarding / Offboarding, then click on Onboarding.

To modify a step, click on it. In the* Open: Activities* pop-up window, make any desired modifications to the step, then click Save.

To add a new step, click Add a line at the bottom of the listed activities in the* Activities To Create* tab, and a blank* Create Activities* pop-up window appears. Enter all the information in the pop-up window, then click Save & Close if there are no other steps to add, or click Save & New if more steps are needed.

## Create onboarding plan[](#create-onboarding-plan)

Some companies require different onboarding plans, when there are department-specific onboarding procedures that do not apply to the whole company. For these cases, a new department-specific onboarding plan must be created.

To create a new onboarding plan, navigate to Employees app ‣ Configuration ‣ Onboarding / Offboarding. Click the New button in the upper-left corner, and a blank* Employee Plans* form loads.

Enter the Plan Name, and select the Department using the drop-down menu. This creates a plan* exclusively* for that department.

Add the various onboarding activities by clicking Add a line in the* Activities To Create* tab, and[ configure each activity](#onboarding-plan-form).

Example

 A company specializing in the manufacturing and selling of outdoor metal furniture may have a large factory that produces the products, and a separate sales office. This company may have two separate onboarding plans, one for factory workers, and one for office workers.

The onboarding plan for the factory workers is set for the Manufacturing department, and includes specialized tasks relating to factory jobs. These include gathering the new employees uniform and safety gear, assigning a safety course, emailing their team about the new hire, going over benefits, and more.

## Launch onboarding plan[](#launch-onboarding-plan)

After an employee has been hired and their employee profile[ is created](../recruitment/offer_job_positions.html#recruitment-new-employee), navigate to the desired employee’s profile by clicking on their Kanban card on the** Employees** app dashboard, then click the Launch Plan button on their employee profile, and a blank* Launch Plan* pop-up window loads.

The top of the screen displays a button for each available plan, as well as a button for the various available activities. Click the desired onboarding plan to select it. Then, using the calendar selector, set a date in the Due Date field. This is typically the employee’s first day, but any date can be selected.

The* Plan Summary* section of the* Launch Plan* pop-up window displays all the steps in the selected plan, along with the user icon for the person assigned to each activity.

Click the Schedule button, and Odoo schedules everything in the plan according to their respective due dates.

All scheduled activities appear in the both chatter of the employee profile, and in the chatter of the users with assignments relating to the plan.

Note

 If any activity assignments were configured to Ask at launch, an Assigned to field appears on the* Launch Plan* pop-up window. Using the drop-down menu, select the user responsible for all the unassigned activities.

Important

 Onboarding can only be launched for[ users](../../general/users.html)of the database. If there is any missing information on the employee’s profile, a warning listing the information needed appears.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/employees/onboarding.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](departments.html)|
- [previous](new_employee.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Employees](../employees.html)»
- [Onboarding]()