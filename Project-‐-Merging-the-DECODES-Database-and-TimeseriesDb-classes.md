# Purpose

To simplify various database operations. Currently two "independent" database classes `decodes.db.Database`  and `decodes.tsdb.Timeseries` are required depending on the exact operations.

`decodes.db.Database` requires a `DatabaseIO` implementation and supports an XML implementation and has multiple public members for data.
`decodes.tsdb.TimeseriesDb` supports some of the DECODES data directly with DAO objects and others requires the Database for others.

Additionally a non-zero number of subordinate objects call the static `Database::getDb()` to initialize themselves as owned by a given instance. `decodes.db.Database` basically acts as a singleton but if you look at DbImport two instances *do* need to be maintained, one to read the XML export file and another to stuff the data in.

To simplify things it would be good to merge to a single `OpenDcsDatabase interface` the contains a minimal set of features that each implementation must provide, or it's possible that a simple abstract class with some concrete implementations of a few things would suffice.

So currently we have

```mermaid
---
title: Current situation
---
classDiagram
   class DatabaseIO
      DatabaseIO : public static makeDatabaseIO(int type, String url)

   class DatabaseConnectionOwner {
     -java.sql.Connection conn : an assumed single jdbc Connection
     Dao make<something>Dao()

   }

   class Database {
      private static Database _db 
     
      private DatabaseIO dbIo

      public EnumList enumList
       ... Additional data lists
      public makeLoadingAppDao()
   }

   Database --* DatabaseIO

   SqlDatabaseIO --|> DatabaseIO
   SqlDatabaseIO --|> DatabaseConnectionOwner

  class TimeseriesDb {
     public static connect(url, username, password)
     public make<Multiple>Dao()
  }

  TimeseriesDb --|> DatabaseConnectionOwner
  TimeseriesDb --* SqlDatabaseIO
  note for TimeseriesDb "Uses SqlDatabaseIO static member to get 'decodes database version'"

  TimeseriesDb --* Database : calls static getDb() to then retrieve unit <br/>conversion from the decodes database.<br/>Database *must* already be initialized

```

None of those classes have a constructor that takes a connection or a `javax.sql.DataSource`. Additionally with the current implementations, specifically the XML database it's rather difficult to just make that leap - Correction, creating a `javax.sql.DataSource` and `java.sql.Connection` have been somewhat easy so long as it is remembered that all it's for is passing the directory location around.

# Current direction (Everything is DAO)

```mermaid
---
Current Direction
---
classDiagram
   class OpenDcsDatabase["abstract class/interface OpenDcsDatabase"] {
     +DecodesSettings getSettings() : Retrieve the general application settings for this instance.
     +Database getDecodesDatabase() : Stop gap for transition
     +TimeSeriesDb getTimeSeriesDb() : Stop gap for transition

     +~T extends DaoBase~ T getDao(Class~? extends Dao~ daoType) : Likely a concrete implementation that uses reflection on "this"

     +Map~Class~? extends DaoBase~, T~ getDaos(Class~? extends Dao~... daoTypes) : maybe ?

     ...
     other baseline functions
   }


   class SupportsEnumDao["interface"] {
     public EnumDao getEnumDao()
   }

   OpenDCSDcsDatabase --|> Database : extends    
   OpenDCSDcsDatabase --|> SupportsEnumDao : implements
```

Given the above design anywhere the needs an EnumDao would just do the following:
(This assumes some other improvements like a ServiceLoader for the actual databases and `DecodesSettings` not being a singleton.

```java
...
// Initial setup
OpenDcsDatabase db = DatabaseService.getDatabaseFor(decodesSettings); // or DatabaseService.getDatabaseFor(<a javax.sql.DataSource>)
...
App app = new App(db);
app.run();

...
// within App
try(EnumDao dao = db.getDao(EnumDao.class))
{
   DbEnum dbEnum = dao.getByName("season");
   // other operations
}

...
```

It may also make sense to create a version of the DAOs and get<Type>Dao that take a java.sql.Connection/org.jdbi.Handle. It's fairly often that we'll be doing multiple operations to the data and by being able to ensure we have a single connection we can then handle transactions correctly. Right now pretty much everything is autocommit which *can* leave things in an overall bad state.

This design does also make the DAOs stateful, which it likely makes sense to get away from. Initial work will likely not go this far but any developer working on this should keep it and mind if something comes to a head.

Making the DAOs stateless and always take a "data-access-key" (term used by CWMS), or just the OpenDcsDatabase instance, it will be easier to deal with transactions and multi backend implementations. (CWMS has a goal of using it's CDA REST API for data (locations, timeseries, ratings, etc) and Postgres for the Comps/Routings/algo/etc. Which not possible, or at least not easy, in any of the current schemes.

This will more work that previous designs were we treated the existing `decodes.db.Database` as the "interface" during the transition, but will allow for a cleaner separation of efforts.

## Current interface for DatabaseService:
```mermaid
---
Current DatabaseService design, subject to change, likely minor.
---
classDiagram
   class DatabaseService {
     <<service>>
     +OpenDcsDatabase getDatabaseFor(DecodesSettings)$ : Given a settings file, create a database instance (making the datasource)
     +OpenDcsDatabase getDatabaseFor(DecodesSettings, Properties credentials)$ : Given a settings file and specific creds, (making the datasource)
     +OpenDcsDatabase getDatabaseFor(javax.sql.DataSource)$ : Assume this DataSource is valid and determine and create an instance.
     -DecodesSettings getdecodesSettingsFromJdbc(javax.sql.DataSource)$ : Will assume a table exists as (key varchar,value varchar)
   }

   class Database {
     <<Decodes Database>>
   }

   class OpenDcsDatabaseImpl {
     <<CWMS/HDB/etc>>
   }

   OpenDcsDatabase <.. DatabaseService
   <<interface>> OpenDcsDatabase
   OpenDcsDatabase <|.. OpenDcsDatabaseImpl
   Database *-- OpenDcsDatabaseImpl
   TimeseriesDb *-- OpenDcsDatabaseImpl
   DecodesSettings *-- OpenDcsDatabaseImpl


   class DatabaseProvider {
     <<interface>>
    +boolean canCreate(DecodesSettings settings);
    +OpenDcsDatabase createDatabase(String appName, DecodesSettings settings, Properties credentials) throws DatabaseException
    +default OpenDcsDatabase createDatabase(DecodesSettings settings, Properties credentials) throws DatabaseException : Uses null as app name
    +OpenDcsDatabase createDatabase(javax.sql.DataSource dataSource, DecodesSettings settings)
  }

  OpenDcsDatabaseImpl ..> DatabaseProvider
  DatabaseService ..> DatabaseProvider
```