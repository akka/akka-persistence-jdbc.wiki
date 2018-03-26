**Note** This page shows release info about old releases only. New release notes can be found [here](https://github.com/dnvriend/akka-persistence-jdbc/releases).

# Akka 2.5.x

## 3.2.0 (2018-01-22)
For use with Akka 2.5.x only, please use the 2.8.0 release for Akka 2.4 

Changes since v3.1.0
  - Added possibility for physical deletion of marked journal messages.
    To physically delete events `jdbc-journal.logicalDelete` setting should be set to `false`.
  - Akka 2.5.8 -> 2.5.9
  - Merged #139. Thanks to [Dmitriy Zakomirnyi](dmi3zkm).

## 3.1.0 (2017-12-20)
For use with Akka 2.5.x only, please use the 2.8.0 release for Akka 2.4 

Changes since v3.0.1
  - The internal events by tag implementation could perform poorly in some special cases, this has been resolved. (see #155)
  - EventsByTag queries are now executed more efficiently by avoiding re-querying data (see #149)
  - The eventsByTag and currentEventsByTag queries are now documented (in scaladoc) to explain the guarantees offered by this plugin (and its caveats).
  - Removed dependency on JournalRow in ReadJournalDao.
    This is a breaking change for everyone who implements a custom ReadJournalDao.
  - Updated Scala versions to 2.12.4 / 2.11.12
  - Akka 2.5.6 -> 2.5.8
  - Merged #139, #140, #141, #143, #145, #146, #148, #14, #152, #153, #154, #157, #158. Thanks to
    [Renato Cavalcanti](renatocaval), [Ruud Welling](WellingR), [Sean Sullivan](sullis).

## 3.0.1 (2017-10-27)
For use with Akka 2.5.x only, please use the 2.8.0 release for Akka 2.4 

Changes since v3.0.0
  - Align JournalTables with the sql schemas (issue #130)
  - Current events by tag fix (issue #124)
  - fixes for max ordering jump (issue #126)
  - Allow configuration of ask timeout when querying maxOrdering (issue #123)
  - Cache dependencies in Travis CI.
  - sbt-release 1.0.6
  - Akka 2.5.4 -> 2.5.6
  - Merged PRs #122, #127, #128, #129, #132, #133, #135. Thanks to [Jimin Hsieh](jiminhsieh),
    [Renato Cavalcanti](renatocaval), [Sean Sullivan](sullis),
    [Ruud Welling](WellingR), [Adam Chaulk](acchaulk).

## 3.0.0 (2017-08-29)
Changes since v2.5.2.0
  - Akka 2.5 release only, please use the 2.7.x release for Akka 2.4 
  - EventsByTag query treats the offset as exclusive instead of inclusive. **This is a breaking change!** All users of
    the eventsByTag query can now reuse the `Offset` from the last received `EventEnvelope` to resume the query.
  - The database schemas have been updated with an extra index to improve the eventsByTag query performance
  - Fixed bug in eventsByTag and currentEventsByTag query, which could case some event to be skipped
  - Implemented batch writing for the journal which results in better throughput.
  - The reference config no longer contains environment specific defaults such as the slick profile and the databas url.
    Instead, the reference config documents how to configure these. 
  - Fixed a potential issue where actors could retrieve their latest sequence number too early upon restart.
  - Slick 3.2.0 -> 3.2.1 (Note: Slick 3.2.1 is not binary compatible with 3.2.0)
  - Akka 2.5.2 -> 2.5.4
  - Merged PRs #121, #120, #119, #117, #115, #114, #113, #111, #110. Thanks to [Jimin Hsieh](jiminhsieh),
    [Renato Cavalcanti](renatocaval), [Frederic Gendebien](frederic-gendebien), [Sean Sullivan](sullis),
    [Ruud Welling](WellingR), [Sarah Gerweck](sarahgerweck).


## 2.5.2.0 (2017-06-09)
  - Merged PR #105 (aenevala)(aenevala) Added support for event adapters on query side for 2.5.2.0, thanks!
  - Akka 2.5.1 -> 2.5.2

## 2.5.1.0 (2017-05-03)
  - Akka 2.5.0 -> 2.5.1

## 2.5.0.0 (2017-04-13)
  - Merged PR #97 [Dan Di Spaltro](dispalt) Update to akka-2.5.0-RC2, thanks!
  - Akka 2.5.0-RC2 -> Akka 2.5.0


# Akka 2.4.x

## 2.8.0 (2017-10-27)
For use with Akka 2.4.x only, please use release 3.0.1 with Akka 2.5

Changes since v2.7.0
  - **This is a breaking change!**  EventsByTag query treats the offset as exclusive instead of inclusive. All users of
    the eventsByTag query can now reuse the `Offset` from the last received `EventEnvelope` to resume the query.
  - Align JournalTables with the sql schemas (issue #130)
  - Current events by tag fix (issue #124) 
  - fixes for max ordering jump (issue #126)
  - Allow configuration of ask timeout when querying maxOrdering (issue #123)
  - sbt-release 1.0.6
  - Merged PRs #122, #127, #128, #129, #132, #133. Thanks to [Jimin Hsieh](jiminhsieh),
    [Renato Cavalcanti](renatocaval), [Sean Sullivan](sullis),
    [Ruud Welling](WellingR), [Adam Chaulk](acchaulk).

## 2.7.0 (2017-08-29)
Changes since v2.4.18.2
  - For use with Akka 2.4.x only, please use release 3.0.0 with Akka 2.5
  - The database schemas have been updated with an extra index to improve the eventsByTag query performance
  - Fixed bug in eventsByTag and currentEventsByTag query, which could case some event to be skipped
  - Implemented batch writing for the journal which results in better throughput.
  - The reference config no longer contains environment specific defaults such as the slick profile and the databas url.
    Instead, the reference config documents how to configure these. 
  - Fixed a potential issue where actors could retrieve their latest sequence number too early upon restart.
  - Slick 3.2.0 -> 3.2.1 (Note: Slick 3.2.1 is not binary compatible with 3.2.0)
  - Akka 2.4.18 -> 2.4.20
  - Merged PRs #121, #120, #119, #117, #115, #114, #113, #111, #110. Thanks to [Jimin Hsieh](jiminhsieh),
    [Renato Cavalcanti](renatocaval), [Frederic Gendebien](frederic-gendebien), [Sean Sullivan](sullis),
    [Ruud Welling](WellingR), [Sarah Gerweck](sarahgerweck).


## 2.4.18.2 (2017-06-09)
  - Fixed Issue #106 'JdbcReadJournal in javadsl does not support CurrentEventsByTagQuery2 and EventsByTagQuery2'

## 2.4.18.1 (2017-06-04)
  - Merged PR #103 (aenevala)(aenevala) Added support for event adapters on query side, thanks!

## 2.4.18.0 (2017-05-03)
  - Akka 2.4.17 -> 2.4.18
  - Merged PR #88 [Andrey Kouznetsov](kouznetsov) Compiled inserts, thanks!
  - Tweaked threads, maxConnections and minConnections to leverage [slick issue #1461 - fixes issue 1274: Slick deadlock](https://github.com/slick/slick/pull/1461)

## 2.4.17.1 (2017-02-24)
  - Slick 3.1.1 -> 3.2.0
  - Scala 2.11.8 and 2.12.1 support
  - The following slick profiles are supported:
    - `slick.jdbc.PostgresProfile$`
    - `slick.jdbc.MySQLProfile$`
    - `slick.jdbc.H2Profile$`
    - `slick.jdbc.OracleProfile$`

## 2.4.17.0.3.2.0-RC1
  - Slick 3.2.0-RC1 test release
  - Akka 2.4.17
  - Only availabe on Bintray's JCenter

## 2.4.17.0 (2016-02-12)
  - New versioning scheme; now using the version of Akka with the akka-persistence-inmemory version appended to it, starting from `.0`
  - Akka 2.4.16 -> 2.4.17

## 2.6.12-3.2.0-M2 (2016-12-21)
  - Special thanks to (joseblas)(joseblas) for PR #85: Slick 3.2.0-M1 migration, thanks!
  - Special thanks to [Timothy Klim](timothyklim) for PR #86: Upgrade slick to 3.2.0-M2, thanks!
  - Slick 3.2.0-M2 test release
  - Scala 2.11.8 and 2.12.1 build
  - Only availabe on Bintray's JCenter
  - The following slick profiles are supported:
    - `slick.jdbc.PostgresProfile$`
    - `slick.jdbc.MySQLProfile$`
    - `slick.jdbc.H2Profile$`
    - `slick.jdbc.OracleProfile$`

## 2.6.12 (2016-12-20)
  - Akka 2.4.14 -> 2.4.16

## 2.6.11 (2016-12-09)
  - Merged PR #3 [Sergey Kisel](skisel) - Freeslick support to use it with Oracle, thanks!

## 2.6.10 (2016-11-22)
  - Akka 2.4.13 -> 2.4.14

## 2.6.9 (2016-11-20)
  - Akka 2.4.12 -> 2.4.13

## 2.6.8 (2016-11-03)
  - Akka 2.4.10 -> 2.4.12
  - Fixed 'Snapshot storage BLOB handling' by [Sergey Kisel](skisel), thanks!
  - Filter out events that have already been deleted.
  - Removed the _non-official_ and __never-to-be-used__ bulk loading interface.
  - Support for the new queries `CurrentEventsByTagQuery2` and `EventsByTagQuery2`, please read the akka-persistence-query documentation to see what has changed.
  - The akka-persistence-jdbc plugin only supports the `akka.persistence.query.NoOffset` and the `akka.persistence.query.Sequence` offset types.
  - There is no support for the `akka.persistence.query.TimeBasedUUID` offset type. When used, akka-persistence-jdbc will throw an IllegalArgumentException if offered to the read-journal.

## 2.6.7 (2016-09-07)
  - Merged PR #75 (jroper)(jroper) - Removed binary dependency on slick-extensions, thanks!
  - Please note, slick-extensions 3.1.0 are open source, but the license didn't change, so you cannot use it for free, you still need a [Lightbend Subscription](https://www.lightbend.com/platform/subscription).
  - Akka 2.4.9 -> 2.4.10

## 2.6.6 (2016-08-22)
  - Merged PR #66 (monktastic)(monktastic), eventsByPersistenceId should terminate when toSequenceNr is reached, thanks!

## 2.6.5 (2016-08-20)
  - Akka 2.4.9-RC2 -> 2.4.9

## 2.6.5-RC2 (2016-08-06)
  - Akka 2.4.9-RC1 -> 2.4.9-RC2

## 2.6.5-RC1 (2016-08-03)
  - Akka 2.4.8 -> 2.4.9-RC1

## 2.6.4 (2016-07-30)
  - Merged PR #62 [jtysper](jtysper), Fix Oracle support, thanks!

## 2.6.3 (2016-07-27)
  - Merged PR #61 [Nikolay Tatarinov](rockjam), Sql optimizations, thanks!

## 2.6.2 (2016-07-26)
  - Fix for issue #60 where an immutable.Vector was trying to be matched by the serializer in TrySeq stage.

## 2.6.1 (2016-07-23)
  - Support for the __non-official__ bulk loading interface [akka.persistence.query.scaladsl.EventWriter](https://github.com/dnvriend/akka-persistence-query-writer/blob/master/src/main/scala/akka/persistence/query/scaladsl/EventWriter.scala)
    added. I need this interface to load massive amounts of data, that will be processed by many actors, but initially I just want to create and store one or
    more events belonging to an actor, that will handle the business rules eventually. Using actors or a shard region for that matter, just gives to much
    actor life cycle overhead ie. too many calls to the data store. The `akka.persistence.query.scaladsl.EventWriter` interface is non-official and puts all
    responsibility of ensuring the integrity of the journal on you. This means when some strange things are happening caused by wrong loading of the data,
    and therefore breaking the integrity and ruleset of akka-persistence, all the responsibility on fixing it is on you, and not on the Akka team.

## 2.6.0 (2016-07-17)
  - Removed the `deleted_to` and `created` columns of the `journal` table to become compatible with
   `akka-persistence-query` spec that states that all messages should be replayed, even deleted ones
  - New schema's are available for [postgres](postgres-schema), [mysql](mysql-schema) and [h2](h2-schema)
  - No need for Query Publishers with the new akka-streams API
  - Codacy code cleanup
  - There is still no support for Oracle since the addition of the ordering SERIAL column which Oracle does not support. Help to add Oracle support is appreciated.

## 2.5.2 (2016-07-03)
  - The `eventsByTag` query should now be fixed.

## 2.5.1 (2016-07-03)
  - There is no 2.5.1; error while releasing

## 2.5.0 (2016-06-29)
  - Changed the database schema to include two new columns, an `ordering` and a `deleted` column. Both fields are needed
    to support the akka-persistence-query API. The `ordering` column is needed to register the total ordering of events
    an is used for the offset for both `*byTag` queries. The deleted column is not yet used.
  - Known issue: will not work on Oracle (yet).

## 2.4.1 (2016-06-20)
  - Merged PR #57 [Filipe Cristóvão](fcristovao), Added support for the H2 database, thanks!  

## 2.4.0 (2016-06-19)
  - Merged PR #55 [Filipe Cristóvão](fcristovao), Redesign of the serializer/deserializer to make it possible to override it to implement your own serialization strategy, thanks!  
  - This is potentially a breaking change for users that implement there own DAO or extend and override some of the features of the default one:
    1. The DAO package has been change from `akka.persistence.jdbc.dao.bytea` to `akka.persistence.jdbc.dao.bytea.journal`
    2. The DAOs constructor has changed from (db: Database, profile: JdbcProfile, cfg: JournalConfig) to (db: Database, profile: JdbcProfile, cfg: JournalConfig, serialization: Serialization), so it gets the akka.serialization.Serialization injected.
  - Removed the `jdbc-journal.serialization`, `jdbc-snapshot-store.serialization` and `jdbc-read-journal.serialization` setting as the DAOs have to implement their own serialization strategy.
  - The following interfaces `akka.persistence.jdbc.dao.JournalDao`, `akka.persistence.jdbc.dao.ReadJournalDao` and `akka.persistence.jdbc.dao.SnapshotDao` have been changed as the DAOs have to implement their own strategy, they'll have to work with `AtomicWrite`, `PersistentRepr` and `Any` as types.   

## 2.3.3 (2016-06-13)
  - Fix for the async query `eventsByTag` that failed when using an Oracle database.

## 2.3.2 (2016-06-12)
  - This release has a configuration how the the slick database driver gets resolved. The following driver names must be used:
    - `slick.driver.PostgresDriver$`
    - `slick.driver.MySQLDriver$`
    - `com.typesafe.slick.driver.oracle.OracleDriver$`
  - The journal, snapshot and readjournal plugins now all use defaults as stated in the reference.conf, it is not necessary to define properties when using a plugin-id that has not been defined in reference.conf          

## 2.3.1 (2016-06-10)
  - Async queries should take a max number of elements from the result set according to the
  `jdbc-read-journal.max-buffer-size` configuration. This should result in better memory usage and better IO performance.

## 2.3.0 (2016-06-10)
  - This is a feature, configuration and (maybe) API breaking release when you rely on the DAO's, my apologies.
  - Killed some [feature-creep], this will result in a better design of the plugin.
    - Removed support for the Varchar (base64/text based serialization),
    - Removed support for the in-memory storage, please use the [akka.persistence-inmemory](https://github.com/dnvriend/akka-persistence-inmemory) plugin,
    - Removed the queries `eventsByPersistenceIdAndTag` and `currentEventsByPersistenceIdAndTag` as they are not supported by Akka natively and can be configured by filtering the event stream.
  - Implemented async queries, fixes issue #53 All async queries do not work as expected
  - Implemented akka persistence plugin scoping strategy, fixes issue #42 Make it possible to have multiple instances of the plugin (configured differently)

## 2.2.25 (2016-06-08)
  - Merged PR #54 [Charith Ellawala](ellawala) Honour the schemaName setting for the snapshot table, thanks!
  - Compiling for Java 8 as Akka 2.4.x dropped support for Java 6 and 7 and only works on Java 8 and above  

## 2.2.24 (2016-06-05)
  - Akka 2.4.6 -> 2.4.7

## 2.2.23 (2016-05-25)
  - Akka 2.4.5 -> 2.4.6

## 2.2.22 (2016-05-18)
  - Merged PR #52 [Gopal Shah](shah) for issue [#44 - Unable to differentiate between persistence failures and serialization issues](https://github.com/dnvriend/akka-persistence-jdbc/issues/51), thanks!
  - Akka 2.4.4 -> 2.4.5

## 2.2.21 (2016-04-30)
  - Disabled the default dependency on HikariCP-Java6 v2.3.7,
  - Added dependency on HikariCP v2.4.6 for better performance and bug fixes

## 2.2.20 (2016-04-29)
  - Merged PR #50 [Andrey Kouznetsov](kouznetsov) for issue [#44 - Leaking connections](https://github.com/dnvriend/akka-persistence-jdbc/issues/44), thanks!

## 2.2.19 (2016-04-26)
  - Merged PR #46 [Andrey Kouznetsov](kouznetsov) Significant performance boost by using compiled queries, thanks!
  - Merged PR #47 [Andrey Kouznetsov](kouznetsov) Ability to get Database instance from JNDI, thanks!
  - **_Disable the async queries as they are implemented very sketchy, please use the synchronous query API with client side polling._**  

## 2.2.18 (2016-04-19)
  - Text based serialization formats

## 2.2.17 (2016-04-14)
  - Fix for [Issue #41 - Provide a way to shut-down connections explicitly](https://github.com/dnvriend/akka-persistence-jdbc/issues/41), the database connections will be automatically shut down when the ActorSystem shuts down when calling `system.terminate()` in which `system` is the ActorSystem instance.
  - Akka 2.4.3 -> 2.4.4

## 2.2.16 (2016-04-01)
  - Akka 2.4.2 -> 2.4.3

## 2.2.15 (2016-03-18)
  - Merged PR #37 [William Turner](turner) Make offset sequential on eventsByTag queries, thanks!

## 2.2.14 (2016-03-17)
  - Determine events where appropriate by using an offset using the query api was not tested and thus the implementation was incorrect. This has been corrected and the documentation altered where appropriate.

## 2.2.13 (2016-03-17)
  - Release to enable Bintray to sync with JCenter, so no big changes here  

## 2.2.12 (2016-03-17)
  - Added the appropriate Maven POM resources to be publishing to Bintray's JCenter
  - Refactored the akka-persistence-query interfaces, integrated it back again in one jar, for jcenter deployment simplicity

## 2.2.11 (2016-03-09)
  - Journal and SnapshotDAO implementation are configurable, when you need to implement your own persistency strategy,
  - Enable/Disable Serialization, the default journal and snapshot DAO rely on serialization, only disable when you known what you are doing,
  - Scala 2.11.7 -> 2.11.8

## 2.2.10 (2016-03-04)
  - Fix for parsing the schema name configuration for the `deleted_to` and `snapshot` table configuration.  

## 2.2.9 (2016-03-03)
  - Fix for propagating serialization errors to akka-persistence so that any error regarding the persistence of messages will be handled by the callback handler of the Persistent Actor; `onPersistFailure`.  

## 2.2.8 (2016-02-18)
  - Added InMemory option for journal and snapshot storage, for testing

## 2.2.7 (2016-02-17)
  - Akka 2.4.2-RC3 -> 2.4.2

## 2.2.6 (2016-02-13)
  - akka-persistence-jdbc-query 1.0.0 -> 1.0.1

## 2.2.5 (2016-02-13)
  - Akka 2.4.2-RC2 -> 2.4.2-RC3

## 2.2.4 (2016-02-08)
  - Compatibility with Akka 2.4.2-RC2
  - Refactored the akka-persistence-query extension interfaces to its own jar: `"com.github.dnvriend" %% "akka-persistence-jdbc-query" % "1.0.0"`

## 2.2.3 (2016-01-29)
  - Refactored the akka-persistence-query package structure. It wasn't optimized for use with javadsl. Now the name of the ReadJournal is `JdbcReadJournal` for both Java and Scala, only the package name has been changed to reflect which language it is for.
  - __Scala:__ akka.persistence.jdbc.query.journal.`scaladsl`.JdbcReadJournal
  - __Java:__ akka.persistence.jdbc.query.journal.`javadsl`.JdbcReadJournal

## 2.2.2 (2016-01-28)
  - Support for looking up DataSources using JNDI

## 2.2.1 (2016-01-28)
  - Support for the akka persistence query JavaDSL

## 2.2.0 (2016-01-26)
  - Compatibility with Akka 2.4.2-RC1

## 2.1.2 (2016-01-25)
  - Support for the `currentEventsByPersistenceIdAndTag` and `eventsByPersistenceIdAndTag` queries

## 2.2.1 (2016-01-24)
  - Support for the `eventsByTag` live query
  - Tags are now separated by a character, and not by a tagPrefix
  - Please note the configuration change.

## 2.1.0 (2016-01-24)
 - Support for the `currentEventsByTag` query, the tagged events will be sorted by event sequence number.
 - Table column names are configurable.
 - Schema change for the journal table, added two columns, `tags` and `created`, please update your schema.

## 2.0.4 (2016-01-22)
 - Using the typesafe config for the Slick database configuration,
 - Uses HikariCP as the connection pool,
 - Table names and schema names are configurable,
 - Akka Stream 2.0.1 -> 2.0.1
 - Tested with Oracle XE

## 2.0.3 (2016-01-18)
 - Optimization for the `eventsByPersistenceId` and `allPersistenceIds` queries.

## 2.0.2 (2016-01-17)
 - Support for the `eventsByPersistenceId` live query

## 2.0.1 (2016-01-17)
 - Support for the `allPersistenceIds` live query

## 2.0.0 (2016-01-16)
 - A complete rewrite using [slick](http://slick.lightbend.com/) as the database backend, breaking backwards compatibility in a big way.

## 1.2.2 (2015-10-14)
 - Merged PR #28 [Andrey Kouznetsov](https://github.com/prettynatty) Removing Unused ExecutionContext, thanks!

## 1.2.1 (2015-10-12) 
 - Merged PR #27 [Andrey Kouznetsov](https://github.com/prettynatty) don't fail on asyncWrite with empty messages, thanks! 

## 1.2.0 (2015-10-02)
 - Compatibility with Akka 2.4.0
 - Akka 2.4.0-RC3 -> 2.4.0
 - scalikejdbc 2.2.7 -> 2.2.8
 - No obvious optimalizations are applied, and no schema refactorings are needed (for now)
 - Fully backwards compatible with akka-persistence-jdbc v1.1.8's schema and configuration 

## 1.2.0-RC3 (2015-09-17) 
 - Compatibility with Akka 2.4.0-RC3
 - No obvious optimalizations are applied, and no schema refactorings are needed (for now)
 - Please note; schema, serialization (strategy) and code refactoring will be iteratively applied on newer release of the 2.4.0-xx branch, but for each step, a migration guide and SQL scripts will be made available.
 - Use the following library dependency: "com.github.dnvriend" %% "akka-persistence-jdbc" % "1.2.0-RC3"
 - Fully backwards compatible with akka-persistence-jdbc v1.1.8's schema and configuration 

## 1.2.0-RC2 (2015-09-07) 
 - Compatibility with Akka 2.4.0-RC2
 - No obvious optimalizations are applied, and no schema refactorings are needed (for now)
 - Please note; schema, serialization (strategy) and code refactoring will be iteratively applied on newer release of the 2.4.0-xx branch, but for each step, a migration guide and SQL scripts will be made available.
 - Use the following library dependency: "com.github.dnvriend" %% "akka-persistence-jdbc" % "1.2.0-RC2"
 - Fully backwards compatible with akka-persistence-jdbc v1.1.8's schema and configuration 

# Akka 2.3.x
## 1.1.9 (2015-10-12)
 - scala 2.10.5 -> 2.10.6
 - akka 2.3.13 -> 2.3.14
 - scalikejdbc 2.2.7 -> 2.2.8

## 1.1.8 (2015-09-04)
 - Compatibility with Akka 2.3.13
 - Akka 2.3.12 -> 2.3.13

## 1.1.7 (2015-07-13)
 - Scala 2.11.6 -> 2.11.7
 - Akka 2.3.11 -> 2.3.12
 - ScalaTest 2.1.4 -> 2.2.4

## 1.1.6 (2015-06-22)
 - ScalikeJdbc 2.2.6 -> 2.2.7
 - Issue #22 `persistenceId` missing in `JournalTypeConverter.unmarshal(value: String)` signature; added a second parameter `persistenceId: String`, note this breaks the serialization API.

## 1.1.5 (2015-05-12)
 - Akka 2.3.10 -> 2.3.11
 - MySQL snapshot statement now uses `INSERT INTO .. ON DUPLICATE UPDATE` for `upserts`
 - Merged Issue #21 [mwkohout](https://github.com/mwkohout) Use a ParameterBinder to pass snapshot into the merge statement and get rid of the stored procedure, thanks!

## 1.1.4 (2015-05-06)
 - ScalikeJDBC 2.2.5 -> 2.2.6
 - Akka 2.3.9 -> 2.3.10
 - Switched back to a Java 7 binary, to support Java 7 and higher based projects, we need a strategy though when [Scala 2.12](http://www.scala-lang.org/news/2.12-roadmap) will be released. 
 - Merged Issue #20 [mwkohout](https://github.com/mwkohout) Use apache commons codec Base64 vs the java8-only java.util.Base64 for Java 7 based projects, thanks!

## 1.1.3 (2015-04-15)
 - ScalikeJDBC 2.2.4 -> 2.2.5
 - Fixed: 'OutOfMemory error when recovering with a large number of snapshots #17'

## 1.1.2 (2015-03-21)
 - Initial support for a pluggable serialization architecture. Out of the box the plugin uses the
   `Base64JournalConverter` and `Base64SnapshotConverter` as serializers. For more information
   see the [akka-persistence-jdbc-play](https://github.com/dnvriend/akka-persistence-jdbc-play) example
   project that uses its own JSON serialization format to write journal entries to the data store.

## 1.1.1 (2015-03-17)
 - ScalikeJDBC 2.2.2 -> 2.2.4
 - Java 8 binary, so it needs Java 8, you still use Java 6 or 7, upgrade! :P
 - Using the much faster Java8 java.util.Base64 encoder/decoder
 - Bulk insert for journal entries (non-oracle only, sorry)
 - Initial support for JNDI, needs testing though
 - Merged [Paul Roman](https://github.com/romusz) Fix typo in journal log message #14, thanks!
 - Merged [Pavel Boldyrev](https://github.com/bpg) Fix MS SQL Server support #15 (can not test it though, needs Vagrant), thanks!

## 1.1.0
 - Merged [Pavel Boldyrev](https://github.com/bpg) Fix Oracle SQL `MERGE` statement usage #13 which fixes issue #9 (java.sql.SQLRecoverableException: No more data to read from socket #9), thanks!
 - Change to the Oracle schema, it needs a stored procedure definition.

## 1.0.9 (2015-01-20)
 - ScalikeJDBC 2.1.2 -> 2.2.2
 - Merged [miguel-vila](https://github.com/miguel-vila) Adds ´validationQuery´ configuration parameter #10, thanks!
 - Removed Informix support: I just don't have a working Informix docker image (maybe someone can create one and publish it?)

## 1.0.8
 - ScalikeJDBC 2.1.1 -> 2.1.2
 - Moved to bintray

## 1.0.7 (2014-09-16)
 - Merged [mwkohout](https://github.com/mwkohout) fix using Oracle's MERGE on issue #3, thanks! 

## 1.0.6 
 - Fixed - Issue3: Handling save attempts with duplicate snapshot ids and persistence ids
 - Fixed - Issue5: Connection pool is being redefined when using journal and snapshot store

## 1.0.5 (2014-08-26)
 - Akka 2.3.5 -> 2.3.6
 - ScalikeJDBC 2.1.0 -> 2.1.1

## 1.0.4 
 - Added schema name configuration for the journal and snapshot
 - Added table name configuration for the journal and snapshot
 - ScalikeJDBC 2.0.5 -> 2.1.0 
 - Akka 2.3.4 -> 2.3.5 

## 1.0.3 (2014-07-23)
 - IBM Informix 12.10 supported 

## 1.0.2 
 - Oracle XE 11g supported

## 1.0.1
 - scalikejdbc 2.0.4 -> 2.0.5
 - akka-persistence-testkit 0.3.3 -> 0.3.4

## 1.0.0 (2014-07-03)
 - Release to Maven Central

## 0.0.6
 - Tested against MySQL/5.6.19 MySQL Community Server (GPL) 
 - Tested against H2/1.4.179

## 0.0.5
 - Added the snapshot store

## 0.0.4
 -  Refactored the JdbcSyncWriteJournal so it supports the following databases:

## 0.0.3
 - Using [Martin Krasser's](https://github.com/krasserm) [akka-persistence-testkit](https://github.com/krasserm/akka-persistence-testkit)
  to test the akka-persistence-jdbc plugin. 
 - Update to Akka 2.3.4

## 0.0.2
 - Using [ScalikeJDBC](http://scalikejdbc.org/) as the JDBC access library instead of my home-brew one. 

## 0.0.1
 - Initial commit


[aenevala]: https://github.com/aenevala
[dispalt]: https://github.com/dispalt
[monktastic]: https://github.com/monktastic
[fcristovao]: https://github.com/fcristovao
[ellawala]: https://github.com/charithe
[turner]: https://github.com/wwwiiilll
[kouznetsov]: https://github.com/prettynatty
[boldyrev]: https://github.com/bpg
[roman]: https://github.com/romusz
[vila]: https://github.com/miguel-vila
[mwkohout]: https://github.com/mwkohout
[krasser]: https://github.com/krasserm
[shah]: https://github.com/gopalsaob
[rockjam]: https://github.com/rockjam
[jtysper]: https://github.com/jtysper
[jroper]: https://github.com/jroper
[skisel]: https://github.com/skisel
[joseblas]: https://github.com/joseblas
[timothyklim]: https://github.com/TimothyKlim
[jiminhsieh]: http://github.com/jiminhsieh
[renatocaval]: http://github.com/renatocaval
[frederic-gendebien]: http://github.com/frederic-gendebien
[sullis]: http://github.com/sullis
[wellingr]: http://github.com/wellingr
[sarahgerweck]: http://github.com/sarahgerweck
[acchaulk]: https://github.com/acchaulk
[dmi3zkm]: https://github.com/dmi3zkm

[scalikejdbc]: http://scalikejdbc.org/
[slick]: http://slick.typesafe.com/
[slick-jndi]: http://slick.typesafe.com/doc/3.1.1/database.html#using-a-jndi-name
[slick-ex]: http://slick.typesafe.com/doc/3.1.1/extensions.html
[slick-ex-lic]: http://slick.typesafe.com/news/2016/02/01/slick-extensions-licensing-change.html

[apache]: http://www.apache.org/licenses/LICENSE-2.0
[w3c-cond]: http://www.w3.org/Consortium/cepc/
[w3c-proc]: http://www.w3.org/Consortium/pwe/#Procedures
[lightbend]: http://www.lightbend.com/

[postgres]: http://www.postgresql.org/
[ap-testkit]: https://github.com/krasserm/akka-persistence-testkit
[ds]: http://docs.oracle.com/javase/8/docs/api/javax/sql/DataSource.html

[ser]: http://doc.akka.io/docs/akka/current/scala/serialization.html
[event-adapter]: http://doc.akka.io/docs/akka/current/scala/persistence.html#event-adapters-scala

[inmemory]: https://github.com/dnvriend/akka-persistence-inmemory
[postgres-application.conf]: https://github.com/dnvriend/akka-persistence-jdbc/blob/master/src/test/resources/postgres-application.conf
[mysql-application.conf]: https://github.com/dnvriend/akka-persistence-jdbc/blob/master/src/test/resources/mysql-application.conf
[h2-application.conf]: https://github.com/dnvriend/akka-persistence-jdbc/blob/master/src/test/resources/h2-application.conf
[oracle-application.conf]: https://github.com/dnvriend/akka-persistence-jdbc/blob/master/src/test/resources/oracle-application.conf

[postgres-schema]: https://github.com/dnvriend/akka-persistence-jdbc/blob/master/src/main/resources/schema/postgres/postgres-schema.sql
[mysql-schema]: https://github.com/dnvriend/akka-persistence-jdbc/blob/master/src/main/resources/schema/mysql/mysql-schema.sql
[h2-schema]: https://github.com/dnvriend/akka-persistence-jdbc/blob/master/src/main/resources/schema/h2/h2-schema.sql
[oracle-schema]: https://github.com/dnvriend/akka-persistence-jdbc/blob/master/src/main/resources/schema/oracle/oracle-schema.sql