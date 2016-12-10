Each Test Drive taken by a customer is a potential lead for your business. In the Publishing Portal it is necessary to connect your Lead Management system in order to get these leads and follow up with them.

[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/leads1.png]]

<b>Please follow these directions to [Pick the Lead Management System which you want to use to get leads](https://github.com/Azure/AzureTestDrive/wiki/Lead-Management).</b>

After you have configure your lead system in the Publishing Portal and have push your Test Drive to Staging or Production, you can test your leads by going to the Test Drive website and clicking "Start Free Test Drive" in your Test Drive. The lead should make it to the lead system that you configured within a few minutes (With the exception of the "Azure Blob CSV" mechanism, where leads are batched and sent into a CSV in a daily basis).

Each lead passed will contain the following information:

1. ProductId - publishing-portal_dev-center-account_publisher-namespace.publishing-portal_test-drive_marketing_identifier

2. CustomerInfo - {"FirstName":"user's first name","LastName":"user's last name","Email":"user's e-mail","Phone":"user's phone number","Country":"user's country","Company":"user's company","Title":"user's title"}

3. LeadSource - TestDrive-StartTestDrive|publishing-portal_test-drive_marketing_identifier

4. ActionCode - StartTestDrive

5. PublisherDisplayName - publishing-portal_dev-center-account_publisher-short_name

6. OfferDisplayName - publishing-portal_test-drive_marketing_identifier

7. Description - Started Test Drive at timestamp


***
Now next is to [build your test drive deployment package](https://github.com/Azure/AzureTestDrive/wiki/Authoring-Test-Drives). And then the rest of the Publishing Portal fields are [configured here](https://github.com/Azure/AzureTestDrive/wiki/Configure-your-Test-Drive). 