# Functions

Functions are defined with headers similar to variable declarations.

```python
[56]4get_this(43string, 3chr):
	# some code
```

Omit the type prefix if there is no return type.

The arguments are part of the function scope; they can be declared in the header or the body.

# Labels

A label is a collection of methods. A variable gets associated with a label during compile time. This introduces an object-oriented aspect with absolutely no sacrifice in run-time performance.

Also, since it's associated during compile-time, it can change throughout the code; a variable can have a label in one place in the code and a different label somewhere else.

A label is created using the `@` symbol followed by the shape of the variables you want to use with the label. Then you add the label name and a colon for a code block. All the methods for the label will go into the code block.

Take an example of a label `slippery` for variables of the shape `4`.

```python
@4slippery:
	slip(self):
		# There are built-in functions. Just like in python.
		print(self)
		print('Oh no the value just slipped into the screen!')
```

A label is assigned to a variable like how variables are declared in C or C++, but with the `@` symbol. Remember, variables don't have to be declared with a label. You can assign labels to variables. A variable can have a label in one part of your code and another in another part.

```
4guava = 34	# declaring a variable of shape `4`

@slippery guava	# the label has been assigned

guava.slip()	# the slip method of the slippery label is called for guava
```

Just like in python, the object is passed in as the `self` argument in the method. The above method call is equivalent to `@slippery.slip(guava)` directly calling the method of the label and passing the self argument explicitly.
