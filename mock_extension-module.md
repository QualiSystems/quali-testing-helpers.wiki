This module is intended to contain additions and extensions to the 'mock' package that comes out of the box with Python.
For now it contains one important extension, which was created to overcome limitations in the heavily used 'assert_called_once_with' function which have the effect of making tests much more brittle than they should be.

Specifically, we wanted to correct several limitations/design choices:

1. If you decide to change the way you call a function, selecting between using named arguments or regular arguments, you'll probably break your tests
2. If you add an argument to the real function, the test won't break since the mock is not aware of the function interface
3. The test validates all parameters passed to the function, if you change the method signature and add some optional params, you'll break the test. 
4. You might be forced to use unnamed parameters in describing the assertion (because it must match how the function call uses these same arguments), which will make it harder to refactor and make the code less readable.

To reiterate one of the main problems. If my code looks like this:

```python
mocked_obj = Mock()
mocked_obj.say('some_value', 'some_other_value') #This typically happens in 'real' code
mocked_obj.assert_called_once_with('some_value','some_other_value')
```
The above code will **break** if I decide to change my code to call the same function in a different yet equivalent way:
```python
mocked_obj.say(arg1='some_value', arg2='some_other_value') #This typically happens in 'real' code
```

### How to use this package:
To enable the extensions, include the following code in your test class setup function:

```python

from quali.testing.extensions import mocking_extensions
mocking_extensions.bootstrap()
```
This will add an additional function to the mock object. Here's an example usage, assuming we have a function 'say' that has two arguments called 'arg1' and 'arg2':

```python
mock_obj = Mock()
mock_obj.say("some_value","some_other_value")
mock_obj.say.smarter_assert_called_once_with(TestMockingExtensions.StubbedClass.say, arg1="some_value", arg2="some_other_value") 
```
As you can see, we're only checking the specific arguments we care about. The necessary ingredient is passing the real function object to the assertion as well, which allows the code to pull more spec data about its arguments and match them in a better way. This check does **not** depend on whether the user choice to use named params or not when he called this function. It will also fail if we forget a mandatory argument (that does not have a default value).

For more examples, you can check out the [module tests](https://github.com/QualiSystems/quali-testing-helpers/blob/master/quali/test/extensions/test_mocking_extensions.py).