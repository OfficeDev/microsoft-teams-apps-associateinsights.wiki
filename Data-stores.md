# Data Stores

The app uses the following data stores:

**SharePoint Lists:**

Associate Insights app leverages SharePoint list to store product feedback and app configuration details. Below are the six SharePoint lists used in app:

**A. App configurations list**

*	List Name: AppConfigurations
*	Description: The list stores the configurable user interface elements shown in application like title, background color, etc.

*	List Structure:
	 
	|  Name of column|Type|Comment|
	|---|---|---|
	|  LabelName|Single line of Text|Unique value for each label|
	|  LabelValue|Single line of Text|Values to configure the display UI for the application|
	|  ImageURL|Picture|Url of the uploaded images for logo and background|

*	List Values: Label Name should be populated with below values. Label Values can be as per user requirement and Power Apps will display UI basing on these values.

	|  Sr. No.|Label Name|Label Value|ImageURL|
	|---|---|---|---|
	|  1.|AppTitle|Title of the app|NA|
	|  2.|AppTitle_BGColor|Background color of the header in hex code|NA|
	|  3.|App_Logo|NA|Url of the logo of the app|
	|  4.|App_BGImage|NA|URL for the background image of the app|
	|  5.|Store_Title|Title text for the Store label|NA|
	|  6.|Sentiment_Title|Title text for the Sentiment label|NA|
	|  7.|CustomerType_Title|Title text for the Customer Type label|NA|
	|  8.|Product_Title|Title text for the Product label|NA|
	|  9.|TopicList_Title|Title text for the Topic label|NA|
	|  10.|Comment_Title|Title text for the Tell us more comment box label|NA|

	**Note:** The serial number given above in the table is only for pointing label name in the image below:

	![powerapplistvaluespointingout.png](/Wiki/Images/powerapplistvaluespointingout.png)

**B. Product feedback list**

*	List Name: Product Feedback
*	Description: This list is used to capture product feedback from the app. Please ensure to create the list skeleton only and do not add any row values to the list.
 
	|  Name of column|Type|Comment|
	|---|---|---|
	|  Store|Single line of Text|List of stores|
	|  Customer Type|Single line of Text|Type of customer|
	|  Product|Single line of Text|List of products|
	|  Topic|Single line of Text|List of topics|
	|  Comments|Multiple line of Text|Comments given by user|
	|  Sentiment|Single line of Text|Sentiment of the user e.g.: Positive or Concern|

**C. Customer type list**

*	List Name: Customer Type
*	Description: The list is used to populate Customer Type drop-down field.

	|  Name of column|Type|Comment|
	|---|---|---|
	|  CustomerType|Single line of text|Type of customers|

**D. Product list**

*	List Name: Product List
*	Description: The list is used to populate Product List drop-down field.

	|  Name of column|Type|Comment|
	|---|---|---|
	|  ProductName|Single line of text|List of the products|

**E. Store list**

*	List Name: Store List
*	Description: The list is used to populate Store List drop-down field.

	|  Name of column|Type|Comment|
	|---|---|---|
	|  Store Description|Single line of text|List of stores|

**F. Topic list**

*	List Name: Topic List
*	Description: The list is used to populate Topic List drop-down field.

	|  Name of column|Type|Comment|
	|---|---|---|
	|  Topic|Single line of text|List of topics|