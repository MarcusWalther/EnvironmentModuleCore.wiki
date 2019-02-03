Several PowerShell functions are available to get information about the loaded environment modules.

All **loaded environment modules** can be listed with

`Get-EnvironmentModule`

Different filters are available that can be used to narrow the results (for instance name and Version filters).

All **available aliases** can be displayed with

`Get-EnvironmentModuleAlias`

Multiple filters are available as well, in order to reduce the result set.

The **available functions** of the environment can be displayed using

`Get-EnvironmentModuleFunction`

As usual, this function can be specialized using various filter arguments.

The **modified environment variables** can be listed with the help of the command

`Get-EnvironmentModulePath`

The **available environment module parameters** can be listed with the help of the command

`Get-EnvironmentModuleParameter`