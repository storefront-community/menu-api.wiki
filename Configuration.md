## Configure the API

You can configure the API using a configuration file or a environment file.

See the following examples and make the appropriate changes to match your use case.

### Configuration file

Create a configuration file `appsettings.json` at project root directory .

```json
{
  "AllowedHosts": "*",
  "ConnectionString": "",
  "JWT": {
    "Issuer": "http://api.localhost/",
    "Audience": "http://client.localhost/",
    "Secret": ""
  },
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "RabbitMQ": {
    "Host": "amqp://user:pass@hostName:port/vhost",
    "Exchange": "StorefrontCommunity"
  },
  "Sentry": {
    "Dsn": "",
    "IncludeRequestPayload": true,
    "IncludeActivityData": true,
    "Logging": {
      "MinimumBreadcrumbLevel": "Warning"
    }
  }
}
```

### Environment file

Use an environment configuration file (e.g. `gallery-api.conf`) if you are running the API in a Docker container or as a service on Linux. This is also the same key-value pair that you can use as environment variables on Windows.

```bash
Storefront_Menu__AllowedHosts="*"
Storefront_Menu_ConnectionString=""
Storefront_Menu_JWT__Issuer="http://api.example/"
Storefront_Menu_JWT__Audience="http://client.example/"
Storefront_Menu_JWT__Secret=""
Storefront_Menu_Logging_LogLevel__Default="Warning"
Storefront_Menu_RabbitMQ__Host="amqp://user:pass@hostName:port/vhost"
Storefront_Menu_RabbitMQ__Exchange="StorefrontCommunity"
Storefront_Menu_Sentry__Dsn=""
Storefront_Menu_Sentry__IncludeRequestPayload="true"
Storefront_Menu_Sentry__IncludeActivityData="true"
Storefront_Menu_Sentry_Logging__MinimumBreadcrumbLevel="Warning"
```