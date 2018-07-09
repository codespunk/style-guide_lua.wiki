### **[Introduction](https://github.com/codespunk/style-guide_lua/wiki/Introduction)**

* **[When Writing Good Code Isn't Enough](https://github.com/codespunk/style-guide_lua/wiki/Introduction#when-writing-good-code-isnt-enough)**
* **[The Importance of a Standard](https://github.com/codespunk/style-guide_lua/wiki/Introduction#the-importance-of-a-standard)**
* **[The Goal of this Style Guide](https://github.com/codespunk/style-guide_lua/wiki/Introduction#the-goal-of-this-style-guide)**

### **[General Recommendations](https://github.com/codespunk/style-guide_lua/wiki/General-Recommendations)**

* **[Project Structure and Organisation](https://github.com/codespunk/style-guide_lua/wiki/General-Recommendations#project-structure-and-organisation)**
  * **[Favor storing all libraries in src/ when the project contains many files](https://github.com/codespunk/style-guide_lua/wiki/General-Recommendations#favor-storing-all-libraries-in-src-when-the-project-contains-many-files)**

* **[File Naming Conventions](https://github.com/codespunk/style-guide_lua/wiki/General-Recommendations#file-naming-conventions)**
  * **[Scripts which are meant to be run should be prefixed with prj_](https://github.com/codespunk/style-guide_lua/wiki/General-Recommendations#scripts-which-are-meant-to-be-run-executable-should-be-prefixed-with-prj_)**
  * **[Split libraries into two files](https://github.com/codespunk/style-guide_lua/wiki/Introduction#split-libraries-into-two-files)**

* **[Include Files and Require Statements](https://github.com/codespunk/style-guide_lua/wiki/General-Recommendations#include-files-and-require-statements)**
  * **[Use dotfile() over require() when including Lua files](https://github.com/codespunk/style-guide_lua/wiki/General-Recommendations#use-dotfile-over-require-when-including-lua-files)**
  * **[Shared libraries included by require() should be located in the lib/ path of the project folder](https://github.com/codespunk/style-guide_lua/wiki/General-Recommendations#shared-libraries-included-by-require-should-be-located-in-the-lib-path-of-the-project-folder)**
  * **[Favor include paths relative to the source file or the project directory. Do not use absolute paths](https://github.com/codespunk/style-guide_lua/wiki/General-Recommendations#favor-include-paths-relative-to-the-source-file-or-the-project-directory-do-not-use-absolute-paths)**
  * **[All libraries should define header guards to prevent multiple inclusion](https://github.com/codespunk/style-guide_lua/wiki/General-Recommendations#all-libraries-should-define-header-guards-to-prevent-multiple-inclusion)**

### **[Definitions](https://github.com/codespunk/style-guide_lua/wiki/Definitions)**

 * **[Library](https://github.com/codespunk/style-guide_lua/wiki/Definitions#library)**
