Back to [Capsule Based System Firmware Update](Capsule-Based-System-Firmware-Update)

These instructions generate a new self-signed X.509 Certificate Chain using OpenSSL command line utilities for demonstration purpose in capsule signing.

**NOTE:** These instructions only cover how to generate a new X.509 Certificate Chain.  It is up to the product owner to properly handle and protect a the cryptographic pair of private keys and public X.509 certificates used to sign capsule based system firmware update images. 

## Setup OpenSSL Command Line Utilities Environment

**NOTE:** Below steps are required for Windows. Linux may have setup the OpenSSL environment correctly.

``` 
set OPENSSL_HOME=c:\home\openssl\openssl-[version]
set OPENSSL_CONF=%OPENSSL_HOME%\apps\openssl.cnf
```

When OpenSSL (`req` or `ca` command) is used to generate certificates, OpenSSL uses the `openssl.cnf` file for configuration data.  The `-config path/to/openssl.cnf` flag can be used to provide a different path to a config file.

The `openssl.cnf` file must be reviewed to find the current CA path setting.

    [ CA_default ]
        dir = ./demoCA              # Where everything is kept

The following initialization steps may be required:

```
rd ./demoCA /S/Q
mkdir ./demoCA
echo "" > ./demoCA/index.txt
echo 01 > ./demoCA/serial
mkdir ./demoCA/newcerts
```

## Generate a new Self-signed X.509 Certificate Chain

**NOTE:**  The following steps demonstrate how to generate 3-layer certificate chain (RootCA -> IntermediateCA -> SigningCert) with OpenSSL commands.  The user user MUST set a UNIQUE prefix on all three different certificates.  The prefix used in all examples below is `New`. 

## Generate the Root Pair

Generate a Root Key:

```
openssl genrsa -aes256 -out NewRoot.key 2048
```

Generate a self-signed Root Certificate:

```
openssl req -new -x509 -days 3650 -key NewRoot.key -out NewRoot.crt
openssl x509 -in NewRoot.crt -out NewRoot.cer -outform DER
openssl x509 -inform DER -in NewRoot.cer -outform PEM -out NewRoot.pub.pem
```

## Generate the Intermediate Pair

Generate the Intermediate Key:

```
openssl genrsa -aes256 -out NewSub.key 2048
```

Generate the Intermediate Certificate:

```
openssl req -new -days 3650 -key NewSub.key -out NewSub.csr
openssl ca -extensions v3_ca -in NewSub.csr -days 3650 -out NewSub.crt -cert NewRoot.crt -keyfile NewRoot.key
openssl x509 -in NewSub.crt -out NewSub.cer -outform DER
openssl x509 -inform DER -in NewSub.cer -outform PEM -out NewSub.pub.pem
```

## Generate User Key Pair for Data Signing

Generate User Key:

```
openssl genrsa -aes256 -out NewCert.key 2048
```

Generate User Certificate:

```
openssl req -new -days 3650 -key NewCert.key -out NewCert.csr
openssl ca -in NewCert.csr -days 3650 -out NewCert.crt -cert NewSub.crt -keyfile NewSub.key
openssl x509 -in NewCert.crt -out NewCert.cer -outform DER
openssl x509 -inform DER -in NewCert.cer -outform PEM -out NewCert.pub.pem
```

Convert Key and Certificate for signing.  Password is removed with `-nodes` flag for convenience in this demonstration.

```
openssl pkcs12 -export -out NewCert.pfx -inkey NewCert.key -in NewCert.crt
openssl pkcs12 -in NewCert.pfx -nodes -out NewCert.pem
```

## Verify Data Signing & Verification with new X.509 Certificate Chain

Sign a Binary File to generate a detached PKCS7 signature:

```
openssl smime -sign -binary -signer NewCert.pem -outform DER -md sha256 -certfile NewSub.pub.pem -out test.bin.p7 -in test.bin
```

Verify PKCS7 Signature of a Binary File:

```
openssl smime -verify -inform DER -in test.bin.p7 -content test.bin -CAfile NewRoot.pub.pem -out test.org.bin
```

Back to [Capsule Based System Firmware Update](Capsule-Based-System-Firmware-Update)