# Welcome to the RAPPAS wiki!

You will find here tutorials describing use cases of RAPPAS as well as comments on the different analysis options it provides. All tutorials are valid for a UNIX or MAC operating system. RAPPAS can be installed on Windows systems but you will need to adapt the following commands accordingly.

# Prerequisites

- RAPPAS compilation requires a clean JDK 1.8 javac compiler installation. Java >=1.8 is a compulsory requirement as some operations are based on Lambda expressions.
- Apache Ant is used to facilitate the compilation.

We provide instructions for Debian-based Linux distributions. For compiling Java sources with Apache Ant on other operating systems, please perform analogous operations on your system.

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

Installation of Apache Ant:
```
sudo apt-get install ant
```


# Tutorials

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
