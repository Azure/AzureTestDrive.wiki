Debugging:
· Debugging the client side code from the browser – To debug the client side code from the browser, add isDebugging=true to the query string: https://testdrive.azure.com/?isDebugging=true. This will give you the un-minified client-side scripts where you can put breakpoints-in and debug. If you don’t do this, you can still see the un-minified code, by using the map files, but all the variables will be shown as null. This is a defect in the maps (there is nothing we can do about it –as this has to be fixed by the browser vendors).
 
Support:
· Getting additional in-screen debugging information – Pressing Ctrl-ALT+d will give you additional debugging info about a lab 
	
	 
· Getting additional JSON debugging information – Pressing Ctrl+ALT+e will give show additional information like the version of the page the user is running, and to know the auth provider details for the user which could be used when entering the admin user details in the publishing portal. In the publisher portal the admin info is <providerId>;<tenantId>;<primaryEmail>
	

Common Errors:

1) Unique Naming

`{"error":{"code":"InvalidTemplateDeployment","message":"The template deployment 'deployment-1' is not valid according     to the validation procedure. The tracking id is 'cc33b5e7-3d30-4869-b265-c983588fca7d'. See inner errors for details.     Please see https://aka.ms/arm-deploy for usage details.","details":[{"code":"InvalidDomainNameLabel","message":"The domain     name label 7ym3km5rjse5i is invalid. It must conform to the following regular expression: ^[a-z][a-z0-9-]{1,61}[a-z0-    9]$.","details":[]}]}}
'
 
Please follow this instructions to fix the problem – https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-template-functions#uniquestring
 
The following example shows how to create a unique name for a storage account based on your resource group. Inside the resource group, the name is not unique if constructed the same way.
 
"resources": [{ 
    "name": "[concat('storage', uniqueString(resourceGroup().id))]", 
    "type": "Microsoft.Storage/storageAccounts", 

