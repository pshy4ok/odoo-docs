> Source: https://www.odoo.com/documentation/19.0/applications/hr/referrals/points_report.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/hr/referrals/points_report.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/hr/referrals/points_report.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/hr/referrals/points_report.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/hr/referrals/points_report.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/hr/referrals/points_report.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/hr/referrals/points_report.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/hr/referrals/points_report.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/hr/referrals/points_report.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/hr/referrals/points_report.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/hr/referrals/points_report.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/hr/referrals/points_report.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/hr/referrals/points_report.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/hr/referrals/points_report.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/hr/referrals/points_report.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/hr/referrals/points_report.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/hr/referrals/points_report.html)

- [Master](https://www.odoo.com/documentation/master/applications/hr/referrals/points_report.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/hr/referrals/points_report.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/hr/referrals/points_report.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/hr/referrals/points_report.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../lunch.html)|
- [previous](rewards_report.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Referrals](../referrals.html)»
- [Points report]()

# Points report[](#points-report)

The points report in the** Referrals** app allows managers to view the total[ point](points.html)contribution from employees, which can provide insight into the most effective referrers.

Important

 Only users with* Administrator* rights for the** Recruitment** app have access to the reporting features in the** Referrals** app.

To access the* Points* report, navigate to Referrals app ‣ Reporting ‣ Points. This loads the Points report in a default list view, grouped by User, with the users listed in alphabetical order, by first name.

All rows are collapsed by default, displaying the User name, the total number of individual entries logged for the user, and the total Points they have earned.

Click on a row to expand the entries for that user. Each line displays the Applicant, the Stage the applicant reached, and the corresponding Points earned for the stage. The displayed Points appear in green if the user earned points for the stage, and appear in black if no points are received for the stage.

Note

 Stages that do not earn referral points still appear on the list, if the applicant reached that stage. In this example, applicants who reach the New stage do* not* receive any referral points, and zero (0) appears in the Points column, in black.

## Use case: most effective referrers[](#use-case-most-effective-referrers)

One way to use the Points report is to assess which users are referring successful applicants who become employees. This is done by modifying the Points report to show only points earned from the Contract Signed stage.

To view only the successfully hired referrals, navigate to Referrals app ‣ Reporting ‣ Points. Click into the search box, and click Custom Filter…in the** Filters column. This opens a* Custom Filter* pop-up window.

By default, the first field is populated with Stage, and the middle field is populated with is equal to. Using the drop-down menu in the last field, select Contract Signed, then click the Search button.

The Points report now displays only the successful referrals who were hired. The user with both the highest number of entries next to their name, and the highest number of points in the Points, is the most successful referrer.

Example

 In this example, it can be determined that Joe Plumb is the most successful referrer, with three successful referrals, for a total of 150 points.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/hr/referrals/points_report.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../lunch.html)|
- [previous](rewards_report.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Human resources](../../hr.html)»
- [Referrals](../referrals.html)»
- [Points report]()