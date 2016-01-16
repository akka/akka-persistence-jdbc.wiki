# Repository
To include the JDBC plugin into your sbt project, add the following lines to your build.sbt file:

## SBT

```
resolvers += "dnvriend at bintray" at "http://dl.bintray.com/dnvriend/maven"
```

## Maven

```
<repository>
  <snapshots><enabled>false</enabled></snapshots>
  <id>central</id>
  <name>bintray</name>
  <url>http://dl.bintray.com/dnvriend/maven</url>
</repository>
```

## Latest stable release for Akka 2.3.x  

### SBT

```
libraryDependencies += "com.github.dnvriend" %% "akka-persistence-jdbc" % "1.1.9"
```

### Maven

```
<dependency>
    <groupId>com.github.dnvriend</groupId>
    <artifactId>akka-persistence-jdbc_2.10</artifactId>
    <version>1.1.8</version>
</dependency>

<dependency>
    <groupId>com.github.dnvriend</groupId>
    <artifactId>akka-persistence-jdbc_2.11</artifactId>
    <version>1.1.8</version>
</dependency>
```

## Latest stable release for Akka 2.4.x

### SBT

```
libraryDependencies += "com.github.dnvriend" %% "akka-persistence-jdbc" % "2.0.0"
```

### Maven

```
<dependency>
    <groupId>com.github.dnvriend</groupId>
    <artifactId>akka-persistence-jdbc_2.11</artifactId>
    <version>2.0.0</version>
</dependency>
```