Debugging:
· Debugging the client side code from the browser – To debug the client side code from the browser, add isDebugging=true to the query string: https://testdrive.azure.com/?isDebugging=true. This will give you the un-minified client-side scripts where you can put breakpoints-in and debug. If you don’t do this, you can still see the un-minified code, by using the map files, but all the variables will be shown as null. This is a defect in the maps (there is nothing we can do about it –as this has to be fixed by the browser vendors).
 
Support:
· Getting additional in-screen debugging information – Pressing Ctrl-ALT+d will give you additional debugging info about a lab 
	
	 
· Getting additional JSON debugging information – Pressing Ctrl+ALT+e will give show additional information like the version of the page the user is running, and to know the auth provider details for the user which could be used when entering the admin user details in the publishing portal. In the publisher portal the admin info is <providerId>;<tenantId>;<primaryEmail>
	
