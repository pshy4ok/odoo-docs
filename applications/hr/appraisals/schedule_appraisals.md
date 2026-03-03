> Source: https://www.odoo.com/documentation/19.0/applications/hr/appraisals/schedule_appraisals.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/appraisals/schedule_appraisals.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/appraisals/schedule_appraisals.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/appraisals/schedule_appraisals.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/appraisals/schedule_appraisals.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/appraisals/schedule_appraisals.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/appraisals/schedule_appraisals.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/appraisals/schedule_appraisals.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/appraisals/schedule_appraisals.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/appraisals/schedule_appraisals.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/appraisals/schedule_appraisals.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/appraisals/schedule_appraisals.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/appraisals/schedule_appraisals.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/appraisals/schedule_appraisals.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/appraisals/schedule_appraisals.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/appraisals/schedule_appraisals.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/appraisals/schedule_appraisals.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/appraisals/schedule_appraisals.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/appraisals/schedule_appraisals.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/appraisals/schedule_appraisals.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/appraisals/schedule_appraisals.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](new_appraisals.html)|
- [previous](../appraisals.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Appraisals](../appraisals.html)»
- [Schedule appraisals]()

# Schedule appraisals[](#schedule-appraisals)

Odoo’s** Appraisals** app helps managers run recurring performance reviews. Each review can include a self-assessment and can follow any schedule the company sets.

Regular appraisals turn day-to-day work into clear goals and measurable skill targets. They also supply the objective evidence HR needs for raises or promotions, and keep individual performance aligned with company KPIs.

Reviews can be[ scheduled automatically](#appraisals-auto)through an[ appraisal plan](#appraisals-appraisal-plan)that triggers evaluations at set intervals, or[ created manually](#appraisals-manual)whenever needed—such as before a promotion or department transfer.

## Automatic scheduling[](#automatic-scheduling)

To ensure no appraisal is missed, enable automatic scheduling by going to Appraisals app ‣ Configuration ‣ Settings.

The Appraisals Plan settings determine the frequency with which appraisals are scheduled.

### Appraisals plans[](#appraisals-plans)

By default, appraisals are preconfigured to be automatically created six months after an employee is hired, with a second appraisal exactly six months after that.

Once those two initial appraisals have been completed in the employee’s first year, following appraisals are only created once a year (every twelve months).

To modify this schedule, change the number of months in the blank fields under the Appraisals Plans section.

Important

 Changing the Appraisals Plans field updates** every** employee record whose Next Appraisal Dates is empty.

### Appraisals automation[](#appraisals-automation)

Click the checkbox next to Appraisals Automation to have Odoo automatically schedule* and* confirm appraisals.

Appraisals are scheduled according to the[ appraisal plan](#appraisals-appraisal-plan).

## Manually schedule an appraisal[](#manually-schedule-an-appraisal)

Managers can schedule an appraisal at any time, outside the regular cycle.

For example, if an employee is promoted, or transfers to a new role or a new department, an appraisal is scheduled to assess performance in the current role.

To create a new appraisal, open the Appraisals app, and click the New button in the upper-left corner. This opens a blank Appraisals form.

First, select the employee being evaluated in the Employee to review field using the drop-down menu. Once an employee is selected, their manager populates the Appraisers field. The Job and Department fields are populated according to the information on the employee record.

The Appraisal Date is when the appraisal is scheduled to be completed. The default deadline is one month from the current date, but can be adjusted using the calendar selector.

Once the appraisal is marked as complete, a Next Appraisal Date field appears, and is populated with the date of the next appraisal. If there is an[ appraisal plan](#appraisals-appraisal-plan)configured, the Next Appraisal Date field displays Ongoing. This indicates that the following appraisal will be scheduled according to the appraisal schedule.

Last, select the desired Template. The Default template populates this field by default, and is created when the** Appraisals** app is installed. Using the drop-down menu, select a different template, if desired.

Once the information in the top-half of the Appraisals form is complete, click the Confirm button in the upper-left corner. The appraisal is scheduled, the employee and any other appraisers are notified, and both the employee and appraisers can start to fill out the appraisal.

Two additional fields appear once the appraisal is confirmed: a Target Job and a Final Rating field. The Target Job allows the manager to select a job position the employee may be working towards. When a job position is selected in this field, any required skills for the job appear in the* Skills* tab. This aids in seeing where the employee stands in regards to the job requirements[ during the appraisal](new_appraisals.html). The Final Rating field is only populated after the appraisal is complete.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/appraisals/schedule_appraisals.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](new_appraisals.html)|
- [previous](../appraisals.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Appraisals](../appraisals.html)»
- [Schedule appraisals]()