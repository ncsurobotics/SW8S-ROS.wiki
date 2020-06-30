Our current workflow for writing unit tests uses the unittest python library and ROSTest to manage our unit and system tests. This guide gives some best practices.

# Writing non-simulator (unit) tests
Create a python file with a class following the naming format `<name>Test` and ensure it inherits from testcase

ex:

`class PixhawkTest(unittest.TestCase):`

this class will house a set of tests in the same category, in this example it will be pixhawk unit tests. To write a test case, make a function with the naming style `test_<name>`. In these test cases, you are free to do what you like to perform unit tests. In order to assert, use `self.assert<type>` specifics of these can be found in the unittest documentation, but for example you can check equality with 

`self.assertEqual(vertical_rate, 1550.0, MESSAGE)`

It is highly recommended (and required for PRs) that you have good messages that detail what the value should be and what it actually is, that way in case of failure the user can easily understand what went wrong.

ex:

`self.assertEqual(vertical_rate, 1550.0, "PIXHAWK NODE: RC rate does not match sent rate, was {} should be {}".format(vertical_rate, 1550))`

as of now these tests should be located in the same package as the nodes they are unit testing. In that package you will also need a *.test file to run the test. If you're just doing unit tests, the convention is to have it be named sanity_checks.test. I highly recommend looking at the sanity check file in wolf_serial to understand how to write these files (they are just normal launch files with a new "test" tag).

to run these tests use the command `rostest <PACKAGE_NAME> <.TEST FILE>`

ex:

`rostest wolf_serial sanity_checks.test`