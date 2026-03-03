> Source: https://www.odoo.com/documentation/19.0/applications/finance/expenses/approve_expenses.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/expenses/approve_expenses.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/expenses/approve_expenses.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/expenses/approve_expenses.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/expenses/approve_expenses.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/expenses/approve_expenses.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/expenses/approve_expenses.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/expenses/approve_expenses.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/expenses/approve_expenses.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/expenses/approve_expenses.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/expenses/approve_expenses.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/expenses/approve_expenses.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/expenses/approve_expenses.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/expenses/approve_expenses.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/expenses/approve_expenses.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/expenses/approve_expenses.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/expenses/approve_expenses.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/expenses/approve_expenses.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/expenses/approve_expenses.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/expenses/approve_expenses.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/expenses/approve_expenses.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](post_expenses.html)|
- [previous](submit_expenses.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Expenses](../expenses.html)»
- [Approve expenses]()

# Approve expenses[](#approve-expenses)

In Odoo, most users cannot approve expenses; only users with the necessary[ access rights](../../general/users/access_rights.html)or permissions can. This means that a user** must** have at least* Team Approver* rights for the** Expenses** app. Employees with the necessary rights can review expenses, approve or refuse them, and provide feedback with an integrated[ Refuse Expense](#expenses-refuse-report)communication tool.

Please refer to the[ access rights documentation](../../general/users.html)to learn more about managing users and their access rights.

## View expense reports[](#view-expense-reports)

Users who are able to approve expense reports (typically managers) have an Expense Reports main navigation button at the top of the** Expenses** app. This allows managers to view all expense reports they have access rights for. Navigate to Expenses app ‣ Expense Reports, to view the All Reports dashboard.

A list of all expense reports with a status of either To Submit,Submitted,Approved,Posted, or Done appears. Expense reports with a status of Refused are hidden, by default.

## Approve expense reports[](#approve-expense-reports)

Expense reports can be approved in two ways:[individually](#expenses-individual)or[ in bulk](#expenses-multiple).

Important

 Only reports with a status of Submitted can be approved.

It is recommended to display only Submitted reports by ticking the checkbox beside the Submitted filter, in the left column, under the Status section.

If a report is** not** able to be approved, the Approve Report button** does not** appear on the All Reports page.

### Approve individual reports[](#approve-individual-reports)

To approve an individual report, navigate to Expenses app ‣ Expense Reports, and click on an individual report to view the detailed report form.

From here, several options are presented:Approve,Refuse, and Reset to draft. Click Approve to approve the report.

### Approve multiple reports[](#approve-multiple-reports)

To approve multiple expense reports at once, first navigate to Expenses app ‣ Expense Reports to view a list of expense reports. Next, select the reports to approve by ticking the checkbox next to each report being approved, or tick the checkbox next to the Employee column title to select all the reports in the list.

Next, click the Approve Report button.

Tip

 Team managers can view all the expense reports for their team members only. While on the All Reports page, click the**(down arrow)to the right of the search bar, then click My Team in the** Filters section. This presents all the reports for only the manager’s team.

## Refuse expense reports[](#refuse-expense-reports)

Expense reports can** only** be refused on the individual expense report, and** not** from the All Reports dashboard. To open an individual expense report, navigate to Expenses app ‣ Expense Reports, then click on an individual expense report to view the detailed expense report form.

If more information is needed, such as a missing receipt, communicate any necessary information requests in the* chatter* of the report form. On the individual expense report, click either Send message or Log note to open a message text box.

Type in a message, tagging the proper people, and post it to the* chatter* by clicking Send or Log, depending on the method of communication. The message is posted in the chatter, and the tagged people are notified via email.

Note

 The only people that can be tagged in a message are* followers* of the specific report. To see who is a follower, click the**(Show Followers)icon to display the followers of the expense report.

To refuse an expense report, click Refuse, and a Refuse Expense pop-up window loads. Enter a brief explanation for the refusal on the Reason line, then click Refuse.

Once the expense report is refused, the status changes to Refused, and the only button that appears is Reset to Draft.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/expenses/approve_expenses.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](post_expenses.html)|
- [previous](submit_expenses.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Expenses](../expenses.html)»
- [Approve expenses]()