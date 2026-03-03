> Source: https://www.odoo.com/documentation/19.0/applications/websites/livechat/reports.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/websites/livechat/reports.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/websites/livechat/reports.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/websites/livechat/reports.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/websites/livechat/reports.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/websites/livechat/reports.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/websites/livechat/reports.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/websites/livechat/reports.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/websites/livechat/reports.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/websites/livechat/reports.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/websites/livechat/reports.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/websites/livechat/reports.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/websites/livechat/reports.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/websites/livechat/reports.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/websites/livechat/reports.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/websites/livechat/reports.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/websites/livechat/reports.html)

- [Master](https://www.odoo.com/documentation/master/applications/websites/livechat/reports.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/websites/livechat/reports.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/websites/livechat/reports.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/websites/livechat/reports.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](participate.html)|
- [previous](chatbots.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [Live Chat](../livechat.html)»
- [Reports]()

# Reports[](#reports)

Odoo** Live Chat** includes several reports that allow for the monitoring of operator performance and the identification of trends in customer conversations.

The following reports are included in the** Live Chat** app:

- 

[Sessions History](#livechat-sessions-history)

- 

[Session Statistics](#livechat-session-statistics)

- 

[Operator Analysis](#livechat-operator-analysis)

Note

 The* Live Chat Ratings Report* can also be accessed through the Report menu. For more information on this report, and on the** Live Chat** rating process, see[ Live Chat Ratings](ratings.html).

To access a drop-down menu of all the available reports, navigate to Live Chat app ‣ Report.

## Sessions History[](#sessions-history)

The* Sessions History* report displays an overview of live chat sessions, including session dates, participant name and country, session duration, the number of messages, and the rating. It also provides access to the complete transcripts of live chat sessions.

To access this report, navigate to Live Chat app ‣ Report ‣ Sessions History. Each live chat session is represented by a Kanban card.

To view the transcript from a specific session, click the Kanban card. This opens the* Discuss* thread for the conversation.

In the* Discuss* thread, the conversation view displays the entire transcript of the conversation. If the visitor left a rating, it is included at the end of the transcript.

### Export sessions history[](#export-sessions-history)

The information in this report can be exported, or inserted into a spreadsheet.

On the* Sessions History* report, click the**(List)icon to switch to list view. Next, click the**(gear)icon to the right of the History page title to reveal a drop-down menu.

From the drop-down menu, click Export All to export all sessions to a spreadsheet, or Insert list in spreadsheet to insert the information in a new, or existing, spreadsheet.

To only export select sessions, first select the desired sessions to be exported from the list, by clicking the checkbox to the left of each individual session. With the sessions selected, click the** Actions icon at the top of the page, and click Export or Insert list in spreadsheet.

## Session Statistics[](#session-statistics)

The* Session Statistics* report provides a statistical overview of live chat sessions. The default view for this report displays sessions grouped by the date of creation.

To access this report, navigate to Live Chat app ‣ Reports ‣ Session Statistics.

The stacked bar graph view of the* Session Statistics* report, with results grouped by Creation Date (hour), then by rating.[](#id1)

To view a different measure, click the Measures drop-down menu at the top-left of the report. The measures available for this report include:

- 

# of speakers: number of participants in the conversation.

- 

Days of activity: number of days since the operator’s first session.

- 

Duration of Session (min): the duration of a conversation, in minutes.

- 

Is visitor anonymous: denotes whether the conversation participant is anonymous.

- 

Messages per session: the total number of messages sent in a conversation. This measure is included in the default view.

- 

Rating: the rating received by an operator at the end of a session, if one was provided.

- 

Session not rated: denotes if a session did** not** receive a rating at the end of the conversation.

- 

Time to answer (sec): the average time, in seconds, before an operator responds to a chat request.

- 

Visitor is Happy: denotes whether a positive rating was provided. If the visitor gave either a negative or neutral rating, they are considered* unhappy*.

- 

Count: the total number of sessions.

## Operator Analysis[](#operator-analysis)

The* Operator Analysis* report is used to monitor the performance of individual live chat operators.

To access the report, navigate to Live Chat app ‣ Reports ‣ Operator Analysis.

The default view for this report is a bar chart, which only displays conversations from the current month, as indicated by the This Month default search filter. Conversations are grouped by operator.

To view a different measure, click the Measures drop-down menu at the top-left of the report. The measures available for this report include:

- 

# of Sessions: the number of sessions an operator participated in. This measure is included by default.

- 

Average duration: the average duration of a conversation, in seconds.

- 

Average rating: the average rating received by the operator.

- 

Time to answer: the average amount of time before the operator responds to a chat request, in seconds.

- 

Count: the total number of sessions.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/websites/livechat/reports.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](participate.html)|
- [previous](chatbots.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Websites](../../websites.html)»
- [Live Chat](../livechat.html)»
- [Reports]()