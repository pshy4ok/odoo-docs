> Source: https://www.odoo.com/documentation/19.0/applications/general/email_communication/mailjet_api.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/email_communication/mailjet_api.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/email_communication/mailjet_api.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/email_communication/mailjet_api.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/email_communication/mailjet_api.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/email_communication/mailjet_api.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/email_communication/mailjet_api.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/email_communication/mailjet_api.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/email_communication/mailjet_api.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/email_communication/mailjet_api.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/email_communication/mailjet_api.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/email_communication/mailjet_api.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/email_communication/mailjet_api.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/email_communication/mailjet_api.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/email_communication/mailjet_api.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/email_communication/mailjet_api.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/email_communication/mailjet_api.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/email_communication/mailjet_api.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/email_communication/mailjet_api.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/email_communication/mailjet_api.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/email_communication/mailjet_api.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](faq.html)|
- [previous](google_oauth.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Communication in Odoo by email](../email_communication.html)»
- [Mailjet API]()

# Mailjet API[](#mailjet-api)

Odoo is compatible with Mailjet’s API for mass mailing. Set up a dedicated mass mailing server through Mailjet by configuring settings in the Mailjet account and the Odoo database. In some circumstances, settings need to be configured on the custom domain’s DNS settings as well.

## Set up in Mailjet[](#set-up-in-mailjet)

### Create API credentials[](#create-api-credentials)

To get started, sign in to the[ Mailjet Account Information](https://app.mailjet.com/account)page. Next, navigate to the Senders & Domains section and click on SMTP and SEND API Settings.

Then, copy the SMTP configuration settings onto a notepad. They can be found under the Configuration (SMTP only)section. The SMTP configuration settings include the server address, the security option needed (Use SSL/TLS), and the port number. The settings are needed to configure Mailjet in Odoo, which is covered in the[ last section](#maintain-mailjet-api-odoo-setup).

See also

[ Mailjet: How can I configure my SMTP parameters?](https://documentation.mailjet.com/hc/articles/360043229473)

Important

 Odoo[ blocks port 25](email_servers_outbound.html#email-outbound-port-restriction)on Odoo Online and Odoo.sh databases.

Next, click on the button labeled Retrieve your API credentials to retrieve the Mailjet API credentials.

Then, click on the eye icon to reveal the API key. Copy this key to a notepad, as this serves as the Username in the Odoo configuration. Next, click on the Generate Secret Key button to generate the Secret Key. Copy this key to a notepad, as this serves as the Password in the Odoo configuration.

### Add verified sender address(es)[](#add-verified-sender-address-es)

The next step is to add a sender address or a domain to the Mailjet account settings so that the email address or domain is approved to send emails using Mailjet’s servers. First, navigate to the[ Mailjet Account Information](https://app.mailjet.com/account)page. Next, click on the Add a Sender Domain or Address link under the Senders & Domains section.

Determine if a sender’s email address or the entire domain needs to be added to the Mailjet settings. It may be easier to configure the domain as a whole if DNS access is available. Jump to the[ Add a domain](#maintain-mailjet-api-add-domain)section for steps on adding the domain.

Note

 Either all email addresses of the Odoo database users who are sending emails using Mailjet’s servers need to be configured or the domain(s) of the users’ email addresses can be configured.

By default, the email address originally set up in the Mailjet account is added as a trusted sender. To add another email address, click on the button labeled Add a sender address. Then, add the email address that is configured to send from the custom domain.

At minimum the following email addresses should be set up in the provider and verified in Mailjet:

- 

notifications@yourdomain.com

- 

 bounce@yourdomain.com

- 

 catchall@yourdomain.com

 Note

 Replace` yourdomain` with the custom domain for the Odoo database. If there isn’t one, then use the mail.catchall.domain system parameter.

After that, fill out the Email Information form, making sure to select the appropriate email type: transactional email or mass emails. After completing the form, an activation email is sent to the email address and the trusted sender can be activated.

Warning

 To prevent emails from being marked as spam,[set up a custom domain](../email_communication.html#email-online-sh-domain). Using the Odoo-provided subdomain (*dbname.odoo.com*) with the Mailjet server may lead to email deliverability issues, because the email authentication protocols (SPF,DKIM, and DMARC) cannot be configured on that subdomain.

See also

- 

[ Mailjet’s SPF/DKIM documentation](https://documentation.mailjet.com/hc/en-us/articles/360049641733-Authenticating-Domains-with-SPF-and-DKIM-A-Complete-Guide)

- 

[Mailjet’s DMARC documentation](https://documentation.mailjet.com/hc/en-us/articles/20531905163419-Understanding-DMARC)

### Add a domain[](#add-a-domain)

By adding an entire domain to the Mailjet account, all the sender addresses related to that domain are automatically validated for sending emails using Mailjet servers. First, navigate to the[ Mailjet Account Information](https://app.mailjet.com/account)page. Next, click on Add a Sender Domain or Address link under the Senders & Domains section. Then, click on Add domain to add the custom domain.

Note

 The domain needs to be added to the Mailjet account and then validated through the DNS.

After that, fill out the Add a new Domain page on Mailjet and click Continue.

After adding the domain, a validation page will populate. Unless the Odoo database is on-premise (in which case, choose Option 1), choose Option 2: Create a DNS Record. Copy the TXT record information to a notepad and then navigate to the domain’s DNS provider to complete validation.

#### Setup in the domain’s DNS[](#setup-in-the-domain-s-dns)

After getting the TXT record information from the Mailjet account, add a TXT record to the domain’s DNS. This process varies depending on the DNS provider. Consult the provider for specific configuration processes. The TXT record information consists of the Host and Value. Paste these into the corresponding fields in the TXT record.

#### Return to Mailjet account information[](#return-to-mailjet-account-information)

After adding the TXT record to the domain’s DNS, navigate back to the Mailjet account. Then, navigate to Account Information ‣ Add a Sender Domain or Address, click the gear icon next to Domain, and select Validate.

This action can also be done by going to the[ Sender domains & addresses](https://app.mailjet.com/account/sender)page on the Mailjet account information and clicking on Manage.

Next, click Check Now to validate the TXT record that was added on the domain. A success screen will appear if the domain is configured correctly.

After successfully setting up the domain, there is an option to Authenticate this domain (SPF/DKIM). This button populates SPF&DKIM provider.

See also

[ Mailjet’s SPF/DKIM/DMARC documentation](https://documentation.mailjet.com/hc/articles/360042412734-Authenticating-Domains-with-SPF-DKIM)

## Set up in Odoo[](#set-up-in-odoo)

To complete the setup, navigate to the Odoo database and go to the Settings. With[ Developer mode (debug mode)](../developer_mode.html#developer-mode)turned on, go to the Technical Menu ‣ Email ‣ Outgoing Mail Servers. Then, create a new outgoing server configuration by clicking on the Create button.

Next, input the` SMTP server`(in-v3.mailjet.com),`port number`(587 or 465), and` Security(SSL/TLS)`that was copied earlier from the Mailjet account. They can also be found[ here](https://app.mailjet.com/account/setup). It is recommended to use SSL/TLS even though Mailjet may not require it.

For the Username, input the API KEY. For the Password, input the SECRET KEY that was copied from the Mailjet account to the notepad earlier. These settings can be found on Mailjet ‣ Account Settings ‣ SMTP and SEND API Settings.

Then, if the Mailjet server is used for mass emailing, set the Priority value higher than that of any transactional email server(s). Finally, save the settings and Test the Connection.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/email_communication/mailjet_api.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](faq.html)|
- [previous](google_oauth.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Communication in Odoo by email](../email_communication.html)»
- [Mailjet API]()