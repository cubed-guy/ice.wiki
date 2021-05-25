The fundamental data structures are unsigned integers, static and dynamic arrays, typed and void pointers and structs. The type of a variable is determined by a type prefix.

1. **Integers**: An integer is prefixed with a digit `0-6`. The integer will use the number of bits equal to two raised to the power of the prefixed number.
	
	| Prefix | Number of bits |
	| ------ | -------------- |
	| 0      | 1              |
	| 1      | 2              |
	| 2      | 4              |
	| 3      | 8              |
	| 4      | 16             |
	| 5      | 32             |
	| 6      | 64             |
	
2. **Static Arrays**: The integer size prefix can be prefixed with a number enclosed in square brackets to declare a static array of that length. You can prefix this similarly many times to create multidimensional arrays.\
![](https://raw.githubusercontent.com/cubed-guy/ice/master/doc_images/array_declaration.png)\
*an array of 56 16-bit integers called `this`*

3. **Dynamic arrays**: Using a digit `0-6` instead of the enclosed number makes it a dynamic array. The digit refers to the size of the integer used to store the length of the array (similar to the number of bits used for an integer using the integer size prefix)

4. **Typed pointers**: *(Look. 99.9% of all the code I've ever written is in python; I might do some stupid things with pointers and stuff. Don't laugh)*
     Prefixing this sequence of digits and brackets with an asterisk makes it a pointer (eg. `*[56]4that`). Dynamic arrays are always pointers and they store the address along with the array length. The compiler knows the type-information, which is not stored during run-time.

5. **Void Pointers**: Prefixing the integer size prefix with a caret `^` makes it a void pointer that stores the size and the address of the data pointed to.

6. **Structs**: Replacing the integer size prefix with comma-separated type prefixes enclosed within parenthesis makes a struct. *(i might make it so you can name the fields of a struct)*

Variables can be declared one or more times anywhere in a scope (which is different inside and outside functions). The type in all the declarations must match.

### Ownership of pointers

Every pointer has an ownership bit which tells whether it owns the data. If a pointer that owns data goes out of scope, the pointed data is dereferenced. Also, when an owning pointer is assigned different data, the owned data is also dereferenced.

Ownership only can be *transferred* from pointer to pointer, and not copied. This makes pointers unique owners. (There exists a workaround, but I won't tell you how to break a language I made.)
