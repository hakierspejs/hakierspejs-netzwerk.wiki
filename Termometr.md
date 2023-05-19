# Termometr Mi Temperature 2 i usługa przesyłania odczytów do Graphite
1. Na raspberce (tej z napisem TEMPERATURA) jest sklonowane repo z githuba (o to: https://github.com/JsBergbau/MiTemperature2 )
2. Trzeba zainstalować wszystkie dependencies potrzebne do odpalenia LYWSD03MMC.py
3. Następnie trzeba połączyć się z termometrem (MAC A4:C1:38:42:47:F9) przez bluetooth. Nie każda raspberka potrafi to zrobić, nam zadziałała mniejsza.
4. Utworzyć skrypt `sendToGraphite.sh` w tym samym folerze:
```
#!/bin/bash

#use e.g with that script: MySensor.sh 
#!/bin/bash
#DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" >/dev/null 2>&1 && pwd )"
#$DIR/LYWSD03MMC.py -d <device> -2p -p2 75 -o2 -4 -p1 33 -o1 -6 -r --debounce --skipidentical 50 --name MySensor --callback sendToInflux.sh

echo "hakierspejs.temperatura.temperature $3 $6" | nc -N graphite.hs-ldz.pl 2003
echo "hakierspejs.temperatura.humidity $4 $6" | nc -N graphite.hs-ldz.pl 2003
echo "hakierspejs.temperatura.voltage $5 $6" | nc -N graphite.hs-ldz.pl 2003`
```

Używa się go tak: 
`python3 LYWSD03MMC.py -d A4:C1:38:42:47:F9 --callback sendToGraphite.sh`

5. Należy utworzyć plik `./etc/systemd/system/hs-temperature.service`
```
[Service]
WorkingDirectory=/home/pi/MiTemperature2
User=pi
ExecStart=/home/pi/MiTemperature2/venv/bin/python -u LYWSD03MMC.py -d A4:C1:38:42:47:F9 -int 60 --callback sendToGraphite.sh
Restart=always
# Restart service after 10 seconds if the service crashes:
RestartSec=10
KillSignal=SIGINT
SyslogIdentifier=hs-temperature

[Install]
WantedBy=multi-user.target
```
6. Enablować tą usługę.

Kto powinien umieć to zrobić: d33tah, Krystian aka kotlovecrafta
