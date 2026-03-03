> Source: https://www.odoo.com/documentation/19.0/applications/marketing/sms_marketing/twilio.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/marketing/sms_marketing/twilio.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/marketing/sms_marketing/twilio.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/marketing/sms_marketing/twilio.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/marketing/sms_marketing/twilio.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/marketing/sms_marketing/twilio.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/marketing/sms_marketing/twilio.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/marketing/sms_marketing/twilio.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/marketing/sms_marketing/twilio.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/marketing/sms_marketing/twilio.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/marketing/sms_marketing/twilio.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/marketing/sms_marketing/twilio.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/marketing/sms_marketing/twilio.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/marketing/sms_marketing/twilio.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/marketing/sms_marketing/twilio.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/marketing/sms_marketing/twilio.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/marketing/sms_marketing/twilio.html)

- [Master](https://www.odoo.com/documentation/master/applications/marketing/sms_marketing/twilio.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/marketing/sms_marketing/twilio.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/marketing/sms_marketing/twilio.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/marketing/sms_marketing/twilio.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../events.html)|
- [previous](pricing_and_faq.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Marketing](../../marketing.html)»
- [SMS Marketing](../sms_marketing.html)»
- [SMS via Twilio]()

# SMS via Twilio[](#sms-via-twilio)

## What is Twilio[](#what-is-twilio)

Twilio is a third-party provider that enables you to send SMS messages to your clients. Odoo provides an easy way to use this service within your Odoo apps.

### Why would I need it?[](#why-would-i-need-it)

Although Odoo already comes with an out-of-the-box (IAP) solution for SMS messages, it might not work in some countries with stricter legal requirements. Currently, Odoo registers itself when possible to avoid extra setup for its customers, however in some countries that is not enough and the client itself must do it. This can be done through Twilio.

## Setup your Twilio account[](#setup-your-twilio-account)

By creating a Twilio account, you will be able to create a virtual phone number from which you will be able to send SMS messages. These cost credits that are to be bought on Twilio, not Odoo.

- 

Go to[ Twilio](https://www.twilio.com)

- 

Sign up and create a Twilio account

- 

 Within your Twilio account, you can create multiple accounts (e.g. one for testing, one for each sub-company, etc.)

- 

Create a new account

  - 

 Enter the name, and select Twilio for the type

  - 

 Select your Billing Country and click Create new account

  - 

 Select the different options that match your needs

    - 

 For the Twilio product, select SMS

    - 

 For How to build with Twilio, select With no code at all

    - 

 For your goal, select 3rd party integrations

  - 

 Click on Get Started with Twilio

- 

 You account is now created, and you should arrive on your Dashboard

- 

 Go to Phone Numbers ‣ Manage ‣ Buy a number

- 

 Buy a number (it is a paying service, but you should have received some credits to start with)

- 

Go back to bottom of the Dashboard page

- 

 Copy the Account SID and Auth Token

 Important

 In case of a testing account, you will only be able to send SMS to phones that you have verified within[ Twilio’s console](https://console.twilio.com).

Note

 Sending SMS to some countries (such as the US or Canada) might require a registration. This can only be done by you, and not by Odoo. Please check out[ Twilio’s Help Center](https://help.twilio.com).

## Setup Odoo to use Twilio[](#setup-odoo-to-use-twilio)

- 

[Install](../../general/apps_modules.html#general-install)the Twilio SMS module (`sms_twilio`)

- 

In Odoo, go to Settings ‣ General Settings ‣ Contacts ‣ Send SMS, select Send via Twilio option, and save your change.

- 

Go back to that option, and click Configure Twilio Account

- 

 Paste the copied credentials accordingly

- 

 Click on Reload numbers

- 

 Your newly bought phone number should appear in the list

- 

 You can use the Test Number field to send an SMS

 You can have multiple numbers (for instance once per country, or one per campaign), in that case, you can reorder the numbers. By default, when sending an SMS to a client, Odoo will select the number whose country is the same as the client. If none matches, Odoo will use the first number available from the list respecting the order you have chosen.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/marketing/sms_marketing/twilio.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](../events.html)|
- [previous](pricing_and_faq.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [Marketing](../../marketing.html)»
- [SMS Marketing](../sms_marketing.html)»
- [SMS via Twilio]()