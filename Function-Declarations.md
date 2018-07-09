## Always Declare Function Parameter and Return Types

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

Consider the following example of a function in Lua with undocumented parameter types:

    function
       SetValue(
          collection,
          value,
          tag
    )

It's easy to determine that the first parameter probably expects a table but you're not sure. The second parameter is more ambiguous in that it simply wants a value. Does it matter if the value is a string? Does it want a number? The answer might be provided by any accompanying documentation, code comments, or at worst, by reading the code and making an educated guess. And `tag`, the third parameter could mean anything. It's also impossible to tell if this function returns a value.

Compare the previous example to this one:

    function
    --[[ void ]]
       SetValue(
          --[[ _IN     table ]] collection,
          --[[ _IN     int ]] value
          --[[ _IN_OPT string ]] tag
    )

Now it can be plainly seen that the collection is indeed a table and the value expects an integer number. By `int` this means that the number only cares about the whole-number value and passing a real number would provide undefined behavior. The `tag` parameter is clearly a string. And the result `void` indicates that no value is returned.

Functions should *always* include data types their parameters and return type. This provides a clear declaration of a function's input and output without ambiguity.

The following is a list of implied types and ranges. Note that as there is no signed or unsigned type, each implied type can be either and it's up to the function's implementation to handle anything that is out of range.

| Implied Type | Range
--- | ---
| byte | -128 to +127, 0 to +255
| short | -32768 to +32767, 0 to +65535
| int | -2147483648 to +2147483647, 0 to 4294967295
| quad | -9223372036854775807 to 9223372036854775807, 0 to 18446744073709551615
| real | +- 2.2250738585072013e-308 till +- 1.7976931348623157e+308

## Annotate Inputs, Outputs, and Optional Parameters

Consider the following function:

    function
    --[[ table ]]
        Tale_Insert(
        --[[ table ]] collection,
        --[[ ? ]] value
    )

It can be deduced just by this declaration that function `Tale_Insert()` accepts a table `collection` and inserts `value` into it. The ambiguity is that tables are passed as references and can be altered in a function. It's impossible to tell from this whether `collection` or a copy of it is modified and returned as the result. There just isn't enough information.

By adding simple annotations to the data types we can easily provide the answer:

    function
    --[[ table ]]
        Tale_Insert(
        --[[ _IN_OUT table ]] collection,
        --[[ _IN     ? ]] value)

As you can see, `collection` is shown as being both an input and an output. This annotation tells us that it has been modified by the function.

The following is a table of commonly used annotations:

| Annotation | Description
--- | ---
| _IN | The parameter is input-only and is not modified.
| _IN_OPT | This input parameter is optional.
| _OUT | The parameter is assigned a value. Only tables can be passed by reference.
| _OUT_OPT | The output parameter is optional.
| _IN_OUT | The value of the parameter is both read and modified.

Note that type annotation are left-justified with the variable indented to match the longest annotation. The reason for this is to improve vertical flow at a minimal cost of horizontal space. Variable names are **never** indented as this can lead to wasted space for parameter lists which include data types that are exceptionally long.

## Write Functions Vertically Not Horizontally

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

The perfect layout of a function is easy on the eyes with all important information available at a glance.

## 79 Characters for 80 Columns

A maximum width of 80 columns is the most prevalent standard for programming languages and it is often more than enough to express a complete thought in any language that supports arbitrary line breaks, such as Lua. The maximum width of each line of a source file should not exceed 79 characters. Technically speaking, it provides compatibility for editors which place a marker glyph in the final column (line 80) when wrapping and for editors which may begin wrapping at line 80. Although this restriction is primarily motivated by philosophical reasons as it also encourages writing code which is short, concise, and to the point.

Some teams prefer longer line length and it's acceptable to choose an increased width if one can be agreed upon.
