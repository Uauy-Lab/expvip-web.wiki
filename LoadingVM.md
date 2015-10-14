# Loading Virtual Machine #

The ```expVIP``` Virtual Machine (VM) allows you to analyse your own RNA-Seq expression experiments locally.  


## Requirements ##

The virtual machine requires:

* [VirtualBox](https://www.virtualbox.org), version 5 or newer.
* 6GB of RAM
* A 64-bit operating system running on an x86_64 architecture. (Intel, AMD)
* 10GB of free space. 


## Default data ##
The default values loaded in the virtual machine are available in this [link](https://www.dropbox.com/sh/n15tpsqj92wfn8u/AABivEEUj4sRd9tG830WnSi4a?dl=0)

You can get a virtual machin with expVIP installed with either the data preloaded or an empty database for your analysis [here](https://www.dropbox.com/sh/73i7ulj1hk6gdpd/AAARGuJDN0MnaZ7iLmMzSSp9a?dl=0)

### Available VMs ###
1. **expVIPNoData.ova** This VM is ready to use, but it has no data on it. You can load a custom meta data. 
1. **expVIPWheatMetadata.ova** This VM contains the wheat metadata, for the initial set of studies. You can add your own study here and export it for DESeq2 or Sleuth
1. **expVIPwithWheatData.ova** This has all the data loaded in the [website](http://www.wheat-expression.com). You can add your own data and compare it with the values of public available experiments. 

## Loading the virtual machine ##

Download the ```ova``` virtual machine and double click it. Virtual Box will open it. Accept the default options. 

If The virtual machine is not loaded, go to the menu ```File``` and click ```Import applience```. Open the ```.ova``` you want to use 


Availabe VMs:
* ```expVIP.ova``` expVIP is installed with an empty database. This VM requires to setup your own samples. 
 

## Setup shared folders ##

To load your custom experiments, you have setup a shared folder with your samples.

* The folder must contain one folder per each experiment. 
* Each experiment folder must be named with the same accession number that you use in your metadata.  (See bellow)
* The samples must be  ```fastq``` or ```fq.gz``` files


1. On the Oracle VM VirtualBox Manager select expVIP and click on the settings button
![alt text](images/Shared_Folder01.png "")
1. Click in ```Shared folders```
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
Select ```expVIP``` from the VM list and press start. 
![alt text](images/StartVM01.png "")


## NOTES ##
[Kallisto](http://pachterlab.github.io/kallisto/about.html) is included in the virtual for convinence. It is free for non-commercial use, but it requires a license for commercial use. The distribution of Kallisto, with the corresponding license is included in ```~/software/``` in the VM.  





