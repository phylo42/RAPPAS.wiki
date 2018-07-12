# Welcome to the RAPPAS wiki!

You will find here tutorials describing use cases of RAPPAS as well as comments on the different analysis options it provides. All tutorials are valid for a UNIX or MAC operating system. RAPPAS can be installed on Windows systems but you will need to adapt the following commands accordingly.

# Tutorials

## Prerequisites

- RAPPAS compilation requires a clean JDK 1.8 javac compiler installation. Java >=1.8 is a compulsory requirement as some operations are based on Lambda expressions.
- Apache Ant is used to facilitate the compilation.

## Debian distributions (Debian, Ubuntu, Mint ...)

1. If not already done, please install the OpenJDK libraries of the proprietary Oracle JDK 1.8.

Using OpenJDK 1.8:
```
#install packages
sudo apt-get update
sudo apt-get install openjdk-8-jdk
#update relevant symlinks to make v1.8 default
sudo update-java-alternatives --set java-1.8.0-openjdk-amd64

```
Using the proprietary Oracle JDK 1.8:
```
#install packages
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
#update relevant symlinks to make v1.8 default
sudo apt-get install oracle-java8-set-default
```

2. Install Apache Ant:
```
sudo apt-get install ant
```

If everything went fine, the command `java -version` should return lines similar to:
```
java version "1.8.0_161"          <<--- the version must be > 1.8.x
Java(TM) SE Runtime Environment (build 1.8.0_161-b12)
Java HotSpot(TM) 64-Bit Server VM (build 25.161-b12, mixed mode)
``` 

3. Download and build RAPPAS
```
git clone -b master https://github.com/blinard-BIOINFO/RAPPAS.git
cd RAPPAS && ant -f build-cli.xml
```

4. Test RAPPAS executable
If everything went fine, you should be able to launch RAPPAS.
A simple test can be to display its help page:
`java -jar dist/RAPPAS.jar -h`
Note: `java -jar XXX.jar` calls the java interpreter on a jar archive. Any RAPPAS command-line option must appear after these elements.

## MAC OS

1. If not already done, install the OpenJDK libraries of the proprietary Oracle JDK 1.8.
Download the JDK from the [Oracle JDK 8 webpage](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

2. Unpack the jdk by running the file `jdk-8uxxx-macosx-x64.dmg`.

3.Your JDK is installed. Note that you may have to explicitely export the JDK with the command:
`export JAVA_HOME=/Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home`
To avoid to reproduced this step, just add this line in your bash profile.

4. If everything went fine, the command `java -v` should return lines similar to:
```
java version "1.8.0_161"          <<--- the version must be > 1.8.x
Java(TM) SE Runtime Environment (build 1.8.0_161-b12)
Java HotSpot(TM) 64-Bit Server VM (build 25.161-b12, mixed mode)
``` 
5. Ant is bundle with the latest version of MAC OS. But if your need to install it:
```
#install brew if not already done
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew update
brew install ant
```
6. Download and build RAPPAS
```
git clone -b master https://github.com/blinard-BIOINFO/RAPPAS.git
cd RAPPAS && ant -f build-cli.xml
```

7. Test RAPPAS executable
If everything went fine, you should be able to launch RAPPAS.
A simple test can be to display its help page:
`java -jar dist/RAPPAS.jar -h`
Note: `java -jar XXX.jar` calls the java interpreter on a jar archive. Any RAPPAS command-line option must appear after these elements.


## Tutorial n°1: Accurate identification of viruses


## Tutorial n°2: Diversity estimation using bacterial 16S rRNAs

This tutorial is an analogue to the tutorial provided on [this page](http://fhcrc.github.io/microbiome-demo/).
1. Open a terminal and create a working directory.
`mkdir RAPPAS_tutorial_1
cd RAPPAS_tutorial_1`
2. Download RAPPAS and the tutorial dataset
`git clone -b master https://github.com/blinard-BIOINFO/RAPPAS.git`
2. Move into the tutorials 1 directory




## Build the RAPPAS database

## Placement of metagenomic reads

## Post-analysis of the result and diversity measures

# Comments on PhyML / PAML


# A non-exhaustive list of software related to phylogenetic placements

## Placement post-analysis 

## Placement visualisation 

## Alternatives to RAPPAS
