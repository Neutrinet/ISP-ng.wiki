This page aims to guide you through the steps to put ISPng in production. If you haven't run ISPng before, it is recommended to [setup a dev environment](https://github.com/Neutrinet/ISP-ng/wiki/Bootstrapping) first, to get to know the stack.

## OpenVPN setup

This guide assumes you have done the following:

1. Have a Debian-based instance ready (Debian 8 'Jessie' or higher, Ubuntu 15.04 or higher)
2. Create a CA certificate, which will only be used to sign the client certificates, as to establish mutual trust upon connection.
3. Have a range of public IPs which can be routed through your host (as a friendly reminder, take a look at BCP-38 to make sure you don't open up your network too much).
4. Decided on a public IP to use for ISPng, on which it will serve its API, and if wanted, related frontends.
5. Have a keypair (self-signed or signed by a trusted CA) for the API, as it's HTTPS only. That is to say, you can run it via HTTP but then we will come and steal all your data and make your server [explode](http://plaintext.is.so.bad/api/explode?nuke=yes). You have been warned.

## The fun stuff
### Keypair config

At first, we'll import your CA cert and key into a Java keystore. You can use following commands to do exactly that:

Next, same exercise, but for the API cert and key:

### OpenVPN config

You can find a template config below, which is used in production at Neutrinet. It requires some additional files, which are to be shared by all your VPN instances. You can find those below.



> If you want to allow smartcards (e.g. the Belgian eID), you will have to include the root CA's of said entities to your CA.crt, by simply concatenating all the BASE64-armored files.

## Finishing touches

If ISPng works well, you probably want it to be started automatically at boot. As we aim to please, you can find a SystemD service definition file here, along with simple instructions on how to activate it. If you don't run SystemD because of things, we'd appreciate it if you could help us make a decent script for SysV and/or Upstart. But it'll probably be a lot simpler to use SysD.