Aliases can be added to the environment in the "*.pse1" file. A new parameter is registered in the _Parameters_ variable as shown below.

## Example of a pse1 file adding new parameters
```powershell
@{
    ...
    Parameters = @{
        "MyProgram.Parameter1" = "Default"
        "MyProgram.Parameter2" = "Value2"
    }
    ...
}
```
The parameters can than be read or manipulated using the functions listed below.

| **Function**   | **Description**  | 
|----------------|------------------|
| **Set-EnvironmentModuleParameter** | Change the value of a parameter. |
| **Get-EnvironmentModuleParameter** | Get the information object of a parameter (including the value). |

