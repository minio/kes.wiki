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
    https://127.0.0.1:7373/v1/key/create/my-key -k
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
    https://127.0.0.1:7373/v1/key/import/my-key -k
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
    https://127.0.0.1:7373/v1/key/delete/my-key -k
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
    https://127.0.0.1:7373/v1/key/generate/my-key -k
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
    https://127.0.0.1:7373/v1/key/decrypt/my-key -k
```

#### Sample Response
```JSON
{
  "plaintext": "TIDXCHZxPr84r7ktggCCW7otoz5T4zsRENi4THCjXPo="
}
```