Functions can be added to the environment in the "*.psm1" file. A new function is registered using the following procedure:

| **Function**   | **Description**  | 
|----------------|------------------|
| AddFunction    | Adds a new function to the environment. The function name is given as first argument and the scriptblock as second argument. |

## Example of a psm1 file manipulating the environment
```powershell
param(
    [parameter(Position=0, Mandatory=$true)]
    [EnvironmentModules.EnvironmentModule]
    $Module
)

$Module.AddFunction("Start-MyApplication", {
    & application.exe $args + @("something")
})
```