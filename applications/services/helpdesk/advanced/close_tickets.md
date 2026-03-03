> Source: https://www.odoo.com/documentation/19.0/applications/services/helpdesk/advanced/close_tickets.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/helpdesk/advanced/close_tickets.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/helpdesk/advanced/close_tickets.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/helpdesk/advanced/close_tickets.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/helpdesk/advanced/close_tickets.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/helpdesk/advanced/close_tickets.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/helpdesk/advanced/close_tickets.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/helpdesk/advanced/close_tickets.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/helpdesk/advanced/close_tickets.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/helpdesk/advanced/close_tickets.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/helpdesk/advanced/close_tickets.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/helpdesk/advanced/close_tickets.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/helpdesk/advanced/close_tickets.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/helpdesk/advanced/close_tickets.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/helpdesk/advanced/close_tickets.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/helpdesk/advanced/close_tickets.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/helpdesk/advanced/close_tickets.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/helpdesk/advanced/close_tickets.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/helpdesk/advanced/close_tickets.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/helpdesk/advanced/close_tickets.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/helpdesk/advanced/close_tickets.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](track_and_bill.html)|
- [previous](after_sales.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Helpdesk](../../helpdesk.html)»
- [Advanced](../advanced.html)»
- [Close tickets]()

# Close tickets[](#close-tickets)

After work has been completed on a ticket in the** Helpdesk** app, there are several ways it can be closed. Manually closing solved tickets keeps the pipeline up to date, while automatically closing inactive tickets prevents unnecessary blocking issues. Allowing customers to close their own tickets minimizes confusion around whether an issue is considered solved or not. This results in increased operational capacity for support teams, and higher customer satisfaction.

## Manually close solved tickets[](#manually-close-solved-tickets)

As work on a ticket progresses, it is moved along to the next stage in the pipeline. When the issue is solved, the ticket is moved to a* folded* stage. This marks the ticket as* closed*.

To fold a stage, navigate to the Helpdesk dashboard and click on a team to open the pipeline. Hover over a stage’s heading, and then click the**(gear)icon that appears in the top-right corner of that stage’s Kanban column.

Warning

 Clicking the gear icon also displays the option to Fold the stage. This setting folds the stage* temporarily* to simplify the Kanban view. This does** not** close the tickets in this stage. It also does not permanently fold the stage. If a stage needs to be folded so the tickets can be marked as closed, continue following the steps below.

From the menu that appears, select Edit. This opens the stage’s settings. Tick the checkbox labeled Folded in Kanban, and then Save & Close to confirm the changes. Now, tickets are* closed* once they reach this folded stage.

## Automatically close inactive tickets[](#automatically-close-inactive-tickets)

Tickets that are inactive for a set period of time can be automatically closed. At that point, they are moved to a folded stage.

Go to the team’s settings page by going to Helpdesk ‣ Configuration ‣ Helpdesk Teams. Under the Self-Service section, enable Automatic Closing.

If only one of the team’s stages is folded in the Kanban view, it is the default selection in the Move to Stage field. If the team has more than one folded stage, the stage that occurs first in the pipeline is the default for this field. If no stage is folded, the default selection is the last stage in the pipeline.

The After days of inactivity field defaults to` 7`, but can be adjusted if necessary.

Warning

 The After days of inactivity field does** not** take the working calendar into account when tracking the amount of time a ticket has been inactive.

If only certain stages should be used to track days of inactivity, they can be added to the In Stages field.

Example

 A team’s pipeline is created with the following stages:

- 

`New`

- 

` In Progress`

- 

` Customer Feedback`

- 

` Closed`

 Tickets can linger in the Customer Feedback stage, because once an issue is solved, customers may not respond immediately. At that point, the tickets can be closed automatically. However, tickets in the New and In Progress stages may remain inactive due to assignment or workload issues. Closing these tickets automatically would result in issues going unsolved.

Therefore, the Automatic Closing settings would be configured as below:

- 

Automatic Closing:*checked*

- 

 Move to Stage:`Solved`

- 

 After` 7` days of inactivity

- 

 In Stages:`Customer Feedback`

##  Allow customers to close their own tickets[](#allow-customers-to-close-their-own-tickets)

Enabling the Closure by Customers setting allows customers to close their own tickets when they determine that their issue has been resolved.

Start by navigating to Helpdesk ‣ Configuration ‣ Helpdesk Teams and select a team. On the team’s settings page, scroll to the Self-Service section and tick the checkbox for Closure by Customers.

After the ticket closing settings are enabled, a Close Ticket button is available for customers when they view their ticket through the customer portal.

Note

 Customers are able to view their tickets by clicking the View the ticket link they receive by email. The link is included in the Request Acknowledgment template, which is added to the first stage of a team by default. This link does not require a customer to have access to the portal to view or respond to their ticket.

Customers with access to the[ portal](../../../general/users/user_portals.html)are able to view their tickets under My Account ‣ Tickets.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/helpdesk/advanced/close_tickets.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](track_and_bill.html)|
- [previous](after_sales.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Helpdesk](../../helpdesk.html)»
- [Advanced](../advanced.html)»
- [Close tickets]()