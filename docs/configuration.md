# Configuration File Reference

_Last updated: 2026-12-17 9:50 PM PST_

← [README](../README.md)

Save as `orm_skyway_config.json` in your project root directory before running the script. Any value left blank or omitted will be prompted for interactively. CLI flags always override values in this file.

> **Quick start:** Ready-to-use sample configuration files are provided in the `docs/samples/` directory of the repository, one per supported database type. Copy the appropriate file to your project root, rename it to `orm_skyway_config.json`, and edit the values for your environment. See the [Sample configuration files](#sample-configuration-files) section below for the full list.

```json
{
    "jdbc_url":          "jdbc:mysql://localhost:3306/mydb",
    "db_schema":         "",
    "db_user":           "alice",
    "db_password":       "secret",

    "jdbc_driver_jar":   "C:/drivers/mysql-connector-java-8.0.33.jar",
    "jdbc_driver_class": "com.mysql.cj.jdbc.Driver",
    "db_type":           "",

    "jx_home":           "C:/SoftwareTree/JDX5.x",

    "object_model_package":        "com.example.json.model",
    "reverse_eng_template_config": "reverse_eng_template",

    "model_overview": "An e-commerce object model with customers, orders, and products",
    "tables":         "",

    "docker_image_name": "my-ecommerce-service",
    "docker_image_tag":  "1.0",
    "gilhari_host_port": 80,

    "skip_reverse_eng":  false,
    "skip_compile":      false,
    "verbose":           false
}
```

---

## About the `tables` field

The `tables` field controls which database tables are included in the object model:

- **Leave blank** — the script shows an interactive menu listing all available tables; you pick the ones you want.
- **Comma-separated list** — e.g. `"customer,order,product"` — skips the menu and uses exactly those tables.
- **`"all"`** (the word alone) — selects every user table automatically, excluding JDX internal tables.

> **`--yes` mode (non-interactive / CI):** `tables` must be set — either to `"all"` or a specific list. The script exits with an error if `tables` is blank in `--yes` mode. Run `--phase introspect` first to see all available table names.

---

## Field reference

### Database connection (Phase 1)

| Key | Description |
|---|---|
| `jdbc_url` | JDBC connection URL. The DB type (MySQL, PostgreSQL, SQLite, etc.) is inferred automatically from this URL. |
| `db_schema` | Schema or catalog to inspect. The meaning varies by database — see the per-DB examples below. For PostgreSQL, if left blank the script defaults to the `public` schema. |
| `db_type` | Overrides the DB type inferred from `jdbc_url`. Leave blank for auto-detection (recommended). Valid values: `MYSQL`, `POSTGRES`, `ORACLE`, `MSSQL`, `SQLITE`, `SNOWFLAKE`, `COCKROACHDB`, `DB2`, `SAPHANA`, `MARIADB` *(experimental)*, `DATABRICKS` *(experimental)*, `SPANNER` *(experimental)*, `YUGABYTE` *(experimental)*, `GENERIC` (any other JDBC-compliant data source — see [GENERIC mode](#generic-mode--connecting-to-any-jdbc-data-source) below). Useful when the JDBC URL format is non-standard and auto-detection fails. |
| `db_user` | Database username |
| `db_password` | Database password |
| `jdbc_driver_jar` | Full path to the JDBC driver JAR. Used both to connect in Phase 1 and copied into `config/` for Docker packaging in Phase 3. In [Docker mode](docker_mode.md), use a path inside the project directory (e.g. `config/mydriver.jar`), because host paths are not visible inside the container. If the configured jar cannot be used there, ORM_Skyway prints a warning that names both jars and uses the driver bundled with the image instead; that driver is then also the one packaged into the Gilhari image (1.0.37). |
| `jdbc_driver_lic` | Path to a licence file that the JDBC driver needs (e.g. CData drivers). Leave blank: a `.lic` file with the same stem next to the jar (`cdata.jdbc.splunk.jar` → `cdata.jdbc.splunk.lic`) is found automatically. Set it only if your licence file is named differently. The licence file is copied into `config/` with the jar. |
| `jdbc_driver_class` | JDBC driver class name. A default is suggested based on the detected DB type, but can be overridden — set this explicitly if your JDBC driver JAR uses a different class name. Common values: `com.mysql.cj.jdbc.Driver`, `org.postgresql.Driver`, `org.sqlite.JDBC`, `com.microsoft.sqlserver.jdbc.SQLServerDriver`, `com.ibm.db2.jcc.DB2Driver`, `net.snowflake.client.api.driver.SnowflakeDriver` |

The DB type (MySQL, PostgreSQL, SQLite, etc.) is inferred automatically from the JDBC URL. You only need to supply it manually via `--db-type` if it cannot be detected.

> **What "experimental" means for `db_type` values above:** ORM_Skyway is expected to support the database, but it hasn't yet gone through full verification against a real instance (reverse-engineering, model generation, REST packaging, CRUD, checked directly against the database). `db_type` values above without an "(experimental)" tag have been verified. Full definition and the current status list: [README § Supported Databases](../README.md#meaning-of-verified-and-experimental-status-below).

### Per-database `jdbc_url` and `db_schema` examples

The relationship between `jdbc_url` and `db_schema` varies by database. Use the examples below as a guide.

**PostgreSQL** *(✅ Verified)*

In PostgreSQL, the database name and schema name are separate concepts. The database name goes in the JDBC URL path; the schema name (e.g. `public`, `myschema`) goes in `db_schema`. The script automatically injects `?currentSchema=<db_schema>` into the JDBC URL written into the generated ORM files so the JDX runtime resolves tables in the correct schema.

If `db_schema` is left blank, the script defaults to the `public` schema — this avoids ambiguity when JDXMetadata tables exist in multiple schemas and keeps the object model focused on one domain. If your tables are in a different schema, set `db_schema` explicitly.

```json
"jdbc_url":   "jdbc:postgresql://localhost:5432/mydb",
"db_schema":  "public"
```

To target a non-default schema:

```json
"jdbc_url":   "jdbc:postgresql://localhost:5432/mydb",
"db_schema":  "myschema"
```

If you already include `?currentSchema=myschema` in your JDBC URL, leave `db_schema` blank — the script extracts it from the URL automatically. If both are set, they must match or the script will exit with an error.

```json
"jdbc_url":   "jdbc:postgresql://localhost:5432/mydb?currentSchema=myschema",
"db_schema":  ""
```

**MySQL** *(✅ Verified)*

In MySQL, the database name and schema name are the same concept. The database name appears in the JDBC URL path, and `db_schema` should match it to scope table discovery to that database only.

If `db_schema` is left blank, the script extracts the database name from the JDBC URL automatically (e.g. `sakila` from `jdbc:mysql://localhost:3306/sakila`) and uses it as the effective schema. This avoids cross-database table leakage. If extraction fails, a warning is shown and all databases are scanned.

```json
"jdbc_url":   "jdbc:mysql://localhost:3306/sakila",
"db_schema":  "sakila"
```

`db_schema` can also be left blank — the script will extract `sakila` from the URL:

```json
"jdbc_url":   "jdbc:mysql://localhost:3306/sakila?useSSL=FALSE",
"db_schema":  ""
```

If your MySQL URL includes connection parameters (e.g. `?useSSL=FALSE`), include them in `jdbc_url` — `db_schema` still just holds the database name if set explicitly.

> **"Public Key Retrieval is not allowed":** with MySQL 8's default `caching_sha2_password` authentication and `useSSL=FALSE`, Connector/J reports a login it cannot complete this way, e.g. after a server restart or for a user name it has not seen, rather than as "access denied". Add `allowPublicKeyRetrieval=true` to the URL (`...?useSSL=FALSE&allowPublicKeyRetrieval=true`), or connect with SSL. Check the user name and password too: a wrong user can produce the same message.

If `db_schema` is set explicitly, it must match the database name in `jdbc_url` — in MySQL these are the same concept and a mismatch will cause the script to exit with an error.

**Oracle** *(✅ Verified)*

In Oracle, `db_schema` is the schema owner (typically the username). Leave it blank to inspect all schemas visible to the connecting user, or set it to the specific owner whose tables you want.

```json
"jdbc_url":   "jdbc:oracle:thin:@localhost:1521:orcl",
"db_schema":  "MYOWNER"
```

> **Known limitation — `LONG`/LOB columns and `ORA-22295`:** a single `LONG` or
> other large LOB value written via `insert()` that is 8,192 characters or
> longer can leave the cached `INSERT` statement in a bad state such that any
> subsequent large LOB write (any column) on that same statement fails with
> `ORA-22295`, until the process is restarted. `update()` is not affected.
> This is an Oracle JDBC driver-level limitation, not a JDX defect — JDX 5.25
> added a `clearParameters()` call aimed at this, but it is not sufficient on
> its own against the affected driver releases.
>
> **Driver-version dependent, and the boundary is known:** confirmed absent
> on every `ojdbc8` release up to and including **23.3.0.23.09**, and present
> on **23.4.0.24.05** and every release since (through the newest published at
> time of testing). **Recommended workaround: pin `jdbc_driver_jar` to
> `ojdbc8 23.3.0.23.09`** — validated against the full Oracle test suite with
> no other regressions (scores identically to the current driver). If you
> hit `ORA-22295` after a large `LONG`/LOB insert and can't pin the driver,
> restarting the affected process/container also clears it, but does not
> prevent recurrence.

**SQLite** *(✅ Verified)*

SQLite has no schema concept. Leave `db_schema` blank and put the file path in `jdbc_url`. No credentials are needed.

```json
"jdbc_url":   "jdbc:sqlite:./config/my_database.db",
"db_schema":  ""
```

> **Important — local use:** The JDBC URL path is resolved relative to the working directory of the process connecting to the database. Always run the script from your project root directory. If the file is not found, SQLite silently creates a new empty database, which will appear to connect successfully but contain no tables.

**SQLite and Docker (Phase 3):**

SQLite is file-based, not network-based. Unlike other databases where `localhost` is replaced with `host.docker.internal`, the database file itself must be accessible inside the container. ORM_Skyway handles this automatically in two modes controlled by `embed_db_file_in_microservice`:

- **Mount mode** (`embed_db_file_in_microservice: false`, default) — the database directory is mounted into the container at runtime via a Docker volume. The generated `run_docker_app` scripts include the `-v` mount automatically. This is recommended for development since DB changes are visible immediately without rebuilding the image. SQLite WAL files (`db-wal`, `db-shm`) and other companion files are accessible because the entire directory is mounted, not just the single file.

- **Embed mode** (`embed_db_file_in_microservice: true`) — the database directory is baked into the Docker image at build time. The image is fully self-contained and shippable without any host filesystem dependency. Use this for demos, certification, or distribution. Note: data is static — rebuild the image to pick up any changes to the database file.

In both modes, the script rewrites the JDBC URL in `.docker.jdx` to a fixed container path (`/opt/<image_name>/db/<filename>`) regardless of whether the original path was relative or absolute, ensuring consistent behaviour across all operating systems.

**SQL Server (MSSQL)** *(✅ Verified)*

In MSSQL, the database name appears in the URL and `db_schema` holds the schema (typically `dbo`).

```json
"jdbc_url":   "jdbc:sqlserver://localhost:1433;databaseName=mydb",
"db_schema":  "dbo"
```

**Snowflake** *(✅ Verified)*

In Snowflake, the database, schema, and warehouse are all specified as URL parameters. The `db_schema` field holds the schema name. If left blank, the script extracts the schema from the `schema=` URL parameter automatically. If both are set, they must match or the script will exit with an error.

```json
"jdbc_url":   "jdbc:snowflake://<account>.snowflakecomputing.com/?db=<database>&schema=<schema>&warehouse=<warehouse>",
"db_schema":  "<schema>",
"jdbc_driver_class": "net.snowflake.client.api.driver.SnowflakeDriver"
```

`db_schema` can also be left blank — the script will extract the schema from the URL `schema=` parameter automatically:

```json
"jdbc_url":   "jdbc:snowflake://myaccount.snowflakecomputing.com/?db=mydb&schema=myschema&warehouse=mywarehouse",
"db_schema":  ""
```

See [Snowflake JDBC driver documentation](https://docs.snowflake.com/en/developer-guide/jdbc/jdbc) for driver download and setup instructions.

**Key-pair authentication (1.0.42).** With `private_key_file=...` (or `authenticator=snowflake_jwt`) in the URL, set `db_user` to the Snowflake user and leave `db_password` empty: no password is asked for. Keep the key's passphrase out of files with `"env_connection_properties": ["private_key_pwd"]` (the container then reads `JDX_DB_PROP_private_key_pwd` from `gilhari/orm_skyway.env`). The key file must be visible inside both containers:

- Phase 1 in ORM_Skyway's container: `set ORM_SKYWAY_EXTRA_MOUNT=C:\keys:/keys:ro` before `run_orm_skyway.cmd` (see [Docker mode](docker_mode.md));
- the service container: `"docker_extra_mounts": ["C:/keys:/keys:ro"]`, which `run_docker_app` passes to `docker run`.

```json
"jdbc_url":   "jdbc:snowflake://myaccount.snowflakecomputing.com/?db=mydb&schema=myschema&warehouse=mywarehouse&private_key_file=/keys/rsa_key.p8",
"db_user":    "ORMCP_SVC",
"db_password": "",
"env_connection_properties": ["private_key_pwd"],
"docker_extra_mounts": ["C:/keys:/keys:ro"]
```

**Least privilege.** Give the service's Snowflake user a role with `SELECT` only on the mapped tables (or views) and on the two JDX tables (`JDXMETADATA`, `JDXSEQUENCE`). Every role also inherits `PUBLIC`, so check `SHOW GRANTS TO ROLE PUBLIC`: on a trial account, for example, `PUBLIC` can read `SNOWFLAKE_SAMPLE_DATA`, which an administrator can remove with `REVOKE IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE_SAMPLE_DATA FROM ROLE PUBLIC`.

**Checking that the service reaches Snowflake.** After the health check, run one data call (e.g. a `getAggregate` COUNT) and look for it in Snowflake's Query History under the service's user. Turn off "Hide queries that don't consume credits"; otherwise the query may not be listed.

**CockroachDB** *(✅ Verified — PostgreSQL interface)*

PostgreSQL-compatible. Use the standard PostgreSQL JDBC driver and follow the same `db_schema` guidance as PostgreSQL.

```json
"jdbc_url":   "jdbc:postgresql://<host>:<port>/<database>",
"db_schema":  "public",
"jdbc_driver_class": "org.postgresql.Driver"
```

**SAP HANA** *(✅ Verified — SAP HANA Cloud and on-premise)*

In SAP HANA, `db_schema` is the schema name — `DBADMIN` by default on HANA Cloud trial instances.

```json
"jdbc_url":   "jdbc:sap://<host>:443?encrypt=true&validateCertificate=true",
"db_schema":  "DBADMIN",
"jdbc_driver_class": "com.sap.db.jdbc.Driver"
```

Default port is `443` for HANA Cloud, `30015` for on-premise SAP HANA. Set `db_type` to `SAPHANA` explicitly — JDX has a dedicated HANA code path, and this token is required rather than auto-detected.

If using a HANA Cloud trial instance, its IP allowlist may need to be opened (e.g. `0.0.0.0/0`) for ORM_Skyway to reach it from your machine.

See [SAP HANA JDBC driver (ngdbc.jar) download](https://tools.hana.ondemand.com/#hanatools) for driver setup instructions.

**DB2 (LUW)** *(✅ Verified)*

In DB2, `db_schema` is the schema name (typically the username or a named schema). The database name goes in the JDBC URL.

```json
"jdbc_url":   "jdbc:db2://localhost:50000/mydb",
"db_schema":  "MYSCHEMA",
"jdbc_driver_class": "com.ibm.db2.jcc.DB2Driver"
```

`db_type` can be left blank — `DB2` is auto-detected from the URL and accepted directly.

> **Known limitation:** five DB2-specific JDBC connection properties added in JDX 05.26 (e.g. for advanced connection tuning) cannot currently be passed through `jdbc_url`. The DB2 driver (jcc) requires these properties in a `;`-terminated block, but `;` is also the field separator JDX uses internally in the generated `JDX_DATABASE` line, so the terminator doesn't survive. Core reverse-engineering, REST packaging, and CRUD operations are unaffected — this only blocks the small set of advanced properties. Workaround: none currently; tracked as a follow-up fix (either escaping/quoting the URL field, or accepting these properties through a separate config field).

See [IBM DB2 JDBC driver documentation](https://www.ibm.com/docs/en/db2-big-sql/7.1.0?topic=drivers-jdbc-driver) for driver download and setup instructions.

**Databricks** *(experimental — not yet verified)*

Databricks uses token-based authentication. The `db_user` should be set to `token` and `db_password` to your personal access token.

```json
"jdbc_url":   "jdbc:databricks://<host>:443/default;transportMode=http;ssl=1;httpPath=<http_path>;AuthMech=3",
"db_schema":  "<schema>",
"db_user":    "token",
"db_password":"<your_token>",
"jdbc_driver_class": "com.databricks.client.jdbc.Driver"
```

**MariaDB** *(experimental — not yet verified)*

MariaDB is MySQL-compatible. The `db_schema` field behaves the same as MySQL — it should match the database name in the JDBC URL, or leave blank for auto-extraction.

```json
"jdbc_url":   "jdbc:mariadb://localhost:3306/mydb",
"db_schema":  "mydb",
"jdbc_driver_class": "org.mariadb.jdbc.Driver"
```

**Spanner (PostgreSQL interface)** *(experimental — not yet verified)*


Uses Spanner's PostgreSQL-compatible interface. Two connection options are available — Option B is recommended since it uses the same PostgreSQL JDBC driver as all other PostgreSQL-family databases in `orm_skyway`, and is fully compatible with `orm_skyway`'s UUID support.

**Option B (Recommended): PGAdapter + standard PostgreSQL JDBC driver**

The easiest way to run locally on Windows is the combined PGAdapter + Spanner emulator Docker image — no Google Cloud credentials, no project, no `gcloud` CLI, and no separate JRE required:

```bat
docker pull gcr.io/cloud-spanner-pg-adapter/pgadapter-emulator
docker run -d -p 5432:5432 -p 9010:9010 -p 9020:9020 gcr.io/cloud-spanner-pg-adapter/pgadapter-emulator
```

This starts both PGAdapter and the Spanner emulator in one container. Any database name you connect to is auto-created — no `CREATE DATABASE` step needed. Data is stored in memory only — all state is lost when the container stops.

Connect using the standard PostgreSQL JDBC driver on `localhost:5432` (pgjdbc 42.0.0 or higher — the `postgresql-42.2.29.jar` already bundled in the Gilhari SDK works):

```json
"jdbc_url":          "jdbc:postgresql://localhost:5432/test-db",
"db_schema":         "",
"db_user":           "",
"db_password":       "",
"jdbc_driver_jar":   "C:/SoftwareTree/JDX5.x/external_libs/postgresql-42.2.29.jar",
"jdbc_driver_class": "org.postgresql.Driver"
```

**Spanner-specific schema notes** — Spanner's PostgreSQL dialect has a few differences from standard PostgreSQL worth knowing before designing a test schema:
- Every table must have an explicit `PRIMARY KEY` — no implicit rowid
- `SERIAL` is not supported — use `BIGINT` or `VARCHAR` PKs, or UUID with `gen_random_uuid()` (supported in Spanner's PostgreSQL dialect)
- Foreign key constraints are not enforced by the local emulator (they work on real Cloud Spanner)
- Some DDL features differ — check [Spanner PostgreSQL dialect DDL](https://cloud.google.com/spanner/docs/reference/postgresql/data-definition-language) if you hit issues

For Cloud Spanner (not emulator), PGAdapter connects to your real instance and requires Google Cloud credentials. See [Start PGAdapter](https://cloud.google.com/spanner/docs/pgadapter-start) for details.

**Option A (Fallback): Spanner JDBC driver directly**

If PGAdapter isn't an option, use the Spanner JDBC driver to connect directly. Download it from [https://cloud.google.com/spanner/docs/jdbc-drivers](https://cloud.google.com/spanner/docs/jdbc-drivers).

For the local emulator:
```json
"jdbc_url":          "jdbc:cloudspanner://localhost:9010/projects/emulator-project/instances/test-instance/databases/test-db;usePlainText=true",
"db_schema":         "",
"db_user":           "",
"db_password":       "",
"jdbc_driver_jar":   "C:/drivers/google-cloud-spanner-jdbc-x.x.x.jar",
"jdbc_driver_class": "com.google.cloud.spanner.jdbc.JdbcDriver"
```

For Cloud Spanner, replace the URL with:
```json
"jdbc_url": "jdbc:cloudspanner:/projects/<project>/instances/<instance>/databases/<database>?dialect=POSTGRESQL"
```

See `docs/samples/orm_skyway_config_spanner.json` for a complete sample configuration with both options.

**YugabyteDB** *(experimental — not yet verified, PostgreSQL interface)*

Also PostgreSQL-compatible. Same driver and `db_schema` guidance as CockroachDB and PostgreSQL above — not yet independently verified.

**Other file-based databases (H2, HSQLDB, Derby, Excel)**

ORM_Skyway includes implicit support for other file-based databases. The same Docker volume mount / embed logic that applies to SQLite also applies to H2 (file mode), HSQLDB (file mode), Derby (embedded mode), and Excel (via JDBC). No sample configuration files are currently provided for these — start from the SQLite sample (`docs/samples/orm_skyway_config_sqlite.json`) and adjust the driver/URL. Note that JDX support for these has not been fully verified end-to-end and may require further enhancements.

**GENERIC mode — connecting to any JDBC data source**

If your database isn't one of the types above, `db_type: "GENERIC"` lets you connect to **any** JDBC-compliant data source — including ones ORM_Skyway has never heard of — without any code changes. JDX passes every non-JDX-internal property straight through to the JDBC driver, with no whitelist filtering. Since Gilhari 0.8.16 (JDX 5.35) this holds for every `db_type`; earlier versions did it only for `GENERIC` and dropped properties they didn't know for the other types. JDX's own internal keys (`JDX_DBTYPE`, `DEBUG_LEVEL`, `JDX_ORMFile`, etc.) are automatically excluded from what gets forwarded, so they never leak into the driver's connection properties.

```json
"db_type":           "GENERIC",
"jdbc_url":          "jdbc:newdb://localhost:1234/mydb;apiKey=abc123;timeout=30",
"db_user":           "myuser",
"db_password":       "mypass",
"jdbc_driver_jar":   "config/newdb-jdbc.jar",
"jdbc_driver_class": "com.newdb.jdbc.Driver"
```

This generates a `JDX_DATABASE` line like:

```
JDX_DATABASE JDX:jdbc:newdb://localhost:1234/mydb;apiKey=abc123;timeout=30;USER=myuser;PASSWORD=mypass;JDX_DBTYPE=GENERIC;DEBUG_LEVEL=0
```

`apiKey=abc123` and `timeout=30` are passed straight through to the driver — nothing in ORM_Skyway or JDX needs to know what they mean.

Any driver-specific properties your database needs can go directly in `jdbc_url`, in either format:

| Format | Example | How properties reach the driver |
|---|---|---|
| Semicolon-separated | `jdbc:db://host/db;key=val` | Parsed into a `Properties` object, passed to the driver explicitly |
| Query string | `jdbc:db://host/db?key=val&key2=val2` | Stay embedded in the URL string; the driver parses them itself |

Both work — use whichever format your specific JDBC driver expects.

Since Gilhari 0.8.16 (JDX 5.35), the service's start-up log names the properties passed to the driver (names only, never values), e.g. `JDX Info: connection properties passed to the JDBC driver: [apiKey, timeout]`.

**Limitations of GENERIC mode:**
- DDL generation uses generic SQL types, which may not match your database's actual type system — you may need to manually adjust types in the generated `.jdx` file.
- If using JDX to generate `CREATE TABLE` statements for a GENERIC data source, auto-increment columns won't have a database-specific keyword appended automatically. You may need to manually edit the generated `.jdx.create` SQL script to add the correct auto-increment syntax for your database.
- Binary columns map to `LONG VARBINARY` by default — override this in the `.jdx` file if your database needs something more specific.

GENERIC mode is the right fallback whenever `db_type` is left unset and the JDBC URL doesn't match any of the known patterns above — see the [Field reference](#field-reference) `db_type` entry.

### SDK location (Phase 1)

| Key | Description |
|---|---|
| `jx_home` | Root directory of the Gilhari SDK installation (the directory containing `libs/`, `external_libs/`, and `config/`). Can also be set as the `JX_HOME` environment variable. |

### Project settings (Phase 1)

| Key | Description |
|---|---|
| `object_model_package` | Java package for the generated model classes, e.g. `com.example.json.model`. Leave blank for no package — `.java` files are generated directly into `src/` and `.class` files into `bin/`, with no `package` declaration. |
| `reverse_eng_template_config` | Base name for the generated config files. Produces `config/<n>.config`, `config/<n>.config.revjdx`, `config/<n>.config.jdx`, and `config/<n>.config.docker.jdx`. |
| `model_overview` | A one-line description of your object model. Written into the ORM spec and read by ORMCP at startup to give AI agents domain context. Example: `"An e-commerce object model with customers, orders, and products"` |
| `tables` | Pre-selects tables to expose, skipping the interactive selection menu. Comma-separated list of table names (e.g. `"customer,order,product"`), or the special value `"all"` (alone) to select every user table. **Required in `--yes` mode** — the script exits with an error if blank. Leave blank to select interactively. Run `--phase introspect` first to see all available table names. |

The generated `config/<n>.config` file also includes a `JDX_METADATA_FILE` directive (e.g. `jdxMetadata_mysql.jdx` for MySQL, `jdxMetadata_postgres.jdx` for PostgreSQL) which tells JDX where to find its internal metadata table definitions. This is written automatically based on the detected DB type and propagates to all derived ORM files (`.revjdx`, `.jdx`, `.docker.jdx`). You do not need to set this manually.

### Docker / Gilhari settings (Phase 3)

| Key | Description |
|---|---|
| `docker_image_name` | Name for the Docker image. Also used as `gilhari_microservice_name` in `gilhari_service.config`. **Required** — must be set to a project-specific name (e.g. `my-sakila-service`) to avoid Docker image conflicts between projects on the same machine. The script will prompt if left blank. |
| `docker_image_tag` | Docker image tag. Default: `1.0` |
| `gilhari_host_port` | Host port mapped to Gilhari's internal port. Default: `80`. The service will be reachable at `http://localhost:<port>/gilhari/v1/`. |
| `docker_platform` | Docker target platform. Default: `linux/amd64` (`softwaretree/gilhari` is currently amd64 only, so this rarely needs to change). |
| `gilhari_base_image` | Base image for the generated `gilhari/Dockerfile`. Default: `softwaretree/gilhari`. Set a tagged image (e.g. `softwaretree/gilhari:0.8.10`) to pin the Gilhari/JDX version the service is built on. |
| `credentials_via_env` | `true` keeps the database user name and password out of the Docker image; they are supplied when the container starts. Default: `false`. Config file only (no command-line flag). See [Keeping credentials out of the Docker image](#keeping-credentials-out-of-the-docker-image-credentials_via_env) below. |
| `docker_hostname` | Fixed host name for the container (`docker run --hostname`). Default: the Docker image name. Needed for node-locked driver licences — see [Node-locked JDBC drivers](#node-locked-jdbc-drivers-cdata-hostname-mac-address-and-docker-network) below. |
| `docker_mac_address` | Fixed MAC address for the container (`docker run --mac-address`), e.g. `02:42:ac:11:00:02`. No default (Docker assigns a random MAC on every run). Needed for node-locked driver licences; when set, the container also gets its own Docker network (see `docker_network`). |
| `docker_network` | Docker network for the service container. Default: none (Docker's default bridge), unless `docker_mac_address` is set: then each service gets its own network, `<docker_image_name>-net`. Set a name to share a network deliberately (e.g. with your database or ORMCP container), or `bridge` to use Docker's default bridge even with a MAC address. `run_docker_app` creates the network if it does not exist. |
| `docker_extra_mounts` | Extra bind mounts for the service container, written into `run_docker_app` as `-v` flags (1.0.42): a list of `host_path:container_path[:ro]`, e.g. `["C:/keys:/keys:ro"]` for a Snowflake key file. Use an absolute host path. For Phase 1 in ORM_Skyway's own container, use `ORM_SKYWAY_EXTRA_MOUNT`. |
| `embed_db_file_in_microservice` | Only applies to file-based databases (SQLite, H2 file mode, HSQLDB file mode, Derby embedded, Excel). Set `true` to bake the database directory into the Docker image (self-contained/shippable). Default `false` = mount the host database directory at runtime via Docker volume — recommended for development. See the SQLite section above for full details. |

### Script behaviour

| Key | Description |
|---|---|
| `skip_reverse_eng` | Set `true` to skip running JDXReverseEngineer (useful to recompile or re-run Phase 3 without repeating the schema step). Default: `false` |
| `skip_compile` | Set `true` to skip Java compilation. Default: `false` |
| `verbose` | Set `true` to enable detailed output: command lines, file writes, class mappings. Equivalent to `--verbose`. Default: `false` |
| `jdx_debug_level` | JDX's own `DEBUG_LEVEL` (0–5), written into the Phase 1 `.jdx` and the Phase 3 `gilhari_service.config`. Default: `5` (least detail). Lower numbers show more: at `3` or lower, JDX logs every SQL statement it runs, with the bound values, so avoid that where the log could be seen and the data is sensitive. Equivalent to `--jdx-debug-level`. |

### Keeping credentials out of the Docker image (`credentials_via_env`)

By default, Phase 3 writes the database user name and password into `config/<n>.config.docker.jdx`, which is copied into the Docker image. Anyone who can pull the image can read them. With

```json
"credentials_via_env": true
```

Phase 3 instead:

- writes placeholders into the `.docker.jdx`: `USER=set_via_JDX_DB_USER_env;PASSWORD=set_via_JDX_DB_PASSWORD_env`. For drivers that also carry credentials inside the JDBC URL (e.g. CData: `jdbc:splunk:...;User=...;Password=...;`), `User=` and `Password=` are removed from the URL in the `.docker.jdx` too. The working `.jdx` keeps the full values, so JDXDemo and other host tools still connect;
- creates `gilhari/orm_skyway.env` (an empty template, listed in `.gitignore`, and never overwritten by later Phase 3 runs) for you to fill in:
  ```
  JDX_DB_USER=alice
  JDX_DB_PASSWORD=secret
  ```
- makes `gilhari/run_docker_app.cmd` / `.sh` pass `--env-file gilhari/orm_skyway.env -e JDX_DB_USER -e JDX_DB_PASSWORD` to `docker run`. Instead of the file, you can set `JDX_DB_USER` / `JDX_DB_PASSWORD` in the shell before running the script; a value set in the shell wins over the file. The script prints a warning if a value is set in neither place;
- adds a `_comment_credentials` note to `gilhari/gilhari_service.config` explaining why `db_username` / `db_password` must not be added there (that file is copied into the image as well).

Precedence at run time (Gilhari 0.8.9 / JDX 5.29 and later): the `JDX_DB_USER` / `JDX_DB_PASSWORD` environment variables, then `db_username` / `db_password` in `gilhari_service.config`, then `USER` / `PASSWORD` in the `.docker.jdx`. Empty values are ignored.

Independently of this option, the `.dockerignore` file written by Phase 3 keeps the other files that carry credentials (`config/*.config`, `*.config.jdx`, `*.config.revjdx`, `*.config.bak`, `gilhari/orm_skyway.env` and `orm_skyway_config.json`) out of the Docker build context.

`credentials_via_env` has no effect for SQLite, which needs no credentials.

### Node-locked JDBC drivers (CData): hostname, MAC address and Docker network

CData JDBC drivers (Excel, Splunk, ...) have node-locked licences: the licence check uses the machine's host name **and** MAC address. Docker gives each container a random MAC address and, by default, a host name of its own, so both must be pinned to the values in effect **when the licence was activated**:

```json
"docker_hostname":    "MYLAPTOP",
"docker_mac_address": "00:1A:2B:3C:4D:5E"
```

If you activated the licence on your host machine (the usual case), these are the host's own values (Windows: `hostname` and `getmac /v`; macOS/Linux: `hostname` and `ifconfig` / `ip link`). If you activated it inside a container, use that container's pinned values. Any other pair fails with "installed but not activated". Without them, the service starts and even reports healthy in `/health/check`, but every data request fails with a licence error. ORM_Skyway prints a warning when it detects a CData driver (`jdbc:excel:` or `jdbc:splunk:` URL, or a `cdata` driver class) and either value is missing.

**One Docker network per service.** Two containers with the same MAC address on one Docker network lose connections intermittently (health checks included): in testing, about 12 to 20% of requests failed with both on Docker's default bridge, and none with each on its own network. So when `docker_mac_address` is set, each service gets its own network, `<docker_image_name>-net`, which `run_docker_app` creates if it does not exist; Phase 3 prints `Service container network: ...`. Port publishing (`-p`) and `host.docker.internal` work the same on it. Set `docker_network` to override this:

- an explicit name, to share a network deliberately — e.g. with an ORMCP container that reaches the service by its container name. Do not put two services with the same MAC address on it;
- `bridge` (or `default`), to use Docker's default bridge as before.

**Splunk (CData driver)** — example:

```json
"jdbc_url":          "jdbc:splunk:URL=https://splunk.example.com:8089;User=admin;Password=secret;",
"jdbc_driver_jar":   "config/cdata.jdbc.splunk.jar",
"jdbc_driver_class": "cdata.jdbc.splunk.SplunkDriver",
"credentials_via_env": true,
"docker_hostname":   "<hostname at activation>",
"docker_mac_address": "<MAC at activation>"
```

For a `jdbc:splunk:` URL, `db_type` defaults to `GENERIC`, and if `db_user` / `db_password` are not set they are taken from `User=` / `Password=` in the URL. Splunk is a read-only data source: see [read-only databases](begin_reverse_engineering.md#read-only-databases). Splunk field names such as `All_Traffic.action` or `tag::eventtype` are handled by JDX's [column naming rule](begin_reverse_engineering.md#column-names-with-special-characters), and Splunk classes have no primary key ([`DB_PRIMARY_KEY_EXISTS FALSE`](orm_refinement.md#tables-and-views-without-a-primary-key)).

---

## Sample configuration files

Ready-to-use sample configuration files are provided in the `docs/samples/` directory of the repository, one per supported database type. Copy the appropriate file to your project root, rename it to `orm_skyway_config.json`, and edit the values for your environment.

| File | Database |
|---|---|
| `orm_skyway_config_postgres.json` | PostgreSQL |
| `orm_skyway_config_mysql.json` | MySQL |
| `orm_skyway_config_oracle.json` | Oracle |
| `orm_skyway_config_sqlite.json` | SQLite |
| `orm_skyway_config_sqlserver.json` | SQL Server (MSSQL) |
| `orm_skyway_config_snowflake.json` | Snowflake |
| `orm_skyway_config_mac_snowflake.json` | Snowflake, macOS-style paths |
| `orm_skyway_config_cockroachdb.json` | CockroachDB |
| `orm_skyway_config_hana.json` | SAP HANA |
| `orm_skyway_config_db2.json` | DB2 (LUW) |
| `orm_skyway_config_databricks.json` | Databricks *(experimental)* |
| `orm_skyway_config_mariadb.json` | MariaDB *(experimental)* |
| `orm_skyway_config_spanner.json` | Spanner (PostgreSQL interface) *(experimental)* |
| `orm_skyway_config_generic.json` | Any other JDBC-compliant data source — [GENERIC mode](#generic-mode--connecting-to-any-jdbc-data-source) |

Each file includes comments explaining the key settings for that database type.

---

## Notes

- **CLI flags always override config file values.** Run `python jdx_reverse_engineer.py --help` or see the [command-line reference](orm_skyway_command_line.md) for all available flags.
- **Sensitive values** like `db_password` can be left blank and entered interactively at runtime rather than stored in the file.
- **To keep credentials out of the Docker image**, set `credentials_via_env` (see [above](#keeping-credentials-out-of-the-docker-image-credentials_via_env)).
- **Do not commit real credentials** to version control. The template in the repo has no real values and is safe to commit.

---

← [README](../README.md) | Next: [Phase 1 — Reverse Engineering](begin_reverse_engineering.md) →
