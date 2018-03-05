
1. Run your machine on a **Linux-Distro** Operating System.<br> 
**_The project doesn’t run on windows OS_**.<br><br>


2. Make sure you have installed<br> 
`Git`<br> 
`Ruby 2.2 or newer`<br> 
`Ruby on Rails 4.2.1 or newer`<br> 
`Nodejs 6.0.0 or newer`<br> 
`NPM 3.8.6 or newer`<br> 
`MySQL 5.5 or newer(also its development files - libmysqlclient-dev)`<br> 
`MongoDB 3.4 or newer`<br> 
`Kallisto 0.42.3 or newer(optional)` Get it from [Here](http://pachterlab.github.io/kallisto/)<br><br>


3. **Clone** the project using **Git** to the default repository.<br>
`git clone {SSH URL}`<br><br>


4. **Package.json**: Remove the third digit for the version from the version of the dependency "**bio-vis-expression-bar**".<br>
`"bio-vis-expression-bar": "^0.7"`<br><br>

5. Run `npm install` using the terminal to install the JavaScript dependencies.<br><br>


6. Run `bundle install` using the terminal to install the gem dependencies.<br><br>


7. **Config/Database.yml**: change the following<br> 
`database: expvip` <br>
`username: expvipUSR` <br>
`password: expvipPWD`<br><br>


8. Run sequence server to download the **NCBI Blast+** and to create the database using the file **Triticum_aestivum.IWGSC2.26.cdna.all.fa**.<br>
`sequenceserver` to install NCBI Blast+ binaries if not installed and to create the database.<br>
Give the path to **Triticum_aestivum.IWGSC2.26.cdna.all.fa** where you have downloaded it to your machine for creating the database.<br><br>


9. Run the following rake tasks to create the database and tables.<br>
`rake db:setup`<br>
`rake db:migrate`<br><br>


10. Run the following rake task to load the factors from the file **FactorOrder.tsv** using `rake load_data:factor[{path to FactorOrder.tsv}]`<br><br>


11. Run the following rake task to load the metadata from the file **default_metadata.txt** using `rake load_data:metadata[{path to default_metadata.txt}]`<br><br>


12. Run the following rake task to load the gene sets from the file **Triticum_aestivum.IWGSC2.26.cdna.all.fa** using `rake load_data:ensembl_genes[IWGSC2.26,{path to Triticum_aestivum.IWGSC2.26.cdna.all.fa}]`<br><br>


13. Run the following rake task to load the homology data from the file **compara_homolgy.txt** using `rake load_data:homology_pairs[IWGSC2.26,{path to compara_homolgy.txt}]`.<br><br>


14. Start **MongoDB** service in order to populate the table with data.<br> 
`sudo service mongod start`<br><br>


15. Run the following rake task to load the data into **MongoDB** from the file **final_output_tmp.txt**<br> using `rake load_data:values_mongo[First Run,IWGSC2.26,tmp,final_output_tmp.txt ]`.<br><br>


16. Run the following rake task to load the data into **MongoDB** from the file **final_output_counts.txt**<br> `rake load_data:values_mongo[First Run,IWGSC2.26,counts,final_output_counts.txt ]`.<br><br>


17. Now run `npm start` make sure node is in the **PATH** it maybe misnamed, so create a symbolic link using `ln -s /usr/bin/nodejs /usr/bin/node`.

