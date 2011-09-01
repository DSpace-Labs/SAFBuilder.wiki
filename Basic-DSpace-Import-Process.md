Once you have your data in Simple Archive Format, you can do with it whatever you like. I frequently then import it into DSpace, and here is an example command of how I do that.


    sudo /dspace/bin/dspace import -a 
        -e dietz.72@osu.edu 
        -c 1811/49710 
        -s /home/peterdietz/Desktop/MelanieSeedsBatch/SimpleArchiveFormat/ 
        -m /home/peterdietz/Desktop/MelanieSeedsBatch/seedsbatch1.map


Here's the full syntax of DSpace's ItemImport

    usage: ItemImport
           
     -t,--test          test run - do not actually import items
     -R,--resume        resume a failed import (add only)
     -a,--add           add items to DSpace
     -c,--collection    destination collection(s) Handle or database ID
     -d,--delete        delete items listed in mapfile
     -e,--eperson       email of eperson doing importing
     -h,--help          help
     -m,--mapfile       mapfile items in mapfile
     -n,--notify        if sending submissions through the workflow, send
                        notification emails
     -p,--template      apply template
     -q,--quiet         don't display metadata
     -r,--replace       replace items in mapfile
     -s,--source        source of items (directory)
     -w,--workflow      send submission through collection's workflow
     -z,--zip           name of zip file
    
    adding items:    ItemImport -a -e eperson -c collection -s sourcedir -m mapfile
    
    adding items from zip file:    ItemImport -a -e eperson -c collection -s sourcedir -z filename.zip -m mapfile
    replacing items: ItemImport -r -e eperson -c collection -s sourcedir -m mapfile
    deleting items:  ItemImport -d -e eperson -m mapfile
    If multiple collections are specified, the first collection will be the one that owns the item.
