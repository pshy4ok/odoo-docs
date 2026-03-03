> Source: https://www.odoo.com/documentation/19.0/contributing/development.html

---

[docs](../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/contributing/development.html)
- [ES](https://www.odoo.com/documentation/19.0/es/contributing/development.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/contributing/development.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/contributing/development.html)
- [ID](https://www.odoo.com/documentation/19.0/id/contributing/development.html)
- [IT](https://www.odoo.com/documentation/19.0/it/contributing/development.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/contributing/development.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/contributing/development.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/contributing/development.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/contributing/development.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/contributing/development.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/contributing/development.html)
- [TH](https://www.odoo.com/documentation/19.0/th/contributing/development.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/contributing/development.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/contributing/development.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/contributing/development.html)

- [Master](https://www.odoo.com/documentation/master/contributing/development.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/contributing/development.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/contributing/development.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/contributing/development.html)

### Navigation

- [ index](../genindex.html)
- [modules](../py-modindex.html)|
- [next](development/coding_guidelines.html)|
- [previous](../contributing.html)|
- [Odoo 19.0 documentation](../index.html)»
- [Contributing](../contributing.html)»
- [Development]()

# Development[](#development)

- [Coding guidelines](development/coding_guidelines.html)
- [Git guidelines](development/git_guidelines.html)

If you are reading this, chances are that you are interested in learning how to contribute to the codebase of Odoo. Whether that’s the case or you landed here by accident, we’ve got you covered!

See also

[ Discover other ways to contribute to Odoo](../contributing.html)

When you feel ready, jump to the[ Environment setup](#contributing-development-setup)section to begin your journey in contributing to the development of Odoo.

## Environment setup[](#environment-setup)

The instructions below help you prepare your environment for making local changes to the codebase and then push them to GitHub. Skip this section and go to[ Make your first contribution](#contributing-development-first-contribution)if you have already completed this step.

- 

First, you need to[ create a GitHub account](https://github.com/join). Odoo uses GitHub to manage the source code of its products, and this is where you will make your changes and submit them for review.

- 

[Generate a new SSH key and register it on your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

- 

Go to[ github.com/odoo/odoo](https://github.com/odoo/odoo)and click on the Fork button in the top right corner to create a fork (your own copy) of the repository on your account. Do the same with[ github.com/odoo/enterprise](https://github.com/odoo/enterprise)if you have access to it. This creates a copy of the codebase to which you can make changes without affecting the main codebase. Skip this step if you work at Odoo.

- 

[Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). It is a command-line (a text interface) tool that allows tracking the history of changes made to a file and, more importantly, working on different versions of that file simultaneously. It means you do not need to worry about overwriting someone else’s pending work when making changes.

Verify that the installation directory of Git is included in your system’s` PATH` variable.

Follow the[ guide to update the PATH variable on Linux and macOS](https://unix.stackexchange.com/a/26059)with the installation path of Git (by default`/usr/bin/git`).

Follow the[ guide to update the PATH variable on Windows](https://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/)with the installation path of Git (by default` C:\Program Files\Git`).

- 

Configure Git to identify yourself as the author of your future contributions. Enter the same email address you used to register on GitHub.

```
$ git config --global user.name "Your Name"
$ git config --global user.email "youremail@example.com"

```

- 

[Install Odoo from the sources](../administration/on_premise/source.html). Make sure to fetch the sources through Git with SSH.

- 

Configure Git to push changes to your fork(s) rather than to the main codebase. If you work at Odoo, configure Git to push changes to the shared forks created on the account** odoo-dev**.

In the command below, replace`<your_github_account>`with the name of the GitHub account on which you created the fork(s).

```
$ cd /CommunityPath
$ git remote add dev git@github.com:<your_github_account>/odoo.git

```

If you have access to` odoo/enterprise`, configure the related remote too.

```
$ cd /EnterprisePath
$ git remote add dev git@github.com:<your_github_account>/enterprise.git

```

```
$ cd /CommunityPath
$ git remote add dev git@github.com:odoo-dev/odoo.git
$ git remote set-url --push origin you_should_not_push_on_this_repository

$ cd /EnterprisePath
$ git remote add dev git@github.com:odoo-dev/enterprise.git
$ git remote set-url --push origin you_should_not_push_on_this_repository

```

- 

That’s it! You are ready to[ make your first contribution](#contributing-development-first-contribution).

## Make your first contribution[](#make-your-first-contribution)

Important

- 

 Odoo development can be challenging for beginners. We recommend you to be knowledgeable enough to code a small module before contributing. If that is not the case, take some time to go through the[ developer tutorials](../developer/tutorials.html)to fill in the gaps.

- 

Some steps of this guide require to be comfortable with Git. Here are some[ tutorials](https://www.atlassian.com/git/tutorials)and an[ interactive training](https://learngitbranching.js.org/)if you are stuck at some point.

Now that your environment is set up, you can start contributing to the codebase. In a terminal, navigate to the directory where you installed Odoo from sources and follow the guide below.

- 

Choose the version of Odoo to which you want to make changes. Keep in mind that contributions targeting an[ unsupported version of Odoo](../administration/standard_extended_support.html)are not accepted. This guide assumes that the changes target Odoo 19, which corresponds to branch` 19.0`.

- 

Create a new branch starting from branch 19.0. Prefix the branch name with the base branch:`19.0-...`. If you work at Odoo, suffix the branch name with your Odoo handle:`19.0-...-xyz`.

Example

```
$ git switch -c 19.0-fix-invoices

```

```
$ git switch -c 19.0-fix-invoices-xyz

```

- 

[Sign the Odoo CLA](https://github.com/odoo/odoo/blob/19.0/doc/cla/sign-cla.md)if not already done. Skip this step if you work at Odoo.

- 

Make the desired changes to the codebase. When working on the codebase, follow these rules:

  - 

Keep your changes focused and specific. It is best to work on one particular feature or bug fix at a time rather than tackle multiple unrelated changes simultaneously.

  - 

Respect the[ stable policy](https://github.com/odoo/odoo/wiki/Contributing#what-does-stable-mean)when working in another branch than` master`.

  - 

Follow the[ coding guidelines](development/coding_guidelines.html).

  - 

Test your changes thoroughly and[ write tests](../developer/reference/backend/testing.html)to ensure that everything is working as expected and that there are no regressions or unintended consequences.

- 

Commit your changes. Write a clear commit message as instructed in the[ Git guidelines](development/git_guidelines.html).

```
$ git add .
$ git commit

```

- 

Push your change to your fork, for which we added the remote alias` dev`.

Example

```
$ git push -u dev 19.0-fix-invoices-xyz

```

- 

Open a PR on GitHub to submit your changes for review.

  - 

Go to the[ compare page of the odoo/odoo codebase](https://github.com/odoo/odoo/compare), or the[ compare page of the odoo/enterprise codebase](https://github.com/odoo/enterprise/compare), depending on which codebase your changes target.

  - 

Select** 19.0** for the base.

  - 

Click on compare across forks.

  - 

Select**<your_github_account>/odoo** or**<your_github_account>/enterprise** for the head repository. Replace`<your_github_account>`with the name of the GitHub account on which you created the fork or by** odoo-dev** if you work at Odoo.

  - 

Review your changes and click on the Create pull request button.

  - 

Tick the Allow edits from maintainer checkbox. Skip this step if you work at Odoo.

  - 

Complete the description and click on the Create pull request button again.

- 

At the bottom of the page, check the mergeability status and address any issues.

- 

As soon as your PR is ready for merging, a member of the Odoo team is automatically assigned for review. If the reviewer has questions or remarks, they will post them as comments and you will be notified by email. Those comments must be resolved for the contribution to go forward.

- 

Once your changes are approved, the review merges them and they become available for all Odoo users after the next code update!
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/contributing/development.rst)

### Navigation

- [ index](../genindex.html)
- [modules](../py-modindex.html)|
- [next](development/coding_guidelines.html)|
- [previous](../contributing.html)|
- [Odoo 19.0 documentation](../index.html)»
- [Contributing](../contributing.html)»
- [Development]()