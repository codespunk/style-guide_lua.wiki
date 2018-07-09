## Tabs or Spaces

There is a holy war fought by some over whether to indent code using tabs or spaces. To summarize, tabs have the advantage that they can be displayed at any indentation defined by the text editor whereas spaces provide an explicit indentation. I disagree with this advantage and consider it to be an illusion. Even though it does provide the the reader with the choice of how to view the code, it can rarely be used in practice. If the project with tabs has its own style guidelines then you must set your environment to match their defined width to ensure that any changes you make is conforming.

A space is always a space and will always be a space. A tab may be two, three, maybe even eight space! You'll never know for sure by looking only at the source code. Therefore tabs are hostile to the programmer, introduce unnecessary ambiguity, and should be avoided.

### Indent using three spaces

Coming from someone who has programmed in many different languages using many different styles, I've found that three spaces is a good fit for Lua.

## Formatting functions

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