> Source: https://www.odoo.com/documentation/19.0/applications/hr/recruitment/applicant_analysis.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/recruitment/applicant_analysis.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/recruitment/applicant_analysis.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/recruitment/applicant_analysis.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/recruitment/applicant_analysis.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/recruitment/applicant_analysis.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/recruitment/applicant_analysis.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/recruitment/applicant_analysis.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/recruitment/applicant_analysis.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/recruitment/applicant_analysis.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/recruitment/applicant_analysis.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/recruitment/applicant_analysis.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/recruitment/applicant_analysis.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/recruitment/applicant_analysis.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/recruitment/applicant_analysis.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/recruitment/applicant_analysis.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/recruitment/applicant_analysis.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/recruitment/applicant_analysis.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/recruitment/applicant_analysis.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/recruitment/applicant_analysis.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/recruitment/applicant_analysis.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](source_analysis.html)|
- [previous](refuse_applicant.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Recruitment](../recruitment.html)»
- [Applicant analysis]()

# Applicant analysis[](#applicant-analysis)

The* Applicant Analysis* report allows recruiting departments to see which job positions have the most applicants, which have the most referrals, and how long it takes for applicants to move through the pipeline.

Knowing how many applicants each specific job position has, along with statistics about how many are hired and refused, can provide valuable insights. This information can assist the recruiting team to pivot their strategies to acquire the most desirable candidates.

## Applicant analysis report[](#applicant-analysis-report)

Start by navigating to Recruitment app ‣ Reporting ‣ Applicant Analysis. This presents a line chart of all applicants for the last year.

Three separate color-coded metrics are presented:In Progress,Hired, and Refused.

Hover the cursor over a month of the chart, and a pop-up window appears, displaying the specific numbers for that month.

### Pivot table view[](#pivot-table-view)

For a more detailed view of the information in the Applicant Analysis report, click the**(Pivot)icon in the top-right corner. This displays all the information in a pivot table.

In this view, the job positions are displayed in the rows, and the columns display the total numbers of applicants, including how many of those applicants were hired or refused, and who is still in the recruitment process. The displayed information can be modified, if desired.

In this example, there are 18 total applicants. Out of that, six have been hired, two have been refused, and ten are still in the recruitment pipeline. The Experienced Developer position has six total applicants, three of which were hired, one refused, and two still in progress.

#### Use case: applicants with referrals[](#use-case-applicants-with-referrals)

To get a better understanding of how effective the company’s[ referral program](../referrals.html)is, the Applicant Analysis report can be modified to show how many applicants were referred by current employees.

From the**(Pivot)view of the Applicant Analysis report, first click the Measures button to reveal a drop-down menu of options.

Click both Has Referrer and Count, to activate those two measures. Then, click Applicant,Hired,In Progress and Refused to deactivate those default measures.

Now, the column displays the number of applicants that came from a referral in the Has Referrer column, and the total number of applicants in the Count column.

In this example, the Experienced Developer and Interior Designer job positions both have applicants from referrals, while the rest do not have any referrals.

##### Hired through referrals[](#hired-through-referrals)

It is possible to modify this report even further to see how many referred applicants end up being hired.

To view this data, click on a**[job position]row, which reveals a drop-down menu. Then, click State to show the various states applicants are currently in.

Note

 Only states that have applicants in them are shown for each job position. If a state does** not** have any applicants, it does not appear in the list.

To expand the other rows, and display the various states, click on the**[job position]button.

Both the Experienced Developer and Interior Designer roles yielded one referral hire each, confirming that developers and designers generate the highest-success referrals.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/recruitment/applicant_analysis.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](source_analysis.html)|
- [previous](refuse_applicant.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Recruitment](../recruitment.html)»
- [Applicant analysis]()