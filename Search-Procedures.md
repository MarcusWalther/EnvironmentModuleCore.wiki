# Environment Module Detection
Environment modules are PowerShell modules with additional Information (pse-file). Hence they are listed as usual PowerShell modules when typing `Get-Module -ListAvailable`. The module dependencies must be checked in order to separate usual and Environment modules. An Environment module has a dependency to the EnvironmentModuleCore module that is part of the psd1 file.

`RequiredModules = @("EnvironmentModuleCore", ...)`

# Root Path Detection
Each Environment module has a root path pointing to the main directory of the module (e.g. the program installation directory). The root path contains the relevant files of the module, like program executables or project files. This directory is identified by a list of relevant files (described in the pse1 file).

> :newspaper: **Syntax**:
> `RequiredItems = @("<File1>",..., "<FileN>")`

> :pencil: _Example_: `RequiredItems = @("notepad++.exe")`

It is also possible to specify different file names targeting the same file. This is mostly relevant for a module that should cover linux and windows systems. For instance if Notepad++ is installed on a linux system, you may search for "notepad++". But on a windows machine you have to search for "notepad++.exe" instead. Use the semicolon to separate the different file names.

> :pencil: _Example_: `RequiredItems = @("notepad++.exe;notepad++")`

## Default Search Paths
The directories that are checked by default are described in the pse1 file. These directories can either be given by a path, an environment variable or a registry key.

### Directory (short syntax)
> :newspaper: **Syntax**:
> `DefaultSearchPaths = @("<Directory>",...)`

> :pencil: _Example_: `DefaultSearchPaths = @("C:\Programs\MyProgram\bin", "/opt/my_program/bin")`

***
💡 **Value Placeholders are supported.**
***

### Directory (long syntax)
> :newspaper: **Syntax**:
> `DefaultSearchPaths = @(@{Type="DIRECTORY";Key="<Variable>";[SubFolder="<SubFolder>"];[Priority=<Priority>]},...)`

> :pencil: _Example_: `DefaultSearchPaths = @(@{Type="DIRECTORY";Key="C:\Programs\MyProgram\bin"})`

***
💡 **Value Placeholders are supported.**
***

### Environment Variables
> :newspaper: **Syntax**:
> `DefaultSearchPaths = @(@{Type="ENVIRONMENT_VARIABLE";Key="<Variable>";[SubFolder="<SubFolder>"];[Priority=<Priority>]},...)`

> :pencil: _Example_: `DefaultSearchPaths = @(@{Type="ENVIRONMENT_VARIABLE";Key="JAVA_HOME";SubFolder="bin"})`

### Registry (Windows only)
> :newspaper: **Syntax**:
> `DefaultSearchPaths = @(@{Type="REGISTRY";Key="<RegistryKey>";[SubFolder="<SubFolder>"];[Priority=<Priority>]},...)`

> :pencil: _Example_: `DefaultSearchPaths = @(@{Type="REGISTRY";Key="HKEY_LOCAL_MACHINE\SOFTWARE\Notepad++"})`

Each search path has a priority. The default paths above have the following priorities:

* **Environment**: 30
* **Directory**: 20
* **Registry**: 25 (extension)

The defined search paths are sorted regarding their priority and checked afterwards. The path with the highest priority number is checked first. The first identified directory that contains the required files is used as module root directory.

## Custom Search Paths
If the root directory of a module can not be found on a System, it is possible to add custom search paths. Therefore the Powershell function _Add-EnvironmentModuleSearchPath_ was added. By default such an custom search path is stored for the active user only. But it is also possible to store the search path for all users of the system, by passing the _-IsGlobal_ argument.

> :newspaper: **Syntax**:
  ```pwsh
  Add-EnvironmentModuleSearchPath <ModuleFullName> (DIRECTORY|REGISTRY|ENVIRONMENT_VARIABLE) <Value> [-SubFolder <SubFolder>] [-Priority <Priority>] [-IsGlobal]
  ```

> :pencil: _Example_:
  ```pwsh
  Add-EnvironmentModuleSearchPath Antlr DIRECTORY D:\Libraries\Antlr\
  ```