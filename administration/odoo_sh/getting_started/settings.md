> Source: https://www.odoo.com/documentation/19.0/administration/odoo_sh/getting_started/settings.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/administration/odoo_sh/getting_started/settings.html)
- [ES](https://www.odoo.com/documentation/19.0/es/administration/odoo_sh/getting_started/settings.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/administration/odoo_sh/getting_started/settings.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/administration/odoo_sh/getting_started/settings.html)
- [ID](https://www.odoo.com/documentation/19.0/id/administration/odoo_sh/getting_started/settings.html)
- [IT](https://www.odoo.com/documentation/19.0/it/administration/odoo_sh/getting_started/settings.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/administration/odoo_sh/getting_started/settings.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/administration/odoo_sh/getting_started/settings.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/administration/odoo_sh/getting_started/settings.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/administration/odoo_sh/getting_started/settings.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/administration/odoo_sh/getting_started/settings.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/administration/odoo_sh/getting_started/settings.html)
- [TH](https://www.odoo.com/documentation/19.0/th/administration/odoo_sh/getting_started/settings.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/administration/odoo_sh/getting_started/settings.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/administration/odoo_sh/getting_started/settings.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/administration/odoo_sh/getting_started/settings.html)

- [Master](https://www.odoo.com/documentation/master/administration/odoo_sh/getting_started/settings.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/administration/odoo_sh/getting_started/settings.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/administration/odoo_sh/getting_started/settings.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/administration/odoo_sh/getting_started/settings.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](online_editor.html)|
- [previous](builds.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Database management](../../../administration.html)»
- [Odoo.sh](../../odoo_sh.html)»
- [Getting started](../getting_started.html)»
- [Settings]()

# Settings[](#settings)

The Settings view allow you to manage the configuration of your project.

## Project name[](#project-name)

The name of your project defines the address used to access your production database. The addresses of your staging and development builds are automatically derived from this name. If you change the project name, only future builds will use the new name.

## Collaborators[](#collaborators)

To grant access to a GitHub user, enter their username and click Add. By default, the user is is granted the Developer role. Click the dropdown menu to select another one:

- 

Admin: full access to all Odoo.sh features and tools. This role is dedicated to project management and has exclusive access to the project’s settings.

- 

Tester: access to staging and development databases and their tools. This role is intended for users performing user acceptance testing (UAT). Testers can work with copies of production data, but they cannot access the production database through Odoo.sh’s tools.

- 

Developer: no access to the production and staging databases. This role is intended for users who modify the code but should not access production data. Developers cannot connect to the production or staging databases and do not have access to the web shell or server logs.

### Feature access by stage and role[](#feature-access-by-stage-and-role)
 | 

Stage
 | 

 Feature
 | 

 Developer
 | 

 Tester
 | 

 Admin
 | 

 Development
 | 

 Connect + / Connect as
 | 

●
 | 

●
 | 

●
 |  | 

[History](branches.html#odoo-sh-branches-tabs-history)
 | 

●
 | 

●
 | 

●
 |  | 

[Mails](branches.html#odoo-sh-branches-tabs-mails)
 | 

●
 | 

●
 | 

●
 |  | 

[Editor](branches.html#odoo-sh-branches-tabs-editor)
 | 

●
 | 

●
 | 

●
 |  | 

[Monitor](branches.html#odoo-sh-branches-tabs-monitor)
 | 

●
 | 

●
 | 

●
 |  | 

[Logs](branches.html#odoo-sh-branches-tabs-logs)
 | 

●
 | 

●
 | 

●
 |  | 

[Upgrade](branches.html#odoo-sh-branches-tabs-upgrade)
 | 

●
 | 

●
 | 

●
 |  | 

[Settings](branches.html#odoo-sh-branches-tabs-settings)
 | 

●
 | 

●
 | 

●
 |  | 

Status
 | 

●
 | 

●
 | 

●
 | 

Staging
 | 

 Connect + / Connect as
 | 

●
 | 

●
 | 

●
 |  | 

[History](branches.html#odoo-sh-branches-tabs-history)
 | 

●
 | 

●
 | 

●
 |  | 

[Mails](branches.html#odoo-sh-branches-tabs-mails)
 | 

●
 | 

●
 | 

●
 |  | 

[Shell](branches.html#odoo-sh-branches-tabs-shell)
 | 

●
 | 

●
 | 

●
 |  | 

[Editor](branches.html#odoo-sh-branches-tabs-editor)
 | 

●
 | 

●
 | 

●
 |  | 

[Monitor](branches.html#odoo-sh-branches-tabs-monitor)
 | 

●
 | 

●
 | 

●
 |  | 

[Logs](branches.html#odoo-sh-branches-tabs-logs)
 | 

●
 | 

●
 | 

●
 |  | 

[Upgrade](branches.html#odoo-sh-branches-tabs-upgrade)
 | 

●
 | 

●
 | 

●
 |  | 

[Settings](branches.html#odoo-sh-branches-tabs-settings)
 | 

●
 | 

●
 | 

●
 |  | 

Status
 | 

●
 | 

●
 | 

●
 | 

Production
 | 

 Connect + / Connect as
 | 

●
 | 

●
 | 

●
 |  | 

[History](branches.html#odoo-sh-branches-tabs-history)
 | 

●
 | 

●
 | 

●
 |  | 

[Shell](branches.html#odoo-sh-branches-tabs-shell)
 | 

●
 | 

●
 | 

●
 |  | 

[Editor](branches.html#odoo-sh-branches-tabs-editor)
 | 

●
 | 

●
 | 

●
 |  | 

[Monitor](branches.html#odoo-sh-branches-tabs-monitor)
 | 

●
 | 

●
 | 

●
 |  | 

[Logs](branches.html#odoo-sh-branches-tabs-logs)
 | 

●
 | 

●
 | 

●
 |  | 

[Backups](branches.html#odoo-sh-branches-tabs-backups)
 | 

●
 | 

●
 | 

●
 |  | 

[Upgrade](branches.html#odoo-sh-branches-tabs-upgrade)
 | 

●
 | 

●
 | 

●
 |  | 

[Settings](branches.html#odoo-sh-branches-tabs-settings)
 | 

●
 | 

●
 | 

●
 |  | 

Status
 | 

●
 | 

●
 | 

●

Legend

●: Available

●: Not available

 Note

- 

 Only admins can access the audit logs and the project settings.

- 

All roles can access the[ builds page](builds.html), but the features available are specific to each role.

## Public access[](#public-access)

When enabling Allow public access, the[ builds page](builds.html)becomes publicly accessible, allowing visitors to connect to development builds. Visitors can also access[ logs](branches.html#odoo-sh-branches-tabs-logs), the[ shell](branches.html#odoo-sh-branches-tabs-shell), and[ mails](branches.html#odoo-sh-branches-tabs-mails)for development builds. Production and staging builds remain private; visitors can only view their status.

## GitHub commit statuses[](#github-commit-statuses)

You can add a GitHub token to allow Odoo.sh to push commit statuses back to GitHub. The token must have the* commit statuses (write)*repository permission.

See also

 For more information, refer to[ GitHub’s documentation on managing access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).

## GitHub key and webhook[](#github-key-and-webhook)

A deploy key and a webhook are automatically created on your GitHub repository to allow Odoo.sh to fetch code and receive commit notifications. As they can be unintentionally modified or deleted, you can use the Verify Deploy Key and Verify Webhook buttons below to verify their configuration.

Note

 Administrative rights on the GitHub repository are necessary.

## Submodules[](#submodules)

The` git submodule` command allows you to[ integrate other Git projects](https://git-scm.com/book/en/v2/Git-Tools-Submodules)into your codebase without copying the code directly.

Note

 A Git repository containing Odoo modules, for example from the[ Odoo Apps Store](https://apps.odoo.com/apps)or[ community modules](https://github.com/OCA), is necessary.

Private repositories

 Before adding[ private GitHub repository](https://help.github.com/articles/making-a-public-repository-private/)as a submodule, it is necessary to add a deploy key:

- 

Paste the SSH URL of the sub-repository (e.g.,`git@github.com:USERNAME/REPOSITORY.git`) and click Add.

- 

Copy the generated Public Key.

- 

On the sub-repository’s GitHub, go to Settings ‣ Deploy keys.

- 

Click Add deploy key, enter a Title, paste the public key into the Key field, and click Add key.

To add a public repository or private repository with a deploy key as a submodule:

- 

Add the submodule to your project.

```
git submodule add -b BRANCH git@github.com:USERNAME/REPOSITORY.git PATH

```

- 

Commit and push the change.

```
git commit -a && git push -u origin master

```

- 

Wait for Odoo.sh to rebuild the project.

## Production database size[](#production-database-size)

This section displays the total storage used by the project. It includes the PostgreSQL database size and disk files in your container (database filestore, session storage, etc.). If the production database exceeds the storage included in your subscription, the plan will be automatically adjusted.

Tip

 To analyze disk usage, run the[ Ncdu tool](https://dev.yorhel.nl/ncdu/man)in the[ web shell](branches.html#odoo-sh-branches-tabs-shell).

## Database workers[](#database-workers)

Additional database workers can be configured to allow your production database to handle higher concurrent loads.

To add more workers, contact your account manager. After payment, the new worker(s) will be added to your project.

Note

 Adding more workers does not automatically fix performance issues. It only increases the number of concurrent connections the server can handle. If some operations remain slow, the issue is likely code-related. If it is not due to your customizations, contact[ Odoo Support](https://www.odoo.com/help).

## Staging branches[](#staging-branches)

Additional staging branches allow you to develop and test multiple features simultaneously. To add more staging branches, request a product increase directly from your Odoo.sh project. A widget will guide you to the subscription portal to complete the purchase. After payment, synchronization with Odoo.sh will occur automatically, and the number of available staging branches will be updated.

## Activation[](#activation)

This section shows the activation status of the project. You can change the activation code if necessary, provided the new code is not already assigned to another project.

Warning

 You cannot change the activation code to:

- 

A code already used in another project

- 

 A trial code (downgrading from paid to trial is not allowed)

- 

An invalid code (not linked to an Odoo.sh custom plan)

For any other issue, contact[ Odoo Support](https://www.odoo.com/help).
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/administration/odoo_sh/getting_started/settings.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](online_editor.html)|
- [previous](builds.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Database management](../../../administration.html)»
- [Odoo.sh](../../odoo_sh.html)»
- [Getting started](../getting_started.html)»
- [Settings]()