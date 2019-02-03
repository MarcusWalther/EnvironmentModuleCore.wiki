The wiki pages should give you more detailed Knowledge About the structure and the usage of the developed PowerShell module.

The environment modules can manipulate the PowerShell environment using different mechanisms. An overview is given in the table below.

| **Category**               | **Description**                             |
|----------------------------|---------------------------------------------|
| [Environment Variables](https://github.com/MarcusWalther/EnvironmentModules/wiki/Working-With-Environment-Variables) | The usual environment variables (_$env:XXX_) of the PowerShell session can be manipulated by the module. All other applications started in the same session can access these variables.|
| [Functions](https://github.com/MarcusWalther/EnvironmentModules/wiki/Working-with-Functions) | PowerShell functions can be added to the environment. The behavior is similar to the functions added to usual PowerShell modules. The major difference is, that environment module functions are only available when the environment module was loaded explicitly. There is no auto discover functionality that loads the module containing the function automatically. |
| [Aliases](https://github.com/MarcusWalther/EnvironmentModules/wiki/Working-with-Aliases) | PowerShell alias definitions can be added to the environment. |
| [Parameters](https://github.com/MarcusWalther/EnvironmentModules/wiki/Working-with-Parameters) | Environment Modules can define parameters that are handled by the environment modules core. These parameters can be read and manipulated by other environment modules or the user |
