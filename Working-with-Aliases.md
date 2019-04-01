Aliases can be added to the environment in the "*.psm1" file. A new alias is registered using the procedure shown below.

| **Function**   | **Description**  | 
|----------------|------------------|
| **AddAlias**   | Adds a new alias to the environment. The alias name is given as first argument and the function name as second argument. A description for the user is passed as third argument to the function. |

## Example of a psm1 file adding a new function
```powershell
param(
    [parameter(Position=0, Mandatory=$true)]
    [EnvironmentModuleCore.EnvironmentModule]
    $Module
)

$Module.AddAlias("ali", "Start-MyProgram", "Use 'ali' to start the Program")
```