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

## Via mapview

## Via the API (R language)
```rlang
#First we fetch the files from the API:
> library(httr)
> fieldwork_json <- GET("https://api.npolar.no/ecotox/fieldwork/?q=&filter-files.filename=polarmake_jan_ove_2008_lipid_pops.xls&format=json")
> lab_json <- GET("https://api.npolar.no/lab/ecotox/?q=&filter-files.filename=Polarmake_Jan_Ove_2008_lipid_POPs.xls&format=json")

#Convert to json
> fieldwork_list <- (content(fieldwork_json))
> lab_list <- (content(lab_json))

#Go down some levels in the list structure
#Result is one long column only with all entries applied.
> fieldwork = fieldwork_list[['feed']][['entries']]
> lab = lab_list[['feed']][['entries']]

#Now we have two lists. We wish to convert them to data frames.
> fieldwork_df <- data.frame(matrix(unlist(fieldwork), nrow=length(fieldwork),byrow=T), stringsAsFactors=FALSE)
> lab_df <- data.frame(matrix(unlist(lab), nrow=length(lab),byrow=T), stringsAsFactors=FALSE)

#What binds the two files together is the field "database_sample_id_base". let's call it "id".
#We set both data frames columns to the same name before merging
> names(fieldwork_df)[8] <- "id"
> names(lab_df)[4] <- "id"

#Work on lab form (analytes) Remove unnecessary columns (i.e. col X1,X2 etc -preferably, keep only three columns before pivoting (x-axis,Y-axis and table values)
> lab_df_col = subset (lab_df, select = -c(X1,X2,X3,X5,X7,X8,X9,X10,X11,X12,X13,X14,X16,X17,X18,X19,X20,X21,X22,X23,X24,X25,X26,X27,X28,X29,X30,X31,X32))

#We need to reshape the lab table so that we can get all values back into an excel sheet.
#We want a table with analytes on the x-axis and fieldwork-id on the y-axis.Analyte values
#should be listed underneath each analyte.
> library(tidyr)
> new_lab <- lab_df_col %>% pivot_wider(names_from = X15, values_from = X6)

#Now the analytes are well reshaped. 
#Lets merge the two datasets.
#OUTER JOIN - also include all entries with no match.
> merged = merge(fieldwork_df, new_lab, all=TRUE) 

#Finally, create the excel sheet - file named "file.xslx"
> library(xlsx)
> write.xlsx(merged, 'file.xlsx', sheetName = "Sheet1", col.names = TRUE, row.names = TRUE, append = FALSE)

#The file can be found in your working directory, if uncertain use
> getwd()

```
