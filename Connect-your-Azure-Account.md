Before going any further in creating your Test Drive offer, it is important to verify that your Azure Subscription and Service Principal are up to date.

   * <b>Azure Subscription</b> - grants you access to Azure services and the Azure Management Portal. The subscription is where resource usage is reported and services are billed.
   * <b>Service Principal</b> - an Active Directory Application that the test drive platform uses to access your Azure Subscription and deploy your test drive. You can follow directions on how to create one [from this blog](http://blog.davidebbo.com/2014/12/azure-service-principal.html). 

       [Note: <b>Stop!</b> It is important that you have an Azure Subscription and a Service Principal before you proceed any further as it is needed in the next few fields]

## Add Azure Accounts to the Publishing Portal
If you are not on your Test Drive offer on the Publishing Portal, please navigate to the tab to enter in the required account details:

[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/connect0.png]]

In the next few sections we will set up all the required Test Drive fields, but first let us plug in your Azure Accounts in Environment Configuration:

[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/connect1.png]]

 * <b>Azure Subscription ID</b> – Enter the Azure Subscription ID here for the Azure Subscription the test drive will deploy in. You can find this by logging in to your Azure portal and navigating to “Subscriptions” from the left-side menu.
 [[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/connect2.png]]
    
    (Example: “a83645ac-1234-5ab6-6789-1h234g764ghty”)

 * <b>Service Principal Tenant ID</b> – Enter the Tenant ID value from your Service Principal Active Directory Application here. To get this Tenant ID from your Service Principal you can navigate in your Active Directory Application under "View Endpoints" and grab the GUID from URLS in the endpoints.
      
   [[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/connect3.png]] 
   [[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/connect4.png]]
       
   The full URL would look something like this:
        https://login.microsoftonline.com/{TenantID}/oauth2/authorize
    (Example: “ab12cde3-f45g-6hi7-89jk-10m6nopqrs11”)

 * <b>Service Principal Object ID</b> – Enter the Client ID value from your Service Principal Active Directory Application here. This is also referred to as your Service Principal Username. It is located in the "Configure" tab of your Active Directory Application.
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/connect5.png]]

    (Example: “ab12cde3-f45g-6hi7-89jk-10m6nopqrs11”)

 * <b>Service Principal Shared Key</b> – Enter the Authentication Key from your Service Principal Active Directory Application here. This is also referred to as your Service Principal Password. It is located in the "Keys" section of your Active Directory Application. <b>Please make sure to have your Service Principal key set to "Never Expire"</b>
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/spkey.png]]

[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/connect6.PNG]][[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/connect7.PNG]][[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/connect8.PNG]]

    (Example: “ABcde1fgHIjKLmn23oP4qRST5uVWxYz6A7bcDEfGHIj=”)

 * <b>Staged Item Viewable to</b> – This field lists the email IDs of users who are allowed to access/view the Staged/Preview version of the test drive. These are the ADMINS of your test drive and will be the people you want testing your offer before it goes to production.

    We recommend using email IDs that are Microsoft Accounts (Live ID). The syntax to enter into this field is:      “MicrosoftAccount;;email@partner.com”.
    (Example: “MicrosoftAccount;;admin@partner.com,MicrosoftAccount;;user1@partner.com”)

Now that these fields are entered, next is to implement your [marketing details for your offer](https://github.com/Azure/AzureTestDrive/wiki/Add-Marketing-to-your-Offer).