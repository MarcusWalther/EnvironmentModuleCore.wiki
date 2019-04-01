Environment variables can be modified in the "*.psm1" file of the module. Several manipulation functions are available that can be directly called on the EnvironmentModule object. All functions require 2 parameters. The first is the name of the environment variable. The second is the value. The environment variable is created if it does not already exist.

| **Function**   | **Description**  | 
|----------------|------------------|
| **AddPrependPath** | Add a new value at the beginning of an environment variable. The result will look like this: _$env:Variable = $newValue;$env:Variable_. This function is especially useful for applications and libraries. Because other programs will usually pick the first match from the environment variable. |
| **AddAppendPath** | Add a new value at the end of an environment variable. The result will look like this: _$env:Variable = $env:Variable;$newValue_. |
| **AddSetPath** | Overwrite an environment variable with a value. The result will look like this: _$env:Variable = $newValue_. |

## Example of a psm1 file manipulating the environment
```powershell
param(
    [parameter(Position=0, Mandatory=$true)]
    [EnvironmentModuleCore.EnvironmentModule]
    $Module
)

$Module.AddSetPath("APPLICATION_EXE_PATH", "$($Module.ModuleRoot)\bin\application.exe")
$Module.AddPrependPath("PATH", $Module.ModuleRoot)
$Module.AddAppendPath("LIB_PATH", "$($Module.ModuleRoot)\lib\")
```