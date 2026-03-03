> Source: https://www.odoo.com/documentation/19.0/applications/hr/lunch.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/lunch.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/lunch.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/lunch.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/lunch.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/lunch.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/lunch.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/lunch.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/lunch.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/lunch.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/lunch.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/lunch.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/lunch.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/lunch.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/lunch.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/lunch.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/lunch.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/lunch.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/lunch.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/lunch.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/lunch.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](lunch/vendors.html)|
- [previous](referrals/points_report.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Human resources](../hr.html)»
- [Lunch]()

# Lunch[](#lunch)

The** Lunch** application in Odoo allows users to conveniently order food and pay for their meal directly from the database.

Before employees can use the** Lunch** application, there are a number of configurations that need to be made:[settings](#lunch-settings),[vendors](lunch/vendors.html),[locations](#lunch-locations),[products](lunch/products.html), and[ product categories](lunch/products.html#lunch-product-categories). Once these are created and configured, employees can view offerings and order food.

## Settings[](#settings)

In the Settings menu, only two items need to be configured: overdraft settings and notifications. To access the settings, navigate to Lunch app ‣ Configuration ‣ Settings.

Configure the following:

- 

Lunch Overdraft: Enter the maximum overdraft amount for employees. The currency format is determined by the localization setting of the company.

- 

Reception notification: Set the message users receive via the** Discuss** app when their food has been delivered. The default message` Your lunch has been delivered.Enjoy your meal!`populates this field, but can be modified, if desired.

### Translation support[](#translation-support)

If a database has multiple languages installed, many forms in the** Lunch** application have the option of entering translations for various fields.

If translations are available to be configured, a language code appears next to a translatable field on a form. To add translations for that field, click the two letter language code (for example,EN for English) and a translation pop-up window appears.

The image below is an example for the Reception notification field in the settings menu.

Navigate to Lunch app ‣ Configuration ‣ Settings. Click the EN in the top-right of the text box beneath the Reception notification section. A Translate: company_lunch_notify_message pop-up window loads with the option to enter a translation for the other languages used by the database.

The first column lists the different languages in alphabetical order, with the currently selected language in bold. The second column has the currently configured message in each column. The last column in the far-right provides a text box to type in a translation for each language.

Enter the text that should appear for each language, then click Save.

## Locations[](#locations)

By default, Odoo creates an` HQ Office` location when the** Lunch** application is installed. If a company has more than one location, they must be configured.

To add a location, navigate to Lunch app ‣ Configuration ‣ Locations. The currently configured locations appear in a list view. Click the New button in the top-left corner and a blank line appears beneath the last location in the list.

Enter the name of the location in the field. Next, click into the Address field to the right of the name, and enter the location’s address. It is possible to enter multiple lines in the address field.

Repeat this for all locations that need to be added.

## Alerts[](#alerts)

It is possible to set up alerts that can either be displayed in the** Lunch** app, or be sent to specific employees via the** Discuss** app.

No alerts are preconfigured by default. To set up an alert, navigate to Lunch app ‣ Configuration ‣ Alerts. Click the New button in the top-left corner and a blank lunch alert form loads. Enter the following information on the form:

- 

Alert Name: Enter a name for the alert. This should be short and descriptive, such as` New Lunch Vendor` or` Order by 11:00 AM`. This field is** required**.

- 

Display: Select how the alert is shown. The options are:

  - 

Alert in app: The alert is visible on the main** Lunch** app dashboard, in an orange box, above the user’s name on the right side of the dashboard.

  - 

Chat notification: The alert is sent to users via the** Discuss** app in a chat window. If this option is selected, the following additional field appears:

    - 

Recipients: Select who receives the chat alert. The options are:Everyone,Employee who ordered last week,Employee who ordered last month, or Employee who ordered last year.

- 

Location: Select the locations the alert appears for using the drop-down menu. Multiple locations can be selected. This field is** required**, therefore, if the alert applies to all locations, select all the locations from the drop-down menu. If this field is left blank, the alert will** not** be displayed.

- 

Show Until: If the alert should expire on a specific date, select the date from the calendar picker.

- 

Active: This option is enabled (appears green) by default. To turn off the alert, click the toggle so that it no longer appears green.

- 

Message: Enter the alert message in this field. This field is** required**.

- 

Notification Time: Select the days of the week the alert is visible or sent. By default, all seven days are active. Click on a checkbox to change the setting from active to inactive.

Note

 If Chat notification was selected for the Display option, a time field appears beneath the Notification Time block. Enter the time the chat message is sent. Next, select if the time is either AM or PM using the drop-down menu to the right of the time field.

See also

- 

[ Vendors](lunch/vendors.html)

- 

[Products](lunch/products.html)

- 

[Orders](lunch/orders.html)

- 

[Manage user accounts](lunch/user-accounts.html)

- 

[Lunch management](lunch/management.html)

- [Vendors](lunch/vendors.html)
- [Products](lunch/products.html)
- [Orders](lunch/orders.html)
- [Manage user accounts](lunch/user-accounts.html)
- [Lunch management](lunch/management.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/lunch.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](lunch/vendors.html)|
- [previous](referrals/points_report.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Human resources](../hr.html)»
- [Lunch]()