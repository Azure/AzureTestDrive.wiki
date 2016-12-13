# Deployment Package

Azure Test Drive deployment packages is a zip file which includes various deployment artifacts. Minimal deployment package should include at least one file called **main-template.json**. This file is Azure Resource Manager deployment template, and Test Drive uses it to instantiate a Lab.

```
   Date     Attr         Size   Compressed Name
---------- ----- ------------ ------------ ------------------------
2016-10-15 ....A         5093         1144 main-template.json
```

For web applications deployment package can include Web Deployment Package. If you need to use multiple deployment templates, deployment package may include these templates.

```
   Date     Attr         Size   Compressed  Name
---------- ----- ------------ ------------  ------------------------
2016-10-15 ....A      4929898      4929898  contoso_webapp.zip
2016-10-15 ....A         3011          799  main-template.json
```

While publishing, deployment artifacts will be uploaded into a blob storage, and every single artifact will be accessible from deployment template.

```
contoso_webapp.zip => https://<testdrive>.blob.core.windows.net/<...>/contoso_webapp.zip
main-template.json => https://<testdrive>.blob.core.windows.net/<...>/main-template.json
```

We call the common part **base uri** and we send it to a main deployment template using **baseuri** parameter. E.g. you can reference **contoso_webapp.zip** like shown in the example below:

```
{
  "parameters": {
    ...
    "baseuri": {
      "type": "string",
      "metadata": {
        "type": "baseuri",
        "description": "Base URI for this deployment template."
      }
    },
    ...
  },
  "resources": [
    ...
    "packageUri": "[concat(parameters('baseuri'),'contoso_webapp.zip')]",
    ...
  ]
}
```

We don’t recommend using external resources, e.g. deployment templates on GitHub, because you Lab may stop working if external resource became unavailable or changed.

# Authoring Deployment Templates

The following article explains how to create ARM deployment templates: [Authoring Azure Resource Manager templates](https://azure.microsoft.com/en-us/documentation/articles/resource-group-authoring-templates/)

# Template Parameters

Your template can include any number of parameters. But please note, all Lab deployments are non-interactive, so Test Drive requires you to specify an intended usage or a default value for parameter. Intended usage take precedence over default value, so you can specify both intended usage and default value, and use default value for debugging.

Test Drive support the following types of intended usage:

| Intended Usage | Data Type    | Comments
| :------------- | :----------- | :-------
| username       | string       | Test Drive populates this parameter with a human-readable string which can be used as a user name.
| password       | securestring | Test Drive populates this parameter with a string which matches most of unique password requirements.
| baseuri        | string       | Test Drive populates this parameter with a base uri of main deployment template, this parameter can be used to build URIs of deployment artifacts.
| sessionid      | string       | Test Drive populates this parameter with a unique session id, which is GUID, e.g. "dfd36ba5-4374-44a9-b072-4db5f93314f0".

Here is an example of value parameters, first three parameters have both intended usage and default value specified, and the last one has only default value:

```
{
  "parameters": {
    "baseUri": {
      "type": "string",
      "metadata": {
        "type": "baseuri",
        "description": "Base URI for this deployment template."
      }
    },
    "username": {
      "type": "string",
      "metadata": {
        "type": "username",
        "description": "Admin user name."
      }
    },
    "password": {
      "type": "securestring",
      "metadata": {
        "type": "password",
        "description": "Admin password."
      }
    }
    "hostingPlanName": {
      "type": "string",
      "defaultValue": "HostingPlan"
    },
    ...
}
```

# Unique Resource Names

If you need to create unique resource name (e.g. for a storage account) we recommend using “uniquestring” function on resource group id:

```
{
  ...
  "variables": {
    "storageAccountName": "[concat('contoso',uniquestring(resourceGroup().id))]"
  },
  ..
}
```

# Template outputs

Azure Test Drive saves all deployment template outputs as is, and they can be referenced from "access information" section.

```
{
  ...
  "outputs": {
    "uri": {
      "type": "string",
      "value": "[concat('http://',variables('webSiteName'),'.azurewebsites.net/')]"
    },
    "username": {
      "type": "string",
      "value": "[parameters('username')]"
    },
    "password": {
      "type": "string",
      "value": "[parameters('password')]"
    }
  }
}
```

Corresponding "access information" text:

```
Access the Test Drive using the following URI: **{{uri}}**
Use following username **{{username}}** and password **{{password}}** to sign in.
```

 
***
When architecturing your test drive, we recommend building an experience where you can generate a URL that lets your customers immediately jump right in. This allows for 0 down time in potentially losing your customers if you are requiring them to download a separate tool or file on their own computer before they can complete the test drive.

Now go and finish all of the fields in the Publishing Portal [here](https://github.com/Azure/AzureTestDrive/wiki/Configure-your-Test-Drive).