> Source: https://www.odoo.com/documentation/19.0/applications/hr/recruitment/add-new-applicants.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/recruitment/add-new-applicants.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/recruitment/add-new-applicants.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/recruitment/add-new-applicants.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/recruitment/add-new-applicants.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/recruitment/add-new-applicants.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/recruitment/add-new-applicants.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/recruitment/add-new-applicants.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/recruitment/add-new-applicants.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/recruitment/add-new-applicants.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/recruitment/add-new-applicants.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/recruitment/add-new-applicants.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/recruitment/add-new-applicants.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/recruitment/add-new-applicants.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/recruitment/add-new-applicants.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/recruitment/add-new-applicants.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/recruitment/add-new-applicants.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/recruitment/add-new-applicants.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/recruitment/add-new-applicants.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/recruitment/add-new-applicants.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/recruitment/add-new-applicants.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](schedule_interviews.html)|
- [previous](recruitment-flow.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Recruitment](../recruitment.html)»
- [Add new applicants]()

# Add new applicants[](#add-new-applicants)

Once an applicant submits an application, either using the online application, or emailing a job position alias, an applicant card is automatically created in the** Recruitment** application.

However, in some instances, applicants may need to be created manually in the database. This could be necessary if, for example, a company accepts paper applications in the mail, or is meeting prospective applicants at an in-person job fair.

To view current applicants, navigate to the Recruitment app, then click the desired job position card. Doing so reveals the Applications page, which displays all applicants for that specific role, in a default Kanban view, organized by stage.

Add new applicants from a job position’s Applications page by using either: the[ quick add](#recruitment-quick-add-applicant)button, or the[ New](#recruitment-create-new-applicant)button.

## Quick add[](#quick-add)

On the Applications page, click the quick add button, represented by a small**(plus)icon in the top-right corner of each stage, to add a new applicant to that stage.

Enter the following information on the card:

- 

Candidate: Select the applicant from the drop-down menu. Displays as the card title in the Kanban view of the Applications page. If the candidate is* not* in the system (from a previous application, or is a current employee), after entering the applicant’s name, click Create “(candidate)”.

- 

Job Position: The current job position populates this field. If needed, the job position can be changed by selecting a different position from the drop-down menu. If a different job position is selected, after the card is created, the card appears on the Applications page for that newly-selected job position.

After the information is entered, click Add. The applicant appears in the list, and a new blank applicant card appears.

If preferred, after entering the Candidate in the Kanban card that appears, click Edit, and a detailed applicant form loads. Refer to the[ New applicant form](#recruitment-applicant-details)section for details about filling out the form.

When doing a quick add, clicking away from an empty card, or clicking the**(trash) icon, discards the applicant.

## New applicant form[](#new-applicant-form)

On the Applications page, click the New button in the top-left corner, and a blank application form loads.

On the new application form, the Job Position and Recruiter fields are populated according to the job position configurations, by default. Additionally, the Department and Company fields in the Details tab may also be populated, if those details are configured on the job position.

Complete the fields in the following sections on the new applicant form.

Note

 Depending on installed applications and configurations, some fields may** not** be displayed.

### Candidate section[](#candidate-section)

- 

Evaluation: Represents a rating for the applicant: one star (******) is Good, two stars (******) is Very Good, and three stars (******)is Excellent.

- 

Candidate: Enter the applicant’s name. This field is displayed as the card title in the Kanban view of the Applications page. This is the** only** required field on the form.

- 

Email: Enter the applicant’s email address.

- 

Phone: Enter the applicant’s phone number.

- 

LinkedIn Profile: Enter the web address for the applicant’s personal profile on LinkedIn.

- 

Job Position: Select the job position the applicant is applying for. This field is populated by default, but can be changed if necessary.

- 

Recruiter: Select the user responsible for the entire recruitment process for the job position.

- 

Interviewers: Using the drop-down menu, select the people to conduct the interviews. The selected people** must** have either* recruiter* or* officer* rights configured for the** Recruitment** application to appear in the drop-down list. Refer to the[ Access rights](../../general/users/access_rights.html)documentation for more information.

- 

Tags: Select as many tags as desired from the drop-down menu. To add a tag that does not exist, type in the tag name, then click Create “new tag”from the resulting drop-down menu.

### Notes tab[](#notes-tab)

Enter any notes regarding the applicant in this tab. These notes are only visible internally, with users that have the proper access rights.

### Details tab[](#details-tab)

The Details tab houses various information regarding the applicant and the job position.

#### Applicant section[](#applicant-section)

Enter the following information in the respective fields:

- 

Degree: Select the applicant’s highest level of education from the drop-down menu. Options are:Graduate,Bachelor Degree,Master Degree, or Doctoral Degree. The Graduate option indicates the applicant graduated at the highest level of school before a Bachelor’s degree, such as a high school or secondary school diploma, depending on the country.

- 

Availability: Select the available start date for the applicant. To select a date, click on the field to reveal a popover calendar. Use the**(left)and**(right)arrows on either side of the month to navigate to the desired month, then click the desired date. Leaving this field blank indicates the applicant can start immediately.

#### Salary package section[](#salary-package-section)

Configure both the offered and proposed salary and benefits in this section. Fill out the following fields:

- 

Expected: Enter the amount the applicant is requesting in this field. The number should be in a` XX,XXX.XX` format. The currency is determined by the localization setting for the company.

- 

Other Benefits: If any benefits are requested by the applicant, enter them in the blank Other Benefits text field to the right of the Expected salary field. The benefits should be short and descriptive, such as` 4 Weeks Vacation` or` Dental Plan`.

- 

Proposed: Enter the amount to be offered to the applicant for the role in this field. The number should be in a` XX,XXX.XX` format.

- 

Other Benefits: If any benefits are offered to the applicant, enter them in the Other Benefits text field to the right of the Proposed field. The benefits should be short and descriptive, such as` Unlimited Sick Time` or` Health Insurance`.

#### Job section[](#job-section)

The following fields are pre-populated when creating a new applicant, as long as these fields are specified on the job position form. Editing the fields is possible, if desired.

- 

Department: select the department the job position falls under from the drop-down menu.

- 

Company: select the company the job position is for using the drop-down menu. This field** only** appears when in a multi-company database.

#### Sourcing section[](#sourcing-section)

This section houses the details regarding the way the applicant applied for the job position. This information is necessary for[ employee referrals](../referrals.html), and allows for reporting on the channels with the highest applicant generation.

- 

Source: Using the drop-down menu, select where the applicant learned about the job position. The following options come preconfigured in Odoo:Search engine,Lead Recall,Newsletter,Facebook,X,LinkedIn,Monster,Glassdoor, and Craigslist. To add a new Source, type in the source, then click Create “(new source)”.

- 

Medium: Using the drop-down menu, specify how the job listing was found. The preconfigured options are:Banner,Direct,Email,Facebook,Google Adwords,LinkedIn,Phone,SMS,Television,Website,X(formerly “Twitter”), or[Push Notifications] (website name). To add a new Medium, type in the medium, then click Create “(new medium)”.

- 

Referred By User: If referral points are to be earned for this job position in the** Referrals** application, select the user who referred the applicant from the drop-down menu. The** Referrals** application** must** be installed for this field to appear.

### Skills tab[](#skills-tab)

Skills can be added to the applicant’s card. For details on adding skills, refer to the[ Create new employees](../employees/new_employee.html#employees-skills)document.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/recruitment/add-new-applicants.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](schedule_interviews.html)|
- [previous](recruitment-flow.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Recruitment](../recruitment.html)»
- [Add new applicants]()