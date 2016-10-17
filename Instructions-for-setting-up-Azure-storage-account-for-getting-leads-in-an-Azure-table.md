1. If you don’t have an Azure account, then click [here](https://azure.microsoft.com/en-us/pricing/free-trial/) to create one. <br/> <br/>
2. Once your Azure account is ready, create a storage account. See screenshot below for instructions. <br/>
Click [here](https://azure.microsoft.com/en-us/pricing/details/storage/) to know about storage pricing. <br/>
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/Azuretable1.png]]
![](https://github.com/Azure/marketplacepublishing-documentation/wiki/images/OfferPublishingGuide/Azuretable1.png)
<img src="https://github.com/Azure/marketplacepublishing-documentation/wiki/images/OfferPublishingGuide/Azuretable1.png"/> <br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>
Save the name of the storage account, this will be used to build the connection string later. <br/><br/>
3. You will see the Azure storage that you just created in your Azure dashboard. (https://portal.azure.com). <br/> <br/>
4. Get the storage account key and save it for creating the connection string. Use instructions below: <br/> 
<img src="https://github.com/Azure/marketplacepublishing-documentation/wiki/images/OfferPublishingGuide/Azuretable2.png"/> <br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/> <br/>
5.	Create connection string as below: <br/> 
`{"connectionString":"DefaultEndpointsProtocol=https;AccountName=Value from step 2;AccountKey=Value from step 4;"}`

  Sample final connection string: <br/>
`{"connectionString":"DefaultEndpointsProtocol=https;AccountName=spzademoaccount;AccountKey=Ld4mIh4DVrsFEaSw21HKbqn05bl5hLVKcw0fJ4DIsa6RuvwlSMZJzQZM312IHersOIMof4DEouEmc0jw=="}`

  Please ensure that you don’t put any spaces before or after the values that you paste to create the connection string. <br/> <br/>
6.	You will see a test lead created in your storage table just after your app is successfully pushed to staging.  <br/> <br/>
7.	You can use [Azure storage explorer](http://azurestorageexplorer.codeplex.com/) (third party app) or any other tool to see the data in your storage table or export the data. <br/>
