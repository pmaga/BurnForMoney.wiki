### Automation

Azure Resource Manager is used to automate environment creation. In order to create an environment from scratch, run: `Deploy.{envCode}.ps1` script that is located in `BurnForMoney.ResourceGroup` project. The script will ask only for credentials to Azure services that can be retrieved from KeePass database. 

To deploy this project, you must have an active Azure account with permissions for the selected subscription.

* Documentation: https://docs.microsoft.com/en-us/azure/azure-resource-manager/
* Snippets: https://github.com/Azure/azure-quickstart-templates