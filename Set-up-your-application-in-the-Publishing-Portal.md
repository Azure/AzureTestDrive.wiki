_[Home](https://github.com/Azure/marketplacepublishing-documentation/wiki) > Set up your application in the Publishing portal_

> **Note:**  _Ensure that you are ready with the artifact which you are going to upload before you proceed with setting up your application in the Publishing portal_.

###Step 1</b>: Sign in to [Publishing Portal](https://publish.windowsazure.com/) 

  If you are a new user and signing in to the Publishing portal for the first time, then you should sign in with the same email id with which your Dev Center account was registered.In this way your Dev Center account and Publishing portal account will be linked with each other. <br\>
If you are added as a co-admin in the Publishing portal, then you can sign in with your co-admin account.

> **Tip:**  _You can refer to [this link](https://github.com/Azure/marketplacepublishing-documentation/wiki/Add-a-co-admin-in-the-Publishing-portal) for guidance on adding a co-admin in the publishing portal_.

###Step 2: Create an application 
In this step we are going to walk you through the steps of an application creation. An application is the complete package which is finally published in the marketplace. An application contains your solution, plan information and marketing metadata(e.g.application description, logos, sample images, links, legal information). Let's get started with the application creation steps.
###2.1 Add an application
* After login, you will land at the Home page as shown in the screenshot below. From the left hand side panel click on the solution which you want to publish. 

> **Note**: _We are actively working on improving the experience. For now we would request you to use the left navigation pane to create your application._
<br\>

<img src="images/OfferPublishingGuide/homepage.PNG"/>

_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/> 


* After that enter an application title and click on the button "CREATE A NEW _your solution type_".

<img src="images/OfferPublishingGuide/CreateDynamicCRMoffernew.png"/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/> 



###2.2 Enter your company details

> **Note:** _This step is a one-time activity. Hence if you already have an application under the same admin account and have already completed this step then you can move on to the next step [2.3 Fill information about your application](https://github.com/Azure/marketplacepublishing-documentation/wiki/Set-up-your-application-in-the-Publishing-portal#23-fill-information-about-your-application)_

* Click on the "WALKTHROUGH" tab on the left hand side panel.<br\>
* Under "Register Your Company", click on the link **Tell us about your Company**

<img src="images/OfferPublishingGuide/WalkThroughnew.png"/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/> 



* Enter the company profile (Short Name and your Company Website URL).
* Set a Publisher Namespace. (Use a concise string representing your company name).

>**Note:** _The publisher identifier cannot be changed once an app is staged or live. Hence carefully select a publisher identifier._

* Select the option "NO" for the CS(Cloud Solution Providers) Reseller Incentive.This isn't an available option for *Marketplace.
* Save the changes by clicking on the save button on the top right-hand side of the page.

> **Note:** _You will find the status of your Dev Center account under the "Dev Center Account Status" section of this page._

**Please see the table below to know which content under this section will be displayed in the marketplace**
<table>
  <thead>
    <tr>
      <th><sub>Section</sub></th><th><sub>Field</sub></th><th><sub>Will it get displayed in the marketplace?</sub></th>
      <th><sub>How will it get displayed in the marketplace?</sub></th>
    </tr>
  </thead>
  <tbody>
<tr><td rowspan="2"><sub>Company Profile</sub></td>
<td><sub>Short name</sub></td>
<td><sub>Yes</sub></td>
<td><sub><a href="https://github.com/Azure/marketplacepublishing-documentation/wiki/How-does-the-marketing-content-get-displayed-in-the-Marketplace%3F#3-app-page">See second image under section 3 in this link</a></sub></td></tr>
<tr><td><sub>Website</sub></td>
<td><sub>No</sub></td><td></td></tr>
<tr><td><sub>Publisher Namespace</sub></td>
<td><sub>Namespace</sub></td>
<td><sub>No</sub></td>
<td></td></tr>
</tbody>
</table>

<br/>

<img src="images/OfferPublishingGuide/CompanyProfilenew.png"/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/> 


###2.3 Fill information about your application
* Click on your application type (under the WALKTHROUGH tab) from the left hand side panel.<br\>
* Enter an app identifier in the OFFER IDENTIFIER textbox. Choose a short, URL-friendly identifier for your app. This identifier will be used in the system and in reports to identify this app. This value cannot be changed after your app has been pushed to staging. App identifiers can only contain lower-case characters, numbers, - and _.

> **Note:** _The app identifier cannot be changed once the app is staged or live. Hence carefully select an app identifier._

* For entering app related metadata refer to the next Section 2.3.1
* For entering marketplace related metadata refer to the [Section 2.3.2](https://github.com/Azure/marketplacepublishing-documentation/wiki/Prepare-the-Marketplace-related-metadata-for-your-application)<br\>
<br\>
<img src="images/OfferPublishingGuide/genericsolution2.PNG"/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/> 

<br\>
**2.3.1 App related metadata** <br/>
From the list given below,select your application type and enter the details as mentioned in the below links.
<br\>
* [PowerBI publishing metadata](https://github.com/Azure/marketplacepublishing-documentation/wiki/Prepare-the-publishing-related-metadata-for-PowerBI)
<br\>
* [Dynamics AX publishing metadata](https://github.com/Azure/marketplacepublishing-documentation/wiki/Prepare-publishing-related-metadata-for-Microsoft-Dynamics-AX)
* [Dynamics CRM metadata](https://github.com/Azure/marketplacepublishing-documentation/wiki/Prepare-the-publishing-related-metadata-for-Dynamics-CRM)
* [Dynamics NAV publishing metadata](https://github.com/Azure/marketplacepublishing-documentation/wiki/Prepare-the-publishing-related-metadata-for-Dynamics-NAV)
<br\>
* [Project Madeira publishing metadata](https://github.com/Azure/marketplacepublishing-documentation/wiki/Prepare-the-publishing-related-metadata-for-Project-Madeira)



**2.3.2 Marketplace related metadata** <br/>
Enter the Marketplace related metadata as per the instructions in the link <br\>[Prepare the Marketplace related metadata for your application](https://github.com/Azure/marketplacepublishing-documentation/wiki/Prepare-the-Marketplace-related-metadata-for-your-application)

###2.4 Create a new plan

> **Note:** _The plan feature is not yet available. However, this step is required to push the application to staging or production_. 

* Navigate to the "PLANS" tab from the left hand side panel.
<br\>
* Click on the button "ADD A NEW PLAN".
<img src="images/OfferPublishingGuide/Plansnew.png"/><br\>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>



* A new dialogue box will open. In the Plan Identifier textbox enter the text "freetrial" and click on the ok button.
<br\>
<img src="images/OfferPublishingGuide/AddAPlannew.png"/>
<br\>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>

<br\>
<img src="images/OfferPublishingGuide/Newplansnew.png"/><br\>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>



###2.5 Provide the marketing content
**English is the default and only supported language**. Please ensure that all the information provided in the fields is in English. These information can be edited even after your application is live.Please refer to [this link](https://github.com/Azure/marketplacepublishing-documentation/wiki/How-does-the-marketing-content-get-displayed-in-the-Marketplace%3F) to find out how the marketing content entered in the Publishing portal get displayed in the Marketplace.
* Navigate to the "MARKETING" tab from the left hand side panel. 

<img src="images/OfferPublishingGuide/Marketingnew.png"/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>



* Enter a marketing identifier under the URL section.
* After that click on the button "English(US)" under the Languages section. 



* The system will take you to the Details tab once you click on the "English(US)" button.Refer to the section 2.5.1 (given below) for guidance on filling out the information under the Details tab.<br\>

> **Important:** _All the fields,excepting the hero icon and sample images,must be filled to be able to push the application to staging or production_.

<b>2.5.1 Details<b/>
* You can navigate to the Details tab by either clicking on the Marketing tab->English(US) (as done in the previous step 2.5) OR by clicking on the Details tab found under the Marketing tab->English(US) in the left hand side panel [shown in the screenshot below].
<br\>

>**Note**: _You can use the following HTML tags to format the summary, long summary and description.<br\>
Allowed HTML Tags are h1, h2, h3, h4, h5, p, ol, ul, li, a[target|href], strong, em, b, i_

* Upload logos of the required specifications (mentioned in the Publishing Portal) in PNG format, one for each size.

>**Important**: _For now, you can download the logos [provided at this link](https://github.com/Azure/marketplacepublishing-documentation/blob/master/Logos.zip?raw=true) and upload them in the publishing portal. <br/> This step is required only to push the application to staging or production. We want to let you know that these logos will be ignored in the staging or in the production environment. For setting up the logo which will be actually reflected in staging or production please refer to [section 6 of this link](https://github.com/Azure/marketplacepublishing-documentation/wiki/Prepare-the-Marketplace-related-metadata-for-your-application#6-logos-and-images-for-your-app)._

**Please see the table below to know which content under this section will be displayed in the marketplace**

<table>
  <thead>
    <tr>
      <th><sub>Section</sub></th><th><sub>Field</sub></th><th><sub>Will it get displayed in the marketplace?</sub></th>
      <th><sub>How will it get displayed in the marketplace?</sub></th>
    </tr>
  </thead>
  <tbody>
<tr><td rowspan="4"><sub>Description</sub></td>
<td><sub>Title <br/>(maximum 50 characters)</sub></td>
<td><sub>Yes</sub></td>
<td><sub><a href="https://github.com/Azure/marketplacepublishing-documentation/wiki/How-does-the-marketing-content-get-displayed-in-the-Marketplace%3F#3-app-page">See the first image under section 3 in this link</a></sub></td></tr>
<tr><td><sub>Summary <br/>(maximum 100 characters)</sub></td>
<td><sub>Yes</sub></td>
<td><sub><a href="https://github.com/Azure/marketplacepublishing-documentation/wiki/How-does-the-marketing-content-get-displayed-in-the-Marketplace%3F#3-app-page">See the second image under section 3 in this link</a></sub></td></tr>
<tr><td><sub>Long summary <br/>(maximum 256 characters)</sub></td>
<td><sub>No</sub></td><td></td></tr>
<tr><td><sub>Description(HTML) <br/>(maximum 1300 characters)</sub></td>
<td><sub>Yes</sub></td>
<td><sub><a href="https://github.com/Azure/marketplacepublishing-documentation/wiki/How-does-the-marketing-content-get-displayed-in-the-Marketplace%3F#3-app-page">See the second image under section 3 in this link</a></sub></td></tr>
<tr><td><sub>Logos</sub></td>
<td><sub>Small, Medium, Large, Wide, Hero</sub></td>
<td><sub>No</sub></td><td></td></tr>
</tbody>
</table>
<br/>

This is how the application details page in the Publishing portal look like:

<img src="images/OfferPublishingGuide/Detailsnew.png"/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>

**2.5.2 Links**

 >**Note**:_This step is required only to push the application to staging or production. We want to let you know that these link(s) will be ignored in the staging or in the production environment. However, you need to complete this step in order to proceed to staging or production from the Publishing portal. For setting up the links which will be actually reflected in staging or production please refer to [section 2.6 of this link](https://github.com/Azure/marketplacepublishing-documentation/wiki/Set-up-your-application-in-the-Publishing-portal#26-provide-support-information) and [section 1.5 of this link](https://github.com/Azure/marketplacepublishing-documentation/wiki/Prepare-the-Marketplace-related-metadata-for-your-application#15-help-link). We are sorry for the inconvenience caused._

* Navigate to the "LINKS" tab from the left hand side panel.
* Enter a name and an URL for each link.<br\>
   

<img src="images/OfferPublishingGuide/Linksnew.png"/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>





**2.5.3 Sample images (Optional)**

>**Note**:_We want to let you know that the sample images(s) provided at this step will be ignored in the staging or in the production environment. Hence please ignore this step. For setting up the images which will be actually reflected in staging or production please refer to [section 6 of this link](https://github.com/Azure/marketplacepublishing-documentation/wiki/Prepare-the-Marketplace-related-metadata-for-your-application#6-logos-and-images-for-your-app). We are sorry for the inconvenience caused._


**2.5.4 Plans**

> **Note:** _The plan feature is not yet available. However, this step is required to push the application to staging or production_. 

* Navigate to the "PLANS" tab under the Marketing tab->English(US) from the left hand side panel.
* Enter the text "Free plan" under Title.
* Enter the text "Free plan" under Summary. 
* Enter the text "Free plan" under Description.

_This is how the plan details page in the Publishing portal look like:_

<img src="images/OfferPublishingGuide/Plansdetailsnew.png"/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>



**2.5.5 Legal**
<br\>The terms of use and privacy policy URL entered in this section are displayed in the Marketplace once the offer is staged of live. <br/>

* Navigate to the "LEGAL" tab from the left hand side panel.
* Provide a link to your policies or terms of use in the "PRIVACY POLICY URL" text box.
* Enter or paste the terms in the large "Terms of Use" text box. The character limit for the legal terms of use is 1,00,000 characters.

**Please see the table below to know which content under this section will be displayed in the marketplace**

<table>
  <thead>
    <tr>
      <th><sub>Section</sub></th><th><sub>Field</sub></th><th><sub>Will it get displayed in the marketplace?</sub></th>
      <th><sub>How will it get displayed in the marketplace?</sub></th>
    </tr>
  </thead>
  <tbody>
<tr><td rowspan="2"><sub>Legal</sub></td>
<td><sub>Privacy policy URL</sub></td>
<td><sub>Yes</sub></td>
<td><sub><a href="https://github.com/Azure/marketplacepublishing-documentation/wiki/How-does-the-marketing-content-get-displayed-in-the-Marketplace%3F#3-app-page">See the first image under section 3 in this link</a></sub></td></tr>
<tr><td><sub>Terms of use</sub></td>
<td><sub>Yes</sub></td>
<td><sub><a href="https://github.com/Azure/marketplacepublishing-documentation/wiki/How-does-the-marketing-content-get-displayed-in-the-Marketplace%3F#3-app-page">See the second image under section 3 in this link</a></sub></td></tr>
</tbody>
</table>


<img src="images/OfferPublishingGuide/Legalnew.png"/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>





> **Important:** _You cannot change the following once an application is staged or live_:
* _App(offer) identifier_
* _Publisher identifier_
* _Plan identifier_.

###2.6 Provide support information
The contact details are used for internal communication between the partner and Microsoft only. Only the support URL will be visible to the customers.<br\>

* Navigate to the "SUPPORT" tab from the left hand side panel.
* Enter the engineering contact, customer support contact and a support URL.

**Please see the table below to know which content under this section will be displayed in the marketplace**

<table>
  <thead>
    <tr>
      <th><sub>Section</sub></th><th><sub>Field</sub></th><th><sub>Will it get displayed in the marketplace?</sub></th>
      <th><sub>How will it get displayed in the marketplace?</sub></th>
    </tr>
  </thead>
  <tbody>
<tr><td><sub>Engineering Contact</sub></td>
<td><sub>Name, Email, Phone
<td><sub>No</sub></td>
<td></td></tr>
<tr><td rowspan="2"><sub>Customer Support</sub></td>
<td><sub>Support Contact <br/>(Name, Email, Phone)</sub></td>
<td><sub>No</sub></td>
<td></td></tr>
<tr><td><sub>Support URL</sub></td>
<td><sub>Yes</sub></td>
<td><sub><a href="https://github.com/Azure/marketplacepublishing-documentation/wiki/How-does-the-marketing-content-get-displayed-in-the-Marketplace%3F#3-app-page">See the first image under section 3 in this link</a></sub></td></tr>
</tbody>
</table>

<img src="images/OfferPublishingGuide/Supportnew.png"/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>





###2.7 Choose the categories
> **Note:** _This step is required only to push the application to staging or production. We want to let you know that these selections will be ignored in the staging or in the production environment. However, you need to complete this step in order to proceed to staging or production from the Publishing portal. We are sorry for the inconvenience caused.For setting up the categories which will be actually reflected in staging or production please refer to [section 1.2 of this link.](https://github.com/Azure/marketplacepublishing-documentation/wiki/Prepare-the-Marketplace-related-metadata-for-your-application#12-categories)_

Navigate to the "CATEGORIES" tab from the left hand side panel and select up to 5 categories. 

<img src="images/OfferPublishingGuide/Categoriesnew.png"/> <br\>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>



###2.8 Try your application in staging

> **Note:**  _You do not need an Azure subscription to push the application to staging. You can simply enter 00000000-0000-0000-0000-000000000000 when you are asked to enter an Azure subscription while staging your application._

Staging means deploying your application in private preview where you can test the functionality before pushing it to production.
To push your application in staging, navigate to the "PUBLISH" tab from the left hand side panel and click on the button "PUSH TO STAGING".
<br\>
<img src="images/OfferPublishingGuide/Publishnew.png"/> <br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>



<br\>A window will pop up asking for subscription. You do not need an Azure subscription for this. Simply enter 00000000-0000-0000-0000-000000000000 in the textbox and click on the "+" button. After that click on the ok button to add GUID.
<br\>
<img src="images/OfferPublishingGuide/subscrip1.png"/> <br/>
_To get the larger resolution of the image right click on the image and select "open image in new tab"._ <br/>


<br\>
Once done, the request will come to us for validation of your application. You can check the progress under the "PUBLISH" tab. If you find that an error is reported, then correct the error and push the application to staging again. Once our validation is done then the application will be staged. Test the application thoroughly in staging before moving to production.

### Next step
[Deploy the application to production](https://github.com/Azure/marketplacepublishing-documentation/wiki/Deploy-the-application-to-production)