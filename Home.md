# How to fill in the ecotox database

1) Find your list of fields variables. Go to https://data.npolar.no/ecotox and choose "template" in the upper left corner.
Name the template: 

   \<your initials>\_\<species>\_\<project name or description> 

   Use underscore to separate words f.ex. KS_GLGU_SEATRACK_2019_Kongsfjorden

   Create a new template based on the variables needed. Check off the parameters in the list of predefined variables first. Save the result and check that select alternatives for your selected fields are included. See image below.

   ![Go through previously created additional fields](https://github.com/npolar/npdc-ecotox/blob/master/docs/img/wiki-ecotox1.jpg)

    Also, for parameters placename, latitude and longitude it is possible to use autocomplete from Svalbard placenames if selected.

   At the bottom of the page is the additional variables others have chosen. Please go through the list and use the same variable names if you need them. If a variable name occur often in excel sheets, the technical staff should be contacted to include it in the list of predefined variables. 

   ![Control select alternatives](https://github.com/npolar/npdc-ecotox/blob/master/docs/img/wiki-ecotox-additional%20fields.jpg)

   Finally add your own additional variables as needed. 

2) Register the dataset at https://data.npolar.no/dataset if not already described.  Describe the variables here if not self explanatory.

3) Mostly cruise-based fieldwork: Fill in expedition information (parent of dataset) in https://data.npolar.no/expedition to combine your data with other researcher's data taken at the same time and place. 


# How to get data back

1) At the moment the ecotox database is closed so you need to ask technically responsible for your data.

2) In the future: Go to http://api-test.data.npolar.no/ecotox/fieldwork/?q=  Drill in on the data you need, f.ex. those connected with your template id number and select "csv" to get a full listing. Copy the data and import to excel.