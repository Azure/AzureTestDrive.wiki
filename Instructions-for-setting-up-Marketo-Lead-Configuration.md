1. Go to “Design Studio” in Marketo. <br/>
<img src="https://github.com/Azure/marketplacepublishing-documentation/wiki/images/OfferPublishingGuide/marketo1.png"/> <br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/><br/>
2. Click on “New Form” <br/>
<img src="https://github.com/Azure/marketplacepublishing-documentation/wiki/images/OfferPublishingGuide/marketo2.png"/> <br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/><br/>
3. Fill the fields in the New Form pop-up <br/>
<img src="https://github.com/Azure/marketplacepublishing-documentation/wiki/images/OfferPublishingGuide/marketo3.png"/> <br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/><br/>

4. Click on “finish” in the next form. Don’t worry about the formatting or fields. <br/>
<img src="https://github.com/Azure/marketplacepublishing-documentation/wiki/images/OfferPublishingGuide/marketo4.png"/> <br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/><br/>

5. Approve and Close. <br/> <br/>

6. On the next page, go to <br/>
<img src="https://github.com/Azure/marketplacepublishing-documentation/wiki/images/OfferPublishingGuide/marketo5.png"/> <br/>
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
10. After your application is successfully pushed to staging you should see a test lead with GUIDs (Example: 52790e0b-14bf-46b2-85b0-214c6d295d56) in your Marketo. Seeing this lead confirms that yours leads are setup fine. If you do not see the lead please check if there are any rules preventing us from writing the lead or filtering the leads. If you still face issues, please use Azure table or CSV option. 

