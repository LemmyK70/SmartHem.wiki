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

* Byte av lösenord för pi:

`passwd`

* Byte av lösenord för pi:

`sudo passwd root`

Ställa in så att putty (SSH) kan logga in som root (i sshd_config-filen):

`nano /etc/ssh/sshd_config`

Lägg till följande rad:

`PermitRootLogin yes`

Spara sshd_config [ctrl]+x,[enter],[enter]

Logga ut från putty och logga sedan in igen med root.

Byt användarnamn (istället för pi):

`usermod -l nyttnamn-d /home/nyttnamn -m pi`

Logga ut från putty och logga sedan in igen med det nya användarnamnet.

Låsa root-kontot:

`sudo passwd -l root`

Inaktivera root-kontots möjlighet att logga in via putty (SSH):

`sudo nano /etc/ssh/sshd_config`

Ändra följande rad:

`PermitRootLogin yes`

till

`PermitRootLogin no`

Slå av sudo-lösenordskontroll för den nya användaren:

sudo nano /etc/sudoers.d/010_pi-nopasswd

Ändra från
`pi`

till

`nyttnamn`

Spara 010_pi-nopasswd [ctrl]+x,[enter],[enter]

Byt namn på sudo-filen från pi till nyttnamn:

`sudo mv /etc/sudoers.d/010_pi-nopasswd /etc/sudoers.d/010_haadmin-nopasswd`

Kolla och ev. ändra värdnamn (host name) från raspberrypi till valfritt:

`Sudo nano /etc/hosts`


* Installera Docker, HassIO, (PIHole) och Portainer via [IOTStack](https://github.com/gcgarner/IOTstack/wiki/Getting-Started)
* Kolla i portainer att alla containrar går igång
* Logga in i home assistant (192.168.1.230:8123)
* Logga in i routern och tilldela fast ip till PI:en
* Installera Hass.io-tilläggen configuratior, node red och duckdns
* Regga domän på duckdns (hanterar https-inlogg, extern anslutning och mobil-appen.
* Port-forward i routern mot PI:en. Port 443 exponeras utåt 8123 inåt.