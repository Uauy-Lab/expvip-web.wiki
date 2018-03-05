Steps to run expVIP-web locally

    1. Run your machine on a Linux-Distro Operating System *****(the project doesn’t run on windows OS).
    2. *****Make sure you have installed Git, Ruby, Ruby on Rails framework, Nodejs, NPM, MySQL (also its development files - libmysqlclient-dev), MongoDB, Kallisto (optional).
    3. Clone the project using Git to the default repository.
    4. *****Package.json: Remove the ending .0 from the version of the dependency "bio-vis-expression-bar".
    5. *****Run npm install using the terminal to install the JavaScript dependencies.
    6. *****Run bundle install using the terminal to install the gem dependencies.
    7. *****Config/Database.yml: change the following 
database: expvip
username: expvipUSR
password: expvipPWD
    8. *****Run sequenceserver to download the NCBI Blast+ and to create the database using the file Triticum_aestivum.IWGSC2.26.cdna.all.fa.
    9. *****Run the following rake tasks to create the database and tables.
rake db:setup
rake db:migrate
    10. Run the following rake task to load the factors from the file FactorOrder.tsv using rake load_data:factor[{path to FactorOrder.tsv}];
    11. Run the following rake task to load the metadata from the file default_metadata.txt using rake load_data:metadata[{path to default_metadata.txt}].
    12. Run the following rake task to load the gene sets from the file Triticum_aestivum.IWGSC2.26.cdna.all.fa using rake load_data:ensembl_genes[IWGSC2.26,{path to Triticum_aestivum.IWGSC2.26.cdna.all.fa}]
    13. Run the following rake task to load the homology data from the file compara_homolgy.txt using rake load_data:homology_pairs[IWGSC2.26,{path to compara_homolgy.txt}].
    14. *****Start MongoDB service in order to populate the table with data using sudo service mongod start.
    15. Run the following rake task to load the data into MongoDB from the file final_output_tmp.txt using rake load_data:values_mongo[First Run,IWGSC2.26,tmp,final_output_tmp.txt ].
    16. Run the following rake task to load the data into MongoDB from the file final_output_counts.txt using rake load_data:values_mongo[First Run,IWGSC2.26,counts,final_output_counts.txt ].
    17. *****Now run npm start make sure node is in the PATH it maybe misnamed, so create a symbolic link using ln -s /usr/bin/nodejs /usr/bin/node.

