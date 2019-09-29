## Development environment

Before you start:

- Install [.NET Core SDK](https://dotnet.microsoft.com/)
- Install [PostgreSQL](https://www.postgresql.org/) or
  [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
- Install [VS Code](https://code.visualstudio.com/) (or your preferred editor)

### Configuration file

Create a configuration file `appsettings.json` at project root directory.
See the following example and make the appropriate changes to match your use case.

```json
{
  "AllowedHosts": "*",
  "ConnectionString": "Database-Connection-String",
  "JWT": {
    "Issuer": "http://api.example/",
    "Audience": "http://client.example/",
    "Secret": "Strong-Secret"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "RabbitMQ": {
    "Host": "amqp://user:pass@hostName:port/vhost",
    "Exchange": "storefront-community.exchange",
    "Queue": "menu-api.queue",
  },
  "Sentry": {
    "Dsn": "https://public-key@sentry.io/project-id",
    "IncludeRequestPayload": true,
    "IncludeActivityData": true,
    "Logging": {
      "MinimumBreadcrumbLevel": "Warning"
    }
  }
}
```

### Using PostgreSQL

To create/drop a PotgreSQL database running in Docker container:

```bash
# Create database
bash .sh/db/postgresql/create.sh /path/to/file.conf

# Drop database
bash .sh/db/postgresql/drop.sh /path/to/file.conf
```

```bash
#file.conf

PGHOST=""
PGPORT=""
PGUSER=""
PGPASSWORD=""
DBNAME=""
```