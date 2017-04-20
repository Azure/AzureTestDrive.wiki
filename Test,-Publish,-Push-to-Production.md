Now that all the necessary content has been added, it is time to publish your Azure Test Drive!

[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/publish0.png]]

## Publishing

There are two publishing stages: Staging and Production.
* <b>Staging</b>: A fully functional preview of the test drive launch page on Azure Marketplace. This page is only accessible to Admin users listed in the “Staged Item Viewable To” field.
* <b>Production</b>: The publicly published test drive page. This page is accessible to anyone who navigates to the test drive offer via the Azure Marketplace.

[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/publish1.PNG]]

Before a test drive version is pushed to Production, it must first be pushed to Staging. This ensures that any changes made in the test drive platform will not immediately impact the currently published test drive page.

To push test drive configurations to Staging, select the <b>Push to Staging</b> button. If it fails, any mistakes or missing details will be displayed as notifications, which then need to be corrected. If it succeeds, the status will say <b>Staged</b>.

Note: When pushing to Staging for the first time, it will ask for Azure Subscription IDs to allow. Enter your Azure Subscription ID from the environment configuration, then select the ‘+’ button, then select the “complete” button, to proceed.
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/publish2.PNG]]

Note: After a Test Drive is push to Staging, usually it takes around 10 minutes for the changes to be reflected in the website.

## URLs

The Test Drive URLs that are generated look like this:
* <b>Staging _**[Deprecated]**_</b>:  testdrive.azure.com/#/test-drive/[Publisher Namespace].[Marketing Identifier]-preview
* <b>Production _**[Deprecated]**_</b>: testdrive.azure.com/#/test-drive/[Publisher Namespace].[Marketing Identifier]

Note: the production URL is on your marketplace URL directly, but you can still use the old platform for debugging & testing your staged offer.

Just for a refresher, the Publisher Namespace is found here:
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/publish3.PNG]]

and the Marketing Identifier is found here:
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/publish4.PNG]]

If you do not have access to the staging link please make sure your login to the testdrive portal is the same as the email you gave in the “Staged Item Viewable To” field.

## Previewing
When you are visiting your staging link, it is important that each field you've entered looks good on the website. Specifically checking for spelling/quality of images/functionality. We suggest clicking through all the links and reading all of the text, as well as starting your own test drive. 

Also, since you have your lead management system set up, every time you start a test drive on your staged environment, it will send you a lead to allow for you to test your lead pipeline.

Here are the Publishing Portal field mappings to the website design:
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/publish5.png]]
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/publish6.png]]
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/publish7.png]]
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/publish8.png]]
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/publish9.png]]

Also please be aware that inside your Azure Subscription, these Test Drives are being deployed. 
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/testdrivetags.png]]

It is important to note that you <b>do not delete</b> any test drive instances as they are provisioned for your customers, so the Test Drive service will automatically clean these Resource Groups up after a customer is finished with it. 

Also, please be aware that we provision tags to help you identify whether these labs are from your Preview Instance or your Production Instance. You can shut down your hot Preview Instances if you want by re-staging your offer with hot instances = 0.


## Go Live
Once you feel comfortable with your Staged offering, now it is time to push your offer to production! Please Request Approval to Production on the Publish tab:
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/publish10.png]]

There is a final review process from Microsoft once the offer has been pushed to double check all the entered information. If for some reason the offer gets rejected there will be a notification sent to you explaining what will need to get fixed for the offer to be ready. If the offer gets approved there will also be a notification sent to you saying that it is now live.


***
For more information we highly suggest checking out the [Test Drive Best Practices](https://github.com/Azure/AzureTestDrive/wiki/Test-Drive-Best-Practices), as well as any [FAQs](https://github.com/Azure/AzureTestDrive/wiki/FAQ) or [Troubleshooting](https://github.com/Azure/AzureTestDrive/wiki/Troubleshooting).
