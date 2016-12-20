Azure Test Drive deployment packages is a zip file which includes various deployment artifacts. Minimal deployment package contains just one file named **main-template.json**. This file is [Azure Resource Manager deployment template] (https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-overview), and Test Drive uses it to instantiate a Lab.

Your deployment templates can contain references to external resource, but the recommended way is to include all resources into a Test Drive deployment package.

The only exception is virtual machine images. Due to its size, it’s impossible to include virtual machine images into Test Drive deployment package, so you must [publish virtual machine images separately] (https://docs.microsoft.com/en-us/azure/marketplace-publishing/marketplace-publishing-getting-started). Please note, If you need a custom image for your virtual machine, you can publishing it as a "hidden VM", in this case this virtual machine will not be visible on the marketplace. Also, you need to make sure your virtual machine images is available in every region you are going to enable for your Test Drive, otherwise Test Drive deployments will fail.

During the publishing, Test Drive unzips your deployment package and puts its content into the internal Test Drive blob container. The container structure reflects the structure of your deployment package:

| package.zip             | Test Drive blob container
| :---------------------- | :------------------------
| main-template.json      | https://<...>.blob.core.windows.net/<...>/main-template.json
| templates/solution.json | https://<...>.blob.core.windows.net/<...>/templates/solution.json
| scripts/warmup.ps1      | https://<...>.blob.core.windows.net/<...>/scripts/warmup.ps1

We call a Uri of this blob container **Base Uri**. Every revision of your Lab has its own blob container, and, therefore, every revision of your Lab has its own **Base Uri**. Test Drive can pass a **Base Uri** of your unzipped deployment package into your template through [template parameters] (https://github.com/Azure/AzureTestDrive/wiki/Deployment-Templates#parameters):

```
"parameters": {
  ...
  "baseUri": {
    "type": "string",
    "metadata": {
      "type": "baseuri",
      "description": "Base URI for this deployment template."
    }
  }
}
```

Inside your template, you can use this parameter to construct a Uri of any file from your Test Drive deployment package. The example below shows how to construct a Uri of the linked template:

```
"templateLink": {
  "uri": "[concat(parameters('baseUri'),'templates/solution.json')]",
  "contentVersion": "1.0.0.0"
}
```

***

See also:

* [Azure Resource Manager overview] (https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-overview)
* [How to publish and manage an offer in the Azure Marketplace] (https://docs.microsoft.com/en-us/azure/marketplace-publishing/marketplace-publishing-getting-started)