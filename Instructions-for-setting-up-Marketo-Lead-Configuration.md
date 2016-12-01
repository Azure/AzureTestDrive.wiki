1. Go to “Design Studio” in Marketo. <br/>
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/marketo1.png]]
<br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/><br/>
2. Click on “New Form” <br/>
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/marketo2.png]]
<br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/><br/>
3. Fill the fields in the New Form pop-up <br/>
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/marketo3.png]]
<br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/><br/>

4. Click on “finish” in the next form. Don’t worry about the formatting or fields. <br/>
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/marketo4.png]]
<br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/><br/>

5. Approve and Close. <br/> <br/>

6. On the next page, go to <br/>
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/marketo5.png]]
<br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/><br/> 

7. You will see text like below in the embed code: 

   ` <script src="//app-ys12.marketo.com/js/forms2/js/forms2.min.js"></script>` <br/>
    `<form id="mktoForm_1179"></form> ` <br/>
    `<script>MktoForms2.loadForm("("//app-ys12.marketo.com", "123-PQR-789", 1179);</script>`

8. Use the values available in the embed code to fill serverId, munchkinId, and formId in the JSON for your marketo instance. <br\> <br/>

  Following will help you determine the Ids from sample data above. <br\>

  serverId = **ys12** <br\>

 munchkinId = **123-PQR-789** <br\>

 formId = **1179** <br\> <br/>

9. Create the JSON as shown below:  <br/>
`{"serverId":"Value","munchkinId":"Value","formId":"Value"}`

 `Sample: {"serverId":"ys12","munchkinId":"123-PQR-789","formId":"1179"}`

  Please ensure there are no spaces in the values you provide. <br/> <br/>
10. After your application is successfully pushed to staging you should see a test lead with GUIDs (Example: 52790e0b-14bf-46b2-85b0-214c6d295d56) in your Marketo. 

To generate your own test leads, try starting your staged test drive with different email accounts. It is important to note that Marketo dedupes the same email, so if you try multiple test drives from the same email account it will only show up as one lead.

## <b>(Recommended)</b> Configure your Marketo Smart Campaign


* Leads are all created and tagged with the same format : "TestDrive-StartTestDrive|productname"
The ideal setup with Marketo is to make a Smart List - http://docs.marketo.com/display/public/DOCS/Create+a+Smart+List and then configure your smart list with either a <b>batch</b> query:
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/marketo9.jpg]]

or a <b>trigger</b> query:
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/marketo6.png]]

* The next step is to schedule and configure the querying to run. Here is an example setup of an active Triggered Campaign Schedule:
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/marketo7.png]]

* Then to view all of your leads you go to "View Campaign Members" : 
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/marketo8.png]]

* If you would like to track a <b>repeat user that has taken a test drive multiple times</b> and change their lead score (or other variable) based on their multiple trials, there is a quick configuration that you can add to your Smart Campaign

1. Set up your Smart List to listen for Data Value Changes in the Lead Source attribute.
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/marketo10.jpg]]

2. Set up your Flow to Change Data Value in the Lead Source attribute.
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/marketo11.jpg]]

There are a variety of ways to configure and tweak with your lead gen system, but to get you started we recommend using this as a base to see your leads.

