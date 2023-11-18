A caching mechanism was implemented in order to speedup the loading time of the module. The cache will contain all Powershell modules that are an EnvironmentModule (that have a dependency to EnvironmentModuleCore). This identification is usually a time consuming process, hence the information is stored persistently on the file system in the file "ModuleCache.xml". As soon as a new environment module was added, it is necessary to rebuild the cache with the help of the **Update-EnvironmentModuleCache** function.

```powershell
Update-EnvironmentModuleCache
```

The cache update will also create the default modules. See [Default Modules](https://github.com/MarcusWalther/EnvironmentModuleCore/wiki/Creating-Environment-Modules#default-modules) for details.