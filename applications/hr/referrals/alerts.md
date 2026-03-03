> Source: https://www.odoo.com/documentation/19.0/applications/hr/referrals/alerts.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/referrals/alerts.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/referrals/alerts.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/referrals/alerts.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/referrals/alerts.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/referrals/alerts.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/referrals/alerts.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/referrals/alerts.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/referrals/alerts.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/referrals/alerts.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/referrals/alerts.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/referrals/alerts.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/referrals/alerts.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/referrals/alerts.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/referrals/alerts.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/referrals/alerts.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/referrals/alerts.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/referrals/alerts.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/referrals/alerts.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/referrals/alerts.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/referrals/alerts.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](referral_analysis.html)|
- [previous](rewards.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Referrals](../referrals.html)»
- [Alerts]()

# Alerts[](#alerts)

In the** Referrals** application, it is possible to post a message, also referred to as an* alert*, at the top of the dashboard to share important information with users.

Alerts remain on the main** Referrals** dashboard for the specified amount of time configured on the individual alert.

## Create an alert[](#create-an-alert)

Only users with* Administrator* access rights for the** Recruitment** app can create alerts. To add a new alert, navigate to the Referrals app ‣ Configuration ‣ Alerts.

Click New to open a blank alert form. Enter the following information on the form:

- 

Date From: the date the alert starts. On this date, the alert is visible on the dashboard.

- 

Date To: the date the alert ends. After this date, the alert is hidden from view.

- 

Company: the current company populates this field, by default. To modify the company the alert should be displayed for, select the desired company from the drop-down menu in this field.

If this field remains blank, the alert is visible to everyone with access to the** Referrals** app.

If a company is specified, only users within that company (who also have access to the** Referrals** app) see the alert. This field** only** appears in a multi-company database.

- 

Alert: enter the text for the alert. This message appears inside the alert banner on the main** Referrals** app dashboard.

- 

On Click: there are three options for the alert. Click the radio button next to the desired selection. The options are:

  - 

Not Clickable: the alert only displays text, there is no link to click.

  - 

Go to All Jobs: the alert contains a link that, when clicked, navigates to the website with all the job positions that are currently posted.

  - 

Specify URL: the alert contains a link to a specific URL that, when clicked, navigates to that URL. When selected, a URL field appears below the On Click section. Enter the desired URL in that field.

## Notify users[](#notify-users)

In addition to posting an alert on the** Referrals** app, users can be contacted directly via email, instead of waiting for users to view the alert when they open the** Referrals** app.

After[ creating an alert](#referrals-create-alert), click the Send Mail button above the alert form. This causes a Send Mail pop-up window to load.

The currently configured users populate the User field, and the Subject is populated with` New Alert In Referrals App`, by default.

The Body is populated with` A new alert has been added to the Referrals app!Check your dashboard now!`, with the word` dashboard` linked to the** Referrals** app dashboard.

Make any desired modifications to the email, then click Send.

## Dismiss an alert[](#dismiss-an-alert)

It is possible to dismiss an alert, if a user does not wish to see a specific alert again.

To dismiss an alert, click the**(remove)icon on the far-right side of the alert on the** Referrals** app dashboard, to remove the alert.

This prevents the alert from appearing again, even when opening the** Referrals** app for the first time in a new session.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/referrals/alerts.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](referral_analysis.html)|
- [previous](rewards.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Referrals](../referrals.html)»
- [Alerts]()