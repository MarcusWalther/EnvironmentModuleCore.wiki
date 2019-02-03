Environment variables can be modified in the "*.psm1" file of the module. Several manipulations are available that can be directly called on the EnvironmentModule object.

| **Function**   | **Description**  | 
|----------------|------------------|
| AddPrependPath | Add a new value at the beginning of an environment variable. The result will look like this: _$env:Variable = $newValue;$env:Variable_. This function is especially useful for applications and libraries. Because other programs will usually pick the first match from the environment variable. |
| AddAppendPath  | Add a new value at the end of an environment variable. The result will look like this: _$env:Variable = $env:Variable;$newValue_. |
| AddSetPath     | Overwrite an environment variable with a value. The result will look like this: _$env:Variable = $newValue_. |

## Example
