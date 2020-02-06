This API documentation assumes that there is a root identity `root.cert` (and the corresponding private key
`root.key`) in your working directory. Further, it assumes that the kes server root identity matches:
```bash
kes tool identity of root.cert
```

***

If there is no such identity in your working directory you can create it via:
```bash
kes tool identity new root --key=root.key --cert=root.cert
```
> Remember that you have to restart the kes server with the correct root identity.

***

## Key API

### Create Key

The **Create Key** endpoint creates a new named cryptographic key.

| Method   | Path                        |
|:--------:|:---------------------------:|
| POST     | /v1/key/create/*:name*      |

#### Sample Request
```bash
$ curl \
    --key root.key \
    --cert root.cert \
    --request POST \
    'https://127.0.0.1:7373/v1/key/create/my-key' -k
```

***

### Import Key

The **Import Key** endpoint imports a cryptographic key into the kes server.

| Method   | Path                        |
|:--------:|:---------------------------:|
| POST     | /v1/key/import/*:name*      |

#### Sample Request
```bash
$ curl \
    --key root.key \
    --cert root.cert \
    --request POST \
    --data '{"bytes":"uNta318uv2GvEmMs5U4HiIWE/GtrpADR0cYZg+nhrkI="}' \
    'https://127.0.0.1:7373/v1/key/import/my-key' -k
```

***

### Delete Key

The **Delete Key** endpoint deletes a new named cryptographic key.

*Please note that is a dangerous operations. Once a named key has been
deleted all data that has been encrypted with it cannot be decrypted
anymore, and therefore, is lost.*

| Method   | Path                        |
|:--------:|:---------------------------:|
| DELETE   | /v1/key/delete/*:name*      |

#### Sample Request
```bash
$ curl \
    --key root.key \
    --cert root.cert \
    --request POST \
    'https://127.0.0.1:7373/v1/key/delete/my-key' -k
```

***

### Generate Key

The **Generate Key** endpoint generates a new data encryption key (DEK) protected
by the named cryptographic key. It returns the DEK as plaintext and encrypted with
the named key. An application should use the plaintext DEK to e.g. encrypt some
application data and must remember the encrypted DEK (ciphertext) to decrypt the
application data in the future. 

| Method   | Path                        |
|:--------:|:---------------------------:|
| POST     | /v1/key/generate/*:name*    |

#### Sample Request
```bash
$ curl \
    --key root.key \
    --cert root.cert \
    --request POST \
    --data '{}' \
    'https://127.0.0.1:7373/v1/key/generate/my-key' -k
```

#### Sample Response
```JSON
{
  "plaintext": "TIDXCHZxPr84r7ktggCCW7otoz5T4zsRENi4THCjXPo=",
  "ciphertext": "eyJhZWFkIjoiQUVTLTI1Ni1HQ00iLCJpdiI6ImJWbHRZVDdpUEtxUjNFYWpvaHp3cmc9PSIsIm5vbmNlIjoiSWxqaHBNcWViUUF5d1MxbyIsImJ5dGVzIjoiYlpNL1liU0E4ZSswVnFSUDhaR2UvdDJHQThrbzRBeXcwNGZBam1KWkIxKzk2OTg4VXYwcFJmRjEvS3poM1hGeCJ9"
}
```

***

### Decrypt Key

The **Decrypt Key** endpoint decrypts an encrypted data encryption key (DEK) with
the named cryptographic key. It returns the plaintext DEK if and only if the encrypted
DEK is authentic and has been encrypted with the named key.

| Method   | Path                        |
|:--------:|:---------------------------:|
| POST     | /v1/key/decrypt/*:name*     |

#### Sample Request
```bash
$ curl \
    --key root.key \
    --cert root.cert \
    --request POST \
    --data '{"ciphertext":"eyJhZWFkIjoiQUVTLTI1Ni1HQ00iLCJpdiI6ImJWbHRZVDdpUEtxUjNFYWpvaHp3cmc9PSIsIm5vbmNlIjoiSWxqaHBNcWViUUF5d1MxbyIsImJ5dGVzIjoiYlpNL1liU0E4ZSswVnFSUDhaR2UvdDJHQThrbzRBeXcwNGZBam1KWkIxKzk2OTg4VXYwcFJmRjEvS3poM1hGeCJ9"}' \
    'https://127.0.0.1:7373/v1/key/decrypt/my-key' -k
```

#### Sample Response
```JSON
{
  "plaintext": "TIDXCHZxPr84r7ktggCCW7otoz5T4zsRENi4THCjXPo="
}
```

***

## Policy

### Write Policy

The **Write Policy** endpoint uploads a named policy to the kes server.

| Method   | Path                        |
|:--------:|:---------------------------:|
| POST     | /v1/policy/write/*:name*    |

#### Sample Request
```bash
$ curl \
    --key root.key \
    --cert root.cert \
    --request POST \
    --data '{"paths":["/v1/key/generate/my-key","/v1/key/decrypt/my-key"]}' \
    'https://127.0.0.1:7373/v1/policy/write/my-policy' -k
```

***

### Read Policy

The **Read Policy** endpoint downloads a named policy from the kes server.

| Method   | Path                        |
|:--------:|:---------------------------:|
| GET      | /v1/policy/read/*:name*     |

#### Sample Request
```bash
$ curl \
    --key root.key \
    --cert root.cert \
    --request GET \
    'https://127.0.0.1:7373/v1/policy/read/my-policy' -k
```

### Sample Response
```
{
  "paths": [
    "/v1/key/generate/my-key",
    "/v1/key/decrypt/my-key"
  ]
}
```

***

### List Policy

The **List Policy** endpoint lists all named policies present at the kes server.

| Method   | Path                        |
|:--------:|:---------------------------:|
| GET      | /v1/policy/list/*:pattern*     |

#### Sample Request
```bash
$ curl \
    --key root.key \
    --cert root.cert \
    --request GET \
    'https://127.0.0.1:7373/v1/policy/list/*' -k
```

### Sample Response
```
[
  "my-policy"
]
```

***

### Delete Policy

The **Delete Policy** endpoint deletes a named policy from kes server.
All identities that have been assigned to this policy will lose all
authorization privileges.  

| Method   | Path                        |
|:--------:|:---------------------------:|
| DELETE   | /v1/policy/delete/*:name*   |

#### Sample Request
```bash
$ curl \
    --key root.key \
    --cert root.cert \
    --request DELETE \
    'https://127.0.0.1:7373/v1/policy/delete/my-policy' -k
```