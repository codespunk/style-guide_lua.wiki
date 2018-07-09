## Formatting Functions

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

### Function parameters and data types must always be defined.

See the section: [Always declare function parameter and return types](https://github.com/codespunk/style-guide_lua/wiki/Declaring-Data-Types#always-declare-function-parameter-and-return-types) for additional information.

### Functions 

for vertical flow

Reading code is an inherently vertical process. As you read you code there may be statements which proceeds horizontally but the natural progression of information is always experienced vertically. Statements are typically read as sentences while lists are a collection of fields. Lists which provide information to the programmer should be broken up vertically as each field is itself a statement.

Consider the following example:

    function --[[ BitSet ]] BitSet_Create(--[[ _IN int ]] length, --[[ _IN_OPT BITSET_BLOCKSIZE ]] blockSize, --[[ _IN_OPT BITSET_BYTEORDER ]] byteOrder)

This function for a BitSet library is exceedingly long requires the reader to stop reading vertically and slowly proceed horizontally, carefully checking for commas which separate each parameter and taking note of its type. It's difficult to read at a glance and contains too much information in a small space. If two source files were to be placed side-by-side it might even truncate.

Consider the following example:

    function
    --[[ BitSet ]]
       BitSet_Create(
          --[[ _IN     int ]] length,
          --[[ _IN_OPT BITSET_BLOCKSIZE ]] blockSize,
          --[[ _IN_OPT BITSET_BYTEORDER ]] byteOrder
    )

Notice how the return type is aligned with the function. This is because the function returns the type. The next indentation is the function name, the next bit of important information. And finally, the parameter list. Not only is it easy to quickly identify each data type, but it's also easy to perform more mundane tasks such as counting the number of arguments; this would have been very difficult otherwise.

many parameters there are and to pick out which part is the data type and which is the variable. It's 

Although programming is a language, some information is provided as a list instead of a statement.

## 80 columns

## Tabs or Spaces

strikes a balance