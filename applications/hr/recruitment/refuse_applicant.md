> Source: https://www.odoo.com/documentation/19.0/applications/hr/recruitment/refuse_applicant.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/recruitment/refuse_applicant.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/recruitment/refuse_applicant.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/recruitment/refuse_applicant.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/recruitment/refuse_applicant.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/recruitment/refuse_applicant.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/recruitment/refuse_applicant.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/recruitment/refuse_applicant.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/recruitment/refuse_applicant.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/recruitment/refuse_applicant.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/recruitment/refuse_applicant.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/recruitment/refuse_applicant.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/recruitment/refuse_applicant.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/recruitment/refuse_applicant.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/recruitment/refuse_applicant.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/recruitment/refuse_applicant.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/recruitment/refuse_applicant.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/recruitment/refuse_applicant.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/recruitment/refuse_applicant.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/recruitment/refuse_applicant.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/recruitment/refuse_applicant.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](applicant_analysis.html)|
- [previous](offer_job_positions.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Recruitment](../recruitment.html)»
- [Refuse applicants]()

# Refuse applicants[](#refuse-applicants)

At any point in the recruitment process, an applicant can be refused for a job position.

To refuse an applicant, start by navigating to the applicant’s card in the** Recruitment** app. This is done in one of two ways:

- 

Navigate to Recruitment app ‣ Applications ‣ All Applications. In the Applications list, click anywhere on the desired applicant’s line to open that specific applicant’s card.

- 

Navigate to the main* Job Positions* dashboard by navigating to Recruitment app ‣ Applications ‣ By Job Position. Next, click on the desired job position card, then click on the individual applicant card from the Applications page.

At the top of the applicant’s card, there are several buttons. Click the one labeled Refuse.

## Refuse reasons[](#refuse-reasons)

*Refuse reasons* allow recruiters to document why an applicant was not a good fit, and send specific refusal reason email templates to the applicant.

Clicking Refuse on an applicant’s form makes the Refuse Reason pop-up window appear.

The default refuse reasons in Odoo, and their corresponding email templates, are:
 | 

Email Template
 | 

 Refusal Reason
 | 

 Recruitment: Refuse
 |  Does not fit the job requirements
 Job already fulfilled
 Duplicate
 Spam
 | 

 Recruitment: Not interested anymore
 |  Refused by applicant: job fit
 Refused by applicant: salary

 Additional refusal reasons[ can be created, and existing ones can be modified (or deleted)](#recruitment-new-refuse).

Select a refusal reason to[ send a refusal email](#recruitment-send-refusal-email).

### Create or modify refuse reasons[](#create-or-modify-refuse-reasons)

To view and configure refuse reasons, navigate to Recruitment app ‣ Configuration ‣ Refuse Reasons. Doing so reveals the Refuse Reasons page, where all the existing refusal reasons are listed.

To create a new refuse reason from the Refuse Reasons page, click the New button in the top-left corner. A blank line appears at the bottom of the list, with an empty field present in the Description column.

Type in the new refuse reason in the field. It is recommended to enter a reason that is short and concise, such as` Offer expired` or` Withdrew application`.

Then, in the Email Template field, click on the field to reveal a drop-down menu. Select an Email Template from the list to be used when this refuse reason is selected.

If a new Email Template is desired, type in the name for the new template in the field. Then, click Create and edit…, and a Create Email Template form pop-up window appears.

In the Create Email Template pop-up window, enter a Name for the form, and an email Subject in the corresponding fields.

Enter the desired email content in the Content tab. Proceed to make any other modifications to the template in the Email Configuration and Settings tabs, then click Save & Close to save the template. Upon clicking that, Odoo returns to the Refuse Reasons list.

The new template appears in the new refuse reason Email Template field.

Note

 Pre-configured recruitment refusal email templates in Odoo use dynamic placeholders, which are personalized placeholders that populate data from the applicant’s record in the email body.

For example, if the applicant’s name is a used in a dynamic placeholder, the applicant’s name appears anytime that dynamic placeholder appears on the email template.

For more detailed information on email templates, refer to the[ Email templates](../../general/companies/email_template.html)documentation.

## Send refusal email[](#send-refusal-email)

After clicking the Refuse button on an applicant form, a[ Refuse Reason](#recruitment-refuse-reasons)is then selected from the Refuse Reason pop-up window. Then, two fields appear below the selected refusal reason:Send Email and Email Template.

The applicant’s email address automatically populates the Send Email field; additional email recipients** cannot** be added.

If an email should** not** be sent to the applicant, uncheck the Send Email checkbox.

The email template associated with the refusal reason populates the Email Template field. If a different email template is desired, select a different template from the Email Template drop-down menu.

To send the refusal email to the applicant, ensure the Send Email checkbox is ticked, then click Refuse at the bottom of the Refuse Reason pop-up window. The refusal email is sent to the applicant, and a red Refused banner appears on the applicant’s card in the top-right corner.

## View refused applicants[](#view-refused-applicants)

After refusal, the applicant’s card is no longer visible in the job position’s Kanban view. However, it is still possible to view applicants who have been refused.

To view only the refused applicants, go to Recruitment app ‣ Applications ‣ By Job Positions, or Recruitment app ‣ Applications ‣ All Applications. Both methods navigate to the Applications dashboard, the only difference is By Job Positions displays applicants in a Kanban view, while All Applications displays applicants in a list view.

On the Applications page, click the**(Toggle Search Panel)button in the search bar, then click Refused, located under the** Filters section.

All applicants that have been refused for the job position appear on the Applications page for that position, organized by the stage they were in when they were refused.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/recruitment/refuse_applicant.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](applicant_analysis.html)|
- [previous](offer_job_positions.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Recruitment](../recruitment.html)»
- [Refuse applicants]()