# Installation on Linux
## Prerequisites
Java is preinstalled in most linux distributions, so you shouldn't need to re-install Java. Also, you don't need Oracle Java, OpenJDK is fine.

### Install Git
    sudo apt-get install git

## Instructions
### Obtain the source code
    git clone git://github.com/peterdietz/SAFBuilder.git
    cd SAFBuilder
### Compile the source code
    ./recompile.sh
### Test that it works
    java -cp classes edu.osu.kb.batch.BatchProcess
It should return the usage syntax:

> USAGE: BatchProcess /path/to/directory metadatafilename.csv  
> Hint -- directory: Use absolute path and no trailing slashes  
> Hint -- metadatafilename: needs to be in the directory, as do the content files  

### Run the SAFBuilder on the sample data
    java -cp classes:javacsv-2.0.jar:commons-io-1.4.jar:xmlwriter-2.2.jar \
        edu.osu.kb.batch.BatchProcess \
        /home/peter/NetBeansProjects/SAFBuilder/src/edu/osu/kb/sample_data \
        AAA_batch-metadata.csv
You have to adjust the previous command to account for your username, and where you downloaded the code to. You would normally write the command on one line, but for neat formatting in wiki, I made it multi-line.