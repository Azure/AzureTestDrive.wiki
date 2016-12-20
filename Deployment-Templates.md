# Deployment Templates

To instantiate a Lab, Test Drive uses [Azure Resource Manager deployment templates] (https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-overview), so, basically, all the information related to ARM templates is applicable for Test Drive templates. You can find information about authoring ARM templates in [this article] (https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-authoring-templates).

But Test Drive runs deployments in a fully automated mode, and because of that, Test Drive templates have some restrictions described below.

* [Parameters] (https://github.com/Azure/AzureTestDrive/wiki/Deployment-Templates#parameters)
* [Accepted Metadata Types] (https://github.com/Azure/AzureTestDrive/wiki/Deployment-Templates#accepted-metadata-types)
* [Unique Names] (https://github.com/Azure/AzureTestDrive/wiki/Deployment-Templates#unique-names)
* [Deployment Location] (https://github.com/Azure/AzureTestDrive/wiki/Deployment-Templates#deployment-location)
* [Outputs] (https://github.com/Azure/AzureTestDrive/wiki/Deployment-Templates#outputs)
* [Subscription Limits] (https://github.com/Azure/AzureTestDrive/wiki/Deployment-Templates#subscription-limits)

## Parameters

Most templates have a set of parameters. Parameters define resource names, resources sizes (e.g. types of storage accounts or virtual machine sizes), user names and passwords, DNS names and so on. When you deploy solutions using Azure Portal, you can manually populate all these parameters, pick available DNS names or storage account names, and so on.

![](https://raw.githubusercontent.com/Azure/AzureTestDrive/master/AzureTestDriveImages/authoring-td/deployment-templates/portal.png)

But Test Drive works in a fully automatic mode, without human interaction. Test Drive supports only a limited set of parameter categories. If a parameter in the original template doesn’t fall into one of the supported categories, you should replace this parameter with a variable or constant value.

You can use any valid name for your parameters, Test Drive recognizes parameter category by using **metadata-type** value. You must specify **metadata-type** for every template parameter, otherwise your template will not pass validation:

```
"parameters": {
  ...
  "username": {
    "type": "string",
    "metadata": {
      "type": "username"
    }
  },
  ...
}
```

All parameters are optional.

## Accepted Metadata Types

| Metadata Type | Parameter Type | Description                          | Sample Value
| :------------ | :------------- | :----------------------------------- | :-----------
| baseuri       | string         | Base URI of your deployment package. | https://<...>.blob.core.windows.net/<...>
| username      | string         | New random user name.                | admin68876
| password      | securestring   | New random password.                 | Lp!ACS^2kh
| sessionid     | string         | Unique Test Drive session id (GUID). | b8c8693e-5673-449c-badd-257a405a6dee

### baseuri

Test Drive initializes this parameter with a [Base Uri] of your deployment package, so you can use this parameter to construct Uri of any file included into your package.

```
"parameters": {
  ...
  "baseuri": {
    "type": "string",
    "metadata": {
      "type": "baseuri",
      "description": "Base Uri of the deployment package."
    }
  },
  ...
}
```

Inside your template, you can use this parameter to construct a Uri of any file from your Test Drive deployment package. The example below shows how to construct a Uri of the linked template:

```
"templateLink": {
  "uri": "[concat(parameters('baseuri'),'templates/solution.json')]",
  "contentVersion": "1.0.0.0"
}
```

All parameters are optional.

### username

Test Drive initializes this parameter with a new random user name:

```
"parameters": {
  ...
  "username": {
    "type": "string",
    "metadata": {
      "type": "username",
      "description": "Solution admin name."
    }
  },
  ...
}
```

Sample value:

```
admin68876
```

You can use either random or constant usernames for your solution. All parameters are optional.

### password

Test Drive initializes this parameter with a new random password:

```
"parameters": {
  ...
  "password": {
    "type": "securestring",
    "metadata": {
      "type": "password",
      "description": "Solution admin password."
    }
  },
  ...
}
```

Sample value:

```
Lp!ACS^2kh
```

You can use either random or constant passwords for your solution. All parameters are optional.

### sessionid

Test Drive initialize this parameter with a unique GUID representing Test Drive session id:

```
"parameters": {
  ...
  "sessionid": {
    "type": "string",
    "metadata": {
      "type": "sessionid",
      "description": "Unique Test Drive session id."
    }
  },
  ...
}
```

Sample value:

```
b8c8693e-5673-449c-badd-257a405a6dee
```

You can use this parameter to uniquely identify test drive session, if it’s necessary. All parameters are optional.

## Unique Names

Some of Azure resources, like storage accounts or DNS names, requires globally unique names.

Every time Test Drive deploys the Lab, it creates a new resource group with a unique name, so it is recommended to use the [uniquestring] (https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-template-functions#uniquestring) function on current resource group ids to generate random unique values:

```
"variables": {
  ...
  "domainNameLabel": "[concat('contosovm',uniquestring(resourceGroup().id))]",
  "storageAccountName": "[concat('contosodisk',uniquestring(resourceGroup().id))]",
  ...
}
```

Make sure you concatenate your contact value ('contosovm') and **uniquestring** output, because this improves the "uniqueness" of generated values and will protect you from intermittent deployment errors.

For example, most resource names cannot start with a digit, but **uniquestring** function can return a string which start with a digit. So, if you use just raw **uniquestring** output, your deployments will fail periodically.

You can find additional information about resource naming rules and restrictions in [this article] (https://docs.microsoft.com/en-us/azure/guidance/guidance-naming-conventions).

## Deployment Location

You can make you Test Drive available in different Azure regions. The idea is to allow a user to pick the closest region, to provide with the beast user experience.

When Test Drive creates an instance of the Lab, it always creates a resource group in the region chose by a user, and then executes your deployment template in this group context. So, your template should pick the deployment location from resource group:

```
"variables": {
  ...
  "location": "[resourceGroup().location]",
  ...
}
```

And then use this location for every resource for a specific Lab instance:

```
"resources": [
  {
    "type": "Microsoft.Storage/storageAccounts",
    "location": "[variables('location')]",
    ...
  },
  {
    "type": "Microsoft.Network/publicIPAddresses",
    "location": "[variables('location')]",
    ...
  },
  {
    "type": "Microsoft.Network/virtualNetworks",
    "location": "[variables('location')]",
    ...
  },
  {
    "type": "Microsoft.Network/networkInterfaces",
    "location": "[variables('location')]",
    ...
  },
  {
    "type": "Microsoft.Compute/virtualMachines",
    "location": "[variables('location')]",
    ...
  }
]
```

Also, you need to make sure that your subscription allows to deploy all the resources you want to deploy to all the regions you are going to enable for your Lab. And, finally, you need to make sure that your virtual machine images are available in all the regions you are going to enable for your Lab, otherwise your deployment template will not work for some regions.

## Outputs

When you deploy, solutions using Azure Portal you can use templates which don't produce any output, because you know all the values you use to populate template parameters and you can always manually inspect properties of any resource.

For Test Drive templates, it's important to return to Test Drive all the information which is required to get an access to the lab, like website Uris, virtual machine host names, user names, and passwords. Please make all your output names readable because Test Drive includes them into email for a customer.

![](https://raw.githubusercontent.com/Azure/AzureTestDrive/master/AzureTestDriveImages/authoring-td/deployment-templates/email.png)

There are no any restrictions related to template outputs. Just remember, Test Drive converts all output values into strings, so if you send an object to the output, a user will see JSON string.

Example:

```
"outputs": {
  "Host Name": {
    "type": "string",
    "value": "[reference(variables('pubIpId')).dnsSettings.fqdn]"
  },
  "User Name": {
    "type": "string",
    "value": "[parameters('adminName')]"
  },
  "Password": {
    "type": "string",
    "value": "[parameters('adminPassword')]"
  }
}
```

## Subscription Limits

One more thing you should take into consideration is subscription and service limits. For example, if you want to deploy up to ten 4-core virtual machine, make sure the subscription you use for your Lab allows you to use 40 cores.

You can find more information about Azure subscription and service limits in [this article] (https://docs.microsoft.com/en-us/azure/azure-subscription-service-limits).

## See Also

* [Azure Resource Manager overview] (https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-overview)
* [Authoring Azure Resource Manager templates] (https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-authoring-templates)
* [Azure Resource Manager template functions] (https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-template-functions)
* [Recommended naming conventions for Azure resources] (https://docs.microsoft.com/en-us/azure/guidance/guidance-naming-conventions)
* [Azure subscription and service limits, quotas, and constraints] (https://docs.microsoft.com/en-us/azure/azure-subscription-service-limits)
