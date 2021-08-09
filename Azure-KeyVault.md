**Warning: this guide is not completed yet and under active development. Azure KeyVault is not officially, yet.** 

This guide shows how to setup a KES server that uses Azure KeyVault as a persistent key store:

1. [**Azure KeyVault Configuration**]()
2. [**KES Server Setup**]()

```
                         ╔══════════════════════════════════════════════╗
┌────────────┐           ║  ┌────────────┐          ┌────────────────┐  ║
│ KES Client ├───────────╫──┤ KES Server ├──────────┤ Azure KeyVault │  ║
└────────────┘           ║  └────────────┘          └────────────────┘  ║
                         ╚══════════════════════════════════════════════╝
```

***


### Azure KeyVault

[Azure KeyVault](https://azure.microsoft.com/services/key-vault) is a managed KMS that provides a secret store that can be used by KES.

An external application, i.e. KES, that wants to store and access secrets in Azure KeyVault, has to be registered in [Azure Active Directory](https://azure.microsoft.com/services/active-directory) and needs client credentials. 

#### 1. Active Directory Service
First navigate to your Active Directory service:

![Step 1](https://raw.githubusercontent.com/wiki/minio/kes/images/azure-keyvault-step1.png)

#### 2. App registration
Then go to App registrations and register a new application for KES:

![Step 2](https://raw.githubusercontent.com/wiki/minio/kes/images/azure-keyvault-step2.png)

Now, you can give the application a name - e.g. `KES-Demo` and register it. 
Once completed, Azure will show you some details about your newly registered application. 

![Step 3](https://raw.githubusercontent.com/wiki/minio/kes/images/azure-keyvault-step3.png)

Some important fields are:
 - The application or client ID
 - The directory or tenant ID
 - The client credentials

The application directory ID will be UUIDs - like `c3b7badf-cd2b-4297-bece-4de5f2e575f6`.
However, there should be no client credentials, yet. So, we need to create a client secret for your KES server.

#### 3. Create client secret

Here we select a client secret that we can give a name - e.g. `KES-Demo` - and select an expiry - e.g. 12 months:

![Step 4](https://raw.githubusercontent.com/wiki/minio/kes/images/azure-keyvault-step4.png)

Once completed, Azure will should a new secret with the chosen description and expiry. 
**Make sure to copy the secret value. It may not be shown to you again.**
This secret value will be required later by KES to authenticate to Azure KeyVault.

![Step 5](https://raw.githubusercontent.com/wiki/minio/kes/images/azure-keyvault-step5.png)

After navigating back to the application overview, Azure will show that the application now has one secret.

![Step 6](https://raw.githubusercontent.com/wiki/minio/kes/images/azure-keyvault-step6.png)

At this point you should have the following information about your Azure application:
 - The application / client ID
 - The directory / tenant ID
 - The value of the newly created secret.

***

Now, we have to configure Azure KeyVault to configure which KeyVault API operations our external application, i.e. KES, can perform.
First, navigate to the `Access policies` tab of your KeyVault instance and add a new access policy:

![Step 7](https://raw.githubusercontent.com/wiki/minio/kes/images/azure-keyvault-step7.png)

Here you specify which KeyVault API your application, i.e. KES, has access to. Select the following five `Secret permissions`:

![Step 8](https://raw.githubusercontent.com/wiki/minio/kes/images/azure-keyvault-step8.png)

Finally, you have to select a principal or a principal and an authorized application. The principal can either be the application itself - then no authorized application has to be selected. Alternatively, you can select a user or group as principal and select our newly registered  KES Azure application as authorized application. Here, we just set the principal. Therefore, just search for the name you have chosen for your application before, e.g. `KES-Demo`, or insert the application UUID.

![Step 6](https://raw.githubusercontent.com/wiki/minio/kes/images/azure-keyvault-step9.png)

Once added, Azure should show you a new access policy associated to your registered KES application. **Make sure you hit `Save` before navigating elsewhere.**.

![Step 6](https://raw.githubusercontent.com/wiki/minio/kes/images/azure-keyvault-step10.png)

Now, we are ready to setup a KES server and connect it to our Azure KeyVault instance.

***

### KES Server Setup