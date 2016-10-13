We will provides leads to you when a user gets an application or requests trial. We can write leads into Salesforce, Dynamics CRM Online or in CSV format in a blob provided by you. 

Choose your appropriate option and then enter the required information as per the instructions given below.

* **Salesforce**
      
            {"objectIdentifier":"value"}
[Click here](https://github.com/Azure/marketplacepublishing-documentation/wiki/Salesforce-Instructions) to get instructions on how to get an objectIdentifier for your Salesforce instance. <br\>

* **Dynamics**
     
 
           {"url":"value","authenticationType":"Office365","userName":"value","password":"value"}
[Click here](https://github.com/Azure/marketplacepublishing-documentation/wiki/Instructions-to-configure-Dynamics-CRM-online-to-get-leads) to get the instructions on how to configure Dynamics CRM Online for getting leads.
<br\>
 
    `Sample value:{"url":"https://domain.crm.dynamics.com","authenticationType":"Office365","userName":"username@domain.onmicrosoft.com","password":"value"}`

* **Blob**
       
           {"connectionString":"value","containerName":"value"}

   [Click here](https://github.com/Azure/marketplacepublishing-documentation/wiki/Instructions-for-setting-up-Azure-storage-account-for-getting-leads-in-CSV) to get the details for generating an Azure blob. 
<br\>

   `Sample value: {"connectionString":"DefaultEndpointsProtocol=https;AccountName=value;AccountKey=value","containerName":"value"}`

* **Marketo**
          
           {"serverId":"Value","munchkinId":"Value","formId":"Value"}

    [Click here](https://github.com/Azure/marketplacepublishing-documentation/wiki/Instructions-for-setting-up-Marketo-Lead-Configuration-to-get-leads) to get the instructions for setting up Marketo Lead Configuration to get leads.

* **Azure Table**
          
           {"connectionString":"DefaultEndpointsProtocol=https;AccountName=Value;AccountKey=Value;"}

   [Click here](https://github.com/Azure/marketplacepublishing-documentation/wiki/Instructions-for-setting-up-Azure-storage-account-for-getting-leads-in-an-Azure-table) to get the instructions for setting up Azure storage account for getting leads in an Azure table.

* **None**<br\>
  Select None if you do not want to avail this feature.