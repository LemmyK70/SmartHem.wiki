Denna beskrivning kommer att ha sina brister, eftersom jag dokumenterar i efterhand..
* Förbered SD-kort med Raspbian (mellaninstallationen, så att man får ett GUI..)
* Installera Docker, HassIO, (PIHole) och Portainer via [IOTStack](https://github.com/gcgarner/IOTstack/wiki/Getting-Started)
* Kolla i portainer att alla containrar går igång
* Logga in i home assistant (192.168.1.230:8123)
* Logga in i routern och tilldela fast ip till PI:en
* Installera Hass.io-tilläggen configuratior, node red och duckdns
* Regga domän på duckdns (hanterar https-inlogg, extern anslutning och mobil-appen.
* Port-forward i routern mot PI:en. Port 443 exponeras utåt 8123 inåt.


