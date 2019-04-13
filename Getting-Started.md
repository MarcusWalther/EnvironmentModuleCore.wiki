### 1. Install the module from the Powershell Gallery
```powershell
Install-Module EnvironmentModuleCore
```

### 2. Choose a folder defined in $env:PSModuleRoot that should be used as storage location
```powershell
# Check the paths that are used to identify Powershell Modules
$env:PSModuleRoot
# Select one folder that is part of this variable (I will use "~/Documents/Powershell/Modules") for this example.
# You can also add a new folder to the environment variable if you like.
```

### 3. Create a new Powershell module manifest (psd1) called "HelloWorld"
```powershell
mkdir ~/Documents/Powershell/Modules/HelloWorld
New-ModuleManifest -Path "~/Documents/Powershell/Modules/HelloWorld/HelloWorld.psd1" -RequiredModules "EnvironmentModuleCore" -RootModule "HelloWorld.psm1" -ModuleList "HelloWorld"
```

### 4. Create a psm1 file and store it next to the manifest file
```powershell
# This content is stored in ~/Documents/Powershell/Modules/HelloWorld/HelloWorld.psm1
param(
  [parameter(Position=0, Mandatory=$true)]
  [EnvironmentModuleCore.EnvironmentModule] $Module
)

$Module.AddSetPath("HELLOWORLD", ("I was set by an environment module"))
```

### 5. Update the Cache so that the module is found
```powershell
Update-EnvironmentModuleCache
```

### 6. Load the module and check the result
```powershell
Import-EnvironmentModule HelloWorld
$env:HELLOWORLD
```