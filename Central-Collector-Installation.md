## Table of contents

* [Requirements](#requirements)
* [Central collector installation](#central-collector-installation)
  * [Option 1: Running as a standalone executable jar](#option-1-running-as-a-standalone-executable-jar)
  * [Option 2: Running with Docker compose](#option-2-running-with-docker-compose)
* [Agent installation](#agent-installation)
* [Advanced Configuration](#advanced-configuration)

## Requirements

* Java 8
* Cassandra 2.1 or later

## Central collector installation

You can install the central collector as either a standalone executable jar file, or as a war file deployed in your favorite servlet container (see [Advanced Configuration](#advanced-configuration) for the latter)

### Option 1: Running as a standalone executable jar

1. Download and unzip [bullfrog-central-0.0.1-dist.zip](https://bintray.com/thefreebit-org/projects/download_file?file_path=thefreebit%2Fbullfrog-central%2F0.0.1%2Fbullfrog-central-0.0.1.zip) (or use the Docker image[https://hub.docker.com/r/thefreebit/bullfrog-central/])

2. Configure the Cassandra connection in `bullfrog-central/bullfrog-central.properties`

3. The first time the central collector connects to Cassandra it will create the keyspace and schema. The keyspace will be created with `replication = { 'class' : 'SimpleStrategy', 'replication_factor' : 1 }`. If you are running a Cassandra cluster and wish to change this, either create the keyspace before starting the central collector for the first time, or alter the replication strategy after the central collector creates the keyspace.

4. From inside the bullfrog-central directory, run `java -jar bullfrog-central.jar`

The central UI will be available at [http://localhost:4000](http://localhost:4000).  This port is configurable under BullFrog UI > Configuration > Web

The central collector will listen for HTTP/2 connections from agents on port 8181 by default (this port is configurable in `bullfrog-central.properties`)

### Option 2: Use Running with Docker Compose

You can use docker-compose to spin up both Cassandra and the BullFrog central collector

1. Clone the [Bullfrog-Docker project](https://github.com/thefreebit/bullfrog-docker)
2. Go into the `docker-compose directory`
3. Run `docker-compose up -d` 

For more advanced docker options, see the [Project README](https://github.com/thefreebit/bullfrog-docker/tree/master/docker-compose).

## Agent installation

1. Download and unzip [bullfrog-0.0.1-dist.zip](https://bintray.com/thefreebit-org/projects/download_file?file_path=thefreebit%2Fbullfrog%2F0.0.1%2Fbullfrog-0.0.1.zip)
2. Create a directory named **bullfrog** in your $ARTIFACTORY_HOME and copy the bullfrog jar into it
    * Make sure the bullfrog directory and all files in it are owned by the user running Artifactory
3. Add `-javaagent:/full/path/to/bullfrog.jar` to your JVM args
    * For a manual installation, modify JAVA_OPTIONS in $ARTIFACTORY_HOME/bin/artifactory.default.
    * For a service installation, modify JAVA_OPTIONS  in $ARTIFACTORY_HOME/etc/default
    * For an RPM or Debian installation, modify JAVA_OPTIONS in /etc/opt/jfrog/artifactory/default
4. Create a file named `bullfrog.properties` in the agent directory (the same directory where `bullfrog.jar` resides):

```
agent.id=
agent.rollup.id=
collector.address=
```

where

* `agent.id` defaults to the hostname where the agent is running. It can be set to any text, and must be unique across all agents. This is also the default display name for the agent in the central UI. The display name for the agent can be modified later in the central UI if needed, without modifying the `agent.id` which is used for storing and querying the agent's data.

* `agent.rollup.id` can be used to roll up data across multiple agents (e.g. across a cluster). It can be set to any text (except cannot contain the '/' character, which is reserved for multi-level rollups). This is also the display name for the rolled up data in the central UI. The display name for the rolled up data (e.g. cluster) can be modified later in the central UI if needed, without modifying the `agent.rollup.id` which is used for storing and querying the roll up data.

* `collector.address` must be set to `hostname:port`, where `hostname` is the hostname (or IP address) of the central collector, and `port` is the central collector's `grpc.port` (as configured in the central collector's `bullfrog-central.properties`).
5. Restart the application

## Advanced configuration

BullFrog is built on top of [Glowroot](https://github.com/glowroot/glowroot), as such all of the functionality available on Glowroot is available in BullFrog. Refer to [Glowroot's Central Collector Installation Wiki](https://github.com/glowroot/glowroot/wiki/Central-Collector-Installation).