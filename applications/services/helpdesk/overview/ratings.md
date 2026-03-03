> Source: https://www.odoo.com/documentation/19.0/applications/services/helpdesk/overview/ratings.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/services/helpdesk/overview/ratings.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/services/helpdesk/overview/ratings.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/services/helpdesk/overview/ratings.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/services/helpdesk/overview/ratings.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/services/helpdesk/overview/ratings.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/services/helpdesk/overview/ratings.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/services/helpdesk/overview/ratings.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/services/helpdesk/overview/ratings.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/services/helpdesk/overview/ratings.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/services/helpdesk/overview/ratings.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/services/helpdesk/overview/ratings.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/services/helpdesk/overview/ratings.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/services/helpdesk/overview/ratings.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/services/helpdesk/overview/ratings.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/services/helpdesk/overview/ratings.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/services/helpdesk/overview/ratings.html)

- [Master](https://www.odoo.com/documentation/master/applications/services/helpdesk/overview/ratings.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/services/helpdesk/overview/ratings.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/services/helpdesk/overview/ratings.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/services/helpdesk/overview/ratings.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../advanced.html)|
- [previous](reports.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Helpdesk](../../helpdesk.html)»
- [Overview](../overview.html)»
- [Customer ratings]()

# Customer ratings[](#customer-ratings)

Asking customers to rate the support they received from a** Helpdesk** team provides an opportunity to gauge team performance and track customer satisfaction.

## Enable customer ratings on Helpdesk teams[](#enable-customer-ratings-on-helpdesk-teams)

To enable* customer ratings* on a helpdesk team, navigate to Helpdesk app ‣ Configuration ‣ Helpdesk Teams. Click on a team from the list to open the settings page. Scroll to the Performance section, and tick the Customer Ratings checkbox.

## Set a ratings request email template on a stage[](#set-a-ratings-request-email-template-on-a-stage)

To automatically request ratings from customers once their tickets have closed, an email template needs to be added to the appropriate stage.

After the Customer Ratings[ setting has been enabled](#helpdesk-enable-ratings)on the team’s settings page, click the Set an Email Template on Stages link. Select a stage from the list, or click New to create a new stage.

Important

 Customers should only be asked to rate tickets once an issue has been resolved and their ticket is* closed*. Therefore, a* ratings request* email should** only** be added to a stage that is folded in the Kanban, as tickets in a* folded stage* are considered closed.

On the stage’s settings page, select the template,`Helpdesk:Ticket Rating Request` in the Email Template field. This template has been preconfigured with ratings customers can use to provide feedback. To view the template, click the arrow button to the right of the field.

After the template is added to the stage, it automatically sends a message when a ticket is moved to that stage. Customers are then asked to rate the support they received with colored icons.

- 

**Satisfied**- green**(smile)icon

- 

** Okay**- yellow**(neutral)icon

- 

** Dissatisfied**- red**(frown)icon

 After selecting a rating, customers are taken to a webpage where they can provide specific written feedback to support their rating. The rating is then submitted, and the rating, as well as any additional comments, are added to the chatter on the ticket.

Tip

 Customer ratings can also be viewed through the Customer Ratings report. To view this report, go to Helpdesk app ‣ Reporting ‣ Customer Ratings.

See also

- 

[ Email templates](../../../general/companies/email_template.html)

- 

[Close tickets](../advanced/close_tickets.html)

- 

[Reporting](reports.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/services/helpdesk/overview/ratings.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../advanced.html)|
- [previous](reports.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Services](../../../services.html)»
- [Helpdesk](../../helpdesk.html)»
- [Overview](../overview.html)»
- [Customer ratings]()