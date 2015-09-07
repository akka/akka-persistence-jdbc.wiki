# Table schema

## H2
The following schema works on H2
    
    CREATE TABLE IF NOT EXISTS public.journal (
      persistence_id VARCHAR(255) NOT NULL,
      sequence_number BIGINT NOT NULL,
      marker VARCHAR(255) NOT NULL,
      message TEXT NOT NULL,
      created TIMESTAMP NOT NULL,
      PRIMARY KEY(persistence_id, sequence_number)
    );
        
    CREATE TABLE IF NOT EXISTS public.snapshot (
      persistence_id VARCHAR(255) NOT NULL,
      sequence_nr BIGINT NOT NULL,
      snapshot TEXT NOT NULL,
      created BIGINT NOT NULL,
      PRIMARY KEY (persistence_id, sequence_nr)
    );

## Postgresql 
The following schema works on Postgresql

    CREATE TABLE IF NOT EXISTS public.journal (
      persistence_id VARCHAR(255) NOT NULL,
      sequence_number BIGINT NOT NULL,
      marker VARCHAR(255) NOT NULL,
      message TEXT NOT NULL,
      created TIMESTAMP NOT NULL,
      PRIMARY KEY(persistence_id, sequence_number)
    );
    
    
    CREATE TABLE IF NOT EXISTS public.snapshot (
      persistence_id VARCHAR(255) NOT NULL,
      sequence_nr BIGINT NOT NULL,
      snapshot TEXT NOT NULL,
      created BIGINT NOT NULL,
      PRIMARY KEY (persistence_id, sequence_nr)
    );

## MS SQL Server
The following schema works on MS SQL Server

    IF NOT EXISTS (SELECT * FROM sys.objects WHERE object_id = OBJECT_ID(N'dbo.journal') AND type in (N'U'))
    CREATE TABLE dbo.journal (
      persistence_id  VARCHAR(255)  NOT NULL,
      sequence_number BIGINT        NOT NULL,
      marker          VARCHAR(255)  NOT NULL,
      message         NVARCHAR(MAX) NOT NULL,
      created         DATETIME      NOT NULL,
      PRIMARY KEY (persistence_id, sequence_number)
    )
    GO

    IF NOT EXISTS (SELECT * FROM sys.objects WHERE object_id = OBJECT_ID(N'dbo.snapshot') AND type in (N'U'))
    CREATE TABLE dbo.snapshot (
      persistence_id VARCHAR(255)  NOT NULL,
      sequence_nr    BIGINT        NOT NULL,
      snapshot       NVARCHAR(MAX) NOT NULL,
      created        BIGINT        NOT NULL,
      PRIMARY KEY (persistence_id, sequence_nr)
    )
    GO

__Note:__
Please set the schema names to "dbo" like so:

    journalSchemaName  = "dbo"
    journalTableName   = "journal"
    snapshotSchemaName = "dbo"
    snapshotTableName  = "snapshot"


## MySQL
The following schema works on MySQL

    CREATE TABLE IF NOT EXISTS journal (
      persistence_id VARCHAR(255) NOT NULL,
      sequence_number BIGINT NOT NULL,
      marker VARCHAR(255) NOT NULL,
      message TEXT NOT NULL,
      created TIMESTAMP NOT NULL,
      PRIMARY KEY(persistence_id, sequence_number)
    );
    
    CREATE TABLE IF NOT EXISTS snapshot (
      persistence_id VARCHAR(255) NOT NULL,
      sequence_nr BIGINT NOT NULL,
      snapshot TEXT NOT NULL,
      created BIGINT NOT NULL,
      PRIMARY KEY (persistence_id, sequence_nr)
    );

__Note:__ 
Please set the schema names to "" like so:

    journalSchemaName  = ""
    journalTableName   = "journal"
    snapshotSchemaName = ""
    snapshotTableName  = "snapshot"

When you wish to use the schemaName for the database name, then fill the
schema names to be the database name

## Oracle
The following schema works on Oracle
    
    CREATE TABLE public.journal (
      persistence_id VARCHAR(255) NOT NULL,
      sequence_number NUMERIC NOT NULL,
      marker VARCHAR(255) NOT NULL,
      message CLOB NOT NULL,
      created TIMESTAMP NOT NULL,
      PRIMARY KEY(persistence_id, sequence_number)
    );
        
    CREATE TABLE public.snapshot (
      persistence_id VARCHAR(255) NOT NULL,
      sequence_nr NUMERIC NOT NULL,
      snapshot CLOB NOT NULL,
      created NUMERIC NOT NULL,
      PRIMARY KEY (persistence_id, sequence_nr)
    );
    
    CREATE OR REPLACE PROCEDURE sp_save_snapshot(
      p_persistence_id IN VARCHAR,
      p_sequence_nr    IN NUMERIC,
      p_snapshot       IN CLOB,
      p_created        IN NUMERIC
    ) IS

      BEGIN
        INSERT INTO public.snapshot (persistence_id, sequence_nr, snapshot, created)
        VALUES
          (p_persistence_id, p_sequence_nr, p_snapshot, p_created);
        EXCEPTION
        WHEN DUP_VAL_ON_INDEX THEN
        UPDATE public.snapshot
        SET snapshot = p_snapshot, created = p_created
        WHERE persistence_id = p_persistence_id AND sequence_nr = p_sequence_nr;
      END;

__Note1:__
Name of the "snapshots" table is also specified in `sp_save_snapshot` body. If you change table names don't forget to update SP as well.

__Note2:__
Oracle schemas are users really. To use a username for the schema name, 
set the configuration like:

    journalSchemaName  = "system"
    journalTableName   = "journal"
    snapshotSchemaName = "system"
    snapshotTableName  = "snapshot"

To not use schema names, set the configuration to:

    journalSchemaName  = ""
    journalTableName   = "journal"
    snapshotSchemaName = ""
    snapshotTableName  = "snapshot"

# Postgresql Configuration
The application.conf for Postgresql should be:


    akka {
      persistence {
        journal.plugin = "jdbc-journal"
        snapshot-store.plugin = "jdbc-snapshot-store"
      }
    }
    
    jdbc-journal {
      class = "akka.persistence.jdbc.journal.PostgresqlSyncWriteJournal"
    }
    
    jdbc-snapshot-store {
      class = "akka.persistence.jdbc.snapshot.PostgresqlSyncSnapshotStore"
    }
    
    jdbc-connection {
       username ="admin"
       password = "admin"
       driverClassName = "org.postgresql.Driver"
       url = "jdbc:postgresql://localhost:5432/mydb"
       journalSchemaName  = "public"
       journalTableName   = "journal"
       snapshotSchemaName = "public"
       snapshotTableName  = "snapshot"
    }    

# MS SQL Server Configuration
The application.conf for MS SQL Server should be:

    akka {
      persistence {
        journal.plugin = "jdbc-journal"
        snapshot-store.plugin = "jdbc-snapshot-store"
      }
    }

    jdbc-journal {
      class = "akka.persistence.jdbc.journal.MSSqlServerSyncWriteJournal"
    }

    jdbc-snapshot-store {
      class = "akka.persistence.jdbc.snapshot.MSSqlServerSyncSnapshotStore"
    }

    mssql {
      host = "localhost"
      port = "1433"
      database = "master"
    }

    jdbc-connection {
      username           = "sa"
      password           = "password"
      driverClassName    = "com.microsoft.sqlserver.jdbc.SQLServerDriver"
      url                = "jdbc:sqlserver://"${mssql.host}":"${mssql.port}";databaseName=${mssql.database}"
      journalSchemaName  = "dbo"
      journalTableName   = "journal"
      snapshotSchemaName = "dbo"
      snapshotTableName  = "snapshot"
      validationQuery    = "select 1"
    }

# MySQL Configuration
The application.conf for MySQL should be:

    akka {
      persistence {
        journal.plugin = "jdbc-journal"
        snapshot-store.plugin = "jdbc-snapshot-store"
      }
    }
    
    jdbc-journal {
      class = "akka.persistence.jdbc.journal.MysqlSyncWriteJournal"
    }
    
    jdbc-snapshot-store {
      class = "akka.persistence.jdbc.snapshot.MysqlSyncSnapshotStore"
    }
    
    jdbc-connection {
       username ="admin"
       password = "admin"
       driverClassName = "com.mysql.jdbc.Driver"
       url = "jdbc:mysql://localhost/test"
       journalSchemaName  = ""
       journalTableName   = "journal"
       snapshotSchemaName = ""
       snapshotTableName  = "snapshot"
    }    

# H2 Configuration
The application.conf for H2 should be:
    
    akka {
      persistence {
        journal.plugin = "jdbc-journal"
        snapshot-store.plugin = "jdbc-snapshot-store"
      }
    }
    
    jdbc-journal {
      class = "akka.persistence.jdbc.journal.H2SyncWriteJournal"
    }
    
    jdbc-snapshot-store {
      class = "akka.persistence.jdbc.snapshot.H2SyncSnapshotStore"
    }
    
    jdbc-connection {
       username ="sa"
       password = ""
       driverClassName = "org.h2.Driver"
       url = "jdbc:h2:mem:test;MODE=PostgreSQL;DB_CLOSE_DELAY=-1"
       journalSchemaName  = "public"
       journalTableName   = "journal"
       snapshotSchemaName = "public"
       snapshotTableName  = "snapshot"
    }
    
# Oracle Configuration
The application.conf for Oracle should be:
    
    akka {
      persistence {
        journal.plugin = "jdbc-journal"
        snapshot-store.plugin = "jdbc-snapshot-store"
      }
    }
    
    jdbc-journal {
      class = "akka.persistence.jdbc.journal.OracleSyncWriteJournal"
    }
    
    jdbc-snapshot-store {
      class = "akka.persistence.jdbc.snapshot.OracleSyncSnapshotStore"
    }
    
    jdbc-connection {
        username ="system"
        password = "oracle"
        driverClassName = "oracle.jdbc.OracleDriver"
        url = "jdbc:oracle:thin:@//192.168.99.99:49161/xe"
        journalSchemaName  = "system"
        journalTableName   = "journal"
        snapshotSchemaName = "system"
        snapshotTableName  = "snapshot"
    }
