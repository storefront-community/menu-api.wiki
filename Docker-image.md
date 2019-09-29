### Run the Menu API in a Docker container

Create an environment configuration file (e.g. `menu-api.conf`).
See the following example and make the appropriate changes to match your use case.

```bash
StorefrontCommunity_Menu__AllowedHosts="*"
StorefrontCommunity_Menu__ConnectionString=""
StorefrontCommunity_Menu_JWT__Issuer="http://api.example.com/"
StorefrontCommunity_Menu_JWT__Audience="http://client.example.com/"
StorefrontCommunity_Menu_JWT__Secret=""
StorefrontCommunity_Menu_Logging_LogLevel__Default="Warning"
StorefrontCommunity_Menu_RabbitMQ__Host="amqp://user:pass@host:port/vhost"
StorefrontCommunity_Menu_RabbitMQ__Exchange="storefront-community.exchange"
StorefrontCommunity_Menu_RabbitMQ__Queue="menu-api.queue"
StorefrontCommunity_Menu_Sentry__Dsn=""
StorefrontCommunity_Menu_Sentry__IncludeRequestPayload="true"
StorefrontCommunity_Menu_Sentry__IncludeActivityData="true"
StorefrontCommunity_Menu_Sentry_Logging__MinimumBreadcrumbLevel="Warning"
```

Replace the word `VERSION` with the desired version and run the command to start the container.

```bash
docker container run -d \
    --name menu-api \
    --hostname menu-api \
    --restart=always \
    -p 5010:80 \
    --env-file /path/to/menu-api.conf \
    storefront.community/api/menu:VERSION
```