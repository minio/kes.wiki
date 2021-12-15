This is the Getting Started guide. Here we show how to setup a local KES server
that stores keys in-memory. Therefore, all keys will be gone once the KES server
has been shut down.

```
                   ╔══════════════════════════════════════════╗
┌────────────┐     ║   ┌────────────┐          ┌───────────┐  ║
│ KES Client ├─────╫───┤ KES Server ├──────────┤ In-Memory │  ║
└────────────┘     ║   └────────────┘          └───────────┘  ║
                   ╚══════════════════════════════════════════╝
```


***

### 1. Install KES
If you haven't installed KES yet, [install](https://github.com/minio/kes#install) it first.

### 2. Setup the server
A KES server can only be run with TLS - since [secure-by-default](https://en.wikipedia.org/wiki/Secure_by_default). Here we use self-signed certificates for simplicity.

#### 2.1 Generate a TLS private key and certificate for the KES server.
The following command will generate a new TLS private key `server.key` and
a X.509 certificate `server.crt` that is self-signed and issued for the IP `127.0.0.1`
and DNS name `localhost` (as SAN). You may want to customize the command to match your
setup.
 ```sh
kes tool identity new --server --key server.key --cert server.crt --ip "127.0.0.1" --dns localhost
```
> Any other tooling for X.509 certificate generation works as well. For example, you could use `openssl`:
> ```
> $ openssl ecparam -genkey -name prime256v1 | openssl ec -out server.key
>
> $ openssl req -new -x509 -days 30 -key server.key -out server.crt \
>    -subj "/C=/ST=/L=/O=/CN=localhost" -addext "subjectAltName = IP:127.0.0.1"
> ```

#### 2.2 Create the root identity
As the root identity we can perform any operation without having to worry about policies for now.
A new identity can be created via:
```sh
kes tool identity new --key=root.key --cert=root.crt root
```
The identity of the new `root.crt` can be displayed via:
```sh
kes tool identity of root.crt

Identity:  3ecfcdf38fcbe141ae26a1030f81e96b753365a46760ae6b578698a97c59fd22
```

#### 2.3 Server configuration
 
Here we use a minimal KES server configuration - `config.yml`- with an in-memory key store
which will **not** persist keys:

```yaml
address: 0.0.0.0:7373

admin:
  # Insert the identity of your 'root.crt' here.
  identity: 3ecfcdf38fcbe141ae26a1030f81e96b753365a46760ae6b578698a97c59fd22

tls:
  key:  server.key
  cert: server.crt
```

#### 2.4 Start the KES server
Now, switch to a new terminal window and start the KES server:
```sh
kes server --config config.yml --auth off
```
> `--auth=off` is required since our `root.crt` certificates is self-signed

![Server startup](https://raw.githubusercontent.com/wiki/minio/kes/images/KES-server-startup.png)

### 3. Use the client CLI
Now, we try to connect to the KES server, create a new secret key, derive a new data key
and then decrypt the data key ciphertext.

#### 3.1 Specify the mTLS client private key and X.509 certificate
Switch back to the previous terminal window to set the following environment variables:
```
export KES_CLIENT_KEY=root.key
export KES_CLIENT_CERT=root.crt
```

#### 3.2 Create a new secret key
``` 
kes key create -k my-key
```
> We have to specify `-k` since we use self-signed certificates.

#### 3.3 Derive a new data key plaintext/ciphertext pair
```
kes key derive -k my-key
```

You will see some output similar to:
```
{
  plaintext : ...
  ciphertext: ...
}
```
The plaintext is a base64-encoded 256-bit key. 
The ciphertext is the plaintext key encrypted with `my-key` at the server.

#### 3.4 Decrypt the ciphertext and get back the original plaintext key:  
```
kes key decrypt -k my-key <base64-ciphertext>
```

***

For more CLI commands see: `kes --help`
```
Usage:
    kes [options] <command>

Commands:
    server                   Starts a KES server.
    key                      Manage secret keys.
    log                      Work with server logs.
    policy                   Manage the kes server policies.
    identity                 Assign policies to identities.
    tool                     Run specific key and identity management tools.

    -v, --version            Print version information.
    -u, --update             Update kes to latest release.
    -h, --help               Show this list of command line options.
```