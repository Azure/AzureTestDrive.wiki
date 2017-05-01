This document provides you with instructions on how to setup your Dynamics CRM Online system so that Microsoft can provide you with sales leads.

**User permissions required for performing the following steps:**
you need to be an admin on your Dynamics CRM Online instance to install a solution and 
you need to be a tenant admin to create a new service account for lead service.

**Installing the solution:** <br/>
1. Download Microsoft Marketplace Lead Writer solution from [here](https://testdriveaccount.blob.core.windows.net/testdrivecon/MicrosoftMarketplacesLeadIntegrationSolution_1_0_0_0_target_CRM_6.1_managed.zip) and save it locally. <br/>
2. Go to Dynamics CRM online settings.  <br/>
(If you don’t see the options like in the image below, then you don’t have the required permissions) <br/>

[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/crmonline1.png]]
<br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>
<br/>
3.	Click on Import, and select the solution that you downloaded in step 1.  <br/>

[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/crmonline2.png]]
<br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>
<br/>
4.	Finish installing the solution. <br/>

**User permissions:** <br/>
We need you to share service account information with us so that we can authorize to write leads into your Dynamics CRM instance. The steps below walk you through how to create the service account and permissions to assign. <br/>
1.	Go to [Microsoft Office 365 Admin Portal](https://go.microsoft.com/fwlink/?LinkId=225975) <br/>
2.	Click on “Admin” tile: <br/>
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/crmonline3.png]]
<br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>
<br/>
3.	Click on “Add a user” <br/>
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/crmonline4.png]]
<br/>

_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>
<br/>
4.	Create a new user for the lead writer service. Please ensure following 
*       Provide a password and uncheck “Make this user change their password when they first sign in”
* 	Select the role to be “User (no administrator access)”
* 	Select product license as shown below. (You will be charged for the license you select; the solution will work with Dynamics CRM Online Basic license as well) <br/>
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/crmonline7.png]]
<br/>

_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>
<br/>

5.Go to Dynamics CRM online go to Settings->Security, and click on <br/>

[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/crmonline5.png]]
<br/>

_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>
<br/>
6.Select the user that you created in Step 4, click on Manage Roles in the top ribbon, and assign the role as shown below: <br/>

[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/crmonline6.png]]
<br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>
<br/>

This role is created by the solution that you imported and has permissions to only write the leads and to know solution version for ensuring compatibility.

For Dynamics 365 8.2, additional permission are required for the Microsoft Marketplace Lead Writer role created by the solution that you imported. While in Security, select Security Roles and find the role for Microsoft Marketplace Lead Writer, choose that role and change the setting for create/read/write for the User Entity UI Settings in the Core Records tab shown below: 
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/crmonline10.png]]
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/crmonline11.png]]

