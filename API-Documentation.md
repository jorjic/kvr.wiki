```
🔷: Server
🔶: Client
```


## 🔶 kvr.InitializeModule()
```
boolean, string kvr.InitializeModule()
```

### Description
Attempts to load the vrmod client module

### Returns

`boolean moduleInit` True if the module was loaded successfully

`string error` A string describing why the module could not be loaded, if the module was not loaded

### Example

```lua
print( kvr.InitializeModule() )
-- false    Missing dependency: bin/openvr_api.dll
```

## 🔶 kvr.IsModuleLoaded()
```
boolean kvr.IsModuleLoaded()
```

### Description
Returns if the binary module is loaded

### Returns

`boolean isLoaded` If the vrmod binary module is currently loaded