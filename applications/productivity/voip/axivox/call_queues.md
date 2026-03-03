> Source: https://www.odoo.com/documentation/19.0/applications/productivity/voip/axivox/call_queues.html

---

[docs](../../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/voip/axivox/call_queues.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/voip/axivox/call_queues.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/voip/axivox/call_queues.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/voip/axivox/call_queues.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/voip/axivox/call_queues.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/voip/axivox/call_queues.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/voip/axivox/call_queues.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/voip/axivox/call_queues.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/voip/axivox/call_queues.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/voip/axivox/call_queues.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/voip/axivox/call_queues.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/voip/axivox/call_queues.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/voip/axivox/call_queues.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/voip/axivox/call_queues.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/voip/axivox/call_queues.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/voip/axivox/call_queues.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/voip/axivox/call_queues.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/voip/axivox/call_queues.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/voip/axivox/call_queues.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/voip/axivox/call_queues.html)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../didww.html)|
- [previous](dial_plan_advanced.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Productivity](../../../productivity.html)»
- [Phone](../../voip.html)»
- [Axivox](../axivox.html)»
- [Call queues]()

# Call queues[](#call-queues)

A call queue organizes and routes incoming calls when all agents are busy, placing callers on hold in the order they called. This system helps manage high call volumes more efficiently, ensures fair workload distribution, and provides a more predictable experience for both callers and agents.

This document explains how to configure call queue settings and log into a queue from the Odoo database.

See also

[ Set up on hold music](vm_audio_messages.html#voip-axivox-music-on-hold)

## Add a queue[](#add-a-queue)

To add a call queue in Axivox, navigate to the[ Axivox management console](https://manage.axivox.com). In the left menu, click Queues. Next, click Add a queue. From here, set up the call queue.

- 

Name: The call queue’s name. A required field.

- 

Internal Extension: The extension agents can transfer callers to. A required field.

- 

Strategy: How calls are routed. Choose the option that best matches the company’s needs for this call queue:

  - 

Call all available agents: The call is sent to every agent.

  - 

Calls the agent who has received the call for the longest time: The call is sent to the agent with the longest idle time.

  - 

Calls the agent who has received the least call: The call is sent to the agent who has handled the fewest calls in a time window.

  - 

Call a random agent: The call is sent to a random agent.

  - 

Call agents one after the other: The call is sent to the next agent in a specified order. This order is remembered, and the order does not reset after each call.

  - 

Call agents one after the other starting with the first in the list: The call is sent to the next agent in a specified order. This order is remembered, and the order does reset after each call.

- 

Maximum waiting time in seconds: How long a customer can wait in the queue before getting forwarded to voicemail or a specific agent.

- 

Maximum duration of ringing at an agent: How long an individual agent’s phone rings before the call gets moved onto the next step in the dial plan. Learn more about[ dial plans](dial_plan_basics.html).

- 

Static agents: Agents in the queue who receive calls without logging in.

- 

Dynamic agents: Agents who must log into the queue to receive calls from it.

See also

- 

[ Music on-hold](vm_audio_messages.html#voip-axivox-music-on-hold)

- 

[Dial plan basics](dial_plan_basics.html)

- 

[Advanced dial plans](dial_plan_advanced.html)

## Agent connection[](#agent-connection)

Agents have three ways to join a call queue:

- 

Static agents connect automatically.

  - 

Static agents are always signed into the call queue.

- 

Manager logs in specific agents, via the[ Axivox management console](https://manage.axivox.com).

- 

Agent connects to the queue in Odoo, via the** VoIP** widget.

### Connect to the queue through Axivox[](#connect-to-the-queue-through-axivox)

Once the call queue is set up and the changes are applied, a manager can log into the[ Axivox management console](https://manage.axivox.com)and connect dynamic agents to the queue manually.

To connect an agent, click Queues, located in the left-hand menu. Doing so opens the Queues dashboard, with a few different columns listed:

- 

Name: name of the queue.

- 

Extension: number of the extension to be dialed to reach the queue.

- 

Agent Connection: number to dial for dynamic agents to log into the queue.

- 

Agent disconnection: number to dial for dynamic agents to log out of the queue.

- 

Connected Agents: name of agents connected to the queue.

The following buttons are also available on the Queues dashboard:

- 

Connect an agent: manually connect an agent to the queue.

- 

Report: run a report on the queue.

- 

Delete: delete the queue.

- 

Edit: make changes to the queue’s settings.

When agents are connected to the queue, or are live with a customer, they are displayed under the Connected Agents column.

If they are static agents, they** always** show up as connected.

Connect an agent by clicking the orange button labeled Connect an agent. Then, select the desired agent’s name from the drop-down menu, and click Connect.

To manually log a dynamic agent out of a call queue, navigate to the[ Axivox management console](https://manage.axivox.com), and click Queues from the left-hand menu. Then, click the green Refresh button at the top of the Connected agents column. From here, click the red Disconnect button, and they are immediately disconnected. This can be helpful in situations where agents forget to log out at the end of the day.

#### Report[](#report)

Click Report to open a Queue report page that shows queue activity. This report includes who connected and when when, as well as what phone calls were handled by the queue.f This information is showcased on a separate Queue report page.

Set the report’s date in the Period field. To pick a specific date range, use the From and to fields. The information can be organized by Event type(covered below), and Call ID.

Generate the report by clicking Apply.

Each report can be exported to a CSV file for further use and analysis, via the Export to CSV button.

When the Event type field is clicked, a drop-down menu appears with the following options:

- 

The caller quit

- 

 An agent is connecting

- 

 An agent is disconnecting

- 

 The call was terminated (agent hangs up)

- 

The call was terminated (caller hangs up)

- 

The caller is connected to an agent.

- 

Someone is entering the queue

- 

 The caller exits the queue (no agent is connected)

- 

The caller exits the queue (timeout)

- 

No one is answering

- 

 No one is answering, the caller hangs up

- 

 Transfer

- 

 Blind Transfer(when the caller is transferred without interacting with an agent)

Any or all of the thirteen options can be selected from the Event type drop-down menu. Clicking Check all selects all the available options from the drop-down menu, and clicking Uncheck all removes all selections from the drop-down menu.

To select an individual Event type, click on the desired option in the drop-down menu.

### Connect to queue on Odoo[](#connect-to-queue-on-odoo)

Dynamic agents can connect manually to the Axivox call queue from the Odoo** VoIP** widget once the** VoIP** app is configured for the individual user in Odoo.

To access the Odoo** VoIP** widget, click the**(VoIP)icon in the upper-right corner of the screen anywhere in an Odoo database.

See also

- 

[ Odoo Phone with Axivox](axivox_config.html)

- 

[Phone widget](../voip_widget.html)

For an agent to connect to the call queue, dial the Agent connection number, and then press the green call button**(phone)icon in the** VoIP** widget. Then, the agent hears a short, two-second message indicating the agent is logged in. The call automatically ends.

To view the connected agents in a call queue, navigate to the[ Axivox management console](https://manage.axivox.com), and click Queues from the left-hand menu.

Then, click the green Refresh button at the top of the Connected agents column. Any agent, static or dynamic, that is connected to the queue currently appears in the column next to the queue they are logged into.

To log out of the queue, open the Odoo** VoIP** widget, dial the Agent disconnection number, and then press the green call button**(phone)icon. The agent is disconnected from the queue after a short, two-second message.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/voip/axivox/call_queues.rst)

### Navigation

- [ index](../../../../genindex.html)
- [modules](../../../../py-modindex.html)|
- [next](../didww.html)|
- [previous](dial_plan_advanced.html)|
- [Odoo 19.0 documentation](../../../../index.html)»
- [User Docs](../../../../applications.html)»
- [Productivity](../../../productivity.html)»
- [Phone](../../voip.html)»
- [Axivox](../axivox.html)»
- [Call queues]()