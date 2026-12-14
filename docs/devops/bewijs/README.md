# Grafana-bewijs

Op 14 december 2026 is de Compose-opzet van commit `6b56c0934c348726c085db1d083f19dc19cd6ac1` gecontroleerd. De groene lijn meet de lokale app-container. De gele lijn meet de publieke Pages-site. De browser toont lokale tijd, Europe/Berlin.

## Normale werking

![Beschikbaarheid en gemiddelde responstijd](grafana-normaal.jpg)

![Gemiddelde responstijd en aandeel geslaagde probes](grafana-normaal-onder.jpg)

## Storing

Met `docker compose stop app` is alleen de lokale app gestopt. De groene beschikbaarheidslijn daalt naar nul. Pages blijft bereikbaar.

![Lokale container gestopt](grafana-storing.jpg)

## Herstel

Na `docker compose start app` keert de groene beschikbaarheidslijn terug naar 100 procent. Het vijfminutengemiddelde bevat nog de eerdere foutmetingen. Dat percentage herstelt geleidelijk wanneer deze metingen buiten het venster vallen. Ook de gemiddelde probeduur bevat de mislukte probes.

![Beschikbaarheid hersteld](grafana-herstel.jpg)

![Vijfminutenvenster na de storing](grafana-herstel-onder.jpg)
