> Source: https://www.odoo.com/documentation/19.0/applications/marketing/events.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/marketing/events.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/marketing/events.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/marketing/events.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/marketing/events.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/marketing/events.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/marketing/events.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/marketing/events.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/marketing/events.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/marketing/events.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/marketing/events.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/marketing/events.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/marketing/events.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/marketing/events.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/marketing/events.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/marketing/events.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/marketing/events.html)

- [Master](https://www.odoo.com/documentation/master/applications/marketing/events.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/marketing/events.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/marketing/events.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/marketing/events.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](events/create_events.html)|
- [previous](sms_marketing/twilio.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Marketing](../marketing.html)»
- [Events]()

# Events[](#events)

Explore the various aspects of the Odoo** Events** detailed dashboard, and useful settings, that can be utilized to generate and gather valuable data about events (and their attendees), which can then be used to improve decision-making and event-planning.

See also

[ Odoo Tutorials: Events](https://www.odoo.com/slides/surveys-63)
[

#### Create events

 Discover how to create events with Odoo.
](events/create_events.html)[

#### Sell event tickets

 Learn how to create, configure, and sell event tickets.
](events/sell_tickets.html)[

#### Track and manage talks

 See how to create, track, and manage event tracks with Odoo.
](events/track_manage_talks.html)[

#### Event templates

 Expedite the event-creation process with event templates.
](events/event_templates.html)[

#### Event tracks

 Learn how to create, track, and manage event tracks with Odoo.
](events/event_tracks.html)[

#### Event booths

 Create, manage, and sell event booths.
](events/event_booths.html)[

#### Registration Desk

 Instantly grant access to event attendees with Odoo’s Registration Desk feature.
](events/registration_desk.html)[

#### Revenues report

 Analyze the financial success of events with Odoo.
](events/revenues_report.html)

## Events dashboard[](#events-dashboard)

When the** Events** application is opened, Odoo reveals the main Events dashboard, which can be viewed in a number of different ways. Those different view options are accessible from the Events dashboard in the upper-right corner, via a series of view-related icon buttons.

By default, the Events dashboard is displayed in the** Kanban view, which is populated with a variety of pipeline stages.

This view showcases all the events in the database in their respective stages. By default, the stages are:New,Booked,Announced,Ended, and Cancelled.

Note

 The Ended and Cancelled stages are folded, by default, and located to the right of the other stages.

On each event card, find the scheduled date of the event, the name of the event, the location, the number of expected Attendees, any scheduled activities related to the event, the status of the event, and the person responsible for the event.

To quickly add a new event to a pipeline, click the**(plus)icon at the top of the stage to which the event should be added to reveal a blank Kanban card to fill out.

In this blank Kanban card, enter the name of Event, along with the start and end Date and time.

Then, either click Add to add it to the stage and edit it later, or click Edit to add the event to stage and edit its configurations on a separate page.

Each event card can be dragged-and-dropped into any stage on the Kanban pipeline, providing easy organizational access.

## Settings[](#settings)

To access the event settings and feature options in Odoo** Events**, navigate to Events app ‣ Configuration ‣ Settings. From here, tick the checkboxes beside the desired settings and/or features, and click Save to activate them.

### Events section[](#events-section)

In the Events section of the Settings page, there are selectable features that can be enabled to add various elements to events created with the Odoo** Events** application.

The Schedule & Tracks feature allows users to manage and publish a schedule with tracks for events.*Tracks* is a catch-all term that refers to talks, lectures, demonstrations, presentations, and other similar elements that users may choose to include as part of an event.

When the Schedule & Tracks feature is enabled, two additional fields appear beneath it:Live Broadcast and Event Gamification.

The Live Broadcast feature lets users air tracks online, via a* YouTube* integration.

The Event Gamification feature lets users share a quiz after any event track, in order for attendees to gauge how much they learned from the track they just saw/heard. Companies can also benefit from this feature, in that the subsequent responses and results of the quizzes can help determine where a company’s strengths and weaknesses are, when it comes to their presentations.

Next, is the Online Exhibitors feature. This feature allows users to display sponsors and exhibitors on event pages, which can serve as a valuable incentive to encourage partners and businesses to participate in the event.

The Jitsi Server Domain field represents an external conferencing service that is integrated with Odoo. It is what is used to create and host virtual conferences, community rooms, and other similar elements for events.

The Community Chat Rooms feature allows users to create virtual conference rooms for event attendees, providing them with a centralized place to meet and discuss anything related to the event.

Lastly, there is the Booth Management feature. This feature provides users with the ability to create and manage event booths and booth reservations. When enabled, users can create different booth tiers, with individual price points, and sell them to interested parties.

### Registration section[](#registration-section)

The Registration section of the Settings page provides selectable settings that are directly related to event registration.

The Tickets setting allows users to sell event tickets, via standard sales orders.

The Online Ticketing setting creates a selectable* Event Ticket* product type on product forms, which provides users with the ability to sell event tickets online, via their website/eCommerce store.

### Attendance section[](#attendance-section)

In the Attendance section of the Settings page, there is a selectable setting that is directly related to how attendees can attend/enter the event.

The Use Event Barcode setting, when activated, enables barcode (and QR code) scanning for attendees to enter the event. This provides attendees with quick access, and helps Odoo users easily track, manage, and analyze all event attendees.

The Barcode Nomenclature field, beneath the Use Event Barcode setting, is set to Default Nomenclature, by default, but can be changed at any time.

## Create events[](#create-events)

With Odoo** Events**, events can be manually created from scratch or built off of pre-made templates.

Once launched, the** Events** application then integrates with the** Website** app for the front-end promotion and registration of the event for attendees, the** Sales** app for the purchasing ability of paid tickets, and the** CRM** application through customizable lead generation rules.

See also

[ Create events](events/create_events.html)

## Sell event tickets[](#sell-event-tickets)

Create custom ticket tiers (with various price points) for potential event attendees to choose from, directly on the event template form, under the* Tickets* tab.

Odoo simplifies the ticket-purchasing process by providing plenty of payment method options, as well.

See also

[ Sell event tickets](events/sell_tickets.html)

## Track and manage talks[](#track-and-manage-talks)

Discover how to access various event tracks (talks, presentations, etc.), view entire agendas, and learn how attendees can propose talks for the event.

See also

[ Talks, proposals, and agenda](events/track_manage_talks.html)

## Event templates[](#event-templates)

Learn the process to customize and configure event templates, which can be used to expedite the event-creation process.

See also

[ Event templates](events/event_templates.html)

## Event booths[](#event-booths)

Explore the various ways to create, manage, and sell event booths with the Odoo** Events** application.

See also

[ Event booths](events/event_booths.html)

## Event tracks[](#event-tracks)

Find out how to create, manage, and schedule different experiences (aka* Tracks*) for events with Odoo.

See also

[ Event tracks](events/event_tracks.html)

## Registration desk[](#registration-desk)

Grant access to event attendees quickly and easily with the Odoo** Events*** Registration Desk* feature.

See also

[ Registration Desk](events/registration_desk.html)

## Revenues report[](#revenues-report)

Gain invaluable insight into event-related revenues with customizable reports and metrics.

See also

[ Revenues report](events/revenues_report.html)

- [Create events](#)
  - [New event](events/create_events.html#new-event)
  - [Event form](#)
    - [Tickets tab](events/create_events.html#tickets-tab)
    - [Communication tab](#)
      - [Mail](events/create_events.html#mail)
    - [Questions tab](events/create_events.html#questions-tab)
    - [Notes tab](events/create_events.html#notes-tab)
  - [Publish events](events/create_events.html#publish-events)
  - [Send event invites](events/create_events.html#send-event-invites)
- [Sell event tickets](#)
  - [Configuration](events/sell_tickets.html#configuration)
  - [Sell event tickets with the Sales app](events/sell_tickets.html#sell-event-tickets-with-the-sales-app)
  - [Sell event tickets through the Website app](events/sell_tickets.html#sell-event-tickets-through-the-website-app)
- [Talks, proposals, and agenda](#)
  - [Event website](#)
    - [Talks page](events/track_manage_talks.html#talks-page)
    - [Talk Proposals page](events/track_manage_talks.html#talk-proposals-page)
    - [Agenda page](events/track_manage_talks.html#agenda-page)
- [Event templates](#)
  - [Event templates page](events/event_templates.html#event-templates-page)
  - [Create event template](#)
    - [Event template form](#)
      - [Booths tab](events/event_templates.html#booths-tab)
  - [Use event templates](events/event_templates.html#use-event-templates)
- [Event booths](#)
  - [Configuration](events/event_booths.html#configuration)
  - [Booth categories](#)
    - [Create booth category](events/event_booths.html#create-booth-category)
  - [Add booth to an event](#)
    - [Booth form](events/event_booths.html#booth-form)
  - [Sell event booths](events/event_booths.html#sell-event-booths)
- [Event tracks](#)
  - [Configuration](events/event_tracks.html#configuration)
  - [Event Tracks page](#)
    - [Create event track](#)
      - [Speaker tab](#)
        - [Contact Details section](events/event_tracks.html#contact-details-section)
        - [Speaker Bio section](events/event_tracks.html#speaker-bio-section)
      - [Description tab](events/event_tracks.html#description-tab)
      - [Interactivity tab](events/event_tracks.html#interactivity-tab)
      - [Add Quiz button](events/event_tracks.html#add-quiz-button)
  - [Publish event track](events/event_tracks.html#publish-event-track)
- [Registration Desk](#)
  - [Registration Desk page](events/registration_desk.html#registration-desk-page)
  - [Scan a badge](events/registration_desk.html#scan-a-badge)
  - [Select attendee](events/registration_desk.html#select-attendee)
- [Revenues report](#)
  - [Revenues reporting page](#)
    - [Measures](events/revenues_report.html#measures)
    - [Filters and grouping options](#)
      - [Filter options](events/revenues_report.html#filter-options)
      - [Group By options](events/revenues_report.html#group-by-options)
  - [Sample report: event ticket analysis (graph)](events/revenues_report.html#sample-report-event-ticket-analysis-graph)
  - [Sample report: event type analysis (pivot table)](events/revenues_report.html#sample-report-event-type-analysis-pivot-table)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/marketing/events.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](events/create_events.html)|
- [previous](sms_marketing/twilio.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Marketing](../marketing.html)»
- [Events]()