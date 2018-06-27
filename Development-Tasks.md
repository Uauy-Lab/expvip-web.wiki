# All Current Tasks  
* Fix the download links
* Add a login page
<br>

## Currently Working On
* Prepare for release
<br>

## Finished Tasks
* Add the Ternary plot
* Set up the production server with the latest code on the Virtual Machine to be prepared for the release
* Set up the production server on the local machine 
* Setup server for testing
* Fix the scaling of the heatmap
* Fixing the positioning of the + and - icons for the charts
* Fix the scaling of the charts
    * Fix the scaling of the bar char
* Share button for plots 
    * Send by post to the server all the session storage. 
    * Make new table that contains the json object (as blob, search by hash of the blob) and the gene name and species. If the hash is already in the table, don't insert it
    * return a URL with the "gene" and as only parameter the hashed session storage
    * when the URL is used, have a flag in the load page to remove all the session storage and load the session storage. 
        1. Have a url that returns only the json to send it. 
        1. Write the json in the file itself and load it.
* Get the other session storage data and make them when the user enters
* Add some styling to some parts
* Create the session storage when the user enter the site with default values in it.
* Store the selected studies in the session
* Remove the hard-coded selection of studies then link them with the default tasks chosen from the rake task (load_data:default_studies)
* Default studies ```rake 'load_data:default_studies[filename.txt]'```
* Added expression link to the blast results 
    * Added the expression link to the blast result table
    * Added the expression link to the blast result hits
* Added styling to the navigation bar
* Created a download page 
* Project setup documentation