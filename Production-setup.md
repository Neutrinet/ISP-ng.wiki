This page aims to guide you through the steps to put ISPng in production. If you haven't run ISPng before, it is recommended to [setup a dev environment](https://github.com/Neutrinet/ISP-ng/wiki/Bootstrapping) first, to get to know the stack.

## OpenVPN setup

This guide assumes you have done the following:

1. Create a CA certificate, which will only be used to sign the client certificates, as to establish mutual trust upon connection.
2. Have a range of public IPs which can be routed through your firewall (as a friendly reminder, take a loop at BCP-38 to make sure you don't open up your network too much).
3. Decided on a public IP to use for ISPng, on which it will serve its API, and if wanted, related frontends.
4. Have a keypair (self-signed or signed by a trusted CA) for the API, as its HTTPS only. That is to say, you can run it via HTTP but then we will come and steal all your data and make your server explode (http://plaintext.is.so.bad/api/explode?nuclear=yes). You have been warned.