# Introduction

## When Writing Good Code Isn't Enough

Good code can be accepted as that which fulfills all of its requirements, has the shortest turnaround, and is as performant as possible. While this definition might be acceptable when describing a small library written by a single programmer, it just isn't an appropriate for projects where quality is constrained by scope, cost, and a strict schedule. Maintenance is another important cost to consider in a software's development life cycle and cannot be overlooked.

In <u>[Frequently Forgotten
Fundamental Facts about
Software Engineering](https://pdfs.semanticscholar.org/7eee/629b22cd3db63296cac13a0c37cb0a7235f6.pdf)</u> by Robert L. Glass talks about how maintenance typically consumes 40-80% (60% average) of software costs and that the time spent during this activity is dominated by the additional task of "understanding the existing product." The conclusion made by Glass that maintenance is more difficult than development.

If so much of the cost of software is maintenance, of which the dominant time expenditure is reading and understanding, it can be concluded that any improvement which can be made to productivity to reduce the amount of time required to understand a piece of code, would have a significant impact at increasing its value to the project as whole.

## The Importance of a Standard

It's not unusual to see an author reach for a style guide when writing a novel, perhaps even the venerable <u>[Chicago Manual of Style](http://www.chicagomanualofstyle.org)</u>, originally published in 1906. Words as they are written an presented have a significant impact on reader and how well a particular thought or emotion can be shared.

Accepting that programming is itself a form of communication, even a _language_ unto itself, it should be no surprise then that there are similar guides to for software architects whose final blueprint is the source code they write.

Standards arose from the need to collaborate with others in a way that was consistent for its readers and to alleviate the burden of translation. This would provide some assurance that those familiar with the standard would could not only read but understand the author's intent.

A style guide for software is then no different from any other standard. It's meant to be used as blinders for the author so that they can focus on the content and to provide relief for the reader by providing a consistent presentation.

## The Goal of this Style Guide

The goal of this style guide is to make writing code in Lua easier to write for those coming from strictly typed languages and easier to read for anyone trying to maintain the code later.

As a programmer who is experienced in C++ and Java, I admire Lua's simplicity, ease of implementation, and simple structure. If you are already familiar with other languages then it is very easy to pickup Lua and immediately start producing results without any boilerplate code or the need for a large IDE for analysis and introspection. But all of this simplicity comes at a cost.

As simple can be to write code in Lua, many of the features which make it as approachable as it is are also responsible for making it hard to read. This is primarily due to its lack of strictly defined types, nil values, shared keywords, multiple return values, sparse arrays, second-class objects, tables as the only container, and a small standard library. I could continue on like this for some time but I feel that this short list provides a sufficient impact.

Lua serves its purpose and I recognize that. It is a tiny language that is easy to extend and implement as a scripting language in any environment. You don't _need_ to use a style guide to get things done. But if you plan on maintaining your work or collaborating on it with others, then following any style guide, be it this one or another, is encouraged.

Each individual often has their own personal workflow through which they are most productive. There is an immediate barrier for entry when the first requirement to get anything done is to load up an Integrated Development Environment (IDE), or worse, a specific IDE. While a sophisticated environment is a useful tool for productivity, I believe that code should accessible to anyone using a text editor and able to be introspected naturally with minimal effort. You will see that of the choices I make for style will reflect this.

# General Recommendations

## Definitions

Library:
> A collection of code which defines an object or a group of similar functions or functions which depend on a common state. All functions and state within a library which is global must be be prefixed with that library's name and may be prefixed by an underscore.
> 
> For example, a procedural File library may contain the following functions:
> 
>     File_Open()
>     File_Write()
>     File_Close()
> 
> Whereas an object-oriented file library would contain the following methods:
> 
>     File:open()
>     File:write()
>     File:close()

## Project Structure and Organisation

    Project
    ├── doc                          # Documentation
    ├── include                      # Source dependencies
    │   └── Web-1.52
    │       └── Web.lua
    ├── lib                          # Binary dependencies
    │   └── Lrexlib-PCRE-2.9.0-2
    │       ├── pcre.dll
    │       └── lrex_pcre53.dll
    ├── src                          # Project source files
    │   ├── h_Strategy.lua
    │   └── lib_Strategy.lua
    ├── test
    │   └── test_Win.lua
    │   └── test_Lose.lua
    ├── prj_Game.lua                 # Project file
    └── README.md

For each project, the folders are:

**doc:** Any notes and other documentation are stored here.<br />
**include:** All dependencies which are themselves lua files.<br />
**lib:** Any dependencies which are compiled binaries such as .dll and .so files.<br />
**src:** Any source files which are local to this project.<br />
**test:** Anything related to unit tests, if applicable.<br />

This layout is flexible but it always helps to have a good starting point.

### Favor storing all libraries in src/ when the project contains many files

For small projects it may be convenient to store everything in the same directory. But when a project grows it can become unmanageable to store everything in this way. All libraries should be stored in the src/ folder of the project directory or its subfolders.

## File Names

### Scripts which are meant to be run (executable) should be prefixed with "prj_"

Files which are meant to be run are referred to as "project" files and should be prefixed with prj_.

Example of a project file:

    prj_Game.lua

This is to provide a clear distinction of which files in a directory are meant to be executed. This is in contrast to so many possible naming conventions of the file such as "run.lua", "main.lua", "init.lua", etc. It allows the project to be clearly labeled and also allows multiple project files in the same directory.

### Libraries should be split into two files

Code which is to be considered a "library" should be split into two parts: the header (prefixed by "h_") and the source file (prefixed by "lib_"). Unlike C++, Lua is not a compiled language and a header file in this context has no meaning but is useful as an organizational tool.

Example of a library with header and source file:

    h_Sound.lua
    lib_Sound.lua

The motivation for this is to make provide a common place for documentation and comments, a place to declare forward declarations, a way to clarify the order of includes, and to separate public APIs from private definitions. The importance of a clear chain of dependencies cannot be understated in any a language which does not have any form of compile-time resolution.

Note that headers include their source counterpart which allows the entire library act as a single unit when evaluated by the interpreter. When including a library as a dependency, include only the header file.

## Include Files and Require Statements

### Use dotfile() over require() when including Lua files.

For the sake of clarity, `dotfile()` is preferred over `require()` when including Lua files as it can be easily observed that the dependency is a script. This is in contrast to `require()` which requires the omission of the .lua extension part and makes it unclear whether the dependency is a script, a shared library, or an init file.

### Shared libraries included by require() should be located in the lib/ path of the project folder

Shared libraries such as .dll and .so files are considered binary dependencies and should be stored in the lib/ path of the project folder if they are not already available to the environment's PATH.

### Favor include paths relative to the source file or the project directory. Do not use absolute paths.

All of a project's include paths should be listed either relative to the project directory or relative to the source directory. The reason for this being an option is that it is always faster to perform a single lookup rather than trying to evaluate a source file's relative path; this is because Lua does not treat includes as separate files but rather files which are executed in the context of the calling script. It is recommended that includes be made relative to the source directory except in cases where the entire script needs to be evaluated repeatedly. Never use absolute paths as they are easily broken.

The motivation for using a complete path rather than appending to `package.path` is to mitigate collisions between identically named files which reside in different directories.

Example of paths relative to the project directory:

**project/Project.lua:**
    
    dotfile("src/path/h_FileA.lua")
    
**project/src/path/h_FileA.lua:**

    dotfile("src/path/h_FileB.lua")
    dotfile("src/path/h_FileC.lua")

Example of paths relative to the file directory:

**project/Project.lua:**
    
    dotfile("src/path/h_FileA.lua")
    
**project/src/path/h_FileA.lua:**

    dotfile(SOURCE_PATH .. "h_FileB.lua")
    dotfile(SOURCE_PATH .. "h_FileC.lua")

The easiest way to obtain the source file's path relative to the calling script is through `debug.getinfo(1).source` and extracting the path part. The full expression is as follows:

    local SOURCE_PATH = string.match(debug.getinfo(1).source, '^@(.+/).+$')

### All libraries should define "header guards" to prevent multiple inclusion

All header files should define guards to prevent multiple inclusion which can arise for various files requiring the same dependency. It is documented that the `require()` command prevents multiple inclusion but this is not entirely correct. As includes are resolved at runtime and and are not resolved to their absolute path. This has the side effect where different paths to the same file are regarded as different paths entirely. This can cause problems for scripts which expect to only be evaluated once such as simpletons, initializers, and resource caching.

To guarantee uniqueness, header guards should be in the form `_H_<PROJECT>_<PATH>_<FILE>` and be based on the full path in a project's source tree. Note that if you plan to include code from other sources or you plan on sharing your code with others, `<PROJECT>` should be sufficiently unique to prevent collisions.

For example, this is a good name for a header guard:

    _H_CODESPUNK_LUA_COLLECTION

This is the header for a collection library `h_Collection.lua` located in `lua/` of my `codespunk` repository. I am confident that it will be very unlikely for there to be a collision here due to the uniqueness of `CODESPUNK`.

If you do not have a project or organization which is sufficiently unique, an alternative form is to use `_H_<EMAIL>_<PATH>_<FILE>` which is similar to the package naming convention in Java. An example might look like this:

    _H_COM_GMAIL_CODENERD_LUA_COLLECTION

The reason it is important for provide a unique header guard is because scripts are evaluated at runtime. This is in contrast to C++ which the life of a header include only extends as far as its scope. By its very nature, header guards in Lua must be global in scope.

The complete form of a header guard is as follows:

    if (_H_PROJECT_LUA_COOLCODE) then
       return
    end -- if
    _H_PROJECT_LUA_COOLCODE = true

At the first inclusion of this code, the header guard `_H_PROJECT_LUA_COOLCODE` is undefined. This will proceed to set `_H_PROJECT_LUA_COOLCODE = true` and evaluate the rest of the file. The next time any other code attempts to include this file, this header guard will cause the script to immediately return to mitigate any multiple inclusion.


without use of directory shortcuts . (the current directory) or .. (the parent directory). For example, google-awesome-project/src/base/logging.h should be included as:

## Multiple Inclusion



---

Now where the goal is to understand the code, the additional requirement of understanding the setup use of what might be a foreign environment may be outside the 

documentation api not immediately and conveniently available

A lot of time can be

for those not using an ide

 and the ease of implementation it provides as the host

find Lua's 


Understanding and maintaining source code is just like reading 


---


requiring someone who may already be familiar with a language from 

an argument for which would be that there are many different ways of representing the same information Different needs have different requirements. There is a reason why law does not read as poetry, just as technical reference may not meant to be read from start to finish. Every standard is written to provide blinders to help focus a writer's effort on the content and to simultaneously provide a consistent presentation for the reader.

But not every building is constructed of the same materials, just like

Why then are there so many different standards?




The placement of important details can be distilled.

It should be no surprise then that there are similar guides to 

language style how to we speak/write

---

notes

If so much time is spent maintenance, of which the dominant activity is reading and understanding, it can be concluded that 

Writing Good Code is like Writing a Novel


Write good code is not as straightforward as it might seem. 

Trying to read bad code is a similar experience to reading a bad novel or even a good novel with a bad typesetting. This can lead to an halting or an unnatural progression and make for an unpleasant experience.

 their arrangement and presentation can have a drastic effect 


Through re-reading, careful analysis, it is possible to deduce what your interpretation of the author's intent. Sometimes the code you're provided with even comes with some documentation to distill its purpose and explain its interface, much like a short summary of a novel.

It helps if the standard annoys everyone in some way so everyone feels they are on the same playing field. The proposal
here has evolved over many projects, many companies, and literally a total of many weeks spent arguing. It is no particular
person's style and is certainly open to local amendments.
