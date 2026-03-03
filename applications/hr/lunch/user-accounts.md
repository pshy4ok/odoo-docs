> Source: https://www.odoo.com/documentation/19.0/applications/hr/lunch/user-accounts.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/lunch/user-accounts.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/lunch/user-accounts.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/lunch/user-accounts.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/lunch/user-accounts.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/lunch/user-accounts.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/lunch/user-accounts.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/lunch/user-accounts.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/lunch/user-accounts.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/lunch/user-accounts.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/lunch/user-accounts.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/lunch/user-accounts.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/lunch/user-accounts.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/lunch/user-accounts.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/lunch/user-accounts.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/lunch/user-accounts.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/lunch/user-accounts.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/lunch/user-accounts.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/lunch/user-accounts.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/lunch/user-accounts.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/lunch/user-accounts.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](management.html)|
- [previous](orders.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Lunch](../lunch.html)»
- [Manage user accounts]()

# Manage user accounts[](#manage-user-accounts)

In Odoo’s** Lunch** application, users pay for products directly from their** Lunch** app account. For funds to appear in their account, a** Lunch** app manager must transfer funds into each user’s account.

Important

 To add funds and manage user accounts, the user must have* Administrator*[ access rights](../../general/users/access_rights.html)for the** Lunch** application. Access rights can be managed by navigating to the Settings app app and clicking** Manage Users. Click on a user to view their individual access rights.

The** Lunch** application does** not** directly interface in any way with software or products linked to any monetary accounts or billing. Money** cannot** be transferred from users’ bank accounts, nor can users’ credit cards be charged.

Odoo’s** Lunch** application** only** allows for manual entries of cash exchanges that are handled by the** Lunch** app manager. It is up to each individual company to create the method with which lunch accounts are replenished.

Example

 Some examples of how money can be organized and transferred within a company:

- 

Cash is handed to the** Lunch** app manager, who then updates the user’s account.

- 

Money is automatically deducted from the user’s paychecks, then the** Lunch** app manager updates the account when paychecks are issued. This requires[ adding a salary attachment](../payroll/payslips.html#payroll-worked-days-inputs)for the user’s payslip in the** Payroll** app.

- 

Companies can sell “lunch tickets” at a set price (for example, one ticket costs $5.00). Users can purchase tickets from a** Lunch** app manager, who then updates the user’s account.

## Cash Moves[](#cash-moves)

To add funds to user accounts, each cash move must be individually logged. To view all cash move records, or create a new cash move, navigate to Lunch app ‣ Manager ‣ Cash Moves. Doing so reveals the Cash Moves dashboard.

On the Cash Moves dashboard, all cash moves are presented in a default list view, displaying each record’s Date,User,Description, and Amount. The total of all the cash moves is displayed at the bottom of the Amount column.

### Add funds[](#add-funds)

To add funds to a lunch account, click the New button, located in the top-left corner of the Cash Moves dashboard.

A blank Cash Moves form loads. Enter the following information on the form:

- 

User: Select the user depositing cash into their account from the drop-down menu. If the user is not in the database, they can be created by typing their name in the User field, and clicking either Create “user”or Create and edit…to create the user and edit the Create User form.

- 

Date: Select the date the transaction occurred using the calendar popover.

- 

Amount: Enter the amount being added to the lunch account.

- 

Description: Enter a brief description of the transaction.

## Control Accounts[](#control-accounts)

The main* Control Accounts* dashboard provides an overview of every transaction in the** Lunch** app, including all cash deposits and purchases. To access this dashboard, navigate to Lunch app ‣ Manager ‣ Control Accounts.

Transactions are grouped By Employee, and listed alphabetically by the user’s first name. Their available balance is displayed in the Amount column. This takes into account all deposits and transactions to their lunch account.

Individual transactions are hidden in the default view. To view all transactions for a specific user, click the**(triangle)icon to the left of their name to expand the full list of transactions associated with their lunch account.

Each line includes the transaction Date,User,Description, and Amount.

Important

 The Control Accounts dashboard is a view-only list of transactions within the** Lunch** app, and does** not** allow modifications to be made to any records listed.

Cash moves can be modified through the[ Cash Moves](#lunch-cash-moves)dashboard, only.

Product-related records** cannot** be modified.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/lunch/user-accounts.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](management.html)|
- [previous](orders.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Lunch](../lunch.html)»
- [Manage user accounts]()