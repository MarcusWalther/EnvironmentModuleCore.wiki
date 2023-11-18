Parameters can be added to the environment module in the "*.pse1" file. A new parameter is registered in the _Parameters_ field as shown below. Afterwards it is possible to read or manipulate the parameters at runtime. All parameters are removed when the module is unloaded.

# Static definition (pse1 file)
```powershell
@{
    ...
    Parameters = @{
        "MyProgram.Parameter1" = "Default"
        "MyProgram.Parameter2" = "%[Path]{ModuleRoot}/MySolution.sln%"
    }
    ...
}
```

***
💡 **Value Placeholders are supported.**
***

# Dynamic access
The parameters can be read or manipulated using the functions listed below.

| **Function**   | **Description**  | 
|----------------|------------------|
| **Set-EnvironmentModuleParameter** | Change the value of a parameter. |
| **Get-EnvironmentModuleParameter** | Get the information object of a parameter (including the value). |

```powershell
param(
    [parameter(Position=0, Mandatory=$true)]
    [EnvironmentModuleCore.EnvironmentModule]
    $Module
)

Set-EnvironmentModuleParameter "Program.Parameter3" "MyValue"
```