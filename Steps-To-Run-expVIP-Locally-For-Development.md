1. Run your machine on a **Unix-Like** Operating System.<br> 
**_The project doesn’t run on Windows OS_**.<br><br>


2. Make sure you have installed<br> 
`Git`<br> 
`Ruby 2.2/higher`<br> 
`Ruby on Rails 4.2.1/higher`<br> 
`Nodejs 6.0.0/higher`<br> 
`NPM 3.8.6/higher | or Yarn 1.7.0/higher`<br> 
`MySQL 5.5/higher(also its development files - libmysqlclient-dev)`<br> 
`MongoDB 3.4/higher`<br> 
`Kallisto 0.42.3/higher(optional)` Get it from [Here](http://pachterlab.github.io/kallisto/)<br><br>


3. **Clone** the project using **Git** to the default repository.<br>
`git clone {SSH/URL}`<br><br>


4. **Package.json**: Make sure the release version or github repository pointed for "**bio-vis-expression-bar**" dependency is correct.<br>
e.g. `"bio-vis-expression-bar": "^0.8"`<br><br>

5. Run `npm/yarn install` using the terminal to install the JavaScript dependencies and then run `npm/yarn bundle`.<br><br>


6. Run `bundle install` using the terminal to install the gem dependencies.<br><br>


7. **Mysql Database**: Set your mysql database user and password according to your **Config/Database.yml** file<br> 
`database: expvip` <br>
`username: expvipUSR` <br>
`password: expvipPWD`<br><br>


8. Run `sequenceserver` to install **NCBI Blast+** binaries if not installed and to create the database.<br>
Give the path to the **.fasta** file (e.g. _Triticum_aestivum.IWGSC2.26.cdna.all.fa_ or _IWGSC_v1.1_ALL_20170706_transcripts.fasta_) where you have downloaded it to your machine for creating the database.<br><br>


9. Run the following rake tasks to create the database and tables.<br>
`rake db:setup`<br>
`rake db:migrate`<br><br>


10. Run the following rake task to load the factors from the file **FactorOrder.tsv** using `rake load_data:factor[{path-to-FactorOrder.tsv}]`<br><br>


11. Run the following rake task to load the metadata from the file **default_metadata.txt** using `rake load_data:metadata[{path-to-default_metadata.txt}]`<br><br>


12. Run the following rake task to load the gene set from the file (e.g. _Triticum_aestivum.IWGSC2.26.cdna.all.fa_) using `rake load_data:ensembl_genes[{gene-set-name},{path-to-The-file-containing-gene-set-data}]`<br><br>


13. Run the following rake task to load the homology data from the file (_compara_homolgy.txt_) using `rake load_data:homology_pairs[{gene-set-name},{path-to-the-file-containing-homology-data}]`.<br><br>


14. Start **MongoDB** service in order to populate the table with data.<br> 
`sudo service mongod start`<br><br>


15. Run the following rake task to load the value data into **MongoDB** from the file containing the value data (_final_output_tmp.txt_)<br> using `rake load_data:values_mongo[First Run,{gene-set-name},{tmp/counts},}{path-to-the-file-containing-tmp-or-counts-value-data}]`.<br><br>

16. Now run `npm/yarn start`.

*Note*: If any step was wrong or missed or needed to be modified please update this document so it would be more comprehensive.