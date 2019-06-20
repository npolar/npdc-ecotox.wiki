# Standards for data input

1) Use "." as decimal separator for numbers.
2) Use Svalbard placenames (check correct spelling) whenever it applies.
3) Write in English unless Norwegian is specifically demanded.
4) Use the following template for titles if possible: <your first letters>_<species abbr 4 letters>_<project acronym>_<start year>_<placename>,
f.ex. "KS_COEI_MILKYS_2019_Kongsfjorden"
5) For additional parameters, please check parameter list and reuse parameter names if possible.
6) Use underscore ("_") to connect words in title and for additional parameters. Use small letters throughout (except placenames and title).
7) Only use additional parameters if you think it is experimental data unlikely to be copied by others. If so, please check the parameter list and reuse parameter names whereever possible.
8) Please create metadata for the dataset. You can do this here: https://data.npolar.no/dataset/ Under links, please include the link for the fieldwork, address similar to https://data.npolar.no/ecotox/fieldwork/<id>/edit f.ex.
https://data.npolar.no/ecotox/fieldwork/3a7ce1ca-cae2-4e0e-a2ec-423e9017a752/edit
9) Please include reference. Although this will have to be added later, it is informative to connect a dataset with publications.
10) Units. The database does not have own columns for units - hence use the following units:

volume - liter
latitude,longitude - decimal degrees
weight - kg
girth - cm?
length - cm?
tarsus - cm?
bill - cm?
bill height - cm?
scull - cm?
wing - cm?
egg length - cm, mm?
egg width - 
blubber thickness back -
tusk volume -
tusk length -
tusk girth -
caudal length -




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