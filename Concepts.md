The Concepts section helps you learn about how KES works. In particular, it contains information about the general architecture, authentication as well as authorization and other important topics. The Concepts page
explains various aspects from a conceptual point of view. If you're looking for more concrete documentation
checkout the [Configuration Guide](https://github.com/minio/kes/wiki/Configuration).

 1. **[Components](#components)**
 2. **[Architecture](#architecture)**
 3. **[Access Control](#access-control)**
    1. **[Certificates](#certificates)**
    2. **[Authentication](#authentication)**
    3. **[Authorization](#authorization)**
    4. **[Policies](#policies)**

## Components

Let's start with one application instance and one KES server. The application connects to the KES server via
[TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security), and then, uses the KES server API to perform
operations - like creating a new cryptographic key. The KES server talks to a central key-management system
(KMS).

```
     ┌─────────────┐             ┌────────────┐              ┌─────────┐
     │ Application ├─────────────┤ KES Server ├──────────────┤   KMS   │
     └─────────────┘             └────────────┘              └─────────┘
```

The central KMS contains all the state - including the cryptographic keys. So, for any stateful operation, like
creating a cryptographic master key, the KES server has to reach out to the KMS. Any stateless operation, like 
generating a new data encryption key (DEK), can be handled by the KES server directly without any interaction
with the central KMS. It turns out that the majority of key-management operations are stateless - including
encryption, decryption and key derivation.  

***

## Architecture

In the previous [Components](#Components) section there was just one KES client talking to one KES server.
However, once the application workload passes a certain threshold, there is not really an alternative to adding
more application instances. If all these instances would talk to a traditional KMS directly, e.g. a dedicated
server or hardware appliance,  they eventually exceed the KMS capabilities. 

For example with [Kubernetes](https://kubernetes.io/) it has become relatively easy to automatically add or remove resources based on the current workload. A hardware security appliance may protect cryptographic keys very well but usually cannot scale (automatically). Even if the appliance supports some kind of clustering then scaling means buying more expensive hardware.

In contrast, KES is designed to scale horizontally with the application.

```
    ┌────────────┐
    │ ┌──────────┴─┬─────╮          ┌────────────┐
    └─┤ ┌──────────┴─┬───┴──────────┤ ┌──────────┴─┬─────────────────╮
      └─┤ ┌──────────┴─┬─────┬──────┴─┤ KES Server ├─────────────────┤
        └─┤ KES Client ├─────╯        └────────────┘            ┌────┴────┐
          └────────────┘                                        │   KMS   │
                                                                └─────────┘
```

The KES server decouples the application from the KMS / Key Store and can handle almost all application requests on its own. It only has to talk to the Key Store when creating or deleting a cryptographic key. Similarly, the KES server only uses the KMS to encrypt resp. decrypt the cryptographic keys stored at resp. fetched from the Key
Store. Therefore, the KES server reduces the load on the KMS / Key Store up to several orders of magnitude.

***

## Access Control

In general, all KES server operations require authentication and authorization. However, KES uses the same application-independent mechanism for both: TLS - i.e. mutual TLS authentication (mTLS).

```                 
            ┌──────────────┐                   ┌──────────────┐
            │  KES Client  ├───────────────────┤  KES Server  |
            └──────────────┘        TLS        └──────────────┘
                 (🗝️,📜)             🔒              (📜,🔑)
```                                    

Therefore, a KES client needs a private key / public key pair and a [X.509 certificate](https://en.wikipedia.org/wiki/Public_key_certificate). Here, we explicitly distinguish the public key from the certificate to explain how authentication and authorization works:

### Certificates
KES relies on mutual TLS (mTLS) for authentication. Therefore, each KES client and KES server needs a
private key / certificate pair. So, in case of one KES client and one KES server you will end up with two
private key / certificate pairs.

By default, each mTLS peer has to trust the issuer of the peer's certificate. So, the client has to trust the
issuer of the server certificate and the server has to trust the issuer of the client certificate.
If the client and server certificates have been issued by the same entity - e.g. the same certificate authority (CA) - then both, the client and the server, only have to trust this single entity.

Further, a certificate also describes in which cases a particular public key can be used via the [`Extended Key Usage`](https://tools.ietf.org/html/rfc5280#section-4.2.1.12) extension. In case of mTLS the client certificate
has to have an Extended Key Usage containing `Client Authentication` and the server certificate has to
have an Extended Key Usage containing `Server Authentication`. If your setup is not working as expected it might
be worth checking that the certificates contain the correct Extended Key Usage values.
> ProTip: You can view a certificate in a human-readable format via:
> ```sh
> openssl x509 -noout -text -in <your-certificate.cert>
> ```

### Authentication
In general, a KES server only accepts TLS connections from clients that can present a valid and authentic TLS certificate (📜) during the TLS handshake. By valid we mean a well-formed and e.g. not expired certificate. By authentic we refer to a certificate that has been issued, and therefore cryptographically signed, by a CA that the KES server trusts.

Now, when a KES client tries to establish a connection to the KES server the TLS protocol will ensure that:
 - The KES client actually has the private key (🗝️) that corresponds to the public key in the 
   certificate (📜) presented by the client.
 - The certificate presented by a client has been issued by a CA that the KES server trusts.

**=>** *If the TLS handshake succeeds then the KES server considers the request as authentic.*

> It is possible to skip the certificate verification - for example during testing or development. To do so,
> start the KES server with the `--auth=off` option. Then clients still have to provide a certificate
> but the server will not verify whether the certificate has been issued by a trusted CA. Instead, the
> client can present a self-signed certificate.  
> **Please note that CA-issued certificates are highly recommended for production deployments and
> `--auth=off` should only be used for testing or development.**

### Authorization 

Once the KES server has considered a client request as authentic, it checks whether the client is actually
authorized to perform the request operation - e.g. create a new secret key. Therefore, the server verifies that
the request complies to the policy associated to the client. So, KES relies on a role and policy-based authorization model.

To associate clients to policies the KES server again relies on TLS - i.e. on the client certificate (📜).
More precisely, the KES server computes an **identity** from the certificate: **`🆔 ═ H(📜)`**. Technically,
the *identity function* (**H**) could be any unique mapping. KES uses a cryptographic hash of the client's public key as *identity function*: **`🆔 ═ SHA-256(📜.PublicKey)`**.

So, when the KES server receives an authentic client request, it computes the client identity (🆔) from the
client certificate (📜) and checks whether this identity is associated to a named policy. If such an identity-policy mapping exists, the KES server validates that the request complies to the policy. Otherwise, the server
rejects the request. 

**=>** *The KES server considers a request as authorized if the following two statements hold:*
 - *A policy associated to the identity (🆔), computed from the client certificate (📜), exists.*
 - *The associated policy explicitly allows the operation that the request wants to perform.*

### Policies

The KES server policies define whether a client request is allowed to perform a specific operation - e.g.
creating a secret key. Overall, KES uses policy definitions that are designed to be human-readable and easy
to reason about rather then providing the most flexibility.

A policy consists of a set of [glob](https://en.wikipedia.org/wiki/Glob_(programming)) patterns.
For example:
```toml
my-policy = [
  # You can create the "my-app-key" and generate & decrypt data-encryption keys using the "my-app-key" key.
  "/v1/key/create/my-app-key",
  "/v1/key/generate/my-app-key",
  "/v1/key/decrypt/my-app-key",

  # You can decrypt data encrypted with any key name that matches "shared-keys-*" - for example:
  # "shared-key-1" or "shared-key-user-XY".
  "/v1/key/decrypt/shared-key-*",

  # You can generate & decrypt data-encryption keys encrypted with any key name that matches
  # "shared-key-" and one (single-digit) number, for example: "user-key-5" but not "user-key-12".
  "/v1/key/generate/user-key-[0-9]",
  "/v1/key/decrypt/user-key-[0-9]",
]
```

In general, a policy pattern has the following form:
```
<API-version>/<API>/<operation>/[<argument0>/<argument1>/...]>
```

However, a glob wildcard can not only be part of the argument(s) but can appear in any path segment. For example:
```toml
my-policy = [ 
  # This pattern allows any v1 Key-API operation - e.g. create, delete, decrypt, ... - for the
  # "my-app-key" key. 
  "/v1/key/*/my-app-key" 
]
```
> Please note that non-argument wildcards may implicitly grant access to future functionality e.g. new APIs.
> Therefore, it requires careful evaluation whether such wildcards are appropriate in your scenario.

#### Policy-Identity Relation

The policy-identity mapping is a one-to-many relation. So, there can be arbitrary many identities associated to
the same policy. However, the same identity can only be associated to one identity at one point in time. But
there is one important caveat here:

The one-to-many relation only holds for one server. So, the same identity `A` can be associated to one policy `P`
at the KES server `S1` but can also be associated to a different policy `Q` at the KES server `S2`. So, the two KES servers `S1` and `S2` have distinct and independent policy-identity sets.

Further, you may recall that the KES server computes the client identity from its certificate:
**`🆔 ═ SHA-256(📜.PublicKey)`**. However, when specifying the identity-policy mapping it is totally
valid to associate an arbitrary identity value to a policy. So, the identity value does not need to be
an actual SHA-256 hash value. It can be `"_"`, `"disabled"`, `"foobar123"` or literally any other value.
This is in particular useful for dealing with the special *root* identity.

#### The *root* Identity

The KES server has a special *root* identity that **must** be specified - either via the configuration file or
the `--root` CLI option. In general, *root* is like any other identity except that it cannot be associated to any policy but can perform arbitrary API operations.

So, the *root* identity is especially useful for initial provisioning and management tasks. However, within centrally managed and/or automated deployments - like [Kubernetes](https://kubernetes.io/) - *root* is not necessary and only a security risk. If an attacker gains access to the *root's* private key and certificate it can perform arbitrary operations.

Even though a *root* identity must always be specified, it is possible to *effectively disable* it. This can be done by specifying a *root* identity value that **never** will be an actually (SHA-256) hash value - for example
`--root=_` (underscore) or `--root=disabled`. Since **`🆔 ═ SHA-256(📜.PublicKey)`** will never be e.g.
`disabled` it becomes impossible to perform an operation as *root*.

> Note that even though *root* can perform arbitrary API operation, it cannot change the *root* identity itself.
> The *root* identity can only be specified/changed via the CLI or configuration file. So, an attacker cannot 
> become the *root* identity by tricking the current *root*. The attacker either has to compromise *root's*
> private key or change the initial server configuration.