> Source: https://www.odoo.com/documentation/19.0/applications/productivity/discuss/ice_servers.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/productivity/discuss/ice_servers.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/productivity/discuss/ice_servers.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/productivity/discuss/ice_servers.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/productivity/discuss/ice_servers.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/productivity/discuss/ice_servers.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/productivity/discuss/ice_servers.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/productivity/discuss/ice_servers.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/productivity/discuss/ice_servers.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/productivity/discuss/ice_servers.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/productivity/discuss/ice_servers.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/productivity/discuss/ice_servers.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/productivity/discuss/ice_servers.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/productivity/discuss/ice_servers.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/productivity/discuss/ice_servers.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/productivity/discuss/ice_servers.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/productivity/discuss/ice_servers.html)

- [Master](https://www.odoo.com/documentation/master/applications/productivity/discuss/ice_servers.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/productivity/discuss/ice_servers.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/productivity/discuss/ice_servers.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/productivity/discuss/ice_servers.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](chatter.html)|
- [previous](team_communication.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Discuss](../discuss.html)»
- [Configure ICE servers with Twilio]()

# Configure ICE servers with Twilio[](#configure-ice-servers-with-twilio)

Odoo Discuss uses WebRTC API and peer-to-peer connections for voice and video calls. If one of the call attendees is behind a symmetric NAT, you need to configure an ICE server to establish a connection to the call attendee. To set up an ICE server, first, create a Twilio account for video calls, and then, connect that Twilio account to Odoo.

## Create a Twilio account[](#create-a-twilio-account)

First, go to[ Twilio](https://www.twilio.com)and click Sign up to create a new Twilio account. Next, enter your name and email address, create a password, and accept Twilio’s terms of service. Then, click Start your free trial. Verify your email address with Twilio, as per their instructions.

Next, enter your phone number into Twilio. Then, Twilio will send you an SMS text message containing a verification code. Enter the verification code into Twilio to verify your phone number.

After that, Twilio redirects to a welcome page. Use the following list to answer Twilio’s questions:

- 

For Which Twilio product are you here to use?, select Video.

- 

For What do you plan to build with Twilio?, select Other.

- 

For How do you want to build with Twilio?, select With no code at all.

- 

For What is your goal today?, select 3rd party integrations.

If necessary, change the billing country. Finally, click Get Started with Twilio.

## Locate the Twilio Account SID and Auth Token[](#locate-the-twilio-account-sid-and-auth-token)

To locate the Account SID and Auth Token, go to the Twilio account dashboard. Then, click Develop on the sidebar. In the Account Info section, locate the Account SID and the Auth Token. Both of these are needed to connect Twilio to Odoo.

## Connect Twilio to Odoo[](#connect-twilio-to-odoo)

Open the Odoo database and go to Settings ‣ General Settings ‣ Discuss. Check the box next to Use Twilio ICE servers and enter the Twilio account’s Account SID and Auth Token. Finally, click Save to apply these changes.

## Define a list of custom ICE servers[](#define-a-list-of-custom-ice-servers)

This step is not required for the Twilio configuration. However, if Twilio is not configured or is not working at any given moment, Odoo will fall back on the custom ICE servers list. The user must define the list of custom ICE servers.

In Settings ‣ General Settings ‣ Discuss, click the ICE Servers button under Custom ICE server list.

Odoo will redirect to the ICE servers page. Here you can define your own list of ICE servers.

Note

 For on-premise instances of Odoo, the package` python3-gevent` is necessary for the Discuss module to run calls/video calls on Ubuntu (Linux) servers.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/productivity/discuss/ice_servers.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](chatter.html)|
- [previous](team_communication.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Productivity](../../productivity.html)»
- [Discuss](../discuss.html)»
- [Configure ICE servers with Twilio]()