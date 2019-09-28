### Run Menu API in a Docker container

Create an environment configuration file (e.g. `gallery-api.conf`).
See the following examples and make the appropriate changes to match your use case.

```bash
Storefront_Menu__AllowedHosts="*"
Storefront_Menu_ConnectionString=""
Storefront_Menu_JWT__Issuer="http://api.example.com/"
Storefront_Menu_JWT__Audience="http://client.example.com/"
Storefront_Menu_JWT__Secret=""
Storefront_Menu_Logging_LogLevel__Default="Warning"
Storefront_Menu_RabbitMQ__Host="amqp://user:pass@hostName:port/vhost"
Storefront_Menu_RabbitMQ__Exchange="StorefrontCommunity"
Storefront_Menu_Sentry__Dsn=""
Storefront_Menu_Sentry__IncludeRequestPayload="true"
Storefront_Menu_Sentry__IncludeActivityData="true"
Storefront_Menu_Sentry_Logging__MinimumBreadcrumbLevel="Warning"
```

```bash
docker container run -p 5000:80 menu-api:VERSION --env-file /path/to/file.conf
```