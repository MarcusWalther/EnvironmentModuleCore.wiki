Each Environment Module is defined by the following files.

## Module Manifest File (psd1)
This is the usual module manifest file. It must have a dependency to the EnvironmentModuleCore module, otherwise it is not detected as environment module. See [Microsoft Help](https://docs.microsoft.com/de-de/powershell/scripting/developer/module/how-to-write-a-powershell-module-manifest?view=powershell-6) for details.

```powershell
# Module Manifest Example
@{
    RootModule = '...'
    ModuleVersion = '...'
    GUID = '...'
    Author = '...'
    # The EnvironmentModuleCore dependency is required. Either define it as "RequiredModule" or as "ExternalModuleDependency".
    RequiredModules = @("EnvironmentModuleCore")
    PrivateData = @{
      PSData = @{
        ExternalModuleDependencies = @('EnvironmentModuleCore')
      }
    }
    ModuleList = ...
}
```

## Environment Module Manifest File (pse1)
This is a custom file read by the EnvironmentModuleCore algorithms. The file is required and defines some basic parameters. The syntax is similar to the manifest file shown above.

```powershell
# Environment Module Manifest Example
@{
    Dependencies = @("EnvironmentModuleA", @{Name="EnvironmentModuleB"; Optional="$true"})
    ModuleType = "Default"
    DirectUnload = $false
    RequiredItems = @("MyApplication.exe", @{Type="GIT_REMOTE"; Value="http://remoteUrl.git"})
    DefaultSearchPaths = @("ADirectorySearchPath", @{Type="ENVIRONMENT_VARIABLE";Key="MY_ENVIRONMENTVARIABLE"})
    Parameters = @{
        "ParameterA" = "...";
        "ParameterB" = "..."
    }
}
```

The following attributes are available:

| Attribute name | Data type | Default | Description |
| ---------------|-----------|---------|-------------|
| Dependencies | *String*[] or *Object*[] | @() | The dependencies to load first. See [Dependency Definition](#dependency-definition) for details. |
| RequiredItems | *String[]* | @() | The files that must be exist in the search path directory in order to mark it as module root. See [Root Path Detection](https://github.com/MarcusWalther/EnvironmentModuleCore/wiki/Search-Procedures#root-path-detection) for further details. |
| DefaultSearchPaths | *String[]* or *Object*[] | @() | The directories to check for the required items. See [Root Path Detection](https://github.com/MarcusWalther/EnvironmentModuleCore/wiki/Search-Procedures#root-path-detection) for further details. User defined search paths can be added with the help of the function *Add-EnvironmentModuleSearchPath*. |
| DirectUnload | *Boolean* | $false | A boolean value that does indicate if the module itself should be unloaded after the loading procedure. Only the loaded dependencies will persist if the value is set to "$true". |
| SwitchDirectoryToModuleRoot | *Boolean* | $false | The current directory of the active Powershell session will be set to the module root directory if this value is set to "$true". |
| StyleVersion | *String* | "3.0" | The style version of the module. Not used at the moment, but may be used to identify breaking format changes in the future. |
| Category| *String* | "" | The category of the module. Only used for module grouping. |
| Parameters | *Object* | @{} | The parameters to set on load. See [Working with Parameters](https://github.com/MarcusWalther/EnvironmentModuleCore/wiki/Working-with-Parameters) for details. |
| Paths | *Object* | @{} | The static path manipulations to set. See [Working with Environment Variables](https://github.com/MarcusWalther/EnvironmentModuleCore/wiki/Working-With-Environment-Variables#static-definition-pse1-file) for details. |
| MergeModules | *String*[] | @() | Environment module file (pse1) that should be merged. See [Merge Modules](#merge-modules) for more information. |
| VersionSpecifier| *Object*[] | @() | Special sources that define the concrete version of the installed product. See [Version Specifier](#version-specifier) for more information. |

### Dependency Definition
Dependencies are either specified by string or by an Powershell object. With the help of the object syntax it is possible to set a dependency to optional. That means that the loading procedure will not fail if the module is not available.

```powershell
Dependencies = @("Jenkins", "VisualStudioCode", @{Name="Java"; Optional="$true"})
```

### Merge Modules
It is possible to merge parameter and dependency definitions of other pse1 files into the environment module. This is especially helpful when dependencies are specified in a separate repository.

```powershell
MergeModules = @("%[Path]{ModuleRoot}/Dependencies.pse1%", "D:/MyModule.pse1")
```

All modules that are loaded in the main environment file have a higher priority than the modules specified by the merge module. This way it is possible to overwrite certain modules. In case a special priority is required, it is also possible to specify a priority parameter like shown below. The default priority is 0.

```powershell
Dependencies = @(
    @{
        "Name" = "ProgramD-x64"
        "Priority" = 2
    }
)
```

***
💡 **Value Placeholders are supported.**
***

### Version Specifier
It might by helpful to extract the exact version of an installed environment module. Especially if programs are used that provide auto update possibilities, it is often not possible to specify the version statically in the environment module name. The following sources are supported for the version extraction:
* FILE_VERSION: Reads the version from the meta information of the file. Usually this is used for dll and exe files.
```powershell
VersionSpecifier = @(
  @{
    "Type" = "FILE_VERSION";
    "File" = "%[Path]{ModuleRoot}/myfile.exe%"
  }
)
```
* REGEX_FILE_VERSION: Reads the version from a text file and tries to find a matching regex pattern. This is for instance helpful if the version is specified in a README or code file. The version must be specified by a regex group called "Version".
```powershell
VersionSpecifier = @(
  @{
    "Type" = "REGEX_FILE_VERSION"
    "File" = "%[Path]{ModuleBase}/Readme.txt%"
    "Value" = "VERSION = (?<Version>.+)"
  }
)
```
* CONSTANT_VERSION: A simple constant version value. This is mostly used for testing.
```powershell
VersionSpecifier = @(
  @{
    "Type" = "CONSTANT_VERSION"
    "Value" = "1.4.4"
  }
)
```
* TYPE_REGEX_FILE_NAME_VERSION: The version is extracted from a file name. This is often helpful for java applications, where the version is stored as part of the jar file name. The version must be specified by a regex group called "Version".
```powershell
VersionSpecifier = @(
  @{
   "Type" = "REGEX_FILE_NAME_VERSION"
    "File" = "%{ModuleBase}/*.jar%"
    "Value" = "libabc-j2se-(?<Version>.+)\.jar"
  }
)
```

***
💡 **Value Placeholders are supported.**
***

## Module File - Optional (psm1)
The main code file of the module. It is not required by the EnvironmentModuleCore algorithm. However, it defines the dynamic content like functions, environment variables or aliases.

```powershell
# Module Example
param(
    [parameter(Position=0, Mandatory=$true)]
    [EnvironmentModuleCore.EnvironmentModule]
    $Module
)
...
```