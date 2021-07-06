## API References

### Create an instance of service locator

```C#
IServiceLocator s_serviceLocator = new ServiceLocator()
```

### Modules

The application can be divided into multiple modules, in order to create an application module [LocatorModule](https://github.com/mykhailo-moroz/com.mikeassets.modular-service-locator/blob/main/Runtime/Modules/LocatorModule.cs) should be implemented

**Example:**

```C#
    internal sealed class CoreModule : LocatorModule
    {
        public override void Load()
        {
            Bind<ISceneService, IPreloadService>().ToConstant(new DefaultSceneLoadService());
            Bind<IPoolingService>().ToConstant(new GameObjectsPool("GameObjects Pool"));
        }
    }
```

**How to add the module to service locator:**

```C#
IServiceLocator s_serviceLocator = new ServiceLocator()
var module = new CoreModule();

s_serviceLocator.RegisterModule(module);
```

### Bindinds


