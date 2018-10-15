# Windows

Make sure that you meet all the requirements described in the [previous article](https://github.com/makingwaves/BurnForMoney/wiki/Requirements).

1. Install all required (Azure Developer Tools, .NET Core SDK, Azure Storage Emulator, IDE) and optional packages.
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

# Mac OS