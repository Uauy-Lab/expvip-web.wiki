# Loading data to VM #

The ```expVIP``` Virtual Machine (VM) allows you to analyse your own RNA-Seq expression experiments locally.  


## Requirements ##

The virtual machine requires:

* [VirtualBox](https://www.virtualbox.org), version 5 or newer.
* 6GB of RAM
* A 64-bit operating system running on an x86_64 architecture. (Intel, AMD)
# 10GB of free space. 


## Loading the virtual machine ##

TODO: Document when we clone the image before loading the data. 

## Setup shared folders ##

To load your custom experiments, you have setup a shared folder with your samples.

* The folder must contain one folder per each experiment. 
* Each experiment folder must be named with the same accession number that you use in your metadata.  (See bellow)
* The samples must be  ```fastq``` or ```fq.gz``` files


1. On the Oracle VM VirtualBox Manager select expVIP and click on the settings button
![alt text](images/Shared_Folder01.png "")
1. Click in ```Shered folders```
![alt text](images/Shared_Folder02.png "")
1. Add a new folder 
![alt text](images/Shared_Folder03.png "")
1. Search the ```Folder path``` with the experiments and the files with the metadata
![alt text](images/Shared_Folder04.png "")
![alt text](images/Shared_Folder05.png "")
1. Select the folder
![alt text](images/Shared_Folder06.png "")
1. Make sure that the ```Auto-mount``` option is selected. 
![alt text](images/Shared_Folder07.png "")
1. Accept the settings
![alt text](images/Shared_Folder08.png "")


## Starting the virtual machine ##
Select exp


## Loading the custom metadata ##

##Starting the expVIP web server ##





