***The Entrust KeyControl implementation is work in progress (PR: [xyz]()) and not available, yet.*** 

This guide shows how to setup a KES server that uses Entrust KeyControl as a persistent key store:

```
                         ╔═════════════════════════════════════════════════╗
┌────────────┐           ║  ┌────────────┐          ┌────────────────────┐ ║
│ KES Client ├───────────╫──┤ KES Server ├──────────┤ Entrust KeyControl │ ║
└────────────┘           ║  └────────────┘          └────────────────────┘ ║
                         ╚═════════════════════════════════════════════════╝
```

***

### Entrust KeyControl

[Entrust KeyControl](https://www.entrust.com/digital-security/key-management/keycontrol) is a proprietary KMS that provides a secret store that can be used by KES.

This guide assumes that you have setup an Entrust KeyControl v10.1 cluster. For setting up a Entrust KeyControl cluster checkout the Entrust documentation:
 - [Entrust KeyControl on AWS](https://docs.hytrust.com/DataControl/10.1/Online/Content/Books/Amazon-Web-Services/Creating-KC-Cluster-AWS/Configuring-the-First-KC-Node-AWS.html)
 - [Entrust KeyControl on prem](https://docs.hytrust.com/DataControl/10.1/Online/Content/OLH-Files/Help-content-map-all-books.html) 

<details open="true"><summary><b>1. Create a new Vault</b></summary>

First, login into your KeyControl cluster as `secroot` and create a new **PASM** Vault.

![Step 1](https://github.com/minio/kes/assets/20368805/f6e24eba-8cea-435e-8214-02c0b96db837)

</details>

<details><summary><b>2. Login into Vault</b></summary>

Now, login into your KeyControl cluster as Vault admin (as specified when creating the Vault).
The Vault admin should have received an email with a one-time password. The Vault URL can also
be viewed in the Vault details tab:

![Step 2](https://github.com/minio/kes/assets/20368805/b6e519b0-6054-4ff4-b03a-d3d58fa5cd54)


</details>

<details><summary><b>3. Create a new Box</b></summary>

Once logged into the KeyControl Vault, create a new Box under `Manage Boxes`.
Do not set a checkout or rotation duration.

![keycontrol_2-create-box](https://github.com/minio/kes/assets/20368805/68d46c35-f29c-4d49-887b-c935ce52754a)
![keycontrol_3-create-box](https://github.com/minio/kes/assets/20368805/f83f7111-0b97-4431-9a00-ffd260c2e6c6)
![keycontrol_4-create-box](https://github.com/minio/kes/assets/20368805/ae2ff01c-e12e-41b5-a54c-b2343aaea7e1)


</details>


<details><summary><b>3. Attach the 'Vault User' role policy</b></summary>

Now create a new policy with the `Vault User` role and attach the policy to the user account
used by KES.

![keycontrol_5-create-policy](https://github.com/minio/kes/assets/20368805/0e17780b-ee34-4011-95ba-a172c5b5d4ad)
![keycontrol_6-create-policy](https://github.com/minio/kes/assets/20368805/d5dcd686-52dd-40af-b55d-83e7c272442c)
![keycontrol_7-create-policy](https://github.com/minio/kes/assets/20368805/b98b7c44-d59f-44b7-851e-478db6ce3f8e)


</details>