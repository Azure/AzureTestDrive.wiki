Now that you have authored your Deployment Package, there are just a few configurations left to set before you are ready to publish.

## Access Information
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/config1.png]]
*	<b>Access Information</b> – After a customer gets their test drive, the access information is presented to them. These two fields are meant to share the useful output parameters from your ARM template.

  * You can include the output parameters from the ARM template here in double curly brackets like this: <b>{{outputs}}</b>  to automatically populate them in the message.
         [[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/config2.png]]
  * You can add a newline character by using <b>[BR]</b> as well as any Markdown to format this content.
  * You can also use any [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) (bold, italic, underline, etc.) to format this content.
  
  (Example: “Access the test drive at this URL: {{dashboardURL}}” )

  (Example 2: “Use the following information to login -- Username: {{username}}, Password: {{password}}” )
  
  [[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/config3.png]]

## Configuration
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/config4.png]]

*	<b>Trial Enabled</b> – Sets your test drive to either Enabled (Yes) or Disabled (No). For test drives in Production, switching to Disabled will hide the test drive from being able to be deployed. If there are any test drives actively used by users, those test drives will continue to run until the session expires.

*	<b>Number of Hours Per Trial</b> –  Duration for how long the test drive deployment will stay active, in # of hours. (Test drive terminates automatically after this time period ends).

*	<b>Number of Hot Instances</b> – Number of test drive instances that are already deployed and awaiting access. Customers can instantly access rather than waiting for a deployment.
 
*	<b>Maximum Number of Instances Per User</b> – The number limit on how many test drives each unique user/customer can deploy.

*	<b>Maximum Number Concurrent Instances</b> – The number limit on how many test drive deployments can be active at the same time across all users. (Any integer between 0 and 100. Must be greater or equal than the "NUMBER OF HOT INSTANCES" + "NUMBER OF WARM SESSIONS")

*	<b>Average Deployment Time in Seconds</b> – The amount of time in seconds it takes for the test drive to fully deploy in Azure. 
  [[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/config5.png]]

*	<b>Escalation Email</b> – The email address where test drive error notifications will be sent. You can also use comma separated email addresses/distribution list(s) in this field.


*	<b>Approval Email</b> – The email address(es) that approval requests will be sent to – for customers who have exceeded the test drive launch limit. (Upcoming feature)


*	<b>Number of Warm Sessions</b> – Number limit for how many stopped test drive cloud sessions to keep.

*	<b>Deployment Regions</b> – Select the Region(s) in which you want/need to deploy the test drive ARM template in.
  (Note: If your test drive uses <b>custom images</b>, make sure you select the same region in which the custom images are stored – otherwise it will fail.)

## Deployment Artifacts
[[https://github.com/Azure/AzureTestDrive/blob/master/AzureTestDriveImages/config6.png]]

*	<b>Deployment Artifacts</b> – Upload your test drive ARM template here, in a .zip file. This is the file you offered in the previous section.

  You must upload a zip file containing the Azure Resource Manager (ARM) template to deploy the solution. Please name the main template file: “main-template.json”. 

  (Note: Make sure your ARM template contains Output Parameters for key variables that are needed!)


***
Now you are ready to publish your offer! Please proceed to the section called [Test, Publish, Push to Production](https://github.com/Azure/AzureTestDrive/wiki/Test,-Publish,-Push-to-Production).
