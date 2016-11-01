Back to [Capsule Based System Firmware Update](Capsule-Based-System-Firmware-Update)

These instructions generate a new PKCS7 Certificate Chain using OpenSSL command line utilities.

**NOTE:** These instructions only cover how to generate a new PKCS7 Certificate Chain.  It is up to the product owner to properly handle and protect a PKCS7 Certificate Chain used to sign capsule based system firmware update images. 

## Setup OpenSSL Command Line Utilities Environment
---------------------------------------------------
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

## Generate a new PKCS7 Certificate Chain
-----------------------------------------
**NOTE:** User MUST set a UNIQUE prefix on all files when generating a new certificate.  The prefix used in all examples below is `New`.

Generate a new key:

```
openssl genrsa -aes256 -out NewRoot.key 2048
```

Generate a new certificate:

```
openssl req -new -x509 -days 3650 -key NewRoot.key -out NewRoot.crt
openssl x509 -in NewRoot.crt -out NewRoot.cer -outform DER
openssl x509 -inform DER -in NewRoot.cer -outform PEM -out NewRoot.pub.pem
```

## Generate Sub Certificate
---------------------------

Generate key:

```
openssl genrsa -aes256 -out NewSub.key 2048
```

Generate certificate:

```
openssl req -new -days 3650 -key NewSub.key -out NewSub.csr
openssl ca -extensions v3_ca -in NewSub.csr -days 3650 -out NewSub.crt -cert NewRoot.crt -keyfile NewRoot.key
openssl x509 -in NewSub.crt -out NewSub.cer -outform DER
openssl x509 -inform DER -in NewSub.cer -outform PEM -out NewSub.pub.pem
```

## Generate User Certificate
----------------------------

Generate key:

```
openssl genrsa -aes256 -out NewCert.key 2048
```

Generate certificate:

```
openssl req -new -days 3650 -key NewCert.key -out NewCert.csr
openssl ca -in NewCert.csr -days 3650 -out NewCert.crt -cert NewSub.crt -keyfile NewSub.key
openssl x509 -in NewCert.crt -out NewCert.cer -outform DER
openssl x509 -inform DER -in NewCert.cer -outform PEM -out NewCert.pub.pem
```

Convert Key and Certificate for signing.  Ppassword is removed with `-nodes` flag.

```
openssl pkcs12 -export -out NewCert.pfx -inkey NewCert.key -in NewCert.crt
openssl pkcs12 -in NewCert.pfx -nodes -out NewCert.pem
```

## Verify new PKCS7 Certificate Chain
-------------------------------------

Sign:

```
openssl smime -sign -binary -signer NewCert.pem -outform DER -md sha256 -certfile NewSub.pub.pem -out test.bin.p7 -in test.bin
```

Verify:

```
openssl smime -verify -inform DER -in test.bin.p7 -content test.bin -CAfile NewRoot.pub.pem -out test.org.bin
```

Back to [Capsule Based System Firmware Update](Capsule-Based-System-Firmware-Update)