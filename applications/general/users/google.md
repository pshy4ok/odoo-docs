> Source: https://www.odoo.com/documentation/19.0/applications/general/users/google.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/users/google.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/users/google.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/users/google.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/users/google.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/users/google.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/users/google.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/users/google.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/users/google.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/users/google.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/users/google.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/users/google.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/users/google.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/users/google.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/users/google.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/users/google.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/users/google.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/users/google.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/users/google.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/users/google.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/users/google.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](azure.html)|
- [previous](facebook.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Users](../users.html)»
- [Google Sign-In Authentication]()

# Google Sign-In Authentication[](#google-sign-in-authentication)

The* Google Sign-In Authentication* is a useful function that allows Odoo users to sign in to their database with their Google account.

This is particularly helpful if the organization uses Google Workspace, and wants employees within the organization to connect to Odoo using their Google Accounts.

Warning

 Databases hosted on Odoo.com should not use Oauth login for the owner or administrator of the database as it would unlink the database from their Odoo.com account. If Oauth is set up for that user, the database will no longer be able to be duplicated, renamed or otherwise managed from the Odoo.com portal.

See also

- 

[ Google Calendar synchronization](../../productivity/calendar/google.html)

- 

[Connect Gmail to Odoo using Google OAuth](../email_communication/google_oauth.html)

## Configuration[](#configuration)

The integration of the Google sign-in function requires configuration both on Google* and* Odoo.

### Google API Dashboard[](#google-api-dashboard)

- 

Go to the[ Google API Dashboard](https://console.developers.google.com/).

- 

Make sure the right project is opened. If there isn’t a project yet, click on Create Project, fill out the project name and other details of the company, and click on Create.

Tip

 Choose the name of the company from the drop-down menu.

#### OAuth consent screen[](#oauth-consent-screen)

- 

On the left side menu, click on OAuth consent screen.

- 

Choose one of the options (Internal/External), and click on Create.

Warning

* Personal* Gmail Accounts are only allowed to be** External** User Type, which means Google may require an approval, or for* Scopes* to be added on. However, using a* Google WorkSpace* account allows for** Internal** User Type to be used.

Note, as well, that while the API connection is in the* External* testing mode, then no approval is necessary from Google. User limits in this testing mode is set to 100 users.

- 

Fill out the required details and domain info, then click on Save and Continue.

- 

On the Scopes page, leave all fields as is, and click on Save and Continue.

- 

Next, if continuing in testing mode (*External*), add the email addresses being configured under the Test users step by clicking on Add Users, and then the Save and Continue button. A summary of the app registration appears.

- 

Finally, scroll to the bottom, and click on Back to Dashboard.

#### Credentials[](#credentials)

- 

On the left side menu, click on Credentials.

- 

Click on Create Credentials, and select OAuth client ID.

- 

Select Web Application as the Application Type. Now, configure the allowed pages on which Odoo will be redirected.

In order to achieve this, in the Authorized redirect URIs field, enter the database’s domain immediately followed by`/auth_oauth/signin`. For example:`https://mydomain.odoo.com/auth_oauth/signin`, then click on Create.

- 

Now that the* OAuth client* has been created, a screen will appear with the Client ID and Client Secret. Copy the Client ID for later, as it will be necessary for the configuration in Odoo, which will be covered in the following steps.

### Google Authentication on Odoo[](#google-authentication-on-odoo)

#### Retrieve the Client ID[](#retrieve-the-client-id)

Once the previous steps are complete, two keys are generated on the Google API Dashboard:Client ID and Client Secret. Copy the Client ID.

#### Odoo activation[](#odoo-activation)

- 

Go to Odoo General Settings ‣ Integrations and activate OAuth Authentication.

Note

 Odoo may prompt the user to log-in again after this step.

- 

Go back to General Settings ‣ Integrations ‣ OAuth Authentication, activate the selection and Save. Next, return to General Settings ‣ Integrations ‣ Google Authentication and activate the selection. Then fill out the Client ID with the key from the Google API Dashboard, and Save.

Note

 Google OAuth2 configuration can also be accessed by clicking on OAuth Providers under the OAuth Authentication heading in Integrations.

## Log in to Odoo with Google[](#log-in-to-odoo-with-google)

To link the Google account to the Odoo profile, click on Log in with Google when first logging into Odoo.

Existing users must[ reset their password](../users.html#users-reset-password)to access the Reset Password page, while new users can directly click on Log in with Google, instead of choosing a new password.

See also

- 

[ Google Cloud Platform Console Help - Setting up OAuth 2.0](https://support.google.com/cloud/answer/6158849)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/users/google.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](azure.html)|
- [previous](facebook.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Users](../users.html)»
- [Google Sign-In Authentication]()