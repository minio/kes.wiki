## How to use AWS Secrets Manager (AWS-KMS) as key store

This guide shows how to setup a kes server that uses AWS Secrets Manager as a persistent key store protected by the AWS-KMS:
 1. [**AWS Secrets Manager**](https://github.com/minio/kes/wiki/AWS-KMS-and-AWS-Secrets-Manager#aws-secrets-manager)
 2. [**Setting up a kes server**](https://github.com/minio/kes/wiki/AWS-KMS-and-AWS-Secrets-Manager#setting-up-a-kes-server)

***

### AWS Secrets Manager

The [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) is basically a key-value store for secrets - like passwords, access tokens and cryptographic keys. AWS will encrypt these secrets via their [AWS-KMS](https://aws.amazon.com/kms/) service.

To create, retrieve and delete secrets at/from the AWS Secrets Manager you need an [AWS IAM user](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_identity-management.html) - i.e. an AWS access key and AWS secret key pair with sufficient [IAM policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) permissions. If you already have an IAM user / the access key and secret key, you can skip the following to steps:

1. Go to the [AWS console](https://console.aws.amazon.com/iam/home#/users) and create a new user.
   Use the `Programmatic access` type to create a new access key / secret key pair.
2. Attach policies to that user to grant access to the AWS Secrets Manager and the AWS-KMS.
   AWS has predefined policies (`SecretsManagerReadWrite` and ` AWSKeyManagementServicePowerUser`) that will work
   but will grant too many permissions. Your AWS IAM user needs to have to following permissions:
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Stmt1578498399136",
      "Action": [
        "secretsmanager:CreateSecret",
        "secretsmanager:DeleteSecret",
        "secretsmanager:GetSecretValue"
      ],
      "Effect": "Allow",
      "Resource": "*"
    },
    {
      "Sid": "Stmt1578498562539",
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey",
        "kms:Encrypt",
      ],
      "Effect": "Allow",
      "Resource": "*"
    }
  ]
}
```
> Note that this example policy grants access to all KMS and Secrets Manager resources. You can restrict that by
specifying a AWS ARN as resource.

### Setting up a kes server

First we need to generate a TLS private key and certificate for our kes server.
A kes server can **only** be used with TLS because of authentication & access
control. 

1. We now create a self-signed certificate. However, for a production setup you
   MUST use a certificate signed by CA (e.g. your internal CA or a public CA like
   [Let's Encrypt](https://letsencrypt.org)).
   - `openssl ecparam -genkey -name prime256v1 | openssl ec -out server.key`
   - `openssl req -new -x509 -days 365 -key server.key -out server.cert -subj "/C=/ST=/L=/O=/CN=localhost"`

2. Now you have a server.key and server.cert file. Next, we create the root identity:
   - `kes tool identity new --key="./root.key" --cert="root.cert" root`
     > Note that we create a private key (`root.key`) and a certificate (`root.cert`)
     > for TLS client authentication. Again, the certificate is not signed by a CA that
     > is trusted by the kes server. That is not a security issue per se since only clients
     > with public keys/certificates that are known to the server can perform operations based
     > on policies. 
     > However, we recommend to use client certificates that were issued by a trusted CA. Then
     > the kes server does not even accept connections from untrusted clients.
   - `kes tool identity of root.cert`

3. Since we don't want to give our applications root capabilities we also create an `app` identity:
   - `kes tool identity new --key="./app.key" --cert="app.cert" app`
   - `kes tool identity of app.cert`

4. Now we have defined all entities in our demo setup. Let's wire everything together by creating the
   config file `server-config.toml`:
   ```
   address = "127.0.0.1:7373"
   root = "<kes-tool-identity-of root.cert>"

   [tls]
   key  = "server.key"
   cert = "server.cert"

   [policy.prod-app] 
   paths      = [ "/v1/key/create/app-key", "/v1/key/generate/app-key" , "/v1/key/decrypt/app-key" ]
   identities = [ "<kes-tool-identity-of app.cert>" ]

   
   [keystore.aws.secrets_manager]
   address    = "secretsmanager.us-east-2.amazonaws.com" # Use the secrets manager in your region.
   region     = "us-east-2" # Use your region
   kms_key_id = "" # If you have your own AWS-KMS key, specify it here.

   [keystore.aws.secrets_manager.credentials]
   access_key    = "" # Your AWS Access Key
   secret_key    = "" # Your AWS Secret Key
   ```
5. Finally we can start a kes server in a new window/tab:  
   `kes server --config=server-config.toml --mtls-auth=ignore`

6. In the previous window/tab we now can connect to the server by:
   - `export KES_CLIENT_TLS_CERT_FILE=app.cert`
   - `export KES_CLIENT_TLS_KEY_FILE=app.key`
   - `kes key create app-key -k` // -k is required because we use self-signed certificates  
   Now, you should see the secret `app-key` at the [AWS Secrets Manager console](https://console.aws.amazon.com/secretsmanager/home)

7. Finally, we can derive and decrypt data keys from the previously created `app-key`:
   - `kes key derive app-key -k`
   - `kes key decrypt app-key -k <base64-ciphertext>`