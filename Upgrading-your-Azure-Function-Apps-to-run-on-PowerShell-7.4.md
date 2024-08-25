**_!!! Work in progress !!!_**

_**Note**: Support for PowerShell 7.2 in Azure Functions will end on November 8, 2024. While your existing PowerShell Function Apps running on 7.2 will continue to run, we'll no longer provide updates or customer service for PowerShell 7.2. To ensure that your Functions apps are fully supported, you'll need to upgrade them to PowerShell 7.4. Learn more about [PowerShell End-of-support dates](https://learn.microsoft.com/en-us/powershell/scripting/install/powershell-support-lifecycle?view=powershell-7.4#powershell-end-of-support-dates)._

# Follow this guide to upgrade your existing Azure PowerShell Function Apps to PowerShell 7.4.

To run your Function App on PowerShell 7.4, ensure the value of FUNCTIONS_EXTENSION_VERSION is set to ~4.

**In PowerShell Functions, the value "~7" for FUNCTIONS_WORKER_RUNTIME_VERSION refers to "7.0.x". We do not automatically upgrade PowerShell Function apps that have "~7" to "7.4". Going forward we will require that apps specify both the major and minor version they want to target. Hence, it is necessary to mention "7.4" if you want to target "7.4.x"**

## Developing PowerShell 7.4 function apps locally using VS Code 
1. Open your Azure Functions App using VS Code 
2. Navigate to "local.setting.json" 
3. Add the property "FUNCTIONS_WORKER_RUNTIME_VERSION" and set the value to "7.4".

The local.settings.json file should look like: 
 ```
{ 
  "IsEncrypted": false, 
  "Values": { 
    "AzureWebJobsStorage": "", 
    "FUNCTIONS_WORKER_RUNTIME": "powershell", 
    "FUNCTIONS_WORKER_RUNTIME_VERSION" : "7.4" 
  } 
} 
 ```


## Upgrading your Function App to run on PowerShell 7.4

## Using Azure Portal

_Note: Upgrading the language version of Linux Function Apps is currently not supported via the portal experience. For Linux, follow the instructions below for PowerShell/ARM_

1. Login to Azure Portal 
2. Navigate To Azure Functions Portal 
3. On the left Panel, click on **Configuration** under **Settings**
4. Click on **Function Runtime Settings** blade, verify that the **Runtime version** is set to **~4**. If not, set it to ~4 and click **Save**

![Functions Runtime Settings](https://user-images.githubusercontent.com/108835427/178374423-2dde2684-9d89-477f-a180-f7227164a3b0.png)

____
5. Click on **General settings** blade, change the PowerShell Version Setting to **7.4**. Click **Save**
![PowerShell Version](https://user-images.githubusercontent.com/108835427/178374435-7f0e2a7d-913b-4a07-b0ed-a589c6cfecd2.png)


## Using Azure PowerShell 

### For Windows
1. To verify that your function app is running on Azure Functions Runtime v4, execute the following commands
```
$SubId = … 
$ResourceGroupName = ... 
$AppName = ... 

Get-AzFunctionAppSetting  -Name $AppName -ResourceGroupName $ResourceGroupName -SubscriptionId $SubId  
```

2. If the value of the AppSetting FUNCTIONS_EXTENSION_VERSION is not set to ~4, that means you are not running on the latest Azure Functions v4 runtime. Execute the following command to upgrade: 
```
Set-AzResource -ResourceId "/subscriptions/$SubId/resourceGroups/$ResourceGroupName/providers/Microsoft.Web/sites/$AppName/config/appsettings" -UsePatchSemantics -Properties @{  FUNCTIONS_EXTENSION_VERSION  = '~4' } -Force 
```

3. When running on Windows, you also need to enable .NET 6.0, which is required by version 4.x of the runtime.
```
Set-AzResource -ResourceId "/subscriptions/$SubId/resourceGroups/$ResourceGroupName/providers/Microsoft.Web/sites/$AppName/config/web" -UsePatchSemantics -Properties @{ "NetFrameworkVersion"  = 'v6.0' } -Force
```

4. Once the Azure Function runtime is upgraded to v4, execute the command below to migrate to PowerShell 7.4: 
```
Set-AzResource -ResourceId "/subscriptions/$SubId/resourceGroups/$ResourceGroupName/providers/Microsoft.Web/sites/$AppName/config/web" -UsePatchSemantics -Properties @{ powerShellVersion = '7.4' } -Force 
```

### For Linux
1. Since Linux support for Azure Function PowerShell Apps was not available prior to Functions Runtime v4, your App should already be on Functions Runtime v4. To upgrade your Linux PowerShell Function App to 7.4, execute the command below:
```
Set-AzResource -ResourceId "/subscriptions/$SubId/resourceGroups/$ResourceGroupName/providers/Microsoft.Web/sites/$AppName/config/web" -UsePatchSemantics -Properties @{ linuxFxVersion = 'PowerShell|7.4' } -Force
```

## Creating Azure Functions using PowerShell 7.4 in ARM template 
### For Windows
In your ARM template, please specify these settings: 
```output 
        "siteConfig": { 
            "appSettings": [ 
                ... 
                { 
                    "name": "FUNCTIONS_EXTENSION_VERSION", 
                    "value": "~4" 
                }, 
                { 
                    "name": "FUNCTION_WORKER_RUNTIME", 
                    "value": "powershell" 
                }, 
                ... 
            ], 
            ... 
            "powerShellVersion": "7.4", 
            ... 
        } 
```

### For Linux
```output 
"siteConfig": {
    "appSettings": [
        ...
        {
            "name": "FUNCTIONS_EXTENSION_VERSION",
            "value": "~4"
        },
        {
            "name": "FUNCTION_WORKER_RUNTIME",
            "value": "powershell"
        },
        ...
    ],
    ...
    "linuxFxVersion": "PowerShell|7.4",
    ...
}
```
