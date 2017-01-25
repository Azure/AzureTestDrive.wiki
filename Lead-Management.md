The Lead Management for Azure Marketplace or Test Drive will provides leads to you when a user gets an application or requests a trial. We can write leads into a variety of CRM systems or in a simple CSV format in a blob provided by you. 

Choose your appropriate option and then use the required information as per the instructions given below.

* **Azure Table**
          
           {"connectionString":"DefaultEndpointsProtocol=https;AccountName=Value;AccountKey=Value;"}

   [Click here](https://github.com/Azure/AzureTestDrive/wiki/Instructions-for-setting-up-Azure-storage-account-for-getting-leads-in-an-Azure-table) to get the instructions for setting up Azure storage account for getting leads in an Azure table.

* **Salesforce**
      
            {"objectIdentifier":"value"}
[Click here](https://github.com/Azure/AzureTestDrive/wiki/Instructions-for-setting-up-Salesforce-Lead-Configuration) to get instructions on how to get an objectIdentifier for your Salesforce instance. <br\>

* **Dynamics**
     
 
           {"url":"value","authenticationType":"Office365","userName":"value","password":"value"}
[Click here](https://github.com/Azure/AzureTestDrive/wiki/Instructions-to-configure-Dynamics-to-get-leads) to get the instructions on how to configure Dynamics CRM Online for getting leads.
<br\>
 
    `Sample value:{"url":"https://domain.crm.dynamics.com","authenticationType":"Office365","userName":"username@domain.onmicrosoft.com","password":"value"}`

* **Blob CSV** (Recommended to not use: deprecating in regards to Azure Table!)
       
           {"connectionString":"value","containerName":"value"}

   [Click here](https://github.com/Azure/AzureTestDrive/wiki/Instructions-for-setting-up-Azure-storage-account-for-getting-leads-in-CSV) to get the details for generating an Azure blob. 
<br\>

   `Sample value: {"connectionString":"DefaultEndpointsProtocol=https;AccountName=value;AccountKey=value","containerName":"value"}`

* **Marketo**
          
           {"serverId":"Value","munchkinId":"Value","formId":"Value"}

    [Click here](https://github.com/Azure/AzureTestDrive/wiki/Instructions-for-setting-up-Marketo-Lead-Configuration) to get the instructions for setting up Marketo Lead Configuration to get leads.
