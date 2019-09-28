### Development platform

To run the API you need to install [.NET Core](https://dotnet.microsoft.com/).

### Database

This API is compatible with [PostgreSQL](https://www.postgresql.org/) and [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads).

You need to install and configure the database of your choice.

### Event bus

API uses [RabbitMQ](https://www.rabbitmq.com) for asynchronous messaging strategy.

You need to install and configure the RabbitMQ.

### Error tracking

API sends logs to [Sentry](https://sentry.io) when exceptions are thrown.

You need to have a Sentry account and create a project to get the DSN.