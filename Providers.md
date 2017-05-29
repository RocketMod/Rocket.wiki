## Getting provider implementations
To get a provider implementation, use `R.Providers.GetProvider<T>()` where T is the provider you want to get. If there are multiple implementations, a proxy provider will be returned (see below). If you want to deal with the different provider implementations yourself use `R.Providers.GetProviders<T>()`.

```
IRocketLoggingProvider logger = R.Providers.GetProvider<IRocketLoggingProvider>();
logger.Log(LogLevel.INFO, "Hello world!");
```

## Registering custom providers 
You can register a custom provider type by making an interface which extends `IRocketProviderBase` and which has `RocketProvider` attribute.
```
[RocketProvider]
public interface IMyCustomProvider : IRocketProviderBase
{
   int MyData();
}
```

After that, call `R.Providers.LoadFromAssembly(typeof(MyPlugin).Assembly)` to register them.

## Registering custom implementations
TODO since this is not implemented / working yet anyway

## Provider proxies
Since some providers support multiple implementations, we decided to add provider proxies.
A provider proxy is a proxy which invokes the interface methods on all implementations and returns a common result.

To create a proxy, create a class extending your provider and add `[RocketProviderProxy]` attribute.
```
[RocketProviderProxy]
public MyProviderProxy : IMyCustomProvider 
{
    public int MyData()
    {  
        int i = 0;
        foreach(var provider in R.Providers.GetProviders<MyCustomProvider>())
           i += provider.MyData();
       
        return i;    
    }  
}
```