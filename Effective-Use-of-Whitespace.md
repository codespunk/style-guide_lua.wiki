## Tabs or Spaces

There is a holy war fought by some over whether to indent code using tabs or spaces. To summarize, tabs have the advantage that they can be displayed at any indentation defined by the text editor whereas spaces provide an explicit indentation. I disagree with this advantage and consider it to be an illusion. Even though it does provide the the reader with the choice of how to view the code, it can rarely be used in practice. If the project with tabs has its own style guidelines then you must set your environment to match their defined width to ensure that any changes you make is conforming.

A space is always a space and will always be a space. A tab may be two, three, maybe even eight space! You'll never know for sure by looking only at the source code. Therefore tabs are hostile to the programmer, introduce unnecessary ambiguity, and should be avoided.

### Indent using three spaces

Coming from someone who has programmed in many different languages using many different styles, I've found that three spaces is a good fit for Lua.
