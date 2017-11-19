This tutorial has been tested on the following distributions:
- Ubuntu 16.04 LTS, 64-bits
## Prerequisites

- Java Development Kit (JDK 8.0)
- Eclipse Oxegen
- Javacc plugin in Eclipse

## Configure ePMC in Eclipse
1. Import ePMC -> General -> Existing Projects to Workspace
2. Check Option Seach nested projects -> Uncheck epmc (path/to/ePMC/main)
Then select epmc project:
3. Run configurations -> Arguments -> working directory -> workspace -> choose
 "epmc/main/target/classes"
4. Run configurations -> classpath -> user entries -> add jars -> choose all jar files
 in "epmc/lib"

5. Run configurations -> classpath > user entries > advanced options > add folders >
choose "epmc/main/target/classes"

In the following tutorial, you have to use epmc project.
## Print help message in Eclipse
1. Run configurations -> new Java application EPMC-help -> set main class as "epmc.main.EPMC"
2. Run configurations -> Java application EPMC-help -> add "help --plugin path/to/ePMC/plugins/command-help/target/classes" to Arguments

## Run ePMC in Eclipse
Assume that we want to check the [Dice Program](https://github.com/liyi-david/ePMC/wiki/Getting-Started)
