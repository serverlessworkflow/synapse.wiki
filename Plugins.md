Starting from [0.1.2](https://github.com/serverlessworkflow/synapse/releases/0.1.2), Synapse supports plugins, which are independant libraries that are loaded at runtime to extend Synapse.

# Overview

## Metadata

A plugin must define exactly one `plugin.json` file[1], which contains the metadata used to describe it.

The metadata object is formed as follows:

| Property | Type | Is required | Description |
|------|------|------|-------------|
|name|string|true|The plugin's name. The value is case-insensitive|
|assemblyFileName|string|true|The name of the plugin's assembly file|
|description|string|false|The plugin's description|
|version|semver|false|The plugin's semantic version (ex: 1.0.1)|
|authors|string|false|The plugin's author(s)|
|copyright|string|false|The plugin's copyright information|
|tags|string[]|false|An array containing the plugin's tags|
|licenseUri|uri|false|The uri referencing the plugin's license file|
|readmeUri|uri|false|The uri referencing the plugin's readme file|
|websiteUri|uri|false|The plugin's website uri|
|licenseUri|uri|false|The plugin's repository uri|

[1] *Make sure that the filed is copied to the output directory*
Here's an example an how to achieve this in VisualStudio:

![image](https://user-images.githubusercontent.com/16137162/164456454-9ab92bb5-6158-4cac-853e-0062b59e4637.png)

## Plugin class

A plugin must define exactly one implementation of the [`IPlugin`](https://github.com/serverlessworkflow/synapse/tree/main/src/core/Synapse.Infrastructure/Plugins/IPlugin.cs) interface

Plugin are instanciated using the application [dependency injection](https://docs.microsoft.com/en-us/dotnet/core/extensions/dependency-injection), and can therefore define constructor-based service injections.

The plugin's work is performed when the `InitializeAsync` method is called by the application, and its lifetime is controller by the `stoppingToken` passed in as sole argument. All the work of a plugin should be stopped or cancelled whenever the `stoppingToken` requests cancellaton and/or when it is disposed of.

**Minimal implementation of a plugin base class, with constructor-based service injection:**

```cs
public abstract class PlugginBase
  : IPlugin
{

  public PlugginBase(ILoggerFactory loggerFactory)
  {
     this.Logger = loggerFactory.CreateLogger(this.GetType());
  }

  protected ILogger Logger { get; }

  public virtual ValueTask InitializeAsync(CancellationToken stoppingToken) => ValueTask.CompletedTask;

}
```

# Installing

To install a plugin, simply copy its files into Synapse's plugin directory. Note that your plugin directory can have as many subfolders as you want, and can be organized as you see fit.

Attention, though they can be loaded and unloaded at runtime, qualified plugins, such as IRepositoryPlugins, must be loaded at startup time to work properly.

## Docker

If you run `Synapse` on `Docker`, we strongly recommend you mount a host plugins directory into the `Synapse` repository, so that you can manage your plugins with some degree of persistence.

On Docker, you can achieve that by addind the '-v' flag when running the server:

```
docker run -v /MyHostPluginDirectory:/app/plugins ghcr.io/serverlessworkflow/synapse:latest 
```

# Qualified plugins

Synapse defines qualified plugin interfaces, used to perform and extend specific type of work.

### Repository plugins

[Repository plugin](https://github.com/serverlessworkflow/synapse/tree/main/src/core/Synapse.Infrastructure/Plugins/IRepositoryPlugin.cs) implementations are used by the Synapse server to create the repositories used to abstract the data-layer, technology-specific work to perform to persist the data used by the application.

It requires the implementation of an additional `CreateRepository` method, which is used to create said repositories.

**Minimal implementation of a repository plugin class:**

```cs
public class MyRepositoryPlugin
  : PluginBase, IRepositoryPlugin
{

  public MyRepositoryPlugin(ILoggerFactory loggerFactory)
    : base(loggerFactory)
  {
     
  }

  public IRepository CreateRepository(Type entityType, Type keyType)
  {
    //todo: return new repository instance for the specified entityType and keyType
  }

}
```

#### EventStore

The official repository plugin for [EventStore](https://eventstore.com)

##### Installing

Donwload the [latest release of the `EventStore` repository plugin](https://github.com/serverlessworkflow/synapse/releases/EventStoreRepositoryPlugin.tar.gz)

***Attention**: Requires the server to restart to work as expected*

##### Configuring

Edit the `EventStore` connection string in the plugin's `settings.plugin.json` file.

```json
{
  "ConnectionStrings": {
    "EventStore": "esdb://localhost:2113?tls=false"
  }
}
```

##### Usage

**Default Write Model Repository:**

Pass the `SYNAPSE_PERSISTENCE_WRITEMODEL_DEFAULT_REPOSITORY=EventStore` environment variable to the `server`

**Default Read Model Repository:**

Pass the `SYNAPSE_PERSISTENCE_READMODEL_DEFAULT_REPOSITORY=EventStore` environment variable to the `server`

#### MongoDB

The official repository plugin for [MongoDB](https://www.mongodb.com/)

##### Installing

Download the [latest release of the `MongoDB` repository plugin](https://github.com/serverlessworkflow/synapse/releases/MongoDbRepositoryPlugin.tar.gz) into the server's plugin directory

***Attention**: Requires the server to restart to work as expected*

##### Configuring

Edit the `MongoDB` connection string in the plugin's `settings.plugin.json` file.

```json
{
  "ConnectionStrings": {
    "MongoDB": "mongodb://localhost:27017"
  }
}
```

##### Usage

**Default Write Model Repository:**

Pass the `SYNAPSE_PERSISTENCE_WRITEMODEL_DEFAULT_REPOSITORY=MongoDB` environment variable to the `server`

**Default Read Model Repository:**

Pass the `SYNAPSE_PERSISTENCE_READMODEL_DEFAULT_REPOSITORY=MongoDB` environment variable to the `server`