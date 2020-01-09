Denna beskrivning kommer att ha sina brister, eftersom jag dokumenterar i efterhand..
### Skapa SD-kort
* Ladda hem PiBakery <https://www.pibakery.org/download.html>
  * Gör följande val:   
  * Startup: 
     * On first Boot
     * Set user password to: ______________
     * Set hostname to: ______________
     * Setup WiFi
     * Network: ______________
     * Pass: ______________
     * Reboot
Klicka på "Write"
  * Välj SD-kort
  * Välj Operativsystem: "Raspian Lite"
### Installera OS
* Montera SD-kortet i PI:en och starta PI:en
* Datorn kommer att mala på en stund...
* Ta reda på/tilldela ett fast IP.nummer till PI:en i routern
* Anslut till PI:en via Putty
  * Log in as: pi
  * Password: ___________
* Kör följande kommandon för att uppdatera/uppgradera OS:et:

`sudo apt-get update`

`sudo apt-get upgrade -y`

`sudo apt-get install raspberrypi-kernel`

* Installera Docker, HassIO, (PIHole) och Portainer via [IOTStack](https://github.com/gcgarner/IOTstack/wiki/Getting-Started)
* Kolla i portainer att alla containrar går igång
* Logga in i home assistant (192.168.1.230:8123)
* Logga in i routern och tilldela fast ip till PI:en
* Installera Hass.io-tilläggen configuratior, node red och duckdns
* Regga domän på duckdns (hanterar https-inlogg, extern anslutning och mobil-appen.
* Port-forward i routern mot PI:en. Port 443 exponeras utåt 8123 inåt.


