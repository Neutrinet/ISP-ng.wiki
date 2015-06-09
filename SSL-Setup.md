As the API server is SSL-only, you need to create and import your certificate (self-signed or valid) into a Java KeyStore. Following steps describe how to do so for a SSL cert provided by [Gandi](http://www.gandi.net)

## Keystore generation

`cat GandiStandardSSLCA.pem certificate.pem certificate.key > keypair_with_intermediate.pem` # Gandi intermediate needs to be included in the cert chain for Firefox, otherwise it goes bananas saying "sec_unkown_issuer"

`openssl pkcs12 -export -in keypair_with_intermediate.pem -out server.p12 -name "vpn.neutrinet.be" # convert to PKCS12`

Set export password, use this in the following step

`keytool -importkeystore -deststorepass <pwd> -destkeypass <pwd> -destkeystore neutrinet.keystore -srckeystore server.p12 -srcstoretype PKCS12 -srcstorepass <p12 export pwd> -alias vpn.neutrinet.be # import into keystore`