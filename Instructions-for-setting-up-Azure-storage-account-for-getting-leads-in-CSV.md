**Note**: The Blob storage for leads is not recommended as the leads are not shared instantly. We instead recommend using the [Azure Table storage](https://github.com/Azure/AzureTestDrive/wiki/Instructions-for-setting-up-Azure-storage-account-for-getting-leads-in-an-Azure-table) for instant lead sharing.

1.	If you don’t have an Azure account, then click [here](https://azure.microsoft.com/en-us/pricing/free-trial/) to create one.
2.	Once your account is ready, create a storage account. See screenshot below for instructions. 
Click [here](https://azure.microsoft.com/en-us/pricing/details/storage/) to know about storage pricing.
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/blob1.png]]
<br\>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>

On step 4 above:  
•	Provide a name for the storage account. Save this to fill in the connection string later. <br/>
•	Select account kind as “Blob storage”. <br\>
•	Create a new Resource group (you can use an existing recourse group as well, if you have one). <br/>
•	Select “Pin to dashboard”. <br/>
•	Click create. <br/>
3.	You will see the Azure storage that you just created in your Azure dashboard. (https://portal.azure.com) 
<br/>
4.	Click on the storage account and create a new Container. See below. <br/>
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/blob2.png]]
<br\>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/> 

5.Click on the storage account and create a new Container. See below. 
Save the container name to fill it in the connection string later.

[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/blob3.png]]<br\>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>

6.Create connection string as below: <br/>

`{"connectionString":"DefaultEndpointsProtocol=https;AccountName=account name value from step 3;AccountKey=account key value from step 6","containerName":"container name value from step 5"}`

**Sample final connection string**: 

`{"connectionString":"DefaultEndpointsProtocol=https;AccountName=myleadaccount;AccountKey=zJl99IMsGhm+3RyYWQNuViB8V2WWRGcIqnMQ9PAPn0hSOjbOQ8PUHegzQwngWHGD/gJ6tdFhUdUQeJNYoPMUCw==","containerName":"myleadcontainer"}`
