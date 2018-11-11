The code does only provide one event at the moment. Is is invoked when an Environment module was loaded successfully. The Event is called **"EnvironmentModuleLoaded"** and it does provide two arguments - the module and the loaded directly boolean variable.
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