## Tests

Tests are all functions which return the boolean values `True` or `False` indicating success or failure. They should catch all anticipated exceptions, but allow unanticipated ones to propagate. Currently tests can take up to 6 arguments from the following, should they need them:
* `driver` is the Selenium WebDriver instance for the session. All tests have to require this to interact with Isaac at all, so this is the first argument of all tests.
* `inbox` is a custom object designed to interact with the temporary email service used for creating test accounts. It's quite useful, and abstracts as much away as possible.
* `Users` is another custom object which is stored in a `.pickle` file. It has the login credentials for the test accounts.
* `ISAAC_WEB` is the URL of the Isaac instance to test; this allows swapping between staging, dev and localhost servers.
* `GUERRILLAMAIL` is the URL of the temporary email service (usually the excellent [GuerrillaMail](https://www.guerrillamail.com)).
* `WAIT_DUR` is a constant used to keep track of how long to wait for JavaScript execution and page loading after the DOM is fully loaded. Selenium's WebDriver waits only for the DOM, and has a hard time dealing with asynchronous JavaScript execution. Tests usually `time.sleep(WAIT_DUR)` after things that need waiting for. Explicit waits can also be used, and are more robust. `WAIT_DUR` can be set to a much larger value for testing on headless systems.

Tests are declared in the format (noting that the `**kwargs` is required):
```python
@TestWithDependency("TEST_NAME", ["DEPENDENCY_1_NAME", "DEPENDENCY_2_NAME"])
def test_name(driver, Users, ISAAC_WEB, WAIT_DUR, **kwargs):
    """This is an example.

       ...
    """
    # run some code
    if successful:
        return True
    else:
        return False
```

Even better, the expected route is to return `True` and exceptions are used if things go wrong:

```python
@TestWithDependency("TEST_NAME", ["DEPENDENCY_1_NAME", "DEPENDENCY_2_NAME"])
def test_name(driver, Users, ISAAC_WEB, WAIT_DUR, **kwargs):
    """This is an example.

       ...
    """
    try:
        # do some stuff
        assert thing_that_must_be_true, "Expected 'thing_that_must_be_true', didn't get it!"
        # do more stuff
        wait_for_xpath_element(driver, "//xpath/of/thing/to/wait/for")
        # any final things
        return True
    except AssertionError, e:
        # log e.message
        return False
    except TimeoutException:
        # log that thing to wait for didn't get shown
        return False
```
      
## Adding New Tests

To add a new test, it is usually easiest to copy an existing test and rename it.

Don't forget to update the `"NAME"`, the function name, the `__all__` variable and any dependencies listed. Save the file with the same name as the function in the `./isaactest/tests/` directory and then add the import line to `./isaactest/tests/__init__.py`. The purpose of importing them here is to allow test to be imported like `from isaactest.tests import test_name` but also so that using the `TestWithDependency.run_all_tests(...)` method behaves in an expected manner and knows both about the existence of the tests and also the order it should run them in.

Tests can be arbitrarily complicated; but this greatly increases the chance of failure. If subsequent tests may depend on only part of the test running successfully; split the test up as much as possible. This lets the automated running of tests run as much of the testing routine as possible even if parts fail.

The dependencies of tests can often be implicit; i.e. if a test requires two other tests to have run, and the second of those tests depends on the other - it is a sufficient condition that the second test ran to be sure the first did too. Thus if C depends on A and B, but B depends on A ; it's simplest to write that C depends only on B. Writing out the other dependencies for clarity is also fine.