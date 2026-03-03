> Source: https://www.odoo.com/documentation/19.0/applications/services/timesheets/billing_rates.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/timesheets/billing_rates.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/timesheets/billing_rates.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/timesheets/billing_rates.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/timesheets/billing_rates.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/timesheets/billing_rates.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/timesheets/billing_rates.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/timesheets/billing_rates.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/timesheets/billing_rates.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/timesheets/billing_rates.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/timesheets/billing_rates.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/timesheets/billing_rates.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/timesheets/billing_rates.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/timesheets/billing_rates.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/timesheets/billing_rates.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/timesheets/billing_rates.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/timesheets/billing_rates.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/timesheets/billing_rates.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/timesheets/billing_rates.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/timesheets/billing_rates.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/timesheets/billing_rates.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](time_off.html)|
- [previous](../timesheets.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Timesheets](../timesheets.html)»
- [Timesheet billing rates and leaderboard]()

# Timesheet billing rates and leaderboard[](#timesheet-billing-rates-and-leaderboard)

Odoo’s** Timesheets** app allows you to set personalized[ billing rate targets](#timesheets-billing-rates-targets)for employees. In addition to billing rate targets, a[ leaderboard](#timesheets-billing-rates-leaderboard)can be enabled to motivate employees and gamify their experience. The leaderboard displays the billable and total time logged by employees, and can be enhanced with[ motivational tips](#timesheets-billing-rates-tips).

## Billing rate indicators[](#billing-rate-indicators)

### Configuration[](#configuration)

To enable billing rate indicators, navigate to Timesheets ‣ Configuration ‣ Settings, then enable Billing Rate Indicators, and click Save.

To set up the targets, click Set employee billable time targets, access the employee form that you wish to edit, navigate to the Settings tab, then encode the monthly Billing Time Target in hours or days, depending on the Encoding Method selected in the** Timesheets** Settings.

Note

 Once the Billing Rate Indicators have been enabled, you can also set the employees’Monthly Billing Time Target directly from the** Employees** app.

### Using the billing rate indicators[](#using-the-billing-rate-indicators)

Once enabled, the billing rate indicators are displayed in the upper right corner of the My Timesheets menu in Kanban, grid, and list views for all users. The monthly amount of time logged by the user is displayed in the following format:**logged billable time / billable time target**. The percentage of completion of the billing rate target is also displayed, highlighted in red if the user falls below the target and in green once the target is reached.

Below the billing rate indicators, the total monthly amount of time logged by the user is also displayed.

## Billing rate leaderboard[](#billing-rate-leaderboard)

### Configuration[](#id1)

After the[ monthly billing time targets](#timesheets-billing-rates-targets)have been enabled, Odoo offers the possibility of activating a** billing rate leaderboard** in order to motivate employees and enhance workplace transparency.

To enable the billing rate leaderboard, navigate to Timesheets ‣ Configuration ‣ Settings, activate Billing Rate Leaderboard, then click Save.

### Using the billing rate leaderboard[](#using-the-billing-rate-leaderboard)

The billing rate leaderboard is then displayed in the upper right corner of the My Timesheets view, next to the billing rate indicators. It displays the current top three performers who have logged the highest percentage of their allocated billing hours.

It also shows the amount of time logged by the signed-in user in the format: logged billable time / billable time target, as well as the total time logged.

Clicking on the area of the top three performers opens the leaderboard for all team members. Use the drop-down menu in the upper left corner to switch between the Billing Rate Leaderboard and the Total Time Leaderboard, which displays the total time logged by team members across billable and internal projects.

## Leaderboard tips[](#leaderboard-tips)

**Daily motivational tips**, displayed on the right side of the leaderboard, enhance the billing rate and total time leaderboard. The tips are randomly selected and change daily.

To create or edit existing tips, navigate to Timesheets ‣ Configuration ‣ Tips, then click New or double-click a tip’s text.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/timesheets/billing_rates.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](time_off.html)|
- [previous](../timesheets.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Services](../../services.html)»
- [Timesheets](../timesheets.html)»
- [Timesheet billing rates and leaderboard]()