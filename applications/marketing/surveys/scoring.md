> Source: https://www.odoo.com/documentation/19.0/applications/marketing/surveys/scoring.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/marketing/surveys/scoring.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/marketing/surveys/scoring.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/marketing/surveys/scoring.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/marketing/surveys/scoring.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/marketing/surveys/scoring.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/marketing/surveys/scoring.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/marketing/surveys/scoring.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/marketing/surveys/scoring.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/marketing/surveys/scoring.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/marketing/surveys/scoring.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/marketing/surveys/scoring.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/marketing/surveys/scoring.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/marketing/surveys/scoring.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/marketing/surveys/scoring.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/marketing/surveys/scoring.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/marketing/surveys/scoring.html)

- [Master](https://www.odoo.com/documentation/master/applications/marketing/surveys/scoring.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/marketing/surveys/scoring.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/marketing/surveys/scoring.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/marketing/surveys/scoring.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](questions.html)|
- [previous](create.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Marketing](../../marketing.html)»
- [Surveys](../surveys.html)»
- [Scoring surveys]()

# Scoring surveys[](#scoring-surveys)

To measure a survey participant’s performance, knowledge, or overall satisfaction, Odoo assigns points to survey answers. At the end of the survey, these points are summed up, resulting in the participant’s final score.

To add points to questions, open the Surveys application, choose the desired survey form, and then click on the Options tab. Under the Scoring section, choose between Scoring with answers at the end or Scoring without answers at the end.

- 

Scoring with answers at the end shows the survey participant their answers after completing the survey, and displays which questions they got right or wrong. On questions where there was an incorrect answer, the correct answer will be highlighted.

- 

Scoring without answers at the end does not show the survey participant their answer choices after completing the survey, only their final score.

To indicate correct answers, click on the Questions tab and choose a question. In the question form, check the Is a correct answer box for the choice that is the correct answer and attach a score value.

Back on the Options tab of the survey, set the Success %. The percentage entered determines what percentage of correct answers is needed to pass the survey.

Further on the Options tab of the survey, survey administrators can also choose to make the survey a certification. A certification indicates that the survey asks questions to test the participants’ knowledge level on a subject.

When enabling the Is a certification option, choose a Certification email template. The certification will automatically be emailed using this email template to users who pass the survey with a final score that is greater than or equal to the set Success %.

In the Candidates section, participants can be required to log in to take the survey. If the Login Required setting is enabled, two new options appear: the Attempts Limit checkbox, which limits the number of times a participant can attempt the survey, and the option to Give Badge, located beneath the Certification options in the Scoring section.

Badges are displayed on the eLearning portion of a given user’s portal, and are a way to set milestones and reward participants for passing surveys or gaining points. Besides the awardee, website visitors who access the Courses page will also be able to see the granted badges.

See also

[ Create questions](questions.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/marketing/surveys/scoring.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](questions.html)|
- [previous](create.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Marketing](../../marketing.html)»
- [Surveys](../surveys.html)»
- [Scoring surveys]()