This page aims to guide you through the steps to put ISPng in production. If you haven't run ISPng before, it is recommended to [bootstrap a dev environment](https://github.com/Neutrinet/ISP-ng/wiki/Bootstrapping) first, to get to know the stack.

## OpenVPN setup

This guide assumes you have done the following:

1. Have a Debian-based instance ready (Debian 8 'Jessie' or higher, Ubuntu 15.04 or higher)
2. Create a CA certificate, which will only be used to sign the client certificates, as to establish mutual trust upon connection.
3. Have a range of public IPs which can be routed through your host (as a friendly reminder, take a look at [BCP-38 to make sure you don't open up your network too much).
4. Decided on a public IP to use for ISPng, on which it will serve its API, and if wanted, related frontends.
5. Have a keypair (self-signed or signed by a trusted CA) for the API, as it's served HTTPS only. That is to say, you can run it via HTTP but then we will come and steal all your data and make your server [explode](http://plaintext.is.so.bad/api/explode?nuke=yes). You have been warned.

## The fun stuff
### Keypair config

At first, we'll import your CA cert and key into a Java keystore. You can use following commands to do exactly that:

Next, same exercise, but for the API cert and key:

### OpenVPN config

You can find a template config below, which is used in production at Neutrinet. It requires some additional files, which are to be shared by all your VPN instances. You can find those below.

If you want to run multiple OpenVPN instances, e.g. at multiple port and/or varying between TCP and UDP, change the management port number per instance so that they are unique. ISPng can handle multiple OpenVPN instances, but needs to be able to connect all of them via their management interface.

<pre>
# Allow scripts to be called from OpenVPN
script-security 3

# We would like to be a server
mode server
tls-server

# Yes, of course we want IPv6
tun-ipv6

# Needed for Windows (https://community.openvpn.net/openvpn/wiki/Topology)
topology subnet

# Which local IP address should OpenVPN
# listen on? (optional)
# local [IP]

# Which TCP/UDP port should OpenVPN listen on?
# If you want to run multiple OpenVPN instances
# on the same machine, use a different port
# number for each one.  You will need to
# open up this port on your firewall.
port 1194

# TCP or UDP server?
proto tcp-server
;proto udp

# "dev tun" will create a routed IP tunnel,
# "dev tap" will create an ethernet tunnel.
# Use "dev tap0" if you are ethernet bridging
# and have precreated a tap0 virtual interface
# and bridged it with your ethernet interface.
# If you want to control access policies
# over the VPN, you must create firewall
# rules for the the TUN/TAP interface.
# On non-Windows systems, you can give
# an explicit unit number, such as tun0.
# On Windows, use "dev-node" for this.
# On most systems, the VPN will not function
# unless you partially or fully disable
# the firewall for the TUN/TAP interface.
;dev tap
dev tun

# Interface init
up /etc/openvpn/interface-up.sh
down /etc/openvpn/interface-down.sh

# Management interface
management 127.0.0.1 12345
# Authentication is to be done via the mgmt
# channel, by ISPng
management-client-auth

# SSL/TLS root certificate (ca), certificate
# (cert), and private key (key).  Each client
# and the server must have their own cert and
# key file.  The server and all clients will
# use the same ca file.
#
# See the "easy-rsa" directory for a series
# of scripts for generating RSA certificates
# and private keys.  Remember to use
# a unique Common Name for the server
# and each of the client certificates.
#
# Any X509 key management system can be used.
# OpenVPN can also use a PKCS #12 formatted key file
# (see "pkcs12" directive in man page).
ca keys/ca.crt
cert keys/server.crt
key keys/server.key  # This file should be kept secret

# Diffie hellman parameters.
# Generate your own with:
#   openssl dhparam -out dh1024.pem 1024
# Substitute 2048 for 1024 if you are using
# 2048 bit keys.
dh keys/dh4096.pem

# Suppose that you want to enable different
# firewall access policies for different groups
# of clients.  There are two methods:
# (1) Run multiple OpenVPN daemons, one for each
#     group, and firewall the TUN/TAP interface
#     for each group/daemon appropriately.
# (2) (Advanced) Create a script to dynamically
#     modify the firewall in response to access
#     from different clients.  See man
#     page for more info on learn-address script.

# Scripts to add routes for the clients to
# their tun interface
learn-address ./learn-ip.sh

# The keepalive directive causes ping-like
# messages to be sent back and forth over
# the link so that each side knows when
# the other side has gone down.
# Ping every 10 seconds, assume that remote
# peer is down if no ping received during
# a 120 second time period.
keepalive 10 120

# Select a cryptographic cipher.
# This config item must be copied to
# the client config file as well.
;cipher BF-CBC        # Blowfish (default)
;cipher AES-128-CBC   # AES
;cipher DES-EDE3-CBC  # Triple-DES

# Enable compression on the VPN link.
# If you enable it here, you must also
# enable it in the client config file.
comp-lzo

# The maximum number of concurrently connected
# clients we want to allow.
;max-clients 100

# It's a good idea to reduce the OpenVPN
# daemon's privileges after initialization.
#
# You can uncomment this out on
# non-Windows systems.
user openvpn
group openvpn

# The persist options will try to avoid
# accessing certain resources on restart
# that may no longer be accessible because
# of the privilege downgrade.
persist-key
persist-tun

# Output a short status file showing
# current connections, truncated
# and rewritten every minute.
status openvpn-status.log

# By default, log messages will go to the syslog (or
# on Windows, if running as a service, they will go to
# the "\Program Files\OpenVPN\log" directory).
# Use log or log-append to override this default.
# "log" will truncate the log file on OpenVPN startup,
# while "log-append" will append to it.  Use one
# or the other (but not both).
;log         openvpn.log
;log-append  openvpn.log

# Set the appropriate level of log
# file verbosity.
#
# 0 is silent, except for fatal errors
# 4 is reasonable for general usage
# 5 and 6 can help to debug connection problems
# 9 is extremely verbose
verb 3

# Silence repeating messages.  At most 20
# sequential messages of the same message
# category will be output to the log.
;mute 20
</pre>

learn-IP.sh script:
<pre>
#!/bin/bash

##
# learn-address script which allow
# OpenVPN to run on both TCP and UDP
# with the same range of address on both
# protocol.
#
# wannes@neutrinet.be -- 2014
# tgouverneur -- 2014
##

if [ $# -lt 2 ]; then
  exit 0;
fi
action=$1;
addr=$2;

case ${action} in
    add)
        # Make sure if where route is added is up
	/usr/bin/sudo /sbin/ip link set dev ${dev} up

	v6shorthand="::";

	logger "[VPN] Deleting addr ${addr}" >> /tmp/learn.log
        if [[ $addr =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]
	then
		/usr/bin/sudo /sbin/ip route del ${addr}/32;
	else
		/usr/bin/sudo /sbin/ip -6 route del ${addr};
	fi

        logger "[VPN] Adding addr ${addr} -> ${dev}" >> /tmp/learn.log

	if [[ $addr =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]
	then
		/usr/bin/sudo /sbin/ip route add ${addr}/32 dev ${dev};
	else
        	/usr/bin/sudo /sbin/ip -6 route add ${addr} dev ${dev};
	fi
    ;;
    delete)
        # Actually do nothing, it will be removed next time the client connects
        # to any of the instances.
    ;;
    *)
    ;;
esac

exit 0;
</pre>

> If you want to allow smartcards (e.g. the Belgian eID), you will have to include the root CA's of said entities to your CA.crt, by simply concatenating all the BASE64-armored files -- called [CA stacking](https://community.openvpn.net/openvpn/wiki/Using_Certificate_Chains).

## Finishing touches

If ISPng works well, you probably want it to be started automatically at boot. As we aim to please, you can find a SystemD service definition file [here](https://github.com/Neutrinet/ISP-ng/tree/master/systemd), along with simple instructions on how to activate it. If you don't run SystemD because of things, we'd appreciate it if you could help us make a decent script for SysV and/or Upstart. But it'll probably be a lot simpler to use SysD.