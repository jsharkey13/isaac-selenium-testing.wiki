# Testing Isaac with Selenium WebDriver

The `README.md` file contains the relevant information on setting up and running the Selenium tests.

#### Background

These tests are intended to replace the current by-hand regression testing of Isaac, at least in part. Some tests, like those involving appearance and printing, will never be able to be fully automated.

The tests are often not standalone, and necessarily rely on some tests having completed successfully before they can be run. A few tests may even require 'teardown' tests to run afterwards (like 'SIGNUP' requiring 'DELETE_USER') to ensure that subsequent running of the test suite will not fail. This makes the tests poorly suited to Python's standard unit tester. Instead, a custom decorator class (`TestWithDependency`) is used to manage the dependencies and run the tests in their expected order.

#### Test Details and Adding New Tests

Tests are found in individual files in the `./isaactest/tests/` directory. They should all have comments and reasonable docstrings explaining their function. They contain a single function with the same name as the file, wrapped by the `TestWithDependency` decorator, and all return the boolean `True` if they pass and `False` if they fail. More useful information is printed to a log file and stdout.

For detailed information on what a test is and adding new tests, see [[Adding New Tests]].