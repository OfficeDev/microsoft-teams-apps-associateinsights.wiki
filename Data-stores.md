The app uses the following data stores:

**SharePoint Lists:**

Associate Insights app leverages SharePoint list to store product feedback and app configuration details. Below are the six SharePoint lists used in app:

Let's get started on creating the SharePoint lists: 

### 1. AppConfigurations

SharePoint list to store configurable values used in app screens like title, label, logo, etc. 

* List name: **AppConfigurations**

|	 Name of column|Type|Comment|
|---|---|---|
|  	Title|Single line of Text|Unique value for each label|
|  	LabelValue|Single line of Text|Values to configure the display UI for the application|
|  	ImageURL|Picture|URL of the uploaded images for logo and background|

*  List values:
   * Once the columns are created, please select + New to add entries in SharePoint list 
   * Use the same name under Title column as provided
   * Not applicable columns should be kept as blank
  
|	   Sr. No.|Title|LabelValue|ImageURL|
|---|---|---|---|
|	   1.|AppTitle|Title of the App (e.g. Fabrikam Electronics) |Not applicable|
|	   2.|AppTitle_BGColor|Background color of the header in hex code(e.g. #FFFFFF)|Not applicable|
|	   3.|App_Logo|Not applicable|URL of the logo of the app (e.g. https://fabrikam.sharepoint.com/fabrikam.png)|
|	   4.|App_BGImage|Not applicable|URL of the background image of the app (optional)|
|	   5.|Store_Title|Title text for the Store label (e.g. *Store)|Not applicable|
|	   6.|Sentiment_Title|Title text for the Sentiment label (e.g. *Sentiment)|Not applicable|
|	   7.|CustomerType_Title|Title text for the Customer Type label (e.g. *Customer category)|Not applicable|
|	   8.|Product_Title|Title text for the Product label (e.g. *Products)|Not applicable|
|	   9.|TopicList_Title|Title text for the Topic label (e.g. *Topics)|Not applicable|
|	   10.|Comment_Title|Title text for the Tell us more comment box label(e.g. *Tell us more)|Not applicable|

**_Best Practices_**:
* Please select a light color for ‘AppTitle_BGColor’.
* We recommend to not add any image for App_BGImage for the best user experience.
* Please add an asterisk mark before each field label to indicate mandatory fields. By default, all fields are mandatory.

**Note:** The serial number in above table refers each Title values:
		
[[/Images/powerapplistvaluespointingout.png|Power App list values]]

### 2. Product Feedback SharePoint list

Stores the feedback values provided by users. 

*	List name: **Product Feedback**

|     Name of column|Type|Comment|
|---|---|---|
|     Title|Single line of Text|Name of selected store|
|     Customer Type|Single line of Text|Type of customer|
|     Product|Single line of Text|Name of selected product|
|     Topic|Single line of Text|Name of selected topic|
|     Comments|Multiple line of Text|User comments (max 250 characters)|
|     Sentiment|Single line of Text|Sentiment of the user i.e. Positive or Concern|

### 3. Customer Type SharePoint list
 
Stores value to be used in customer type drop-down field

* List name: **Customer Type**

|   Name of column|Type|Comment|
|---|---|---|
|   Title|Single line of Text|Customer type (e.g. Consumer)|

*  List values:
   * Once the column is created, please select + New to add entries in SharePoint list. 

### 4. Product SharePoint list

Stores value to be used in product drop-down field.

*	List name: **Product List**
	
|     Name of column|Type|Comment|
|---|---|---|
|     Title|Single line of Text|Product name (e.g. Fabrikam MP3 player)|

*  List values:
   * Once the column is created, please select + New to add entries in SharePoint list. 

### 5. Store SharePoint list

Stores values to be used in store drop-down field.

* List Name: **Store List**
	
|   Name of column|Type|Comment|
|---|---|---|
|   Title|Single line of Text|Store name (e.g. Fabrikam Crossroads)|

*  List values:
   * Once the column is created, please select + New to add entries in SharePoint list. 

### 6. Topic SharePoint list

Stores values to be used in topic drop-down field.

* List Name: Topic List
	
|   Name of column|Type|Comment|
|---|---|---|
|   Title|Single line of Text|Topic name (e.g. Product availability)|