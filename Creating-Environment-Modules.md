A new environment module can be created with the function **New-EnvironmentModule**. An example is shown in the call below. Please do always keep the (Naming Convention)[#naming-convention] into account.

```powershell
New-EnvironmentModule -Name "MyNewModule"  # The code will ask for the target location. Use -Path in order to specify the storage target directly.
# Edit-EnvironmentModule "MyNewModule"  # Will open the created module file pse1 in the default editor
```

# Copy Environment Modules
As soon as one environment module is available, it is much easier to copy it using the function **Copy-EnvironmentModule**.

```powershell
Copy-EnvironmentModule "VisualStudio-2019" "VisualStudio-2022" # The new module will be stored in the same folder as the source module
```

# Naming Convention
The name of an environment module plays an important role, because it is used to identify conflicts and default modules. The name of an environment module has the following parts.
* **BaseName**: The base name of the module. Like "VisualStudioCode".
* **Version**: The optional version specifier. The version parts are separated by underscores (for instance *NotepadPlusPlus-7_4_2*).
* **Architecture**: The optional architecture. Either 'x64' or 'x86' are supported at the moment (for instance *NotepadPlusPlus-7_4_2-x86*).
* **AdditionalOptions**: Additional options that are given in the final part of the name. Like *NotepadPlusPlus-7_4_2-x86-DEV*.

It is not possible to load two modules with the same base name. So for instance the module "VisualStudioCode-x64" cannot be imported when "VisualStudioCode-x86" was already loaded.