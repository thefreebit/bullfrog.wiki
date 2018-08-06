## Requirements

* Java 8+ 
* Artifactory 4+ 

## Installation

1. Download and unzip [bullfrog-0.0.2-dist.zip](https://bintray.com/thefreebit-org/projects/download_file?file_path=thefreebit%2Fbullfrog%2F0.0.2%2Fbullfrog-0.0.2.zip)
2. Create a directory named **bullfrog** in your $ARTIFACTORY_HOME and copy the contents of the bullfrog directory into it
    * Make sure the bullfrog directory and all files in it are owned by the user running Artifactory
3. Add `-javaagent:/full/path/to/bullfrog.jar` to your JVM args
    * For a manual installation, modify JAVA_OPTIONS in $ARTIFACTORY_HOME/bin/artifactory.default.
    * For a service installation, modify JAVA_OPTIONS  in $ARTIFACTORY_HOME/etc/default
    * For an RPM or Debian installation, modify JAVA_OPTIONS in /etc/opt/jfrog/artifactory/default
4. Start your application
5. Point your browser to `http://localhost:4000`

## Optional post-installation steps:

* (Only applies to v0.0.1) By default, the BullFrog UI binds to `127.0.0.1` and is only accessible from localhost. If you wish to access the BullFrog UI from remote machines, change the bind address to `0.0.0.0` under BullFrog UI > Configuration > Web. Alternatively, the bind address can be changed directly in `admin.json` (in the same directory as `bullfrog.jar`) after that file is created on first startup.
* The port that the BullFrog UI listens on can be configured under BullFrog UI > Configuration > Web. Alternatively, the port can be changed directly in `admin.json` (in the same directory as `bullfrog.jar`) after this file is created on first startup.
* Authentication for the BullFrog UI can be configured under BullFrog UI > Configuration > Users/Roles
