# README #

## Requirements

### Environment
Expvip runs on **Unix-Like** environments (Linux distribution or mac).<br>
**_The project doesn’t run on Windows OS_**
<br>

### Programs
The following must be installed on your environment (minimum requirements):
```
Git
Ruby 2.2
Rails 4.2.1
Nodejs 6.0.0
NPM 3.8.6 || Yarn 1.7.0
MySQL 5.5 (along with its development files - libmysqlclient-dev)
MongoDB 3.4
Kallisto 0.42.3 (optional)
```
Get Kallisto from [here](http://pachterlab.github.io/kallisto/)


### Data
Data required for setting up expvip can be downloaded form [here](http://www.wheat-expression.com/download)

## Setting up expVIP ##
Follow these steps:

### Software code
1. **Clone** the project using **Git** to the default repository. `git clone {SSH/URL}`
2.  Run `npm/yarn install` using the terminal to install the JavaScript dependencies and then run `npm/yarn bundle`.
3.  Run `bundle install` using the terminal to install the gem dependencies.

### Database set up
1.  **Mysql Database**: Set your mysql database with  user and password according to your **Config/Database.yml** file<br>
`database: expvip` <br>
`username: expvipUSR` <br>
`password: expvipPWD` <br><br>
2.  Run the following rake tasks to create the database and tables.<br>
`rake db:setup`<br>
`rake db:migrate`<br><br>
3.  Run `sequenceserver` to install **NCBI Blast+** binaries if not installed and to create the database.<br>
Give the path to the **.fasta** file (e.g. _Triticum_aestivum.IWGSC2.26.cdna.all.fa_ or _IWGSC_v1.1_ALL_20170706_transcripts.fasta_) where you have downloaded it to your machine for creating the database.<br><br>
4.  Run the following rake task to load the factors from the file **FactorOrder.tsv** using `rake load_data:factor[{path-to-FactorOrder.tsv}]`<br><br>
5.  Run the following rake task to load the metadata from the file **default_metadata.txt** using `rake load_data:metadata[{path-to-default_metadata.txt}]`<br><br>
6.  Run the following rake task to load the gene set from the file (e.g. _Triticum_aestivum.IWGSC2.26.cdna.all.fa_) using `rake load_data:ensembl_genes[{gene-set-name},{path-to-The-file-containing-gene-set-data}]`<br><br>
7.  Run the following rake task to load the homology data from the file (_compara_homolgy.txt_) using `rake load_data:homology_pairs[{gene-set-name},{path-to-the-file-containing-homology-data}]`.<br><br>
8.  Start **MongoDB** service in order to populate the table with data.<br>
`sudo service mongod start`<br><br>
9.  Run the following rake task to load the value data into **MongoDB** from the file containing the value data (_final_output_tmp.txt_)<br> using `rake load_data:values_mongo[First Run,{gene-set-name},{tmp/counts},}{path-to-the-file-containing-tmp-or-counts-value-data}]`.<br><br>

## Run expVIP
After you have followed all the mentioned steps. Run the following command `npm/yarn start` and navigate to `localhost:3000` in your browser.

## Important Note
 If any step was wrong or missed or needed to be modified please create an issue on expvip repository on GitHub and explain your proposed changes to the documentation.<br>
