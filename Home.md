The wiki pages should give you more detailed Knowledge about the structure and the usage of the developed PowerShell module. A hello world example is given [here](https://github.com/MarcusWalther/EnvironmentModuleCore/wiki/Getting-Started).

<p align="center">
<img src="https://github.com/MarcusWalther/EnvironmentModuleCoreSrc/blob/master/Doc/Overview.png?raw=true" height="250">
</p>

The module **EnvironmentModuleCore** is a usual Powershell Module implemented in Powershell and C# files. It gives you the possibility to manipulate the PowerShell environment using Environment Modules. An Environment Module is a Powershell Module with an additional pse1 description file. Such a module can use the following extension points in order to manipulate the environment dynamically:

| **Category**               | **Description**                             |
|----------------------------|---------------------------------------------|
| [Environment Variables](https://github.com/MarcusWalther/EnvironmentModuleCore/wiki/Working-With-Environment-Variables) | The usual environment variables (_$env:XXX_) of the PowerShell session can be manipulated by the module. All other applications started in the same session can access these variables.|
| [Functions](https://github.com/MarcusWalther/EnvironmentModuleCore/wiki/Working-with-Functions) | PowerShell functions can be added to the environment. The behavior is similar to the functions added to usual PowerShell modules. The major difference is, that environment module functions are only available when the environment module was loaded explicitly. There is no auto discover functionality that loads the module containing the function automatically. |
| [Aliases](https://github.com/MarcusWalther/EnvironmentModuleCore/wiki/Working-with-Aliases) | PowerShell alias definitions can be added to the environment. |
| [Parameters](https://github.com/MarcusWalther/EnvironmentModuleCore/wiki/Working-with-Parameters) | Environment Modules can define parameters that are handled by the environment modules core. These parameters can be read and manipulated by other environment modules or the user |

This behavior is visualized by the following picture:
<p align="center">
<img src="https://github.com/MarcusWalther/EnvironmentModuleCoreSrc/blob/master/Doc/Details.png?raw=true" height="300">
</p>
