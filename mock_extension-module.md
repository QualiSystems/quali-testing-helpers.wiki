This module is intended to contain additions and extensions to the 'mock' package that comes out of the box with Python.
For now it contains one important extension, which was created to overcome limitations in the heavily used 'assert_called_once_with' function which have the effect of making tests much more brittle than they should be.

Specifically, we wanted to correct several limitations/design choices:
1. If you decide to change the way you call a function, selecting between using named arguments or regular arguments, you'll probably break your tests
2. If you add an argument to the real function, the test won't break since the mock is not aware of the function interface
3. The test validates all parameters passed to the function, if you change the method signature and add some optional params, you'll break the test. 
4. You might be forced to use unnamed parameters in describing the assertion (because it must match how the function call uses these same arguments), which will make it harder to refactor and make the code less readable.

Usage:
To use the extensions, include the following code in your test class setup function:

''''python

from quali.testing.extensions import mocking_extensions
mocking_extensions.bootstrap()
''''