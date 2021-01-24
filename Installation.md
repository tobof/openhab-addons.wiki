# Installation Instructions

1.) This guide assumes that you have already downloaded and installed OpenHab 3 from <https://www.openhab.org/download/>.
 
2.) Start OH3 with `start.sh` or `start.bat` or `service openhab3 start` if it is not running already.

3.) If you started OH3 with the last command in _2.)_ you need to connect to the Karaf console with `ssh -p 8101 openhab@localhost`. The password is `habopen`.

4.) In the console enter `feature:install openhab-transport-serial` and `feature:install openhab-core-io-transport-mqtt`.

5.) Download the MySensors binding from [>> BINDING DOWNLOAD <<](http://www.oberfoell.com/openhab3/org.openhab.binding.mysensors-3.1.0.jar)

6.) Place the binding in the _addons_ directory. If you installed via apt it is: _/usr/share/openhab2/addons/_

7.) Optional: Enter `log:set DEBUG org.openhab.binding.mysensors` and `log:tail` to receive debug messages.

8.) Enter `bundle:list` in the Karaf console to see all installed bundles. You should find "*MySensors Binding*" and "*nrjavaserial*" active.

If the MySensors binding is listed you're ready to go!

Continue with the [configuration](https://github.com/tobof/openhab2-addons/wiki/Configuration)!