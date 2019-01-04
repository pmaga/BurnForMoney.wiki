# Windows

Make sure that you meet all the requirements described in the [previous article](https://github.com/makingwaves/BurnForMoney/wiki/Requirements).

1. Install all required (Azure Developer Tools, .NET Core SDK, Azure Storage Emulator, PowerShell, IDE) and optional packages.
2. Verify predefined development settings in the `local.settings.json` configuration file.
3. Run `Upgrade-Local-Database.ps1` (BurnForMoney.ResourceGroup/) script to bootstrap local SQL database.
4. Start Azure Storage Emulator.
5. Initialize SQL database, run `~/src/ResourceGroup/_Deploy.Dev.ps1` script.
6. Start the Azure functions host from the main project. All queues should be initialized automatically. 

# Mac OS

1. Install [.NET Core SDK](https://dotnet.microsoft.com/download)
2. Install Azure Developer Tools: `brew tap azure/functions && brew install azure-functions-core-tools`) 
and all optional packages.
3. Install Azure CLI
`brew install azure-cli`
4. Build all projects, run `init_build.sh` script. Change the region to 'US' in case of problems (https://github.com/Azure/azure-functions-host/issues/3525)
5. Verify predefined development settings in the `local.settings.json` configuration file.
6. Start local emulator. First, install Azurite (`~/src/scripts/install_azurite.sh`), then run it (`~/src/scripts/run_azurite_emulator.sh`)
7. Pull docker image first (`~/addons/sql/docker_pull_image.sh`) and then run it (`~/addons/sql/docker_run.sh`). Remember to change a connection string in the `local.settings.json` if it is required.
8. Create and migrate database to the newest version. Create database (`CREATE DATABASE BurnForMoney`) and then run all scripts from `ResourceGroup` (`~/src/ResourceGroup/SqlScripts`).
8. Login to your Azure account: `az login`.
9. Start all functions (`~/src/scripts/run.sh`) or run command: `func start --build` to run all functions from the selected function app.

## Optional

1. Run Strava events listener:
* Authenticate ngrok: run `~/src/scripts/auth_ngrok.sh` and pass authentication token as a parameter (stored in the KeyVault). You only need to do this only one time.
* Start ngrok tunnel: run `~/src/scripts/run_ngrok.sh 7072`.
* Create a new subscription, copy forwarding url from ngrok app (it changes every time when you start up ngrok):
```
curl -X POST \
  http://localhost:7072/api/strava/subscription/create \
  -d '{
	"hostname": "https://e4b3f0e6.ngrok.io"
}'
```