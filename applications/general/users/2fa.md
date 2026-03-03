> Source: https://www.odoo.com/documentation/19.0/applications/general/users/2fa.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/applications/general/users/2fa.html)
- [ES](https://www.odoo.com/documentation/19.0/es/applications/general/users/2fa.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/applications/general/users/2fa.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/applications/general/users/2fa.html)
- [ID](https://www.odoo.com/documentation/19.0/id/applications/general/users/2fa.html)
- [IT](https://www.odoo.com/documentation/19.0/it/applications/general/users/2fa.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/applications/general/users/2fa.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/applications/general/users/2fa.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/applications/general/users/2fa.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/applications/general/users/2fa.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/applications/general/users/2fa.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/applications/general/users/2fa.html)
- [TH](https://www.odoo.com/documentation/19.0/th/applications/general/users/2fa.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/applications/general/users/2fa.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/applications/general/users/2fa.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/applications/general/users/2fa.html)

- [Master](https://www.odoo.com/documentation/master/applications/general/users/2fa.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/applications/general/users/2fa.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/applications/general/users/2fa.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/applications/general/users/2fa.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](access_rights.html)|
- [previous](language.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Users](../users.html)»
- [Two-factor authentication]()

# Two-factor authentication[](#two-factor-authentication)

*Two-factor authentication (2FA)*is a security measure that helps prevent unauthorized access to user accounts.

Practically,2FA means storing a secret in an* authenticator*, usually on a mobile phone, and exchanging a code from the authenticator when logging in.

This means an unauthorized user would need to guess the account password and have access to the authenticator, which is a more difficult proposition.

Note

 Some governments, such as the[ Australian](../../finance/fiscal_localizations/australia.html)government, require 2FA. For these[ fiscal localizations](../../finance/fiscal_localizations.html), it is not possible to deactivate 2FA.

## Requirements[](#requirements)

Important

 These lists are just examples. They are** not** endorsements of any specific software.

Phone-based authenticators are the easiest and most commonly used. Examples include:

- 

[Authy](https://authy.com/)

- 

[FreeOTP](https://freeotp.github.io/)

- 

[Google Authenticator](https://support.google.com/accounts/answer/1066447?hl=en)

- 

[LastPass Authenticator](https://lastpass.com/auth/)

- 

[Microsoft Authenticator](https://www.microsoft.com/en-gb/account/authenticator?cmp=h66ftb_42hbak)

Password managers are another option. Common examples include:

- 

[1Password](https://support.1password.com/one-time-passwords/)

- 

[Bitwarden](https://bitwarden.com/help/article/authenticator-keys/)

Note

 The remainder of this document uses Google Authenticator as an example, as it is one of the most commonly used. This is** not** an endorsement of the product.

## Two-factor authentication setup[](#two-factor-authentication-setup)

After selecting an authenticator, log in to Odoo, then click the profile avatar in the upper-right corner, and select My Profile from the resulting drop-down menu.

Click the Account Security tab, then slide the Two-Factor Authentication toggle to* active*.

This generates a Security Control pop-up window that requires password confirmation to continue. Enter the appropriate password, then click Confirm Password. Next, a Two-Factor Authentication Activation pop-up window appears, with a QR code.

Using the desired authenticator application, scan the QR code when prompted.[](#id1)

Tip

 If scanning the screen is not possible (e.g., the setup is being completed on the* same* device as the authenticator application), click the provided Cannot scan it?link, or copying the code to set up the authenticator manually, is an alternative.

Afterwards, the authenticator should display a* verification code*.

Enter the code into the Verification Code field, then click Activate.

## Logging in[](#logging-in)

To confirm 2FA setup is complete, log out of Odoo.

On the login page, input the username and password, then click Log in. On the Two-factor Authentication page, input the code provided by the chosen authenticator in the Authentication Code field, then click Log in.

Danger

 If a user loses access to their authenticator, an administrator** must** deactivate 2FA on the account before the user can log in.

## Enforce two-factor authentication[](#enforce-two-factor-authentication)

To enforce 2FA for every user in the database, navigate to the Settings app. In the Permissions section, tick the checkbox labeled Enforce two-factor authentication. Then, use the radio buttons to choose whether to apply this setting to Employees only or All users.

Note

 Selecting All users applies the setting to portal users in addition to employees.

Click Save to commit any unsaved changes.
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/applications/general/users/2fa.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](access_rights.html)|
- [previous](language.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [User Docs](../../../applications.html)»
- [General settings](../../general.html)»
- [Users](../users.html)»
- [Two-factor authentication]()