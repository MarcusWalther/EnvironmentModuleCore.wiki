The code does provide different events that can be catched using "Register-EngineEvent".

## EnvironmentModule Loaded
The event is invoked when an EnvironmentModule was loaded successfully. The Event is called **"EnvironmentModuleLoaded"** and it does provide the following arguments:
1. [ModuleInfo] module: The module that was loaded
1. [Boolean] loadedDirectly: $True if the module was loaded directly. False if it was loaded as dependency.
1. [Boolean] silentMode: $True if the module was loaded in silent mode.

The code below shows the usage of this Event by example. It does rename the actual tab of the ConEmu console to the name of the loaded module.

```powershell
$_ = Register-EngineEvent -SourceIdentifier "EnvironmentModuleLoaded" -Action { 
    Param(
        $Module,
        $IsLoadedDirectly
    )
    
    process {
        Write-Verbose "Event: --Module $($Module.FullName) is loaded directly $IsLoadedDirectly"
        if(($IsLoadedDirectly -eq $true) -and ($Module.DirectUnload -eq $false)) {
            $modules = Get-EnvironmentModule | Where-Object {($_.IsLoadedDirectly -eq $true) -and ($_ -ne $Module)}
            $metaModules = $modules | Where-Object {$_.ModuleType -eq [EnvironmentModules.EnvironmentModuleType]::Meta}

            if(($modules.Length -eq 0) -or ($metaModules.Length -eq 0 -and $Module.ModuleType -eq [EnvironmentModules.EnvironmentModuleType]::Meta)) {
                Write-Verbose "Renaming console to $($Module.FullName)"
                ConEmuC -GuiMacro Rename 0 "$($Module.FullName)" 
            }
        }
    }
}
```

## EnvironmentModule Switched
The event is invoked when an EnvironmentModule was switched successfully. The Event is called **"EnvironmentModuleSwitched"** and it does provide the following arguments:
1. [string] moduleFullName: The full name of the module that was replaced.
1. [string] newModuleFullName: The full name of the new module that was loaded.

## EnvironmentModule Parameter Changed
The event is invoked when an EnvironmentModule parameter was changed successfully. The Event is called **"EnvironmentModuleParameterChanged"** and it does provide the following arguments:
1. [string] parameter: The name of the parameter that was set/changed.
1. [ParameterInfo] value: The parameter information object.
