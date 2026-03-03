> Source: https://www.odoo.com/documentation/19.0/applications/hr/employees/badges.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/employees/badges.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/employees/badges.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/employees/badges.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/employees/badges.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/employees/badges.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/employees/badges.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/employees/badges.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/employees/badges.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/employees/badges.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/employees/badges.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/employees/badges.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/employees/badges.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/employees/badges.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/employees/badges.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/employees/badges.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/employees/badges.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/employees/badges.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/employees/badges.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/employees/badges.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/employees/badges.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](equipment.html)|
- [previous](certifications.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Employees](../employees.html)»
- [Badges]()

# Badges[](#badges)

In Odoo, employees can earn badges, either automatically through[ challenges created in the CRM app](../../sales/crm/optimize/gamification.html), through** eLearning** courses, or manually, as managers decide to award them.

Badges are a way to gamify the work day, can be created for any reason, and can be granted to any user.

Important

 Badges can** only** be awarded to[ users of the database](../../general/users.html),*and* if the** eLearning** app is installed.

## View available badges[](#view-available-badges)

To view the available badges that are configured by default, navigate to Employees app ‣ Configuration ‣ Badges.

All badges appear in a default Kanban view, with the badge’s Name and image displayed. Additionally, the number of users awarded the badge for both the current month, and in total, appears, along with the badge description, and the avatar for each user who received the badge.

Each badge has a Grant button to[ award the badge](#employees-grant-badge)from the Badges dashboard.

## Create badges[](#create-badges)

Badges can be created in the database when the default badges are not sufficient. This can be done from the Badges dashboard in the** Employees** app, or from the** CRM** app.

To add a badge in the** Employees** app, first navigate to Employees app ‣ Configuration ‣ Badges, then click the New button in the upper-left corner.

Fill out the badge form as outlined in the[ CRM documentation](../../sales/crm/optimize/gamification.html#crm-create-rewards).

See also

[ CRM Gamification](../../sales/crm/optimize/gamification.html#crm-create-rewards)

## View employee badges[](#view-employee-badges)

To view badges awarded to an employee, open the** Employees** app, and click on an employee record. Click on the Received Badges tab to view any awarded badges.

Note

 If this tab is not visible, it means there is no Related User in the Settings tab. Once a user is populated in the Related User field, the Badges tab appears.

## Grant badges[](#grant-badges)

To grant a badge to an employee, open the employee record, and click into the Received Badges tab. Click the Grant a Badge button to load a Reward Employee pop-up window.

Using the drop-down menu, select the badge being awarded in the What are you thankful for?field. The default options are Good Job,Problem Solver, and Brilliant.

Note

 Additional options appear (e.g.,Get Started,Power user,community Hero) which are associated with challenges. These are automatically granted through completed challenges. While these can be awarded at any time, it is advised to grant badges manually that are* not* associated with a challenge.

Next, enter a brief summary of why the badge is being granted in the field displaying Describe what they did and why it matters (will be public)field. Last, click the Reward Employee button, and the badge is awarded, and is visible in the Badges tab.

Note

 Users cannot grant themselves badges. An error message appears if attempted.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/employees/badges.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](equipment.html)|
- [previous](certifications.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Employees](../employees.html)»
- [Badges]()