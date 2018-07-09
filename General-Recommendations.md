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
