This guide shows how to setup a KES server that uses Fortanix SDKMS as a persistent and secure key store:

```
                         ╔═════════════════════════════════════════════════╗
┌────────────┐           ║  ┌────────────┐              ┌────────────────┐ ║
│ KES Client ├───────────╫──┤ KES Server ├──────────────┤ Fortanix SDKMS │ ║
└────────────┘           ║  └────────────┘              └────────────────┘ ║
                         ╚═════════════════════════════════════════════════╝
```

### Fortanix SDKMS

#### 1. Create Application

First, register a new application that can authenticate and communicate to the Fortanix SDKMS instance.
Therefore, go to the ` Apps` section in the Fortanix SDKMS UI.

![Step 1]()

Now, give the application a descriptive name - e.g. `KES`, select `REST` as integration and choose `API Key` as authentication method.

![Step 2]()

#### 2. Assign Group

Next, assign the application a group. This group will be the default group of the application. Newly created keys will belong to this
group unless an explicit group ID is specified in the KES configuration file.

![Step 3]()

Finally, create the application and copy the applications API key. This key is the access credential to talk to Fortanix SDKMS as the
application.
