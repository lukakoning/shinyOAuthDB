# Changelog

## shinyOAuthDB 0.1.0

First CRAN release. Query a data source from a Shiny app using the
signed-in visitor’s OAuth authorization. The data source applies its own
permissions.

### Connections and queries

- Open session-scoped DBI connections to PostgreSQL, CockroachDB, SQL
  Server, Azure MySQL, Microsoft Fabric, Databricks, Snowflake,
  Redshift, Athena, Trino, Dremio, DuckDB, Oracle Database, SAP HANA,
  SingleStore, and StarRocks. PostgreSQL options include Azure
  PostgreSQL, Google Cloud SQL, and native OAuth on Linux with libpq 18.
- Use API clients for BigQuery, PostgREST, Supabase, ClickHouse,
  CrateDB, libSQL, Oracle REST Data Services, MongoDB, Neo4j, Azure
  Cosmos DB, Elasticsearch, OpenSearch, and Salesforce CRM and Data
  Cloud.
- Pass visitor credentials to fabricQueryR and brickster, or use
  [`oauth_db_token()`](https://lukakoning.github.io/shinyOAuthDB/reference/oauth_db_token.md)
  and
  [`oauth_db_connect()`](https://lukakoning.github.io/shinyOAuthDB/reference/oauth_db_connect.md)
  with other packages.
- Run database and API work in a background process with
  [`oauth_db_task()`](https://lukakoning.github.io/shinyOAuthDB/reference/oauth_db_task.md).
  Each task opens its own connection and discards results when the
  owning session loses authorization.

### Sign-in and connection lifetime

- Use shinyOAuth for sign-in and token renewal. Client presets cover
  Microsoft Entra, BigQuery, Google Cloud SQL, Databricks, Snowflake,
  Supabase, Azure Cosmos DB, and Salesforce.
- Manage connections within each Shiny session. Connect on demand, use
  fresh credentials on reconnect, and retire handles when authorization
  or the session ends.

### Guides and demos

- Each data source has a guide with sign-in setup and a complete Shiny
  app. The getting-started vignette covers connection lifetime and
  background queries.
- Use
  [`oauth_db_demo()`](https://lukakoning.github.io/shinyOAuthDB/reference/oauth_db_demo.md)
  to try the package with Docker, sample data, and local sign-in. Use
  [`oauth_db_cloud_demo()`](https://lukakoning.github.io/shinyOAuthDB/reference/oauth_db_cloud_demo.md)
  to prepare an app for your cloud account.
- If you used the development version’s source and operation API, see
  the [migration
  guide](https://github.com/lukakoning/shinyOAuthDB/blob/main/docs/migration.md).
