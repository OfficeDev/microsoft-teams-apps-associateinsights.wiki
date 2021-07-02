
# Language translations

The applications has been designed to be translated to a language of choice. All the language translations are managed using the colTranslations.xlsx file that can be downloaded from the GitHub repository.

## Understanding translations

### Here is some key information about the translation file

1.  Download and set-up the Associate Insights app.
2.  And open the colTranslations.xlsx file.
3.  The file contains one sheet which in turn constitutes of translation table.
4.  The table is made up of 2 key columns i.e. Locale and IsSupported. PowerApps rely on these columns to decide which language to use.
8.  Rest of the columns are labels that are translated.

####  PowerApp translation formulas

1.  All PowerApps manage translation on App start using the Language() function.

[[/Images/LanguageTranslation1.png|LanguageTranslation1]]

2. Type your locale in between the quotation marks shown in above image.

3.  The excel table data sources are then filtered using the language detected.

[[/Images/LanguageTranslation2.png|LanguageTranslation2]]

#### Updating the translations

Some of the translations might not be accurate, as they have been generated using an automated process. In this case, you can choose to update them. To update:

1.  Download and set-up the Associate Insights app.
2.  And open the colTranslations.xlsx file.
3.  Open the PowerApp where the translation for the label needs to be updated.
4.  Select the component label for which needs to be updated.

[[/Images/LanguageTranslation3.png|LanguageTranslation3]] 

5.  In the image above Label_Store has been selected.
6.  The text property states column name to be updated within the excel file. In this case *Store_Title.
7.  Search for *Store_Title within the colTranslations table in the excel file.
8.  Update the column value for your locale row.

[[/Images/LanguageTranslation4.png|LanguageTranslation4]]  

9.  Save the file.
10.  Switch to the data sources section of the Associate Insights App.
11.  Remove existing colTranslations excel data source.

[[/Images/LanguageTranslation6.png|LanguageTranslation6]] 

12.  In the data source section search for excel and select Import from Excel.

[[/Images/LanguageTranslation7.png|LanguageTranslation7]] 

13.  Browse and select the excel file you modified.
14.  Once selected, you will be asked to select the table to import the data from.
15.  Select colTranslations.
16.  Press Connect.
17.  New Data source appears.

[[/Images/LanguageTranslation8.png|LanguageTranslation8]] 

18.  Switch to Tree View section.
19.  Click Run on Start to run formulas on App Start and load the labels.

[[/Images/LanguageTranslation9.png|LanguageTranslation9]] 

20.  Save and Publish

**Note**

1.  Currently excel data source can read first 100 columns from the excel table.
2.  If your translation table exceeds 100 columns, your powerapp might not be able to read the column value.

## Testing Translations

Once the translations have been configured, you can validate this by configuring browser language or changing app language within Microsoft Teams client application.

#### Changing Browser Language

1.  Open Microsoft teams within Microsoft Edge.
2.  Navigate to Associate Insights App.

[[/Images/LanguageTranslation10.png|LanguageTranslation10]] 

3.  Click on elipisis(…) on the top right corner of the browser and click on Settings.

[[/Images/LanguageTranslation11.png|LanguageTranslation11]] 

4.  Click on Languages on the left-hand side menu.

[[/Images/LanguageTranslation12.png|LanguageTranslation12]] 

5.  Click Add Languages and Select Language of your choice and Click Add.
 
[[/Images/LanguageTranslation13.png|LanguageTranslation13]] 

6.  Once language has been added, click ellipsis(…) next to the Language.
7.  Select Move on the top.

[[/Images/LanguageTranslation14.png|LanguageTranslation14]] 

8.  Once you see the language on top, click ellipsis(…) next to the Language and select the option to make this the default language in the browser
    
9.  Restart the browser. It should now be translated to the selected language.
    
[[/Images/LanguageTranslation15.png|LanguageTranslation15]] 

#### Change Microsoft teams App language

To test app translations within Microsoft Teams client app:

1.  Click on your photo on the top right of the Teams application and click settings.

[[/Images/LanguageTranslation16.png|LanguageTranslation16]]  

2.  Under General Settings, change the App language to language of your choice.
3.  Click Save and Restart.

[[/Images/LanguageTranslation17.png|LanguageTranslation17]] 

4.  The App will load in the language selected.

[[/Images/LanguageTranslation18.png|LanguageTranslation18]] 