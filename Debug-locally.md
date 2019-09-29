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
  "ConnectionString": "",
  "JWT": {
    "Issuer": "http://api.example.com/",
    "Audience": "http://client.example.com/",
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