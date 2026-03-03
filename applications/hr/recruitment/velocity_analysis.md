> Source: https://www.odoo.com/documentation/19.0/applications/hr/recruitment/velocity_analysis.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/recruitment/velocity_analysis.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/recruitment/velocity_analysis.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/recruitment/velocity_analysis.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/recruitment/velocity_analysis.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/recruitment/velocity_analysis.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/recruitment/velocity_analysis.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/recruitment/velocity_analysis.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/recruitment/velocity_analysis.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/recruitment/velocity_analysis.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/recruitment/velocity_analysis.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/recruitment/velocity_analysis.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/recruitment/velocity_analysis.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/recruitment/velocity_analysis.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/recruitment/velocity_analysis.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/recruitment/velocity_analysis.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/recruitment/velocity_analysis.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/recruitment/velocity_analysis.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/recruitment/velocity_analysis.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/recruitment/velocity_analysis.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/recruitment/velocity_analysis.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](team_performance.html)|
- [previous](source_analysis.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Recruitment](../recruitment.html)»
- [Velocity analysis]()

# Velocity analysis[](#velocity-analysis)

The* Velocity Analysis* report provides information on how long applicants stay in each stage of the recruitment process. This is important, as every job position has specific[ process details](new_job.html#recruitment-new-job-position-edit)that state the length of time applicants should expect to wait between specific stages.

Knowing how long applicants remain in each stage can help highlight possible bottlenecks. Analyzing this data allows the recruitment team to assess each stage, identify any issues, and pivot their strategies to move applicants through each stage, within the expected time interval.

## Velocity analysis report[](#velocity-analysis-report)

To access the report, navigate to Recruitment app ‣ Reporting ‣ Velocity Analysis. By default, the report displays data for all job positions, with the stages populating the x-axis, and the number of days populating the y-axis, in a**(Line Chart).

The default filter is Last 365 Days Applicant, showing information for the last 365 days.

Hover over a stage in the line chart to reveal a popover window listing all the job positions within it, and the average number of days each job position sits in each stage.

For a more visually digestible view of the information in the Velocity Analysis report, click the**(Bar Chart)icon in the upper-left corner. This displays all the information in a bar chart.

In this view, it is easier to visualize the differences between the job positions, regarding how long applicants stay in each stage. From this view, recruiters can determine which job positions have delays or bottlenecks at certain stages.

### Use case: comparing times by month[](#use-case-comparing-times-by-month)

With the Velocity Analysis report, it is possible to see if there are certain months where applicants take longer to be moved through the pipeline. To view this data, switch to the**(Pivot)view in the upper-right corner.

This presents the data in a detailed pivot table, with the rows representing the different job positions, and the columns representing the stages. The average Days in Stage populates the various boxes.

Note

 If a field is empty, it indicates no applicant has been in that stage. Instead, all applicants moved from a previous stage without being placed in the stage with an empty field.

Click** Total above the job position rows to collapse the information. Next, click** Total again, revealing a drop-down menu. Click Add Custom Group** at the bottom of the list, revealing further grouping options. Click Start Date from the expanded list.

After doing so, the data presented is grouped with the various months from the previous 365 days for the rows, leaving the Days In Stage as the columns.

In this example,July 2024 had the longest time that applicants spent in each stage, on average. In addition, the Contract Proposal stage had the longest wait time in July, with an average of 31.62 days in that stage.

While this report does not display the reasons applicants stayed in the various stages for these lengths of time, it can be helpful to know when delays occur.

See also

[ Essentials reporting documentation](../../essentials/reporting.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/recruitment/velocity_analysis.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](team_performance.html)|
- [previous](source_analysis.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Recruitment](../recruitment.html)»
- [Velocity analysis]()