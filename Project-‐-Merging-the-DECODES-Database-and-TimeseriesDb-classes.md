# Purpose

NOTE: this is now a smidge behind and will be updated soon. See https://github.com/opendcs/opendcs/pull/681 for the new implementation:
Specially this class: https://github.com/opendcs/opendcs/pull/681/files#diff-3a5ea2216fc531999020381d512fcb6de188592883822d12443347e37bf4de6cR8

---------------

To simplify various database operations. Currently two "independent" database classes `decodes.db.Database`  and `decodes.tsdb.Timeseries` are required depending on the exact operations.

`decodes.db.Database` requires a `DatabaseIO` implementation and supports an XML implementation and has multiple public members for data.
`decodes.tsdb.TimeseriesDb` supports some of the DECODES data directly with DAO objects and others requires the Database for others.

Additional a non-zero number of subordinate objects call the static `Database::getDb()` to initialize themselves as owned by a given instance. `decodes.db.Database` basically acts as a singleton but if you look at DbImport two instances *do* need to be maintained, one to read the XML export file and another to stuff the data in.

To simplify things it would be good to merge to a single `DcsDatabase` the contains a minimal set of features that each implementation must provide, or it's possible that a simple abstract class with some concrete implementations of a few things would suffice.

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

None of those classes have a constructor that takes a connection or a `javax.sql.DataSource`. Additionally with the current implementations, specifically the XML database it's rather difficult to just make that leap.

# Possible direction (Everything is SQL, or at least a DAO)

A recent test was done using Apache Calcite that allows users to implement a few functions and wrap any data source within SQL calls.
If front the XML database with this library we can move to the following:

```mermaid
---
Possible future
---
classDiagram
   class Database["abstract class/interface DcsDatabase"] {
     private javax.sql.DataSource ds : Or JDBI handle
     protected Database(javax.sql.DataSource)
     public <T extends DaoBase> T getDao(Class<? extends Dao> daoType) : Likely a concrete implementation that uses reflection on "this"
     ...
     other baseline functions
   }
   note for Database "decodes.db.Database becomes this as the interface (and becomes an interface) is used in most contexts"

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
Database db = Database.createDatabase(decodesSettings);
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

The idea of Apache Calcite also may not even be required. Several of the XML DB operations are already wrapped within a DAO like object. It would be reasonable to just throw an exception on anything that actually tried to assume a java.sql.Connection instance which would primarily be downstream usages such as an algorithm. Additionally, while reads were fairly trivial to setup with Calcite, I discovered that implementing insert, update, and delete are more difficult. Likely no insurmountable but may not be worth the effort.

# Possible direction (Everything Derives from decodes.db.Database, and becomes DAOs with no public fields.)

A quick experiment showed that having TimeseriesDb extend decodes.db.Database and having the TimeseriesDb constructor initialize the DecodesDatabase did not on it's own break anything. This provides for a relatively simple path towards having a single interface to the database.

The current idea that will be taken a little further in later development efforts by implementing the proposed templated getDao function in the previous section. Given that all actual access and creation would then be handled through the "Database" instance we can suffer keeping the public members a bit longer as the sections that need only DECODES already just take (or can be converted to take) decodes.db.Database and the TimeseriesDb implementations either just use the available interface methods or the areas that call the static `Database::getDb` can be shorted to the "public" member directly, a `TimeseriesDb::getDecodesDb` or a simple cast as the instance as appropriate to a section of code.

I think the largest effort is going to be the GUI elements to use constructor based dependency injection instead of static field references. The work itself is not generally difficult, this has been done in a few places already, but the volume is rather large and will take time.

But this particular change makes it easier to move from the DatabaseIO to the DAO concept independent of or in coordination with those efforts.

And initial PR, https://github.com/opendcs/opendcs/pull/520, shows this approach to be practical. There's still a little work required to fully short out when the global instance can be fully removed. Moving the existing DatabaseIO/Database infrastructure to the DAI/DAOs is likely required due to how embedded the concept of the global singleton of database is. NOTE: for the diagram, the names/parameters may not match the PR exactly, right now just trying to get the gist across.

```mermaid
---
Active PR
---
classDiagram
   class DatabaseIO
      private DecodesSettings settings

      DatabaseIO : public static makeDatabaseIO(DecodesSettings settings, Properties Credentials)
      

   class Database {
      private static Database _db 
     
      private DatabaseIO dbIo

      public EnumList enumList
       ... Additional data lists
      public makeLoadingAppDao()

      ... TODO
      <T extends DaiBase> T getDao(T daoType) throws NotSupportedException
   }

   Database --* DatabaseIO

   SqlDatabaseIO --|> DatabaseIO
   SqlDatabaseIO --|> DatabaseConnectionOwner

  class TimeSeriesDb {    
     public TimeSeriesDb(javax.sql.DataSource, DecodesSettings settings)
  }

  TimeSeriesDb --|> DatabaseConnectionOwner
  TimeSeriesDb --|> Database
  TimeSeriesDb --* SqlDatabaseIO
  note for TimeSeriesDb "Constructor is now responsible for setting up\nthe instances DatabaseIO until further standardization."

  class XmlDatabase {
     public TimeSeriesDb(javax.sql.DataSource, DecodesSettings settings)
  }

  XmlDatabase --|> Database
  note for XmlDatabase "Primary purpose is unification of database creation.\nMaybe used to implement otherwise 'TimeSeriesDb' features even for 'XML'."

  class DatabaseProvider {
     canCreate(DecodesSettings setting)
     create(DecodesSettings setting, javax.sql.DataSource)
  }

```

