> Source: https://www.odoo.com/documentation/19.0/applications/productivity/voip/sales_calls.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/voip/sales_calls.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/voip/sales_calls.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/voip/sales_calls.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/voip/sales_calls.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/voip/sales_calls.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/voip/sales_calls.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/voip/sales_calls.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/voip/sales_calls.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/voip/sales_calls.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/voip/sales_calls.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/voip/sales_calls.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/voip/sales_calls.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/voip/sales_calls.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/voip/sales_calls.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/voip/sales_calls.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/voip/sales_calls.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/voip/sales_calls.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/voip/sales_calls.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/voip/sales_calls.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/voip/sales_calls.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](support_calls.html)|
- [previous](devices_integrations.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Phone](../voip.html)»
- [Sales calls with Odoo Phone]()

# Sales calls with Odoo Phone[](#sales-calls-with-odoo-phone)

Using Odoo** Phone** increases call efficiency, reduces costs, and allows a salesperson to access the Odoo database while on a call. Instead of relying on a separate phone for sales calls, a salesperson can make calls directly from the Odoo database.

This article goes over setting up Odoo** Phone** for a sales team that already has the** Phone** app configured. If it is** not** configured, refer to the[ Phone](../voip.html)documentation to get started.

See also

[ Odoo Tutorial: Sales calls with VoIP](https://www.odoo.com/slides/slide/sales-calls-with-voip-4562)

## Make a sales call[](#make-a-sales-call)

This workflow begins in the** CRM** app. As a salesperson, click into a sales opportunity. If it does not already have a call activity scheduled, click Activities in the opportunity’s chatter, then set the activity’s Activity Type to Call, and then fill out the rest of the activity form, and finally click Schedule.

From here, there are three ways to begin a phone call with the customer:

- 

Hover over the Phone field in the opportunity form, then click** Call.

- 

In the opportunity’s chatter, click the customer’s phone number.

- 

In the upper-right corner, click the**(VoIP)icon to open the VoIP widget. From the Next Activities tab, select the call, and finally click the**(phone)icon near the bottom of the widget.

## Work during a call[](#work-during-a-call)

Once the call with the customer begins, the salesperson can still move about the Odoo database. Also, there are shortcut icons in the* Phone* widget that the salesperson can use to access common actions, like sending an email to the customer, or pulling up their profile. Learn more about[ the documents a salesperson can access](voip_widget.html)during a call.

The salesperson can also take some actions during the call:

- 

**(transfer): Transfer a call to another team member.

- 

**(microphone): The salesperson can mute themselves during a call.

- 

**(pause): Place the caller on hold.

## Handle call follow-ups[](#handle-call-follow-ups)

The* Phone* widget can handle some common follow-up tasks, but salespeople can still navigate Odoo for tasks not available in the widget.

Here are some of the common follow-up tasks that can be managed from the* Phone* widget:

- 

Send a follow-up email sharing new product offerings to the customer using the**(envelope)icon.

- 

Update the customer’s mailing address by clicking on the**(user)icon, which opens their profile.

- 

Schedule a second call with the customer by clicking the**(clock)icon, setting the Activity Type field to Call, and then filling out the rest of the form.

## Send a quotation while on a call[](#send-a-quotation-while-on-a-call)

If the customer is ready to see a sales quotation while on the call, the salesperson can send that quotation without leaving the call.

To send a quotation while on a call, the salesperson should be in the sales opportunity they initiated the call from. From here, they will[ send the quotation as they normally would](../../sales/sales/sales_quotations/create_quotations.html).

An added benefit of being on the call with the customer while the salesperson is sending the quotation is that any specific questions are answered in real-time.

## End the sales call[](#end-the-sales-call)

When it is time to end the call, the salesperson clicks the red**(phone)icon in the lower-right corner of the* Phone* widget. When they do, the call is logged in the opportunity’s chatter.

If they have not done so already, the salesperson then marks the phone call activity as done. To do so, navigate to the opportunity’s chatter and find the Planned Activities section, then click** Mark Done on the planned call to remove it from the Next Activities tab in the* Phone* widget.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/voip/sales_calls.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](support_calls.html)|
- [previous](devices_integrations.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Phone](../voip.html)»
- [Sales calls with Odoo Phone]()