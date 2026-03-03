> Source: https://www.odoo.com/documentation/19.0/developer/reference/frontend/unit_testing.html

---

[docs](../../../index.html)
[Try Odoo for FREE](https://odoo.com/trial)

- [DE](https://www.odoo.com/documentation/19.0/de/developer/reference/frontend/unit_testing.html)
- [ES](https://www.odoo.com/documentation/19.0/es/developer/reference/frontend/unit_testing.html)
- [ES (LATAM)](https://www.odoo.com/documentation/19.0/es_419/developer/reference/frontend/unit_testing.html)
- [FR](https://www.odoo.com/documentation/19.0/fr/developer/reference/frontend/unit_testing.html)
- [ID](https://www.odoo.com/documentation/19.0/id/developer/reference/frontend/unit_testing.html)
- [IT](https://www.odoo.com/documentation/19.0/it/developer/reference/frontend/unit_testing.html)
- [JA](https://www.odoo.com/documentation/19.0/ja/developer/reference/frontend/unit_testing.html)
- [KR](https://www.odoo.com/documentation/19.0/ko/developer/reference/frontend/unit_testing.html)
- [NL](https://www.odoo.com/documentation/19.0/nl/developer/reference/frontend/unit_testing.html)
- [PT](https://www.odoo.com/documentation/19.0/pt_BR/developer/reference/frontend/unit_testing.html)
- [RO](https://www.odoo.com/documentation/19.0/ro/developer/reference/frontend/unit_testing.html)
- [SV](https://www.odoo.com/documentation/19.0/sv/developer/reference/frontend/unit_testing.html)
- [TH](https://www.odoo.com/documentation/19.0/th/developer/reference/frontend/unit_testing.html)
- [VI](https://www.odoo.com/documentation/19.0/vi/developer/reference/frontend/unit_testing.html)
- [ZH (CN)](https://www.odoo.com/documentation/19.0/zh_CN/developer/reference/frontend/unit_testing.html)
- [ZH (TW)](https://www.odoo.com/documentation/19.0/zh_TW/developer/reference/frontend/unit_testing.html)

- [Master](https://www.odoo.com/documentation/master/developer/reference/frontend/unit_testing.html)
- [Odoo 19.1](https://www.odoo.com/documentation/saas-19.1/developer/reference/frontend/unit_testing.html)
- [Odoo 18](https://www.odoo.com/documentation/18.0/developer/reference/frontend/unit_testing.html)
- [Odoo 17](https://www.odoo.com/documentation/17.0/developer/reference/frontend/unit_testing.html)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](unit_testing/hoot.html)|
- [previous](odoo_editor.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [Web framework](../frontend.html)»
- [JavaScript Unit Testing]()

# JavaScript Unit Testing[](#javascript-unit-testing)

Writing unit tests is as important as writing the code itself: it helps to ensure that the code is written according to a given specification and that it remains correct as it evolves.

## Testing Framework[](#testing-framework)

Testing the code starts with a testing framework. The framework provides a level of abstraction that makes it possible to write tests in an easy and efficient way. It also provides a set of tools to run the tests, make assertions and report the results.

Odoo developers use a home-grown testing framework called HOOT. The main reason for using a custom framework is that it allows us to extend it based on our needs (tags system, mocking of global objects, etc.).

On top of that framework we have built a set of tools to help us write tests for the web client (`web_test_helpers`), and a mock server to simulate the server side (`mock_server`).

You can find links to the reference of each of these parts below, as well as a section filled with examples and best practices for writing tests.

## Setup[](#setup)

Before learning how to write tests, it is good to start with the basics. The following steps will ensure that your test files are properly picked up by the test runner.

Note that in existing addons, most of these steps can be skipped since the proper folder structure and asset bundles are probably set up.

- 

Writing files in the right** place**:

All JavaScript test files should be put under the`/static/tests` folder of the related addon (e.g.`/web/static/tests/env.test.js`).

- 

Using the right** name**:

Test files must end with`.test.js`. This is not only a convention, but a requirement for test files to be picked up by the runner. All other JavaScript files will be interpreted either as production code (i.e. the code to be tested), or as test helper files (such as[ web_test_helpers](https://github.com/odoo/odoo/blob/19.0/addons/web/static/tests/web_test_helpers.js)).

Note

 It is to be noted that there is an exception for`.hoot.js` files, which are not considered as test files, but as global modules for the whole test run, while other JavaScript modules are re-created for each test suite. Since the same instance of these modules will be running for the whole test run, they follow strict constraints, such as restricted imports, or advanced memory management techniques to ensure no side-effects are affecting tests.

- 

Calling the files in the right** bundle**:

Test files, added in the right folder, must be included in the` web.assets_unit_tests` bundle. For ease of use, this can be done with glob syntax to import all test and test helper files:

```
# Unit test files
'web.assets_unit_tests': [
    'my_addon/static/tests/**/*',
],

```

- 

Heading to the right** URL**:

To run tests, you can then go to the`/web/tests` URL.

Tip

 This page can be accessed through** Debug menu ‣ Run Unit Tests.

## Writing tests[](#writing-tests)

After creating and including test files, it is time to write tests. You may refer to the following documentation sections to learn about the testing framework.

- [HOOT](unit_testing/hoot.html)
- [Web test helpers](unit_testing/web_helpers.html)
- [Mock server](unit_testing/mock_server.html)
[**Edit on GitHub](https://github.com/odoo/documentation/edit/19.0/content/developer/reference/frontend/unit_testing.rst)

### Navigation

- [ index](../../../genindex.html)
- [modules](../../../py-modindex.html)|
- [next](unit_testing/hoot.html)|
- [previous](odoo_editor.html)|
- [Odoo 19.0 documentation](../../../index.html)»
- [Developer](../../../developer.html)»
- [Reference](../../reference.html)»
- [Web framework](../frontend.html)»
- [JavaScript Unit Testing]()