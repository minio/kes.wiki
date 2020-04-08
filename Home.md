Welcome to the KES wiki! Here, you can find information about [MinIO](https://min.io)'s KES project - including architecture and configuration guides, best practices and general documentation.

### First steps

 - If you've never used KES before you may want to take look at our [Getting Started Guide](https://github.com/minio/kes/wiki/Getting-Started) and start your first KES server today.
 - If you want to learn more about KES and how a KES server works then you may want to checkout our [Concepts](https://github.com/minio/kes/wiki/Concepts) overview.

In general, KES is a tool for managing and distributing cryptographic keys in large and distributed systems. It decouples applications from central key-management systems to make key-management scalable again.

*KES*, 
 - *as a stateless service, can scale horizontally with your applications.*
 - *as a minimal and use-case specific system, is very easy to configure and manage.*
 - *as open source project, relies only on common web technologies and is designed to be [secure-by-default](https://en.wikipedia.org/wiki/Secure_by_default).*

***

## Key Store Guides

 - **[Hashicorp Vault](https://github.com/minio/kes/wiki/Hashicorp-Vault-Keystore)**
 - **[AWS SecretsManager](https://github.com/minio/kes/wiki/AWS-Secrets-Manager)**
 - **[Filesystem](https://github.com/minio/kes/wiki/Filesystem-Keystore)**

## KMS Guides
  
 - **[Hashicorp Vault](https://github.com/minio/kes/wiki/Hashicorp-Vault-as-KMS)**
 - **[AWS-KMS](https://github.com/minio/kes/wiki/AWS-KMS)**

## API Documentation

 - **[Server API](https://github.com/minio/kes/wiki/Server-API)**
 - **[Go SDK API](https://pkg.go.dev/github.com/minio/kes?tab=doc)**

## Miscellaneous

 - **[MinIO Object Storage](https://github.com/minio/kes/wiki/MinIO-Object-Storage)**
 - **[TLS Proxies](https://github.com/minio/kes/wiki/TLS-Proxy)**