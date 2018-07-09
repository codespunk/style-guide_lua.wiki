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

## File Naming Conventions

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

### All libraries should define header guards to prevent multiple inclusion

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
