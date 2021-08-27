## Adresacja IPv4
W ramach [HSWAN](https://wiki.hackerspace.pl/projects:hswan) dysponujemy adresacją 10.14.0.0/16.

Aktualnie używany subnet: 10.14.22.0/24

Przeznaczenie adresacji:
* 10.14.22.1 – 10.14.22.9 – infra sieciowa:
  - 10.14.22.1 – centralka
  - ~~10.14.22.2 - wiadro~~ down
  - ~~10.14.22.3 – ramowy-zgred~~ (raczej permanentny down, prawdopodobne uszkodzenie płyty, nie daje oznak życia)
  - 10.14.22.4 – 3com
* 10.14.22.10 – 10.14.22.19 – lokalne usługi:
  - 10.14.22.10 - temp, at (hs-rpi0)
  - 10.14.22.11 - homeassistant (hs-rpi1)
  - ~~10.14.22.13 - zamek (tasmota)~~ down
  - 10.14.22.14 - mikrotik
  - 10.14.22.15 – blade-test (Ubuntu na blade1, hostuje wirtualkę z testową IPĄ oraz dockera z produkcyjnym reverse proxy na nginxie i testowo postawioną giteą)
  - 10.14.22.16 – big-chungus-cmc (CMC – zarządzanie chassis Della z blade'ami)
  - 10.14.22.17 – mediasrv
  - 10.14.22.18 – drukarka (nowy hp)
  - 10.14.22.19 – pi 0 od ata (Beniamina)
* 10.14.22.20 – 10.14.22.128 – DHCP

### OpenVPN
* 10.21.37.0/24

## Topologia (lekko zdezaktualizowana)
![Topologia sieci](https://raw.githubusercontent.com/hakierspejs/wiki/master/media-w-wiki/HS-schemat.svg)