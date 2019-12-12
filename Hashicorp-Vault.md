## How to use Hashicorp Vault as key store

This guide shows how to setup a key server that uses Vault as a persistent and secure key store:
 1. [**Setting up Vault**](https://github.com/minio/keys/wiki/Hashicorp-Vault#setting-up-vault)
 2. [**Setting up a key server**](https://github.com/minio/keys/wiki/Hashicorp-Vault#setting-up-a-key-server)
 3. [**Recommendations**](https://github.com/minio/keys/wiki/Hashicorp-Vault#recommendations)

***

### Setting up Vault

One or multiple key server can use a Vault instance as key store. In particular, the secrets keys are stored at
Vault's Key-Value (KV) [secret engine](https://www.vaultproject.io/api/secret/kv/kv-v1.html). Therefore, we have to setup Vault first and then configure the key server to actually use it.

1. You need to [download and install](https://learn.hashicorp.com/vault/operations/ops-deployment-guide) Vault.   The following Vault config file will store all secret keys on the filesystem. In a real production environment you may want to use [etcd](https://www.vaultproject.io/docs/configuration/storage/etcd.html) or [consul](https://www.vaultproject.io/docs/configuration/storage/consul.html) instead.
   ```
    cat > vault-config.json <<EOF
      {
         "api_addr": "http://127.0.0.1:8200",
          "backend": {
              "file": {
                  "path": "vault/file"
              }
          },
          "default_lease_ttl": "168h",
          "max_lease_ttl": "720h",
          "listener": {
               "tcp": {
                    "address": "0.0.0.0:8200",
                    "tls_disable": true
               }
           }
       }
       EOF
   ```
   > NOTE: In this example we use `"tls_disable": true` for demonstration purposes only,
   > in production setup you MUST generate proper TLS certificates by specifying a [`tls_cert_file`](https://www.vaultproject.io/docs/configuration/listener/tcp.html#tls_cert_file)
     and [`tls_key_file`](https://www.vaultproject.io/docs/configuration/listener/tcp.html#tls_key_file).

2. Start Vault. To avoid running Vault as root we must add the `ipc_lock` capability to the vault binary
   such that it can do `mlock` syscalls. To do so run:  
   - `sudo setcap cap_ipc_lock=+ep $(readlink -f $(which vault))`

   Then we can start Vault via: `vault server -config vault-config.json`
3. We have started Vault successfully. Now, we have to initialize and then unseal it:
   - `export VAULT_ADDR='http://127.0.0.1:8200'` (The address we just configured)
   - `vault operator init`
   
   This produce an output similar to:
   ```
      Unseal Key 1: eyW/+8ZtsgT81Cb0e8OVxzJAQP5lY7Dcamnze+JnWEDT
      Unseal Key 2: 0tZn+7QQCxphpHwTm6/dC3LpP5JGIbYl6PK8Sy79R+P2
      Unseal Key 3: cmhs+AUMXUuB6Lzsvgcbp3bRT6VDGQjgCBwB2xm0ANeF
      Unseal Key 4: /fTPpec5fWpGqWHK+uhnnTNMQyAbl5alUi4iq2yNgyqj
      Unseal Key 5: UPdDVPto+H6ko+20NKmagK40MOskqOBw4y/S51WpgVy/
 
      Initial Root Token: s.zaU4Gbcu0Wh46uj2V3VuUde0

      Vault is initialized with 5 key shares and a key threshold of 3. Please securely
      distribute the key shares printed above. When the Vault is re-sealed,
      restarted, or stopped, you must supply at least 3 of these keys to unseal it
      before it can start servicing requests.
   ```
   Now, we unseal Vault with key shares until we reach the m-out-of-n (e.g 3-out-of-5)
   threshold. Of course, you have to use your own key shares: `vault operator unseal` `<Unseal Key X>`
   Once, Vault is unsealed you can use the root token (displayed before) to perform the
   remaining steps of the setup: `export VAULT_TOKEN=<your-root-token>`
4. Now, we have to enable:
     - the **AppRole** authentication system: `vault auth enable approle`
     - the **K/V** secret engine as key store: `vault secrets enable kv`
5. Next, we need to create an AppRole identity and assign it to a policy
   that allows accessing the K/V secrets engine. We will use the AppRole
   credentials later to authenticate to Vault and fetch (master) keys from
   its K/V store. Our policy may look like this:
   ```
   cat > keys-policy.hcl <<EOF
   path "kv/*" {
        capabilities = [ "create", "read", "delete" ]
   }
   EOF
   ```
   If you don't want to create or delete keys using the key server but want
   to manage that directly using e.g. the Vault CLI (`vault kv --help`) you 
   may use `capabilities = [ "read" ]` instead.

6. Now, we upload that policy and assign a role to it:
    - `vault policy write keys-policy ./keys-policy.hcl`
    - `vault write auth/approle/role/keys-role policies=keys-policy`
    - `vault write auth/approle/role/keys-role token_num_uses=0  secret_id_num_uses=0  period=5m`  
       > This is an optional step that allows token renewal before the period (e.g. 5 min) expires.
       > You can adjust the period to a more appropriate time but 5 min is a sane default.
    - `vault write auth/approle/role/keys-role policies=keys-policy`
    - `vault read auth/approle/role/my-role/role-id`
      ```
      Key        Value
      ---        -----
      role_id    8c03926c-6c51-7a1d-cf7d-62e48ab8d6d7
      ```
    - `vault write -f auth/approle/role/my-role/secret-id`  
      ```
      Key                   Value
      ---                   -----
      secret_id             edd8738c-6efe-c226-74f9-ef5b66e119d7
      ```
      Now we are done. The remaining task is to configure the key server to
      talk to Vault. Therefore, we need the `role_id` and `secret_id`.

***

### Setting up a key server

First we need to generate a TLS private key and certificate for our key server.
A key server can **only** be used with TLS because of authentication & access
control. 

1. We now create a self-signed certificate. However, for a production setup you
   MUST use a certificate signed by CA (e.g. your internal CA or a public CA like
   [Let's Encrypt](https://letsencrypt.org)).
   - `openssl ecparam -genkey -name prime256v1 | openssl ec -out server.key`
   - `openssl req -new -x509 -days 365 -key server.key -out server.cert -subj "/C=/ST=/L=/O=/CN=localhost"`

2. Now you have a server.key and server.cert file. Next, we create the root identity:
   - `key tool identity new --key="./root.key" --cert="root.cert" root`
     > Note that we create a private key (`root.key`) and a certificate (`root.cert`)
     > for TLS client authentication. Again, the certificate is not signed by a CA that
     > is trusted by the key server. That is not a security issue per se since only clients
     > with public keys/certificates that are known to the server can perform operations based
     > on policies. 
     > However, we recommend to use client certificates that were issued by a trusted CA. Then
     > the key server does not even accept connections from untrusted clients.
   - `key tool identity of root.cert`

3. Since we don't want to give our applications root capabilities we also create an `app` identity:
   - `key tool identity new --key="./app.key" --cert="app.cert" app`
   - `key tool identity of app.cert`

4. Now we have defined all entities in our demo setup. Let's wire everything together by creating the
   config file `server-config.toml`:
   ```
   address = "127.0.0.1:7373"
   root = "<key-tool-identity of root.cert>"

   [tls]
   key  = "server.key"
   cert = "server.cert"

   [policy.prod-app] 
   paths      = [ "/v1/key/create/app-key", "/v1/key/generate/app-key" , "/v1/key/decrypt/app-key" ]
   identities = [ "<key tool identity of app.cert>" ]

   [vault]
   address = "https://127.0.0.1:8200"
   [vault.approle]
   id     = "<approle-role-id>"
   secret = "<approle-secret-id>"
   retry  = "15s"
   [vault.status]
   ping = "10s"
   ```
   > Replace `root`, the policy identity and the `vault.approle` credentials with your custom values.

5  Finally we can start a key server in a new window/tab:  
   `key server --config=server-config.toml --mtls-auth=ignore`

6. In the previous window/tab we now can connect to the server by:
   - `export KEY_CLIENT_TLS_CERT_FILE=app.cert`
   - `export KEY_CLIENT_TLS_KEY_FILE=app.key`
   - `key create app-key -k` // -k is required because we use self-signed certificates

7. Finally, we can derive and decrypt data keys from the previously created `app-key`:
   - `key derive app-key -k`
   - `key decrypt app-key -k <base64-ciphertext>`

***

### Recommendations

Here we show some additional configuration steps that can solve specific problems.

#### 1. Control who can create (master) keys.
In general, the key server as well as Vault can create and delete (master) keys.
The key server exposes the `/v1/key/create` and `v1/key/decrypt` REST API. Vault's
K/V store exposes an API for [creating](https://www.vaultproject.io/api/secret/kv/kv-v1.html#create-update-secret) and [deleting](https://www.vaultproject.io/api/secret/kv/kv-v1.html#delete-secret) secrets.

Now, you can control which one can create (or delete) (master) keys using the `keys-policy.hcl`.
If you want to e.g. grant the key server the permission to create **and** delete keys from Vault's
K/V store then use the following policy:
```
path "kv/*" {
   capabilities = [ "create", "read", "delete" ]
}
```
However, you can also grant only the permission to create **but not** to delete keys using:
```
path "kv/*" {
   capabilities = [ "create", "read" ]
}
```
You should **not** grant the key server the permission to `"update"` secret keys. It's not a
security issue if you do but it's a) not necessary and b) it can lead to data corruption in
distributed systems.

This policy **only** specifies whether the key server, **in general**, can create or delete
K/V entries. However, without a policy that explicitly grants access to the `/v1/key/create`
or `/v1/key/delete` API, only the root identity can perform those operations.
Therefore, you can define a key server policy that allows creating and deleting (master) keys
that start with `my-key-`:
```
 cat > create-and-delete-policy.toml <<EOF 
 paths = ["/v1/key/create/my-key-*", "/v1/key/delete/my-key-*"]
 EOF
```
Similarly you can e.g. only allow creating **but not** deleting (master) keys that start with `my-key-`:
```
 cat > create-only-policy.toml <<EOF 
 paths = ["/v1/key/create/my-key-*"]
 EOF
```

#### 2. Isolate Domains
Depending on your setup you may have multiple domains - e.g. `customer-A` and `customer-B`. Now, you may want
to use one central Vault instance managed by your security team as secure key store. For each `customer` you
set up a new key server that fetches the (master) keys from Vault. However, you want to make sure that the
key server of `customer-A` can **never** get access to the key material of `customer-B` and vice versa.

You can achieve this by assigning each key store an unique K/V prefix (e.g. `customer-A`) and grant that key
server only access to to its prefix using Vault's policy system:
```
path "kv/customer-A/*" {
   capabilities = [ "create", "read", "delete" ]
}
```
> Observe the `customer-A` prefix. You will need a separate policy and AppRole id/secret pair per domain.
> So each AppRole role ID must be assigned to the corresponding `kv/customer-...` policy.
 
Then you have to tell the key server to look for (master) keys under a prefix. Therefore, you have to adjust
the `vault` section of key server `A`:
```
[vault]
address = "<vault-address>"
name = "customer-A" # This is the prefix
[vault.approle]
id     = "<approle-role-id-for-customer-A-policy>"
secret = "<approle-secret-id-for-customer-A-policy>"
retry  = "15s"
[vault.status]
ping = "10s"
```
This isolation is separate and independent of [Vault Namespaces](https://www.vaultproject.io/docs/enterprise/namespaces/index.html) and can be used on top or instead of namespaces.