# Installation Instructions

* Download the Online or Offline Version of OpenHAB 2.0 from: <http://www.openhab.org/getting-started/downloads.html> or install via apt-get as stated here: http://docs.openhab.org/installation/index.html
* **PLEASE ENSURE TO USE SNAPSHOT RELEASE AS OF RECENT CHANGES IN OpenHAB2 AS OF 16.11.2016**
* Create a directory and unzip the files into this directory
* Download the MySensors binding from <https://github.com/tobof/openhab2-addons/blob/MySensors/addons/binding/org.openhab.binding.mysensors/target/org.openhab.binding.mysensors-2.0.0-SNAPSHOT.jar> **Klick on RAW**
* Place the binding in the _addons_ directory
* Start OH2 with _start.sh_ or _start.bat_
* In the console enter _feature:install openhab-transport-serial_
* In the console enter _logout_ to stop OH2
* Fire up OH2 again with _start.sh_ or _start.bat_
* Optional: Enter _log:set DEBUG org.openhab.binding.mysensors_ and _log:tail_ to receive debug messages
* Visit the PaperUI to check for a correct initialization of the MySensors binding: <http://localhost:8080/ui/index.html#/configuration/bindings>
* Optional: Visit <http://localhost:8080> to get an overview of the installed interfaces/uis

If the MySensors binding is listed you're ready to go!

Continue with the configuration!

<https://github.com/tobof/openhab2-addons/wiki/Configuration>