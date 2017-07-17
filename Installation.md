# Installation Instructions

1.) Download the Online or Offline Version of OpenHAB 2.0 from: <http://www.openhab.org/getting-started/downloads.html> or install via apt-get as stated here: http://docs.openhab.org/installation/index.html

**PLEASE ENSURE TO USE SNAPSHOT RELEASE AS OF RECENT CHANGES IN OpenHAB2 AS OF 30.12.2016**
 
2.) Start OH2 with _start.sh_ or _start.bat_ or _service openhab2 start_ if it is not running already.

3.) If you started OH2 with the last command in 2.) you need to connect to the karaf console with: _ssh -p 8101 openhab@localhost_. The password is _habopen_.

4.) In the console enter _feature:install openhab-transport-serial_

5.) Download the MySensors binding from [>> BINDING DOWNLOAD <<](http://www.oberfoell.com/openhab2/org.openhab.binding.mysensors-2.2.0-SNAPSHOT.jar)

6.) Place the binding in the _addons_ directory. If you installed via apt it is: _/usr/share/openhab2/addons/_

7.) Optional: Enter _log:set DEBUG org.openhab.binding.mysensors_ and _log:tail_ to receive debug messages

8.) Enter _bundle:list_ in the karaf console to see all installed bundles. You should find "MySensors Binding" and "nrjavaserial" Active.

If the MySensors binding is listed you're ready to go!

Continue with the configuration!

<https://github.com/tobof/openhab2-addons/wiki/Configuration>