> Source: https://www.odoo.com/documentation/19.0/applications/general/users.html

---

[docs](../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/users.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/users.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/users.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/users.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/users.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/users.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/users.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/users.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/users.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/users.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/users.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/users.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/users.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/users.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/users.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/users.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/users.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/users.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/users.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/users.html)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](users/language.html)|
- [previous](apps_modules.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Users]()

# Users[](#users)

Odoo defines a* user* as someone who has access to a database. An administrator can add as many users as the company needs and, in order to restrict the type of information each user can access, rules can be applied to each user. Users and access rights can be added and changed at any point.

See also

- 

[ Change languages](users/language.html)

- 

[Access rights](users/access_rights.html)

- 

[Superuser mode](users/access_rights.html#access-rights-superuser)

- 

[Create and modify groups](users/access_rights.html#access-rights-groups)

## Add individual users[](#add-individual-users)

To add new users, navigate to Settings app ‣ Users section ‣ Manage Users, and click on New.

Fill in the form with all the required information. Under the[ Access Rights](users/access_rights.html)tab, choose the group within each application the user can have access to.

The list of applications shown is based on the applications installed on the database.

After filling out all the necessary fields on the page,**(Save manually). An invitation email is automatically sent to the user, using the email in the Email Address field. The user must click on the link included in the email to accept the invitation, and to create a database login.

Warning

 If the company is on a monthly subscription plan, the database automatically updates to reflect the added users. If the company is on a yearly or multi-year plan, an expiration banner appears in the database. An upsell quotation can be created by clicking the banner to update the subscription. Alternatively,[send a support ticket](https://www.odoo.com/help)to resolve the issue.

### User type[](#user-type)

User Type can be chosen on the Manage Users page by clicking on the search bar, and then[ setting a filter](../essentials/search.html#search-preconfigured-filters)for either Internal User or Portal User.

Odoo databases have three types of users:Internal User,Portal, and Public. Users are considered* internal database* users. Portal users are* external users*, who only have access to the database portal to view records. Public users are those visiting websites, via the website’s frontend. See the documentation on[ User portals](users/user_portals.html).

The Portal user option does** not** allow the administrator to choose access rights. These users have specific access rights pre-set (such as, record rules and restricted menus), and usually do not belong to the usual Odoo groups.

## User devices[](#user-devices)

For security purposes, when a user logs into the database, the various login information, such as the IP address, is stored in the user’s profile. It is best practice to check this periodically, to ensure all access is from the user, and no one else has accessed the database.

To check the logged-in devices, click the user icon in the upper-right corner, and click My Profile. This opens the user’s profile in the** Settings** app. Click the Devices tab to view a Kanban list of all devices the user has logged into the database with. Any device currently logged into the system displays a green circle next to the device name on the Kanban card.

Click on a card to view the details for the device. Each card displays the User name, the Name of the device, the Last IP Address used as well as the Linked IP Address. It also shows the First Activity and Last Activity, which shows when the device first logged into the database, and the last time it was active on the database.

If a device is legitimate and should be retained, click Save.

If the device is legitimate but should** not** be retained, and does not pose a security risk, click Delete.

### Revoke devices[](#revoke-devices)

If a listed device is** not** a legitimate user device, and could be a potential security risk, remove the device and revoke access by clicking the Revoke button.

A Security Control pop-up window loads, asking to` Please confirm your identity by entering your password`. Enter the user’s password, then click Confirm Password.

The device disappears from the Devices tab and can no longer be used to log into the database.

## Deactivate users[](#deactivate-users)

To deactivate (i.e. archive) a user, navigate to Settings app ‣ Users section ‣ Manage Users. Then, tick the checkbox to the left of the users to be deactivated.

After selecting the appropriate user to be archived, click the**(Actions)icon, and select Archive from the resulting drop-down menu. Then, click OK from the Confirmation pop-up window that appears.

Danger

** Never** deactivate the main/administrator user (admin). Making changes to admin users can have a detrimental impact on the database. This includes* impotent admin*, which means that no user in the database can make changes to the access rights. For this reason, Odoo recommends contacting an Odoo Business Analyst, or our Support Team, before making changes.

### Error: too many users[](#error-too-many-users)

If there are more users in an Odoo database than provisioned in the Odoo Enterprise subscription, the following message is displayed.

When the message appears, the database administrator has 30 days to act before the database expires. The countdown is updated every day.

To resolve the issue, either:

- 

Add more users to the subscription by clicking the Upgrade your subscription link displayed in the message to validate the upsell quotation, and pay for the extra users.

- 

[Deactivate users](#users-deactivate), and reject the upsell quotation.

Warning

 If the company is on a monthly subscription plan, the database automatically updates to reflect the added users. If the company is on a yearly or multi-year plan, an expiration banner appears in the database. An upsell quotation can be created by clicking the banner to update the subscription. Alternatively, users can[ send a support ticket](https://www.odoo.com/help)to resolve the issue.

Once the database has the correct number of users, the expiration message disappears automatically after a few days, when the next verification occurs.

## Password management[](#password-management)

Password management is an important part of granting users autonomous access to the database at all times. Odoo offers a few different methods to reset a user’s password.

Tip

 Odoo has a setting to specify the length needed for a password. This setting can be accessed by navigating to Settings app ‣ Permissions section, and entering the desired password length in the Minimum Password Length field. By default the value is` 8`.

### Reset password[](#reset-password)

Sometimes, users might wish to reset their personal password for added security, so they are the only ones with access to the password. Odoo offers two different reset options: one initiated by the user to reset the password, and another where the administrator triggers a reset.

#### Enable password reset from login page[](#enable-password-reset-from-login-page)

It is possible to enable/disable password resets directly from the login page. This action is completed by the individual user, and this setting is enabled by default.

To change this setting, go to Settings app ‣ Permissions section, activate Password Reset, and then click Save.

On the login page, click Reset Password to initiate the password reset process, and have a reset-token sent to the email on file.

#### Send reset instructions[](#send-reset-instructions)

Go to Settings app ‣ Users & Companies ‣ Users, select the user from the list, and click on Send Password Reset Instructions on the user form. An email is automatically sent to them with password reset instructions.

Note

 The Send Password Reset Instructions button** only** appears if the Odoo invitation email has already been confirmed by the user. Otherwise, a Re-send Invitation Email button appears.

This email contains all the instructions needed to reset the password, along with a link redirecting the user to an Odoo login page.

### Change user password[](#change-user-password)

Go to Settings app ‣ Users & Companies ‣ Users, and select a user to access its form. Click on the**(Actions)icon, and select Change Password from the resulting drop-down menu. Enter a new password in the New Password column of the Change Password pop-up window that appears, and confirm the change by clicking Change Password.

Note

 This operation only modifies the password of the users locally, and does** not** affect their Odoo account.

If the Odoo password needs to be changed, use the[ send the password reset](#users-reset-password-email). Odoo.com passwords grant access to the* My Databases* page, and other portal features.

After clicking Change Password, the page is redirected to an Odoo login page where the database can be re-accessed using the new password.

## Multi Companies[](#multi-companies)

The Multi Companies field on a user form allows an administrator to provide access to multiple companies for users. To configure a multi-company environment for a user, navigate to the desired user by going to:Settings app ‣ Users section ‣ Manage users. Then, select the user to open their user form, and configure with multi-company access.

Under Multi Companies in the Access Rights tab, set the fields labeled Allowed Companies and Default Company.

The Allowed Companies field can contain multiple companies. These are the companies the user can access and edit, according to the set access rights. The Default Company is the company the user defaults to, upon logging in each time. This field can contain only** one** company.

Warning

 If multi-company access is not configured correctly, it could lead to inconsistent multi-company behaviors. Because of this, only experienced Odoo users should make access rights changes to users for databases with a multi-company configuration. For technical explanations, refer to the developer documentation on[ Multi-company Guidelines](../../developer/howtos/company.html).

See also

[ Companies](companies.html)

- [Change languages](users/language.html)
- [Two-factor authentication](users/2fa.html)
- [Access rights](users/access_rights.html)
- [User portals](users/user_portals.html)
  - [Granting portal access](users/user_portals/portal_access.html)
  - [Updating portal info](users/user_portals/updating_portal_info.html)
- [Facebook sign-in authentication](users/facebook.html)
- [Google Sign-In Authentication](users/google.html)
- [Microsoft Azure sign-in authentication](users/azure.html)
- [LDAP authentication](users/ldap.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/users.rst)

### Navigation

- [ index](../../genindex.html)
- [modules](../../py-modindex.html)|
- [next](users/language.html)|
- [previous](apps_modules.html)|
- [Odoo 19.0 documentation](../../index.html)»
- [User Docs](../../applications.html)»
- [General settings](../general.html)»
- [Users]()