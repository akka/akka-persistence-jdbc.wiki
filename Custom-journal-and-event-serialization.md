# Custom Journal and Event serialization
Akka-persistence has support for your own journal and snapshot formats. Out of the box it comes with an implementation that serializes to Base64. Just extend the `JournalTypeConverter` and `SnapshotTypeConverter`, and register your serializer in the application.conf, and your off serializing with your own format. For more information please seethe [example play application](https://github.com/dnvriend/akka-persistence-jdbc-play) that uses JSON to serialize the payload to the database. 

    jdbc-connection {
       journal-converter  = "akka.persistence.jdbc.serialization.journal.Base64JournalConverter"
       snapshot-converter = "akka.persistence.jdbc.serialization.snapshot.Base64SnapshotConverter"
    }