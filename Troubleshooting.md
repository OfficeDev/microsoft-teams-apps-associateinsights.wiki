# Troubleshooting

Please use the following guide to troubleshoot if there is any error in the app:

**Generic possible issue**: The formula errors identified in the Power Apps even after the configuration and import.

![troubleshootingguide-part1.png](/Wiki/Images/troubleshootingguide-part1.png)

**Reason:** Cannot find the data source.

**Steps to follow:**

* **Step 1:** Identify the list for which the error has occurred. Power Apps Studio will show red color cross mark, need to click on "Edit in the formula bar"

* **Step 2:** Open the related list on SharePoint and click on the list settings option under Gear icon (Settings) seen near the top right of the screen:

* **Step 3:** Compare the document column names with list column names:

	![troubleshootingguide-part3.png](/Wiki/Images/troubleshootingguide-part3.png)


* **Step 4:** If the column names are not matching update the list with the specified column names. The app will not work if the specified column/list names are not exactly same as specified.

* **Step 5:** Refresh the data source connection for the SharePoint list in Power Apps Studio to resolve the issue. Then go to file menu click on Save then publish the app.

**Didn't find your problem here?**

Please, report the issue [here](https://github.com/OfficeDev/microsoft-teams-<<ToDo>>/issues/new)