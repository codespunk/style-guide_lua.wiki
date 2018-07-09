## When to Declare Data Types

Lua is a dynamically typed language and therefore its variables don't have types, rather its the values themselves that define a type. Values are stored in variables which are then passed around as references.

The following is a non-inclusive list of the various types in Lua:

| Value Type | Description
--- | ---
| nil | A type which represents the absence of a value.
| boolean | A type whose value is either `true` or `false`.
| number | A type which represents any real number.
| string | A reference to an array of characters.
| function | A reference to a function.
| table | The native container data type.

Even though variables do not have types in Lua, it is very useful to document in your code what kind of type your code is expecting for both yourself and others.

### Always declare function parameter and return types

Consider the following example of a function in Lua with undocumented parameter types:

    function
       SetValue(
          collection,
          value
    )

It's easy to determine that the first parameter probably expects a table but you're not sure. The second parameter is more ambiguous in that it simply wants a value. Does it matter if the value is a string? Does it want a number? The answer might be provided by any accompanying documentation, code comments, or at worst, by reading the code and making an educated guess. It's also impossible to tell if this function returns a value.

Compare the previous example to this one:

    function
    --[[ void ]]
       SetValue(
          --[[ table ]] collection,
          --[[ int ]] value
    )

Now it can be plainly seen that the collection is indeed a table and the value expects an integer number. By `int` this means that the number only cares about the whole-number value and passing a real number would provide undefined behavior. The result of `void` indicates that no value is returned.

Functions should *always* include data types their parameters and return type. This provides a clear declaration of a function's input and output without ambiguity.

### It isn't necessary to always declare variable data types

It isn't necessary to *always* declare a data type. Most of the time it can be inferred and other times knowing what it is just isn't important, especially for temporary variables such as indices and iterators.

The following are examples of variables which have an obvious type:

    local group = {}
    local index = 123
    local pi = 3.14

And here is a simplified example of where the type may be unknown. The type of value stored in `a` may even change throughout the loop:

    for a in pairs(fields) do
       print(a)
    end -- for
