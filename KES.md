### Objective:

General KES information to expand our knowledge!.

### Using CA-issued certificates for the KES pods:

Conceptually, if you want to use CA-issued certificates for the KES pods, your CA needs to issue a certificate valid for the SAN names under which the KES pods are reachable. I.e. `*.kes-tenant-kes-hl-svc.default.svc.cluster.local` This name may depend on the namespace of your tenant. 

This certificate should be stored as K8S secret and mounted on the KES pods.

In the KES config file you can specify where the KES pod will look for its certificate. Ref: https://github.com/minio/kes/blob/master/server-config.yaml#L19-L21

<img width="1092" alt="Screenshot 2023-02-08 at 4 14 36 PM" src="https://user-images.githubusercontent.com/6667358/217652363-21db6f52-f938-4a16-9183-922036fc81e1.png">

<img width="1840" alt="Screenshot 2023-02-08 at 4 16 07 PM" src="https://user-images.githubusercontent.com/6667358/217652626-05e736be-f291-4382-b5c4-a22bde0d4442.png">

* Do we need to import any Vault certs into KES configuration?

```
Yes, since KES has to talk to Vault it needs to be able to verify the Vault server certificate.
```

* What kind of certs do we need to get from Vault team?

```
Usually, the CA certificate that issued the certificate for Hashicorp Vault.
```

### SANs list for KES server

* `kes-tenant-kes-hl-svc` KES Service to communicate with the port via port: `7373/TCP`

<img width="1840" alt="Screenshot 2023-02-08 at 4 21 20 PM" src="https://user-images.githubusercontent.com/6667358/217653694-0d1a26c1-0f92-41fc-9582-11fd1be0b123.png">

```
*.<service-name>.<namespace>.svc.cluster.local
*.kes-tenant-kes-hl-svc.default.svc.cluster.local
           |               |
           |               |___ Namespace
           |___ Service
```
