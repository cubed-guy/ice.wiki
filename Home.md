Welcome to the cool-lang wiki!

The language has been designed to have a one-to-one relation with assembly code for maximum performance, while still providing features to make it easy to code.

There is a sense of object orientation with a concept I call "label". A label is like a class, except we define only methods, no attributes. A label is not instantiated but rather assigned to a variable. The advantage is that, based on the needs, a variable can be assigned different labels at different times.

To maintain performance and the one-to-one relation with assembly, labels are not assigned during runtime, *but during compile-time*. It is assigned to a variable based on *where* it is in the program and the method calls are simply converted to function calls with the appropriate variable as the `this` or the `self` argument. A quirk of compile-time label assignment is that labels need no constructor method as there is no instantiation nor are there any attributes.

I've also borrowed the data definition methods (aka `__dunder__` methods) and the indentation from Python because that's what makes Python great (and that I am primarily a Python programmer).

Note that, unlike a class in Python or C++, the label is not the type of a variable. You may say the type *comprises* of the label and is only the label. Apart from defining how the data interacts with everything, we also need to define how it is stored.

Check out the other wiki pages to learn more!