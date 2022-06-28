Different fields of the pse1 file support placeholders that can be used to avoid the need of an additional psm1 file. The placeholders start always with a percentage sign and end with a percentage sign. 

| **Placeholder**   | **Description**  | 
|----------------|------------------|
| **%[Path]{ModuleBase}%** | The path to the directory containing the module description file (psd1). |
| **%[Path]{ModuleRoot}%** | The path to the root directory of the module (see "Search Procedure" for details). |
| **%[Path]{TmpDirectory}%** | The path to the temporary directory of the module. |

An example is shown below

```powershell
    ...
    DefaultSearchPaths = @("%[Path]{ModuleBase}%")

    Parameters = @(
        @{
            Name="ProgramD.Parameter3"
            Value="%[Path]{ModuleRoot}/MySolution.sln%"
        }
    )

    Paths = @(
        @{
            Mode="SET"
            Variable="PROGRAM_D_ENV_VARIABLE"
            Value="%[Path]{ModuleRoot}/Subfolder%"
        },
        @{
            Mode="APPEND"
            Variable="PROGRAM_D_ENV_VARIABLE_2"
            Value="%[Path]{ModuleRoot}/Subfolder%;%[Path]{ModuleRoot}/Subfolder2%;StaticContent"
        }
    )
    ...
```