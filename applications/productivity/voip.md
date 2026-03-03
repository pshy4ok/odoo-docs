> Source: https://www.odoo.com/documentation/19.0/applications/productivity/voip.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/voip.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/voip.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/voip.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/voip.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/voip.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/voip.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/voip.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/voip.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/voip.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/voip.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/voip.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/voip.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/voip.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/voip.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/voip.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/voip.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/voip.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/voip.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/voip.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/voip.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](voip/onsip.html)|
- [previous](whatsapp.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Productivity](../productivity.html)»
- [Phone]()

# Phone[](#phone)

Note

 As of Odoo 19.0, the* VoIP* module has been renamed to* Odoo Phone*.

The Odoo** Phone** app enables businesses to handle calls over the internet by integrating directly with Odoo apps like** CRM** and** Helpdesk**. The** Phone** app can link calls and messages to customer interactions, log communication history, and automate call routing based on predefined rules. Features like call recording and analytics provide insights into call volume and response times, helping businesses streamline external communication and track team performance.
[

#### *Phone* widget

 Get started with the** Phone** widget essentials, including actions that can be taken during a call.
](voip/voip_widget.html)[

#### Devices and integrations

 Learn how to access the** Phone** widget from different devices (like phones) and apps (like Linphone).
](voip/devices_integrations.html)

See also

[ Odoo Tutorials: Phone](https://www.odoo.com/slides/voip-voice-over-ip-315)

## About VoIP[](#about-voip)

The** Phone** app uses the following technologies to make and receive calls in Odoo:

- 

**Voice over Internet Protocol (VoIP)**: Technology that is used to handle calls that are not made from a phone line.

- 

**Session Initiation Protocol (SIP)**: Technology included in VoIP that specifically handles the setup, management, and termination of calls.

- 

**Call queue**: A system to route calls (usually in a support team). This allows customers to wait for help if no support agents are available.

- 

**Dial plans**: A system to define how VoIP calls are routed, based on set rules.

## Configure the Phone app[](#configure-the-phone-app)

To make VoIP calls in Odoo, first[ install](../general/apps_modules.html#general-install)the** Phone** app.

Once the app is installed, a**(Phone) icon will appear at the top of the screen. When this icon is clicked, a** Phone** pop-up widget appears on the screen. This is where users can make and receive calls, send emails, edit user and employee info, and manage activities. The pop-up widget stays open when navigating other Odoo apps.

### Assign user permissions[](#assign-user-permissions)

By default, users can receive their own calls, and managers can receive calls for their team members. To grant additional VoIP permissions to a user, go to Settings app ‣ Users & Companies ‣ Users and search for the user. Open the user’s contact card and navigate to the* Access Rights* tab. Go to the* Productivity* section, and in the VoIP field select the desired access level.

There are three access roles for VoIP:

- 

No: cannot access VoIP features.

- 

Officer: can view and report on all calls.

- 

Administrator: can view, report, and manage call settings.

Important
 Database administrators are not automatically granted administrator rights for VoIP.
Make sure to set the correct access level for each VoIP user.

To modify these roles or add custom roles, see[ Create and modify groups](../general/users/access_rights.html#access-rights-groups).

### Connect to a VoIP provider[](#connect-to-a-voip-provider)

Making calls through the** Phone** app also requires a VoIP service provider. Odoo supports three verified providers by default:[Axivox](voip/axivox.html),[DIDWW](voip/didww.html), and[ OnSIP](voip/onsip.html). Click on the cards below to learn how to configure these service providers in the Odoo database:
[

#### Axivox configuration

 Learn how to set up Axivox in Odoo. This includes adding users to Axivox, setting up call queues, and more.
](voip/axivox.html)[

#### OnSIP configuration

 Learn how to set up OnSIP in Odoo. This includes entering OnSIP credentials into Odoo and handling troubleshooting.
](voip/onsip.html)[

#### DIDWW configuration

 Learn how to set up DIDWW in Odoo. This includes entering DIDWW credentials into Odoo and purchasing new numbers.
](voip/didww.html)

Other providers must meet two requirements to connect with Odoo:

- 

The VoIP host must provide access to a SIP server via a websocket connection.

- 

The VoIP host must support WebRTC protocol.

Important

 If these requirements are met, it should be possible to add the alternate provider to Odoo. However, Odoo recommends using a verified provider, and cannot guarantee that every alternate provider is compatible with the** Phone** app.

To add credentials for an alternate provider, go to the Phone app ‣ Configuration ‣ Settings. Click New and enter the provider information (like the websocket’s URL). Enter the domain created by the alternate provider in the OnSIP Domain field.

For issues setting up the VoIP service provider in Odoo, follow the[ relevant troubleshooting steps](voip/voip_widget.html#voip-voip-widget-troubleshooting-voip). For any other issues with the VoIP service provider, reach out directly to their support team.

## VoIP workflows[](#voip-workflows)

Odoo** Phone** is popular with sales teams and support teams, but can be useful for other teams as well. Click the cards below to learn about VoIP workflows in Odoo:
[

#### Sales teams and VoIP

 Learn how to use Odoo** Phone** for a sales team workflow. This includes making sales calls, handling follow-ups, and sending a sales quotation while on a call.
](voip/sales_calls.html)[

#### Support queues and VoIP

 Learn how to use Odoo** Phone** for a support team workflow. This includes joining a call queue as an agent and handling live phone support tickets.
](voip/support_calls.html)

- [Odoo Phone with OnSIP](voip/onsip.html)
- [Axivox](#)
  - [Odoo Phone with Axivox](voip/axivox/axivox_config.html)
  - [Manage users in Axivox](voip/axivox/manage_users.html)
  - [Voicemails and audio messages](voip/axivox/vm_audio_messages.html)
  - [Dynamic caller ID](voip/axivox/dynamic_caller_id.html)
  - [Conference calls](voip/axivox/conference_calls.html)
  - [Dial plan basics](voip/axivox/dial_plan_basics.html)
  - [Advanced dial plans](voip/axivox/dial_plan_advanced.html)
  - [Call queues](voip/axivox/call_queues.html)
- [Odoo Phone with DIDWW](voip/didww.html)
- [Phone widget](voip/voip_widget.html)
- [Devices and integrations](voip/devices_integrations.html)
- [Sales calls with Odoo Phone](voip/sales_calls.html)
- [Support calls with Odoo Phone](voip/support_calls.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/voip.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](voip/onsip.html)|
- [previous](whatsapp.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [Productivity](../productivity.html)»
- [Phone]()