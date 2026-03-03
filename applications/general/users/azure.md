> Source: https://www.odoo.com/documentation/19.0/applications/general/users/azure.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/users/azure.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/users/azure.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/users/azure.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/users/azure.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/users/azure.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/users/azure.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/users/azure.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/users/azure.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/users/azure.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/users/azure.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/users/azure.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/users/azure.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/users/azure.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/users/azure.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/users/azure.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/users/azure.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/users/azure.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/users/azure.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/users/azure.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/users/azure.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](ldap.html)|
- [previous](google.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Users](../users.html)»
- [Microsoft Azure sign-in authentication]()

# Microsoft Azure sign-in authentication[](#microsoft-azure-sign-in-authentication)

The Microsoft Azure OAuth sign-in authentication is a useful function that allows Odoo users to sign in to their database with their Microsoft Azure account.

This is particularly helpful if the organization uses Azure Workspace, and wants employees within the organization to connect to Odoo using their Microsoft Accounts.

Warning

 Databases hosted on Odoo.com should not use OAuth login for the owner or administrator of the database as it would unlink the database from their Odoo.com account. If OAuth is set up for that user, the database will no longer be able to be duplicated, renamed, or otherwise managed from the Odoo.com portal.

See also

- 

[ Outlook Calendar synchronization](../../productivity/calendar/outlook.html)

- 

[Connect Microsoft Outlook 365 to Odoo using Azure OAuth](../email_communication/azure_oauth.html)

## Configuration[](#configuration)

Integrating the Microsoft sign-in function requires configuration on Microsoft and Odoo.

### Odoo System Parameter[](#odoo-system-parameter)

First activate the[ developer mode](../developer_mode.html#developer-mode), and then go to Settings ‣ Technical ‣ System Parameters.

Click New and in the blank row that appears, add the following system parameter` auth_oauth.authorization_header` to the Key field, and set the Value to` 1`. Then click Save to finish.

### Microsoft Azure dashboard[](#microsoft-azure-dashboard)

#### Create a new application[](#create-a-new-application)

Now that the system parameters in Odoo have been set up, it’s time to create a corresponding application inside of Microsoft Azure. To get started creating the new application, go to[ Microsoft’s Azure Portal](https://portal.azure.com/). Log in with the Microsoft Outlook Office 365 account if there is one, otherwise, log in with a personal Microsoft account.

Important

 A user with administrative access to the* Azure Settings* must connect and perform the following configuration steps below.

Next, navigate to the section labeled Manage Microsoft Entra ID(formally* Azure Active Directory*). The location of this link is usually in the center of the page.

Now, click on the Add (+)icon, located in the top menu, and then select App registration from the drop-down menu. On the Register an application screen, rename the Name field to` Odoo Login OAuth` or a similarly recognizable title. Under the Supported account types section select the option for Accounts in this organizational directory only (Default Directory only - Single tenant).

Warning

 The Supported account types can vary by Microsoft account type and end use of the OAuth. For example: Is the login meant for internal users within one organization or is it meant for customer portal access? The above configuration is used for internal users in an organization.

Choose Personal Microsoft accounts only if the target audience is meant for portal users. Choose Accounts in this organizational directory only (Default Directory only - Single tenant)if the target audience is company users.

Under the Redirect URL section, select Web as the platform, and then input` https://<odoo base url>/auth_oauth/signin` in the URL field. The Odoo base URL is the canonical domain at which your Odoo instance can be reached (e.g.*mydatabase.odoo.com* if you are hosted on Odoo.com) in the URL field. Then, click Register, and the application is created.

#### Authentication[](#authentication)

Edit the new app’s authentication by clicking on the Authentication menu item in the left menu after being redirected to the application’s settings from the previous step.

Next, the type of* tokens* needed for the OAuth authentication will be chosen. These are not currency tokens but rather authentication tokens that are passed between Microsoft and Odoo. Therefore, there is no cost for these tokens; they are used merely for authentication purposes between two APIs. Select the tokens that should be issued by the authorization endpoint by scrolling down the screen and check the boxes labeled:Access tokens (used for implicit flows)and ID tokens (used for implicit and hybrid flows).

Click Save to ensure these settings are saved.

#### Gather credentials[](#gather-credentials)

With the application created and authenticated in the Microsoft Azure console, credentials will be gathered next. To do so, click on the Overview menu item in the left-hand column. Select and copy the Application (client) ID in the window that appears. Paste this credential to a clipboard / notepad, as this credential will be used in the Odoo configuration later.

After finishing this step, click on Endpoints on the top menu and click the* copy icon* next to OAuth 2.0 authorization endpoint (v2)field. Paste this value in the clipboard / notepad.

#### API permissions[](#api-permissions)

Odoo needs permission to read the signed-in user’s profile information from Microsoft Graph during the OAuth flow. At minimum, ensure the delegated permission User.Read is granted on the Azure app registration. Otherwise, the login process may fail or be unable to correctly link the Microsoft account to the Odoo user.

Note

 User.Read is often added by default for new app registrations, but it should be explicitly verified here.

To configure this, click on the Manage menu item in the left-hand column, then:

- 

Click API permissions in the left menu.

- 

Click(+) Add a Permission.

- 

Select Microsoft Graph under Commonly Used Microsoft APIs.

- 

Choose Delegated Permissions.

- 

Search for User.Read, select it, and click Add permissions.

### Odoo setup[](#odoo-setup)

Finally, the last step in the Microsoft Azure OAuth configuration is to complete the setup in Odoo. Navigate to Settings ‣ Integrations and enable the checkbox for OAuth Authentication. Click Save to save the changes and refresh the page. Scroll down to the Integrations section, and click on OAuth Providers. Then click New.

Enter the Provider name as` Azure`. Paste the Application (client) ID from the previous section into the Client ID field. After completing this, paste the new OAuth 2.0 authorization endpoint (v2)value into the Authorization URL field.

For the UserInfo URL field, paste the following URL:`https://graph.microsoft.com/oidc/userinfo`

 In the Scope field, paste the following value:`openid profile email`. Next, the Windows logo can be used as the CSS class on the login screen by entering the following value:`fa fa-fw fa-windows`, in the CSS class field.

Check the box next to the Allowed field to enable the OAuth provider. Finally, add` Microsoft Azure` to the Login button label field. This text will appear next to the Windows logo on the login page.

Save the changes to complete the OAuth authentication setup in Odoo.

### User experience flows[](#user-experience-flows)

For a user to log in to Odoo using Microsoft Azure, the user must be on the Odoo password reset page. This is the only way that Odoo is able to link the Microsoft Azure account and allow the user to log in.

Note

 Existing users must[ reset their password](../users.html#users-reset-password)to access the Odoo password reset page. New Odoo users must click the new user invitation link that was sent via email, then click on Microsoft Azure. Users should not set a new password.

To sign in to Odoo for the first time using the Microsoft Azure OAuth provider, navigate to the Odoo password reset page(using the new user invitation link). A password reset page should appear. Then, click on the option labeled Microsoft Azure. The page will redirect to the Microsoft login page.

Enter the Microsoft Email Address and click Next. Follow the process to sign in to the account. Should 2FA be turned on, then an extra step may be required.

Finally, after logging in to the account, the page will redirect to a permissions page where the user will be prompted to Accept the conditions that the Odoo application will access their Microsoft information.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/users/azure.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](ldap.html)|
- [previous](google.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Users](../users.html)»
- [Microsoft Azure sign-in authentication]()