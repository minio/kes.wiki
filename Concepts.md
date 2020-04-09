The Concepts section helps you learn about how KES works. In particular, it contains information about the general architecture, authentication as well as authorization and other important aspects.

## Components

```
    ╔═════════════════════════════════════════════════════════════════════════╗
    ║                                ┌───────┐                                ║
    ║                                |  KMS  ├─────┐                          ║
    ║                                └───┬───┘     |                          ║
    ║                                    |         |                          ║
    ║                                    |         |                          ║
    ║  ┌────────────┐              ┌─────┴──────┐  |           ┌───────────┐  ║
    ║  │ KES Client ├──────────────┤ KES Server ├──┴───────────┤ Key Store │  ║
    ║  └────────────┘              └────────────┘              └───────────┘  ║
    ╚═════════════════════════════════════════════════════════════════════════╝
```

Let's start with one KES server and one KES client - even though, in the general case, there can be arbitrary many clients talking to arbitrary many servers. 

The KES client connects to the KES server over [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) and uses the KES server API to perform operations - for example creating a new key. The KES server itself is stateless and gets started with an initial configuration. However, to perform certain stateful operations - like creating a key - it needs to keep some state somewhere. Therefore, a KES server requires a **key store** / **secret store**, specified as part of the initial configuration. Whenever a client request changes the overall state, the KES server updates the key store to represent this new state. Multiple independent KES servers synchronize themselves via a common key store.

In addition to a key store, the KES server can also be connected to a Key-Management-System (**KMS**). If available, the KES server will use to the KMS to protect keys / secrets stored at the key store. The KMS is an optional component, and only required when trying to achieve certain (additional) security guarantees.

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

### Authentication
In general, a KES server only accepts TLS connections from clients that can present a valid and authentic TLS certificate (📜) during the TLS handshake. By valid we mean a well-formed and e.g. not expired certificate. By authentic we refer to a certificate that has been issued, and therefore cryptographically signed, by a certificate authority ([CA](https://en.wikipedia.org/wiki/Certificate_authority)) that the KES server trusts.

Now, when a KES client tries to establish a connection to the KES server the TLS protocol will ensure that:
 - The KES client actually has the private key (🗝️) that corresponds to the public key in the 
   certificate (📜) presented by the client.
 - The certificate presented by a client has been issued by a CA that the KES server trusts.

**=>** *If the TLS handshake succeeds then the KES server considers the request as authentic.*

> It is possible to skip the certificate verification - for example during testing or development. To do so,
> start the KES server with the `--mtls-auth=ignore` option. Then clients still have to provide a certificate
> but the server will not verify whether the certificate has been issued by a trusted CA. Instead, the
> client can present a self-signed certificate.  
> **Please note that CA-issued certificates are highly recommended for production deployments and
> `--mtls-auth=ignore` should only be used for testing or development.**

### Authorization 

Even though a KES client may be able to authenticate, it may not be authorized to perform a certain API operation. A KES client has to be assigned to a policy that explicitly grants access for the requested API operation. Otherwise, the KES server will reject the request. By default, a KES client is not assigned to any policy, and therefore, cannot perform any API operation.

To explain how the KES server maps requests to policies we introduce the concept of identities:

In the context of KES, an identity is basically some information that can be extracted from the TLS certificate and uniquely identifies the entity to which the certificate belongs to.

One example for an identity would be the public key in the certificate. However, public keys may be large, i.e. RSA keys, and therefore, are not really user friendly. Instead, KES uses the hash of the public key as identity. Event though any cryptographic hash function could be used for this task, KES defaults to [SHA-256](https://en.wikipedia.org/wiki/SHA-2).

When a client tries to establish a connection the KES server verifies that the certificate is valid and that the
client actually has the private key. Then the KES server computes the client identity from the client certificate
and applies whatever policy is associated with the identity.

This leads to a secure authorization mechanism because:
 - The TLS protocol ensures that a client can establish a connection if and only if it has the
   private key that corresponds to the public key in the certificate which it presents to the KES
   server.
 - The hash function uniquely maps public keys to identities since it is collision-resistant.

**=>** Only specific public keys have a policy and only the clients that know the corresponding private keys to these public keys can use them to connect to the server.

### Policies

A policy specifies a set of allowed API operations. All not explicitly allowed operations are forbidden. In general, a policy consists of API path glob patterns that have the following form:
```
<API-version>/<API>/<operation>/<argument>
```  
For example, the API pattern for creating arbitrarily named keys looks like this:
```
/v1/key/create/*
```
Similarly, the API pattern for creating named keys that start with `my-key-` looks like this:
```
/v1/key/create/my-key-*
```
Now, a policy contains one or multiple of these patterns.

It's important to know that an identity can only be assigned to **at most** one policy at one point
in time. However, multiple identities can be assigned to the same policy.