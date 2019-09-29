### Run the Menu API in a Docker container

Replace the word `VERSION` with the desired version of the Docker image and make appropriate changes to the environment variables to match your use case.

```bash
docker container run -d \
  --name menu-api \
  --hostname menu-api \
  -p 5010:80 \
  -e ASPNETCORE_AllowedHosts="*"
  -e ASPNETCORE_ConnectionString="Database-Connection-String"
  -e ASPNETCORE_JWT__Issuer="http://api.example.com/"
  -e ASPNETCORE_JWT__Audience="http://client.example.com/"
  -e ASPNETCORE_JWT__Secret="Strong-Secret"
  -e ASPNETCORE_Logging_LogLevel__Default="Warning"
  -e ASPNETCORE_RabbitMQ__Host="amqp://user:pass@host:port/vhost"
  -e ASPNETCORE_RabbitMQ__Exchange="storefront-community.exchange"
  -e ASPNETCORE_RabbitMQ__Queue="menu-api.queue"
  -e ASPNETCORE_Sentry__Dsn="https://public-key@sentry.io/project-id"
  -e ASPNETCORE_Sentry__IncludeRequestPayload="true"
  -e ASPNETCORE_Sentry__IncludeActivityData="true"
  -e ASPNETCORE_Sentry_Logging__MinimumBreadcrumbLevel="Warning"
  storefront.community/api/menu:VERSION
```