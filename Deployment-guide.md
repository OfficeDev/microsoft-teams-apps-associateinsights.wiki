**Prerequisites**

To begin, you will need:
 
* Power Apps Studio
* SharePoint
* Power BI
* A copy of Associate Insights app package from GitHub repo [here](https://github.com/OfficeDev/microsoft-teams-apps-associateinsights/blob/master/Deployment/AssociateInsights_PowerApp.zip)

## Step 1: Create SharePoint Site from Microsoft Teams

This step is recommended if you want to set up a dedicated team of associates to access the Associate Insight Power App. If you already have a Team with all required members then you can ignore this step. 
	
* Open Teams desktop app or open [https://teams.microsoft.com/go#](https://teams.microsoft.com/go#)
* Click on the **Teams** tab in the left menu bar.
* Click on **Join or create team** and then Click on **Create team** button.

[[/Images/joinorcreateteam.png|Join or create Team]]

*	In the resulting popup, select **Build your team from scratch**..
*	In the popup to select type of the team, select **Private**..
*	Enter the team details such as Team name and description and click **Next** to create the team. 
*	Add any members that you may want to add in your newly created team and then close the popup tab.
*	The team will get created successfully which will also create a SharePoint site of the same name.
*	Enter the SharePoint URL [https://{tenantname}.sharepoint.com/_layouts/15/sharepoint.aspx](https://{tenantname}.sharepoint.com/_layouts/15/sharepoint.aspx)(replace the tenantname with your tenant name) in a browser and login using your SharePoint credentials. Check here and you will be able to see the SharePoint site of the same name under Site section.

## Step 2: Create SharePoint list

*	Search the SharePoint site (if you have followed step 1 then your SharePoint site name will be same as your team name) [https://{tenantname}.sharepoint.com/_layouts/15/sharepoint.aspx](https://{tenantname}.sharepoint.com/_layouts/15/sharepoint.aspx)(replace the tenantname with your tenant name) 
*	Alternatively you can see your Team name under the Site section, click on it to open your SharePoint site.
* Click on + New > List:

[[/Images/createsharepointsitelist.png|Create SharePoint list]]

_Note_: Before getting started on creating SharePoint list, please take a note of below points: 

* SharePoint list name and columns should be named as-is for successful deployment. 
* You will be required to add images while creating the SharePoint list. Please follow below instructions to upload the images: 

   * Upload the images to the Shared Documents (Documents folder) folder in the SharePoint site.
   * Copy the image URL of the image that you just uploaded in Documents which will be like below (for getting URL first click on the name of uploaded image and then click on the View Original button at the top bar): 
	"sharepointsitename"/Shared%20Documents/"uploaded image name with extension". _Example: If the uploaded image name is ‘XYZ.png’ then the image path will be: "sharepointsitename"/Shared%20Documents/XYZ.png_
		
**A. Application configuration list**

*	List name: AppConfigurations
*	Description: SharePoint list to store configurable values used in app screens like titles, labels, logos, etc. 

* SharePoint list by default provides column named “Title”. You are required to modify column setting '	Require that this column contains information:' as 'No'. This is required to allow Power Apps to add/update the SharePoint list values. Please follow below instructions to change column settings: 

   * Click on the Settings icon at the top right of the SharePoint list and click on the List settings:
		
    [[/Images/editsharepointtitlefield-part1.png|Edit SharePoint fields]]

   * Under the “Columns” section, click on the “Title” column under Column (click to edit).
	
    [[/Images/editsharepointtitlefield-part3.png|Edit SharePoint title]]

   * Change the column setting of 'Require that this column contains information:' to 'No'. By default SharePoint list keeps it 'Yes'.

   * Rename the Title column name with the first column name as provided in each SharePoint list structure. In this case, it will be 'LabelName'. 

|	 Name of column|Type|Comment|
|---|---|---|
|  	LabelName|Single line of Text|Unique value for each label (renamed from Title)|
|  	LabelValue|Single line of Text|Values to configure the display UI for the application|
|  	ImageURL|Picture|URL of the uploaded images for logo and background|

*  List values: Label Name should be populated with below values. Label Values can be as per user requirement and Power Apps will display UI based on these values.

|	   Sr. No.|LabelName|LabelValue|ImageURL|
|---|---|---|---|
|	   1.|AppTitle|Title of the App|NA|
|	   2.|AppTitle_BGColor|Background color of the header in hex code|NA|
|	   3.|App_Logo|NA|URL of the logo of the app|
|	   4.|App_BGImage|NA|URL of the background image of the app|
|	   5.|Store_Title|Title text for the Store label|NA|
|	   6.|Sentiment_Title|Title text for the Sentiment label|NA|
|	   7.|CustomerType_Title|Title text for the Customer Type label|NA|
|	   8.|Product_Title|Title text for the Product label|NA|
|	   9.|TopicList_Title|Title text for the Topic label|NA|
|	   10.|Comment_Title|Title text for the Tell us more comment box label|NA|

**_Best Practice_**:
* Please select a light color for ‘AppTitle_BGColor’.
* Do not add any image for App_BGImage.
* Please put asterisk mark before title text of Store label, Sentiment label, Customer Type label, Product label, Topic label and Tell us more comment box label to indicate the mandatory field.

**Note:** The serial number given above in the table is only for pointing label name in the image below:
		
[[/Images/powerapplistvaluespointingout.png|Power App list values]]

**B. Product feedback list**

*	List name: Product Feedback
*	Description: This list is used to capture product feedback provided by the associates. Please ensure to create the list skeleton only and do not add any row values to the list.
	
|     Name of column|Type|Comment|
|---|---|---|
|     Store|Single line of Text|List of stores (renamed from Title)|
|     Customer Type|Single line of Text|Type of customer|
|     Product|Single line of Text|List of products|
|     Topic|Single line of Text|List of topics|
|     Comments|Multiple line of Text|Comments given by user|
|     Sentiment|Single line of Text|Sentiment of the user e.g.: Positive or Concern|

**C. Customer type list**

* List name: Customer Type
* Description: The list is used to populate Customer Type drop-down field.

|   Name of column|Type|Comment|
|---|---|---|
|   CustomerType|Single line of Text|Type of customers (renamed from title)|

**D. Product list**
*	List Name: Product List
*	Description: The list is used to populate Product List drop-down field.
	
|     Name of column|Type|Comment|
|---|---|---|
|     ProductName|Single line of Text|List of the products (renamed from title)|

**E. Store list**
* List Name: Store List
* Description: The list is used to populate Store List drop-down field.
	
|   Name of column|Type|Comment|
|---|---|---|
|   StoreDescription|Single line of Text|List of stores (renamed from title)|

**F. Topic list**
* List Name: Topic List
* Description: The list is used to populate Topic List drop-down field.
		
|   Name of column|Type|Comment|
|---|---|---|
|   TopicName|Single line of Text|List of topics (renamed from title)|
 
## Step 3: Set up Power Apps package

* Download the package from [here](https://github.com/OfficeDev/microsoft-teams-apps-associateinsights/blob/master/Deployment/AssociateInsights_PowerApp.zip) in your device.

* Import the package into the Power Apps environment:

   * Open Power Apps website [(Click here)](https://make.preview.powerapps.com/)
	
   * Select Apps -> Import canvas app as shown below:
		
   [[/Images/importpowerapps-part1.png|Import Power App]]
	
   * Upload the zip package (that you downloaded) via clicking on Upload button.

   * Click on the wrench icon present under ‘Action’ label to changes the name of the app. Change the name of the app and click on save:
		
   [[/Images/importpowerapps-part4.png|Import Power App]]
	
  * Click on import button at bottom and check if imported successfully 
	
  [[/Images/importpowerapps-part6.png|Import Power App]]

  * Click on the ‘Open App’ which is present in the first sentence "Open and test your app in the Power Apps Studio" under heading "Next steps ..." to open the app in edit mode.

  * After the app opens in edit mode, go to data source tab as below:

  [[/Images/configuringapplication-part2.png|Configuring Application]]

  * Remove the existing SharePoint lists (if shown):

  [[/Images/configuringapplication-part3.png|Configuring Application]]

  * Search for SharePoint in the Data sources search box and click on the SharePoint to create connection.
  
  * Enter the URL of created SharePoint site and click on connect.

  [[/Images/configuringapplication-part5.png|Configuring Application]]

  * Choose the SharePoint lists you will need in the app and click on Connect:

  * Save the app by going to File -> Save option:

  * Publish the app and close the app.

**Troubleshooting Guide:** [See Documentation](Troubleshooting)

**Conclusion:** The Associate Insights application is customized and deployed to your work-space. This can be further integrated in Microsoft Teams channel.

**2. Share the Power App and SharePoint Site:** Give access of Associate Insights Power App and SharePoint Site to appropriate users.

*	**Share PowerApp:** Admin needs to share the app to all individuals who will be using the app. For giving access of Associate Insights Power App, please follow below steps:

* Go to Power Apps website. [Click here](https://make.preview.powerapps.com/)

* Click on the Apps from left hand menu bar, select the app which you have imported above in the first point second heading (i.e. "Importing Power Apps package") and click on the three dots.

* After clicking on the three dot you will see more option menu, click on the Share option.	

* Now share the app by searching the name or typing email address then select the user. Check "Send an email invitation to new users" if you want to send email to the user.
	
[[/Images/sharepowerapp-part3.png|Share Power App]]

Here you will have two options i.e. you can make a user as end user of the App or make a user as Co-owner of the App(Optional).
		
**Make End User:**
		
[[/Images/sharepowerapp-part4.png|Share Power App]]
		
**Make Co-owner:**	
		
[[/Images/sharepowerapp-part5.png|Share Power App]]

*	**Share SharePoint site:** Admin also needs to share the SharePoint site to all individuals who will be using the app. For giving access of SharePoint site, please follow below steps:

* Go to SharePoint site that is created above in the first point first heading first step (i.e. "Step 1: Create SharePoint site") and click on Settings icon at top right corner and click on the "Site permission":
				
[[/Images/sharesharepointsite-part1.png|Share SharePoint Site]]

* Click on "Advanced Permissions settings".

* Click on the Grant Members option from top menu bar and search the user name or type the email address of the user to whom you want to share the site.
			
[[/Images/sharesharepointsite-part2.png|Share SharePoint Site]]

**Note:** Once Admin share the app and SharePoint site and User/Co-owner access it for the first time it will ask for Allow/Deny SharePoint data source permission. User/Co-owner should click on "Allow" to use the app.
	
[[/Images/sharesharepointsite-part3.png|Share SharePoint Site]]

**3. Export Teams Package:** Export Teams package to install the app in the Teams's channel. Please follow below step:
				
Open  Power Apps website [Click here](https://make.preview.powerapps.com).  Go to Apps menu in the left menu bar and you will be able to see the app you have imported. Select the imported app, click on Add to Teams and then click on "Download App" to download the app to your local computer (or [Click here](/Package/Associate_Insights_App-Teams_Package.zip) and then click on Download to download zip folder directly):

[[/Images/exportteamspackage.png|Export Teams package]]

**4. Add App to Teams's Channel:** Add the exported package in the Teams to consume by the users. Please follow the below steps:

**Step 1:** Go to Teams -> Apps (in the left menu) -> Upload a Custom App. Select the downloaded zip package from the previous step and click on "Open".
	
[[/Images/addtoteams-part1.png|Add to Teams]]
	
**Step 2:** After you click on Open you can install the app Teams's Channel. After you click on "Add to Teams" one pop-up will open in that you can select the appropriate channel and then click on add:

[[/Images/addtoteams-part2.png|Add to Teams]]

Add app to appropriate channel by searching the channel name:

[[/Images/addtoteams-part3.png|Add to Teams]]

App added to Teams's channel successfully.

**Note for using app in mobile Teams:** Once app added to Teams's channel successfully and end user wants to use it in mobile Teams app then he/she needs go to channel and then click on 3 dots beside the app title and click on Open to open the app in mobile Teams itself.

**Conclusion:** Once the app is opened, AppConfigurations(SharePoint list) will bring all the configurable information i.e. AppLogo, AppTitle, AppHeaderBGColor, AppBGColor, etc and other SharePoint list: Store List, Customer Type, Product List, Topic List will bring values for their respective drop-downs.

**Note: Below steps are the optional for setting up Power BI report.**

If you wish to set up a Power BI report that fetches product feedback data in various tiles and charts with filter option, submitted by the Associate Insights app then only proceed with below steps.

**5. Deployment of Associate Insights Power BI Report:** The purpose of the Power BI dashboard is to see the consolidated, graph representation and filtration of the data. Associate Insights Power BI deployment to your environment consists of following three steps:
	
1. Pre-requisites.

2. Configuring Power BI.

3. Publish to Service.

**1. Pre-requisites:**

* Download Power BI desktop from [Microsoft Store](https://www.microsoft.com/en-us/store/b/home).

* Proceed with these steps only after you have deployed the Associate Insights Power Apps:

**2. Configuring Power BI:**

**Step 1:** Download the Power BI package to your local folder. [Click here](/Package/Associate_Insights_Power_BI.pbix) and then click on "Download" button.

**Step 2:** Open the Power BI file and click on “Edit Queries” from the “Home” menu at the top:	

**Step 3:** That should open up the “Edit Queries” screen like below and click on the “Data Source Settings” from the at top:


[[/Images/powerbidashboardimplementation-part2.png|PowerBI Dashboard]]

**Step 4:** Click on “Change Source” from the modal dialog box:

[[/Images/powerbidashboardimplementation-part3.png|PowerBI Dashboard]]

**Step 5:**  Click on “Change Source” from the modal dialog box then update the SharePoint URL and click on OK and then Close buttons:

[[/Images/powerbidashboardimplementation-part4.png|PowerBI Dashboard]]

**Step 6:**  After you update the SharePoint URL you will see an error for “Edit Credentials”, click on the “Edit Credentials” and choose “Microsoft Account” from the Authentication pop up, select the site from the drop-down “Select which level to apply these settings to” and click “Sign In”:

[[/Images/powerbidashboardimplementation-part5.png|PowerBI Dashboard]]

**Step 7:**  After clicking on "Sign In" it should ideally open up a modal window asking you to select your User ID or enter User ID.

**Step 8:**  Upon selecting your User ID click “Connect”.

**Step 9:**  After clicking connect, you will ideally see an error. This is normal. Select the Queries on the left hand side where there is an error. Under the “Query Settings” pane on the right hand side, delete the steps “Navigation” and “Renamed Columns” (ideally except the source).

[[/Images/powerbidashboardimplementation-part8.png|PowerBI Dashboard]]

**Step 10:**  Now the source should populate with all the lists from the SharePoint site.

[[/Images/powerbidashboardimplementation-part9.png|PowerBI Dashboard]]

**Step 11:**  Select the correct list. If you are fixing the error from “ProductFeedback” query on the left hand Queries window, select “ProductFeedback” list. If you fixing the error on “AppConfigurations” query, select the “AppConfigurations” list. Click on the “Table” against the correct list for the each of the queries.

**Step 12:**  This should bring the “Navigation” and “Renamed Columns” step back and the error should go away and you should see the data in the tables.

[[/Images/powerbidashboardimplementation-part2.png|PowerBI Dashboard]]

**Step 13:**  Once you eliminate errors from both the queries, click “Close and Apply” under the Home menu up at the top. You should see the query change being applied and the report should point to the SharePoint list you created.

[[/Images/powerbidashboardimplementation-part11.png|PowerBI Dashboard]]


**Step 14:**  If still app title shows error icon at top then again go to "Edit Queries" at top menu bar and select the AppConfigurations table then rename the Title column as "Label Name" and click on "Close and Apply" from top menu bar. See below image:

[[/Images/powerbidashboardimplementation-part14.png|PowerBI Dashboard]]


In a similar way if detail table shows error icon then again go to "Edit Queries" at top menu bar and select the "Product Feedback" data table and rename Title column as "Store".

**3. Publish to Service:**

**Step 1:** Click on Publish to publish your Power BI Dashboard:
	
[[/Images/powerbidashboardimplementation-part12.png|PowerBI Dashboard]]


**Step 2:** After click on publish select the appropriate channel in which you want to publish the report. (We recommand to publish it in "My Workspace")

[[/Images/powerbidashboardimplementation-part13.png|PowerBI Dashboard]]


**Conclusion:** The Associate Insights Power BI Dashboard is customized successfully. This can be further integrated in Microsoft Teams channel.

**6. Share Power BI Report:**

**Step 1:** Go to Power BI portal. [Click here](https://msit.powerbi.com/)

**Step 2:** Click on My workspace -> click on the report name that you have published in the previous step -> click on share icon:

[[/Images/sharepowerbireport-part.png|Share PowerBI Dashboard]]


**Step 3:** After clicking on share icon you will see a side window (i.e. Share report) where you can add users by searching their name or email id and click on the share.

**7. Add Power BI Report to Teams's Channel:** Add the Power BI Dashboard to Teams's Channel that we have created in second point(i.e. "2. Deployment of Associate Insights Power BI"). If you have published your Power BI Dashboard in second point second heading fourteenth step (i.e. "Step 14: Click on Publish to publish your Power BI Dashboard") then only follow these steps otherwise first publish Power BI Dashboard:

**Step 1:** Go to the Teams channel in which you want to add the Power BI Dashboard and click on "+" icon from top:
	
[[/Images/addpowerbidashboard-part1.png|Add PowerBI Dashboard to Teams]]

**Step 2:** After click on "+" icon it should open a pop-up, in that pop-up search for Power BI and click on it:
	
[[/Images/addpowerbidashboard-part2.png|Add PowerBI Dashboard to Teams]]

**Step 3:** After you click on the Power BI icon it should open the below pop-up, in that pop-up search for the published Power BI Dashboard name and click on it and save it:
	
[[/Images/addpowerbidashboard-part3.png|Add PowerBI Dashboard to Teams]]

**Step 4:** After saving the tab it will open the Power BI Dashboard in the Teams's channel like below:
	
[[/Images/addpowerbidashboard-part4.png|Add PowerBI Dashboard to Teams]]

**8. Set auto refresh frequency of Power BI report:** You need to set refresh frequency of Power BI report to see the updated data published Power BI report in the Teams channel. Please follow the below steps:

**Step 1:** Go to Power BI portal. [Click here](http://msit.powerbi.com/)

**Step 2:** Now expand My workspace and select published report under Datasets heading and expand Data source credentials and click on "Edit credentials":


[[/Images/powerbirefresh-part1.png|Refresh PowerBI report]]

**Step 3:** After you click on Edit credentials that ideally it should open a sign in window. After signed in successfully expand the Scheduled refresh and press the Off/On toggle button so it will become On then click on "Add another time" to set the refresh frequency as per your choice(Select the Refresh frequency and Time zone as appropriate).

[[/Images/powerbirefresh-part2.png|Refresh PowerBI report]]

**Note:** You can set upto 9 different time for Scheduled refresh considering 30 minutes difference for each.