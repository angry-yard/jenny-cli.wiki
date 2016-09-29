# Code Generation

Jenny will allow you to use templates and a database to generate files that will aid in saving 
precious development time.

## Usage

To create the initial configuration file needed by Jenny:

```bash
jenny init
```

Once the jenny.config.json exists, a database must be added.  This will add the database and
connection information to the configuration.  It will also scan each table and enter the 
corresponding information for each table and column.  This schema information allows developers to
utilize this functionality while the project is not connected to the database.

To add another database, regardless of type, simply run this command again.

```bash
jenny database --add --user [username] --password [password] --server [server] --database [databaseName]
```

or you can use the shorthand version

```bash
jenny database -add [username] [password] [server] [databaseName]
```

If the schema has been modified, a check can be run to ensure the database configuration is up 
to date.  Note - this will not change any custom configurations added.

```bash
jenny database --refresh [databaseName]
```

A database configuration is needed.  If there is a least one database configured, the first database will
be used and all templates will be used

```bash
jenny generate
```

Or a template can be specified

```bash
jenny generate --template:[templateName]
```

Projects can be created in the config file, which allow greater flexibility with mixing and matching
templates and databases. This will allow easier way to run with less parameters.

```bash
jenny generate --project [projectName]
```