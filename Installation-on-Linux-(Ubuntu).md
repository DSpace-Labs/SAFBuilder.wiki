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
    ./safbuilder.sh
It should return the usage syntax:

> USAGE: BatchProcess /path/to/directory metadatafilename.csv  
> Hint -- directory: Use absolute path and no trailing slashes  
> Hint -- metadatafilename: needs to be in the directory, as do the content files  

### Run the SAFBuilder on the sample data
    ./safbuilder.sh /path/to/SAFBuilder/src/edu/osu/kb/sample_data AAA_batch-metadata.csv

This should then run the SAFBuilder over the included SampleData that came with this package. You can then inspect the SimpleArchiveFormat directory that was created, and that would then be suitable input for batch import to DSpace.