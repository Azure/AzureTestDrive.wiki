
1.	If you don’t have an Azure account, then click [here](https://azure.microsoft.com/en-us/pricing/free-trial/) to create one.
2.	Once your account is ready, create a storage account. See screenshot below for instructions. 
Click [here](https://azure.microsoft.com/en-us/pricing/details/storage/) to know about storage pricing.

<img src="https://github.com/Azure/marketplacepublishing-documentation/wiki/images/OfferPublishingGuide/blob1.png"/> <br\>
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

<img src="https://github.com/Azure/marketplacepublishing-documentation/wiki/images/OfferPublishingGuide/blob2.png"/> <br\>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/> 

5.Click on the storage account and create a new Container. See below. 
Save the container name to fill it in the connection string later.

<img src="https://github.com/Azure/marketplacepublishing-documentation/wiki/images/OfferPublishingGuide/blob3.png"/> <br\>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>

6.Create connection string as below: <br/>

`{"connectionString":"DefaultEndpointsProtocol=https;AccountName=account name value from step 3;AccountKey=account key value from step 6","containerName":"container name value from step 5"}`

**Sample final connection string**: 

`{"connectionString":"DefaultEndpointsProtocol=https;AccountName=spzaleadaccount;AccountKey=zJl99IMsGhm+3RyYWQNuViB8V2WWRGcIqnMQ9PAPn0hSOjbOQ8PUHegzQwngWHGD/gJ6tdFhUdUQeJNYoPMUCw==","containerName":"spzaleadcontainer"}`
