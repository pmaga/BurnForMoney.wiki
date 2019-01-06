### Requirements
* [PowerShell](https://github.com/PowerShell/PowerShell). For Linux/MacOs additional installation of `Az` module is required. Open PowerShell console (`pwsh`), type `Install-Module -Name Az` and after installation is complete, enable AzureRM aliases: `Enable-AzureRmAlias`.




### How to deploy Azure resources?

* Open PowerShell console (`pwsh` in the terminal).
* Log in to your Azure account: `az login`.
* Run ARM script (`~\src\ResourceGroup`) for selected environment, e.g.: `_Deploy.Test.ps1`.


> Warning:
`.DeployCredentials.ps1` script is currently not support by MacOs/Linux platform.

