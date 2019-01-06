### Requirements
* [PowerShell](https://github.com/PowerShell/PowerShell). Linux/MacOs requires an additional installation of `Az` module is required. Open PowerShell console (`pwsh`), type `Install-Module -Name Az` and after installation is complete, enable AzureRM aliases: `Enable-AzureRmAlias`.
* [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)

### How to deploy Azure resources?

* Open PowerShell console (`pwsh` in the terminal).
* Log in to your Azure account: `az login`.
* Run ARM script (`~\src\ResourceGroup`) for selected environment, e.g.: `_Deploy.Test.ps1`.

> Warning:
`.DeployCredentials.ps1` script is currently not supported by MacOs/Linux platform.

