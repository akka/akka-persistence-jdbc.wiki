__JNDI:__

[ScalikeJDBC has support for JNDI connections](http://scalikejdbc.org/documentation/configuration.html), and using that
example it should be as easy as adding the jndiPath to the configuration with the dataSourceName, and off you go:

    jdbc-connection {
      journalSchemaName  = "public"
      journalTableName   = "journal"
      snapshotSchemaName = "public"
      snapshotTableName  = "snapshot"
      jndiPath           = ""
      dataSourceName     = ""
    }

