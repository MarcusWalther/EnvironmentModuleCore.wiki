Functions can be added to the environment in the "*.psm1" file. A new function is registered using the procedure shown below.

| **Function**   | **Description**  | 
|----------------|------------------|
| **AddFunction** | Adds a new function to the environment. The function name is given as first argument and the scriptblock as second argument. |

## Example of a psm1 file adding a new function
```powershell
param(
    [parameter(Position=0, Mandatory=$true)]
    [EnvironmentModuleCore.EnvironmentModule]
    $Module
)

$Module.AddFunction("Start-MyApplication", {
    & application.exe $args + @("something")
})
```

Functions can be overwritten by other environment modules, so that the user automatically calls the function of the youngest module. If you want to call a specific function of a specific module, you could use the following method:

```powershell
Invoke-EnvironmentModuleFunction <FunctionName> <ModuleName> -ArgumentList <Arguments>
```