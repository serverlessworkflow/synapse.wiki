The server is the core component of the Synapse solution.

It hosts the Management, Runtime and Monitoring APIs, as well as the Dashboard.

Its key features are:
- Implements the core functionality (commands and queries) of Synapse
- Manages workflow-related data
- Instanciates, drives and manages workflow instances
- Performs complex event correlations

## Installing

The server can be installed in many different way, but the easier is doubtlessly to use `synctl`:

```
synctl system install --help
```

## Configuration

### appsettings file

The server can be fully configured using the appsettings.json file. Check its root model [application options](https://github.com/serverlessworkflow/synapse/blob/main/src/core/Synapse.Application/Configuration/SynapseApplicationOptions.cs) for more info.

### Environment Variables

The server can be fully configured using the following environment variables:

| Name | Type | Description |
|------|------|-------------|
|SYNAPSE_SKIP_CERTIFICATE_VALIDATION|boolean|If true, configures http clients to skip certificate validation|
|SYNAPSE_API_HOSTNAME|string|Defines the advertised host name of the APIs. Defaults to `synapse` |
|SYNAPSE_API_HTTP_SCHEME|`http` or `https`|Configures the HTTP scheme. Defaults to `http`|
|SYNAPSE_API_HTTP_PORT|integer|The HTTP port number. Defaults to `42286`|
|SYNAPSE_API_GRPC_SCHEME|`http` or `https`|Configures the GRPC scheme. Defaults to `http`|
|SYNAPSE_API_GRPC_PORT|integer|The GRPC port number Defaults to `41387`|
|SYNAPSE_CLOUDEVENTS_SINK_URI|uri|The uri to publish cloud events to|
|SYNAPSE_PERISTENCE_WRITEMODEL_DEFAULT_REPOSITORY|string|The name of the repository plugin to use by default for write model repositories|
|SYNAPSE_PERISTENCE_READMODEL_DEFAULT_REPOSITORY|string|The name of the repository plugin to use by default for read model repositories|
|SYNAPSE_PLUGINS_DIRECTORY|string|The path to the plugins root directory. Defaults to `plugins`|
|SYNAPSE_RUNTIME_CORRELATION_MODE|`dual` or `active` or `passive`|Check correlation mode for more details. Defaults to `dual`|
|SYNAPSE_RUNTIME_CORRELATION_MAX_ACTIVE_DURATION|duration|The maximum duration a correlated activity can be active before switching to `sleep` mode|