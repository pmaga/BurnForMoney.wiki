### Safeguarding passwords

All passwords are stored in the KeePass database, included in version control system. This database should store all credentials used by BurnForMoney projects (Azure services, APIs, etc.).

Application passwords are deployed by ARM scripts to Key Vault storage and should be retrieved only from this service. All apllications must be properly authorised to have an access to Key Vault services.

- Documentation: https://docs.microsoft.com/en-us/azure/key-vault/
- Access: In order to get secrets from Azure Key Vault, user/application must be authorized. User can be authorized via email address, but applications must be registered via Azure Managed Service Identity. All access policies should be added to ARM script (section Microsoft.KeyVault/vaults/accessPolicies).
- Azure Key Vault is additionally protected by a 'soft-delete' feature that allows to recover an entire resource in case of accidental deletion.
