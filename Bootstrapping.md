#Bootstrapping a new ISPng instance

##Getting ISPng and its dependencies

```shell
sudo su
add-apt-repository ppa:webupd8team/java
apt-get update
apt-get install git maven zookeeperd oracle-java8-installer

git clone https://github.com/Neutrinet/ISP-ng.git
cd ISP-ng
mvn clean install
```

##Setting up a dev environment

To easily get started developing and testing with live OpenVPN instances, a handy VM is supplied containing a few instances with a production-like config and self-signed certificates. 

1. Download the development VM [here](https://mega.co.nz/#!HEhBwRjD!wLDvoG8AkqbDeVm26pBt0Nrcor0u05obs3kTPfVuEyk) (user:neutrinet, password:password). This will take a considerable time to complete, so hit play on a Beyoncé record and be fabulous while waiting in front of your computer. Or continue with the next steps.
2. Download the CA certificates used by the VM and starter config for use with ISPng [here](https://mega.co.nz/#!ORJDAZaI!mExNn-N7CbcEvi6OuxzLRjDRdqHDJdvTAmuVUyfHYuo). These files are not tracked by git, it's easiest to just move 'em into the ISP-ng folder
3. Congrats, the boring part is over. Now, you need to initialize ISPng. Do this by executing following command

The bootstrap command will create two things:
- A bootstrap user, email: boot@strap.be, password: password, which you can use to generate unlock keys for creating your own account and in the process checking if everything functions as expected
- It will add the dev range used by the OpenVPN instances (192.168.221.0 and fd01:2345::/36)

```shell
cd /to/ISP-ng
java -cp target/ISP-NG-VPN-jar-with-dependencies.jar Bootstrap
```
##Running ISPng

1. Adjust the config.properties to match the dev VM
2. Start ISPng by 
```shell
cd /to/ISP-ng
java -jar target/ISP-NG-VPN-jar-with-dependencies.jar
```

Done! Because we feel you did an excellent job following the guide above, here is a [reward](https://www.flickr.com/photos/sheeprus/3692299873/in/photolist-6Ch17D-4GuFCD-4DNdsR-5V4aJK-5NCHv2-q3hrG-41pbNo-LHtF-4HsH7t-b2GAZP-ciJSu3-dHLVJP-hZxeos-gJDzDb-hKUTsz-6WyaeN-JdHFs-apH4c9-6qNs2-6Dg6fE-6jJ9m2-ismea-h7Ua6H-5CuMGk-gJEmNZ-chVzjd-6Wy8B9-akSPes-aT8y1n-oxuuEK-8THiEJ-ciJLiw-b6u5p2-doykdt-dWSByq-6gqN5n-9117E-dTsyWp-6dv2iR-dQZP6o-APevQ-foY398-aqMyvB-gUSWwM-b2GLVg-7szpy-6Wy4i3-2YB5Rd-6ssGqV-6Doqnd).
