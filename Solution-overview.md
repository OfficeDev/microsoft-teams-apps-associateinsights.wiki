# Solution overview

**Power App**

Associate Insights app is a Power App which is designed and implemented using Power Apps platform. The app is using SharePoint connector. Power Apps package contains the manifest JSON file along with configuration files which includes .msapp file. Once the app is opened it will ask your consent for allowing/denying the SharePoint connection, click on Allow then AppConfigurations list(SharePoint list) will bring all the configurable information i.e. AppLogo, AppTitle, AppHeaderBGColor, AppBGImage, etc and other lists like Store List, Customer Type, Product List, Topic List will bring values for their respective drop-downs from SharePoint. 

**Connectors**

Power Apps has connectors to various Microsoft-based and third-party applications, currently this application uses only SharePoint connector.

**Data Storage**

* This application uses SharePoint list to store product feedback data and other configurable settings like display names for fields, drop-down data values etc.