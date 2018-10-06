# Environment Module Detection
Environment modules are PowerShell modules with additional Information (pse-file). Hence they are listed as usual PowerShell modules when typing `Get-Module -ListAvailable`. The module dependencies must be checked in order to separate usual and Environment modules. An Environment module has a dependency to the EnvironmentModules module that is described in the psd1 file.

`RequiredModules = @("EnvironmentModules", ...)`

# Root Path Detection
Each Environment module has a root path pointing to the working directory (variable `$module.RootPath`). The root path contains the relevant files for the module, like program executables or project files. This directory is identified by a list of relevant files (described in pse1 file).

`RequiredFiles = @("<File1>",..., "<FileN>")`

## Default Search Paths
The directories that are checked by default are described in the pse1 file. These directories can either be given by a path, an environment variable or a registry key.

`DefaultRegistryPaths = @("<RegistryKey1>",...,"<RegistryKeyN>")`

`DefaultEnvironmentPaths = @("<Variable1>",...,"<VariableN>")`

`DefaultFolderPaths = @("<Directory1>",...,"<DirectoryN>")`

Each search path has a priority. The default paths above have the following priorities:

* **Registry**: 30
* **Environment**: 20
* **Directory**: 10

The defined search paths are sorted regarding their priority and checked afterwards. The first identified directory that contains the required files is used as module root directory.

Furthermore it is possible to add a sub path for the search. This Sub path can be added to all default values shown above with a semicolon.

`DefaultRegistryPaths = @("<RegistryKey>;<SubPath>",...)`

`DefaultEnvironmentPaths = @("<Variable1>;<SubPath>",...)`

`DefaultFolderPaths = @("<Directory1>;<SubPath>",...)`

## Custom Search Paths
If the root directory of a module can not be found on a System, it is possible to add custom search paths. Therefore the function `Add-EnvironmentModuleSearchPath` was added.