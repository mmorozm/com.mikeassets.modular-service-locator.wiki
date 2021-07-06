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

### Bindings

In order to register service inside the locator, it should be **bound**

**Bindings example:**

```C#
  var locator = new ServiceLocator();
       
  locator.Bind<ITestService>().ToTransient<TestService>(); // each time object will be resolved with a new instance
  locator.Bind<ITestParamsService>().ToSingletone<TestParamsService>(); // object will be created only once and this instance remains

  locator.Bind<ITestService>().ToConstant(new TestService()); // binds and object to a concrete instance
```

_**Multiple bindings are supported**_

```C#
  var locator = new ServiceLocator();
       
  locator.Bind<ITestService1, ITestService2>().ToTransient<TestService>(); // each time object will be resolved with a new instance
  locator.Bind<ITestParamsService1, ITestParamsService2>().ToSingletone<TestParamsService>(); // object will be created only once and this instance remains

  locator.Bind<ITestService1, ITestService2>().ToConstant(new TestService()); // binds and object to a concrete instance
```

**_Bindings could be added through LocatorModule_**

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