# Environment Module Detection
Environment modules are PowerShell modules with additional Information (pse-file). Hence they are listed as usual PowerShell modules when typing `Get-Module -ListAvailable`. The module dependencies must be checked in order to separate usual and Environment modules. An Environment module has a dependency to the EnvironmentModuleCore module that is part of the psd1 file.

`RequiredModules = @("EnvironmentModuleCore", ...)`

# Root Path Detection
Each Environment module has a root path pointing to the main directory of the module (e.g. the program installation directory). The root path contains the relevant files of the module, like program executables or project files. This directory is identified by a list of relevant files (described in the pse1 file).

`RequiredItems = @("<File1>",..., "<FileN>")`

## Default Search Paths
The directories that are checked by default are described in the pse1 file. These directories can either be given by a path, an environment variable or a registry key.

`DefaultSearchPaths = @("<Directory>",...)`

`DefaultSearchPaths = @(@{Type="ENVIRONMENT_VARIABLE";Key="<Variable>"},...)`

`DefaultSearchPaths = @(@{Type="REGISTRY";Key="<RegistryKey1>"},...)`

Each search path has a priority. The default paths above have the following priorities:

* **Environment**: 30
* **Directory**: 20
* **Registry**: 25 (extension)

The defined search paths are sorted regarding their priority and checked afterwards. The path with the highest priority number is checked first. The first identified directory that contains the required files is used as module root directory.

Furthermore it is possible to add a custom priority and a sub folder for the search. 

`DefaultSearchPaths = @(@{Type="DIRECTORY"; Key="<Directory>"; SubFolder="<SubFolder>"; Priority=<Priority>},...)`

## Custom Search Paths
If the root directory of a module can not be found on a System, it is possible to add custom search paths. Therefore the function `Add-EnvironmentModuleSearchPath` was added.