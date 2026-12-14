# Monitoring starten en controleren

Start vanuit de repository met `docker compose up -d`. Hiervoor zijn Docker en internet nodig. De app wordt uit GHCR opgehaald. Open http://localhost:3000/d/teamplanner voor het dashboard en http://localhost:9090/targets voor de meetstatus. Grafana biedt lokaal anonieme leestoegang. Beide gepubliceerde poorten zijn aan 127.0.0.1 gebonden.

Prometheus meet elke 15 seconden de lokale container en de publieke Pages-site via de blackbox exporter. De targets staan in `monitoring/prometheus.yml`.

| KPI | Berekening | Betekenis |
|---|---|---|
| Beschikbaarheid nu | `probe_success` | Laatste HTTP-probe geeft 1 bij succes en 0 bij een fout |
| Gemiddelde responstijd | `avg_over_time(probe_duration_seconds[5m])` | Gemiddelde volledige probeduur in seconden over vijf minuten |
| Geslaagde probes | `avg_over_time(probe_success[5m])` | Aandeel succesvolle probes in de afgelopen vijf minuten |

De responstijd omvat de netwerk- en HTTP-probe. Het dashboard meet daarmee bereikbaarheid van de frontend. De werking van alle gebruikershandelingen en de bestaande backend vraagt afzonderlijke functionele tests.

Wacht vijf minuten voor een gevuld meetvenster. Stop de app met `docker compose stop app`. Binnen de volgende meting hoort de lokale beschikbaarheid op 0 te komen. Controleer het dalende aandeel geslaagde probes en herstel met `docker compose start app`. Bewaar screenshots voor, tijdens en na de storing, met tijdstip en commit.

Onderzoek bij een storing eerst `docker compose ps` en `docker compose logs app blackbox prometheus`. Controleer daarna de targets in Prometheus en de dashboardverbinding. Een mislukte scrape van de exporter geeft ontbrekende meetgegevens, wat apart van een probe met waarde 0 moet worden onderzocht.

De meetgegevens staan in de containerlaag. `docker compose down` verwijdert deze gegevens. Deze opzet is bedoeld voor een reproduceerbare demonstratie. Stop de omgeving na afloop met `docker compose down`.
