Several PowerShell functions are available to get information about the loaded environment modules and their entities.

An overview can be printed using the function
```powershell
Show-EnvironmentSummary
```

Single entities can be accessed using the functions below. Each function provides individual filter possibilities. Please use the PowerShell help command of the functions for further information.
All **loaded environment modules** can be listed with

| **Function**   | **Description**  | 
|----------------|------------------|
| **Get-EnvironmentModule** | List the environment modules that are loaded or that are available (switch _-ListAvailable_). |
| **Get-EnvironmentModuleAlias** | List the alias definitions that are loaded into the environment. |
| **Get-EnvironmentModuleFunction** | Get the function definitions of all functions loaded into the environment by environment modules. |
| **Get-EnvironmentModuleParameter** | List the parameter definitions that are loaded into the environment. |
| **Get-EnvironmentModulePath** | Get a list of all environment variables that are manipulated by environment modules in the environment. |