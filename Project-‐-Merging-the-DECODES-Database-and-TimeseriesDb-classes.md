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
     +Optional<T> getLegacyDatabase(Class<T> clazz) : Stop gap for transition
     +DataTransaction newTransaction() : Idea from HEC-CWMS-Data-Access library to wrap connections/credentials/etc for multiple implementations

     +~T extends DaoBase~ Optional<T> getDao(Class~? extends Dao~ daoType) : Likely a concrete implementation that uses reflection on "this"
     
     ...
     other baseline functions
   }

   class EnumDao

   class Dao {
      +DbEnum getById(Dbkey) : Dao is stateful
      +DbEnum getById(DataTransaction, DbKey) : Dao is stateless
   }

   EnumDao <|-- Dao

   class SupportsEnumDao["interface"] {
     public EnumDao getEnumDao()
   }

   OpenDCSDcsDatabase --|> Database : extends    
   OpenDCSDcsDatabase --|> SupportsEnumDao : implements
```

```java
...
// Initial setup
OpenDcsDatabase db = DatabaseService.getDatabaseFor(decodesSettings); // or DatabaseService.getDatabaseFor(<a javax.sql.DataSource>)
...
App app = new App(db);
app.run();

...
// within App (stateful)
try(EnumDao dao = db.getDao(EnumDao.class).get())
{
   DbEnum dbEnum = dao.getByName("season");
   // other operations
}

... or (stateless

public App(db)
{
   this.db = db;
   this.enumDao = db.getDao(EnumDao.class).get();
}

... some method
try(DataTransaction tx = db.newTransaction())
{
DbEnum enum = enumDao.getById(tx, <the id>);
}
...
```

Making the DAOs stateless and always take a "data-access-key" (term used by CWMS), or just the OpenDcsDatabase instance, it will be easier to deal with transactions and multi backend implementations. (CWMS has a goal of using it's CDA REST API for data (locations, timeseries, ratings, etc) and Postgres for the Comps/Routings/algo/etc. Which not possible, or at least not easy, in any of the current schemes.

This will be more work that previous designs were we treated the existing `decodes.db.Database` as the "interface" during the transition, but will allow for a cleaner separation of efforts.

I'm fairly confident we can find a way to introduce the access-key (I'm open to better names) without initial drastic changes to the interfaces. Maybe add to the DAI interfaces and have the non-access key versions use the `DatabaseConnectionOwner` instance provide the appropriate information. Not ideal but gets us there without changing literally every DAO and usage all at once.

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