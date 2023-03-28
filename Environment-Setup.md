You can run the project in `designTime` mode. It's good for develop the client side quickly and easily against `InMemory` database.

But when we have to test the project against read db, we have to setup databases and download read GTFS data.

This article will help you to do it.

### Setup connection strings.

First of all, ensure that your project is up to date with the latest master branch.

Add `appSettings.secret.json` file to `WebApp` project, and set to connections:

````
{
  "ConnectionStrings": {
    "AppDbContext": "PUT YOUR CONNECTION STRING HERE", // Suggested Db Name: TransPoster
    "GtfsContext": "PUT YOUR CONNECTION STRING IN HERE" // Suggested Db Name: TransPosterGTFS
  }
}
````

Create same file within `WinService `project.

### Setup GTFS Database

Run the scripts within `Transposter/Models/Migrations/GTFS Database` in this order:
- `create db.sql`
- `Copy curr tables.sql`
- Changes Schema
- other scripts in the folder. Order is not matter.

### Load GTFS Data

Run the WinService project, and wait a few minutes, until the console writes this message: `Update {updateId} ended with result: True.`


### Setup App Database

Run the scripts within `Transposter/Models/Migrations/App Database` in this order:
- `_Initial.sql`
- `Initial Data.sql`
- All other migration scripts

### Run the project

Congratulations! You can now run the project and see real data.
