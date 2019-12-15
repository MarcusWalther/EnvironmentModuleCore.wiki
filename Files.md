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
    # The EnvironmentModuleCore dependency is required. Either as "RequiredModule" or as "ExternalModuleDependency".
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