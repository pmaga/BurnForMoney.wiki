# Windows

Make sure that you meet all the requirements described in the [previous article](https://github.com/makingwaves/BurnForMoney/wiki/Requirements).

1. Install all required (Azure Developer Tools, .NET Core SDK, Azure Storage Emulator, PowerShell, IDE) and optional packages.
2. Create `local.settings.json` file and fill it with the all mandatory settings:

```
{
  "IsEncrypted": false,
  "Values": {
	"FUNCTIONS_WORKER_RUNTIME": "dotnet",
	"AzureWebJobsStorage": "UseDevelopmentStorage=true",
	"AzureWebJobsDashboard": "UseDevelopmentStorage=true",
	<all application settings with secrets retrieved from KeePass database>
  },
  "ConnectionStrings": {
	"KeyVault.ConnectionString": "https://burnformoneykvtest.vault.azure.net/"
  }
}
```
3. Run `Upgrade-Local-Database.ps1` (BurnForMoney.ResourceGroup/) script to bootstrap local SQL database.
4. Start Azure Storage Emulator
5. Start the Azure functions host from the main project. All queues should be initialized automatically. 

# Mac OS

1. Install Azure Developer Tools and all optional packages.
2. Create `local.settings.json` file and fill it with the all mandatory settings:

```
{
  "IsEncrypted": false,
  "Values": {
	"FUNCTIONS_WORKER_RUNTIME": "dotnet",
	"AzureWebJobsStorage": "<connect to dev storage account>",
	"AzureWebJobsDashboard": "<connect to dev storage account>",
	<all application settings with secrets retrieved from KeePass database>
  },
  "ConnectionStrings": {
	"KeyVault.ConnectionString": "https://burnformoneykvtest.vault.azure.net/"
  }
}
```
3. Run command: `func start --build` to run all functions.