# Enable the use of Self-signed certs in Bitwarden Self Hosted environment

*Compatible with MacOS 15+ and IOS 13+ 

## Creating Keys

Create a CA key (your own little on-premise Certificate Authority):

        openssl genpkey -algorithm RSA -aes128 -out private-ca.key -outform PEM -pkeyopt rsa_keygen_bits:2048

Note: instead of -aes128 you could also use the older -des3.

1. Create a CA certificate:

        openssl req -x509 -new -nodes -sha256 -days 3650 -key private-ca.key -out self-signed-ca-cert.crt

Note: the -nodes argument prevents setting a pass-phrase for the private key (key pair) in a test/safe environment, otherwise you'll have to input the pass-phrase every time you start/restart the server.


2. Create a bitwarden key:

        openssl genpkey -algorithm RSA -out bitwarden.key -outform PEM -pkeyopt rsa_keygen_bits:2048


3. Create the bitwarden certificate request file:

        openssl req -new -key bitwarden.key -out bitwarden.csr


4. Create a text file bitwarden.ext with the following content, change the domain names to your setup.

        authorityKeyIdentifier=keyid,issuer
        basicConstraints=CA:FALSE
        keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
        extendedKeyUsage = serverAuth
        subjectAltName = @alt_names

        [alt_names]
        DNS.1 = bitwarden.local
        DNS.2 = www.bitwarden.local


5. Create the bitwarden certificate, signed from the root CA:

        openssl x509 -req -in bitwarden.csr -CA self-signed-ca-cert.crt -CAkey private-ca.key -CAcreateserial -out bitwarden.crt -days 365    -sha256 -extfile bitwarden.ext

Note: As of April 2019 iOS 13+ and macOS 15+, the server certificate can not have an expiry > 825 and must include ExtendedKeyUsage extension https://support.apple.com/en-us/HT210176

Reference - https://bitwarden.com/help/article/certificates/

## Assigning certs in Bitwarden Server

1. Copy the certificates to .BWDATA and edit config.yml

* A Server Certificate (certificate.crt) or bitwarden.crt 
* A Private Key (private.key) or bitwarden.key
* A CA Certificate (ca.crt) or self-signed-ca-cert.crt


The following values in config.yml:

        ssl_certificate_path: /etc/ssl/your.domain/certificate.crt
        ssl_key_path: /etc/ssl/your.domain/private.key
        ssl_ca_path: /etc/ssl/your.domain/ca.crt

Map to the following files on the host:

        ./bwdata/ssl/your.domain/certificate.crtCopy the certificates to .BWDATA and edit config.yml
        ./bwdata/ssl/your.domain/private.key
        ./bwdata/ssl/your.domain/ca.crt

2. Rebuild and Restart Bitwarden

        ./bitwarden.sh rebuild

        ./bitwarden.sh restart


## Add the root certificate and the bitwarden certificate to client computers.

### For ArchLinux 
(Reference - https://wiki.archlinux.org/title/Transport_Layer_Security#Trust_a_certificate_authority_system-wide )

1. Copy the CA cert and Bitwarden cert to the linux system

2. Issue the following command to trust the certs

        trust anchor ca.crt
and

        trust anchor certificate.crt


### For IOS

1. Copy the files to the IOS device (email yourself, dropbox, icloud, etc..)

2. On the device, tap on the cert(s) 

3. Go to 'Settings > General > Profile ' (or 'Settings > Profile')

4. Install and Verify

5. Go to 'Settings > About > Certificate Trust Settings' (way down the list) 
Enable the cert(s)


### For MacOS/Macbook

1. Copy the certs to the laptop

2. Open each cert with Keychain Access

3. Install and Trust All for the cert(s)



