> Source: https://www.odoo.com/documentation/19.0/applications/finance/expenses/post_expenses.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/finance/expenses/post_expenses.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/finance/expenses/post_expenses.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/finance/expenses/post_expenses.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/finance/expenses/post_expenses.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/finance/expenses/post_expenses.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/finance/expenses/post_expenses.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/finance/expenses/post_expenses.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/finance/expenses/post_expenses.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/finance/expenses/post_expenses.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/finance/expenses/post_expenses.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/finance/expenses/post_expenses.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/finance/expenses/post_expenses.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/finance/expenses/post_expenses.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/finance/expenses/post_expenses.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/finance/expenses/post_expenses.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/finance/expenses/post_expenses.html)

- [Master](https://www.odoo.com/documentation/master/applications/finance/expenses/post_expenses.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/finance/expenses/post_expenses.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/finance/expenses/post_expenses.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/finance/expenses/post_expenses.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](reimburse.html)|
- [previous](approve_expenses.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Expenses](../expenses.html)»
- [Post expenses]()

# Post expenses[](#post-expenses)

Once an expense report is[ approved](approve_expenses.html), the next step is to post the expenses to the proper accounting journal.

Important

 To post expense reports to an accounting journal, the user** must** have the following[ access rights](../../general/users/access_rights.html):

- 

Accounting:*Accountant* or* Adviser*

- 

 Expenses:*Manager*

 Only expense reports with an* Approved* status can post the expenses to a journal. To view all expense reports, navigate to Expenses app ‣ Expense Reports. Next, to view** only** approved expense reports that need to be posted, adjust the filters on the left side so only the Approved checkbox is ticked.

Note

 The default All Reports dashboard displays all expense reports that are not Refused.

Expense reports can be posted to accounting journals in two ways:[individually](#expenses-post-individual)or[ in bulk](#expenses-post-multiple).

## Post individual reports[](#post-individual-reports)

To post an individual report, navigate to Expenses app ‣ Expense Reports, and click on an individual report with a Status of Approved, to view the report form. In this view, several options are presented:Post Journal Entries,Report In Next Payslip,Refuse, or Reset to Draft.

Click Post Journal Entries to post the report. The accounting journal the expenses are posted to is listed in the Journal field of the expense report.

After posting the expenses to an accounting journal, a Journal Entry smart button appears at the top of the screen. Click the Journal Entry smart button, and the details for the journal entry appear, with a status of Posted.

## Post multiple reports[](#post-multiple-reports)

To post multiple expense reports at once, navigate to Expenses app ‣ Expense Reports to view a list of expense reports. Next, select the reports to approve by ticking the checkbox next to each report being approved.

Note

 Only expense reports with a status of Approved are able to post the expenses to an accounting journal. If an expense report is selected that** cannot** be posted, such as an unapproved report, or the report has already been posted to a journal, the Post Entries button is** not** visible.

Tip

 To select** only** approved expense reports, adjust the filters on the left side, so that only the Approved checkbox is ticked. Next, tick the checkbox next to the Employee column title to select** all** the Approved reports in the list at once.

Next, click the Post Entries button.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/finance/expenses/post_expenses.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](reimburse.html)|
- [previous](approve_expenses.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Finance](../../finance.html)»
- [Expenses](../expenses.html)»
- [Post expenses]()