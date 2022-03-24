**Welcome to the Ice wiki!**

The main feature of ice is assigning the type to a variable anywhere in a program any number of times. Since they affect only the appearance and behaviour of the variable and not the data itself, we call them _labels_.

```Perl
@str msg = 'Hello, World!' # @str is a label of size 64 bits since it's a 64-bit pointer.
print(msg) # -> Hello, World!

@bytes msg # We change the type of the variable here. Now it acts as a pointer to an array.
print(msg) # -> [72, 101, 108, 108, 111, 44, 32, 87, 111, 114, 108, 100, 33]
```

There are default labels that all labels derive from. They have 

Labels are defined like a python class using a group of methods.

```Perl
# A lot of the syntax is subject to change
@bytes(*3): # zero ended array
    6__len__(self):
        6out = 0
        while *self: self += 1; out += 1
        return out
    @str __str__(self):
        63out
        6n = len(self)*5 + 2
        [n]out
        out[0] = '[' # haven't decided if string literals return the value or a pointer
        *3curr = out.ptr
        while *self:
            @str number = str(*self) + ', ' # labels may have a separate namespace from functions and variables
            memcpy(curr, number, len(number))
            curr += len(number)
            self += 1
        if n == 2: curr += 1
        else: curr -= 2
        memcpy(curr, [']', 0], 2)
        return out.ptr
```

I've also borrowed the data definition methods (aka `__dunder__` methods) and the indentation from Python because that's what makes Python great (plus, I am primarily a Python programmer).