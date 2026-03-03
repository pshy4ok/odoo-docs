> Source: https://www.odoo.com/documentation/19.0/applications/general/companies/digest_emails.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/companies/digest_emails.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/companies/digest_emails.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/companies/digest_emails.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/companies/digest_emails.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/companies/digest_emails.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/companies/digest_emails.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/companies/digest_emails.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/companies/digest_emails.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/companies/digest_emails.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/companies/digest_emails.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/companies/digest_emails.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/companies/digest_emails.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/companies/digest_emails.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/companies/digest_emails.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/companies/digest_emails.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/companies/digest_emails.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/companies/digest_emails.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/companies/digest_emails.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/companies/digest_emails.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/companies/digest_emails.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](email_template.html)|
- [previous](multi_company.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Companies](../companies.html)»
- [Digest emails]()

# Digest emails[](#digest-emails)

*Digest Emails* are periodic snapshots sent via email to users in an organization that include high-level information about how the business is performing.

To start sending digest emails, begin by navigating to Settings app ‣ Emails section, activate the Digest Emails feature, and click Save.

A variety of settings can be configured for digest emails, such as:

- 

Deciding which KPIs are shared in the digest emails

- 

 Determining how often digest emails are sent

- 

 Choosing who in the organization receives digest emails

- 

 Creating custom digest email templates

- 

 Adding additional KPIs(*Studio* app required)

Note

 By default, the Digest Email feature is enabled.Your Odoo Periodic Digest serves as the primary template, which includes all KPI measurements across the Odoo database, and is sent daily to administrators.

Warning

 When creating duplicates of databases that have sending capabilities (not testing-mode), the digest emails continue to send from the duplicate database, unless deactivated.

To deactivate the digest email, navigate to Settings ‣ Emails section. Then, deactivate the Digest Emails feature, by un-ticking the checkbox, and clicking Save. See the section on[ Deactivate digest email](#digest-emails-deactivate).

## Customize default digest email[](#customize-default-digest-email)

To customize the default digest email (*Your Odoo Periodic Digest*), go to Settings app ‣ Emails section ‣ Digest Email field. Then, select Your Odoo Periodic Digest, and click on the↗️ (External link)icon, next to the drop-down menu selection.

A pop-up window appears, and presents a variety of editable settings, which include:

- 

Digest Name: the name of the digest email.

- 

Periodicity: control how often digest emails are sent (Daily,Weekly,Monthly, or Quarterly).

- 

Next Send Date: the date on which the digest email will be sent again.

- 

KPIs tab: check/uncheck each calculated KPI that appears in digest emails. A ticked box indicates an active KPI in the digest email. See the section on[ KPIs](#digest-emails-kpis).

- 

Recipients tab: add/remove users who receive the digest emails. See the section on[ Recipients](#digest-emails-recipients).

Note

 The KPIs can be customized using Odoo* Studio*. Additional costs to the database subscription are incurred should* Studio* need to be installed. See this section on[ Custom KPIs with Odoo Studio](#digest-emails-custom-kpi).

## Deactivate digest email[](#deactivate-digest-email)

To manually deactivate an individual digest email, first navigate to Settings app ‣ Emails section, and click Configure Digest Emails. Then, select the desired digest email from the list that should be deactivated. Then, click Deactivate.

## Manually send digest email[](#manually-send-digest-email)

To manually send a digest email, first navigate to Settings app ‣ Emails section, and click Configure Digest Emails. Then, select the desired digest email, and click SEND NOW. This button is located in the top menu, just above the Digest Name.

## KPIs[](#kpis)

Pre-configured KPIs can be added to the digest email from the KPIs tab of the digest email template form.

First, navigate to Settings app ‣ Emails section, and click Configure Digest Emails.

Then, select the desired digest email, and open the KPIs tab.

To add a KPI to the digest email, tick the checkbox next to the desired KPI. After all KPIs are added (or deselected), click Save.

The following KPIs are available in the KPIs tab on a digest email template form out-of-box in Odoo:
General
- 

 Connected Users

- 

 Messages
 CRM
- 

 New Leads

- 

 Opportunities Won
 Project
- 

 Open Tasks
 Helpdesk
- 

 Tickets Closed
 Live Chat
- 

% of Happiness

- 

 Conversations handled

- 

 Time to answer (sec)
Sales
- 

 All Sales

- 

 eCommerce Sales
 Sales
- 

 All Sales

- 

 eCommerce Sales
 Invoicing
- 

 Revenue

- 

 Banks and Cash Moves
 Point of Sale
- 

 POS Sales
 Recruitment
- 

 Employees

 Custom

##  Recipients[](#recipients)

Digest email recipients are added from the Recipients tab of the digest email template form.

To add a recipient, navigate to Settings app ‣ Emails section, and click Configure Digest Emails. Then, select the desired digest email, and open the Recipients tab.

To add a recipient, click Add a line, and an Add: Recipients pop-up window appears, with all available users to add as recipients.

From the pop-up window, tick the checkbox next to the Name of the user(s), and click the Select button.

To remove a user as a recipient, click the**(cancel)icon to the far-right of the user listed in the Recipients tab.

Click Save to implement the changes.

## Create digest emails[](#create-digest-emails)

To create a new digest email, navigate to Settings app ‣ Emails section, and click Configure Digest Emails. Then, click New to create a new digest email.

A separate page, with a blank digest email template appears, and presents a variety of editable settings, including:

- 

Digest Name: the name of the digest email.

- 

Periodicity: control how often digest emails are sent (Daily,Weekly,Monthly, or Quarterly).

- 

Next Send Date: the date on which the digest email will be sent again.

- 

KPIs tab: check/uncheck each calculated KPI that appears in digest emails. A ticked box indicates an active KPI in the digest email. See the section on[ KPIs](#digest-emails-kpis).

- 

Recipients tab: add/remove users who receive the digest emails. See the section on[ Recipients](#digest-emails-recipients).

From there, give the digest email a Digest Name, specify Periodicity, choose the desired KPIs, and add Recipients, as needed.

After clicking Save, the new custom digest email is available as a selection in the Digest Email field, located in the Settings app ‣ Emails section.

## Custom KPIs with Odoo Studio[](#custom-kpis-with-odoo-studio)

The KPIs on a digest email template form, in the KPIs tab, can be customized using Odoo* Studio*.

Warning

 Additional costs to the database subscription are incurred, should Odoo* Studio* need to be installed.

To begin, click the🛠️ (tools)icon in the top-right of the screen. This is the link to the Odoo* Studio* application.

In order to create additional fields, create two fields on the digest object:

- 

Create a boolean field called` kpi_myfield`, and display it in the KPIs tab.

- 

Create a computed field called` kpi_myfield_value` that computes the customized KPI.

- 

Select the KPIs in the KPIs tab.

Tip

 Here is the[ source code](https://github.com/odoo/odoo/blob/15.0/addons/digest/models/digest.py)for the` digest.py` file, which guides the programmer in the coding of the computed field.

### Computed values reference table[](#computed-values-reference-table)
 | 

LABEL
 | 

 VALUE
 | 

 Connected Users
 | 

` kpi_res_users_connected_value`
 | 

 Messages Sent
 | 

` kpi_mail_message_total_value`
 | 

 New Leads
 | 

` kpi_crm_lead_created_value`
 | 

 Opportunities Won
 | 

` kpi_crm_opportunities_won_value`
 | 

 Open Tasks
 | 

` kpi_project_task_opened_value`
 | 

 Tickets Closed
 | 

` kpi_helpdesk_tickets_closed_value`
 | 

% of Happiness
 | 

` kpi_livechat_rating_value`
 | 

 Conversations handled
 | 

` kpi_livechat_conversations_value`
 | 

 Time to answer (sec)
 | 

`kpi_livechat_response_value`
 | 

 All Sales
 | 

` kpi_all_sale_total_value`
 | 

 eCommerce Sales
 | 

` kpi_website_sale_total_value`
 | 

 Revenue
 | 

` kpi_account_total_revenue_value`
 | 

 Bank & Cash Moves
 | 

` kpi_account_bank_cash_value`
 | 

 POS Sales
 | 

` kpi_pos_total_value`
 | 

 New Employees
 | 

` kpi_hr_recruitment_new_colleagues_value`
[** Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/companies/digest_emails.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](email_template.html)|
- [previous](multi_company.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Companies](../companies.html)»
- [Digest emails]()