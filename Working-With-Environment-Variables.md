Environment variables are the essential feature of this Powershell module. They are manipulated when a module is loaded (statically) or during runtime (dynamically). They can either be speicfied in the "*.psm1"/"*.pse1" file of the module or in an external script. 
Each new value of an environment variable can either be added to the beginning (append) or the end (prepend) of an existing environment variable. Or it can be set (which means that an existing environment variable value is overwritten). All environment variable values are removed when the module is unloaded.

# Static definition (pse1 file)
The simplest way of defining a environment variable is by specifying it in the _*.pse1_ file of the module. The parameter "Paths" does accept a list of environment parameter definitions. Each is specified by a mode, a key and a value.

:newspaper: **Syntax**:
```powershell
Paths = @(
  @{Mode="(SET|APPEND|PREPEND)"; Variable="<Name of Environment Variable>"; Value="<Value>"; [Key="<Key>"]},...
)
```

:pencil: _Example_: 
```powershell
Paths = @(
  @{Mode="APPEND"; Variable="PATH"; Value="%[Path]{ModuleRoot}%;:Value2"},
  @{Mode="SET"; Variable="PATH2"; Value="%[Path]{ModuleRoot}/subfolder%"},...
)
```

***
💡 **Value Placeholders are supported.**
***

***
💡 **If multiple path entries should be added, it is possible to use ":;" or ";:" as platform independent separator.**
***

# Dynamic definition (psm1 file)
Several manipulation functions are available that can be directly called on the EnvironmentModule object in the *.psm1 file. All functions require two parameters (variable name and value) and the offer the possibility for a third parameter (key for dynamic manipulation). The environment variable is created if it does not already exist.

| **Function**   | **Description**  | 
|----------------|------------------|
| **AddPrependPath** | Add a new value at the beginning of an environment variable. The result will look like this: _$env:Variable = $newValue;$env:Variable_. This function is especially useful for applications and libraries. Because other programs will usually pick the first match from the environment variable. |
| **AddAppendPath** | Add a new value at the end of an environment variable. The result will look like this: _$env:Variable = $env:Variable;$newValue_. |
| **AddSetPath** | Overwrite an environment variable with a value. The result will look like this: _$env:Variable = $newValue_. |

:pencil: _Example_:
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

# Manipulation at runtime
As an advanced feature it is also possible to manipulate the environment variable definition at runtime. Therefore it is necessary to define static environment variable with a unique key (either in the *.pse1 or *.psm1 file).

:pencil: _Example_:
```powershell
param(
    [parameter(Position=0, Mandatory=$true)]
    [EnvironmentModuleCore.EnvironmentModule]
    $Module
)

$Module.AddSetPath("APPLICATION_EXE_PATH", "$($Module.ModuleRoot)\bin\application.exe", "APPLICATION_EXE_PATH_KEY")
```

Afterwards it is possible to access the path information object and manipulate it in the Powershell.

:pencil: _Example_:
```powershell
$pathInfo = Get-EnvironmentModulePath -Key "APPLICATION_EXE_PATH_KEY"
$pathInfo.ChangeValue("NewPathValue")
```