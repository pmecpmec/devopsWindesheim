# Rubriccontrole DevOps — 14 december 2026

Deze controle verwijst naar de beoordelingsmatrix in de bovenliggende DevOps-map en de vier volgens de projectnotities vervallen criteria. De resterende maxima tellen op tot 160 punten. De docent kent de punten toe. De omrekening naar een cijfer is nog onbekend.

| Criterium | Maximaal | Bewijs | Status |
|---|---:|---|---|
| Broncode en pipeline toegankelijk, knock-out | 10 | Publieke repository en Actions-runs | Aangetoond |
| Volledige build | 10 | Web, APK en Docker in geslaagde main-run | Aangetoond |
| Volledige teststage | 10 | Analyse, 155 tests, coverage en Goss in main-run | Aangetoond |
| Release en deployment | 10 | GHCR-release en Pages uit de image | Technisch aangetoond, deploymentvorm met Bram afstemmen |
| Omgevingen gescheiden | 5 | PR controleert, alleen main deployt, release gebruikt production | Aangetoond |
| Docker-image | 5 | Dockerfile en geslaagde image-build | Aangetoond |
| Tien werkende unittests | 10 | `test/unit/` en testuitvoer | Aangetoond binnen suite van 155 unit- en widgettests |
| Drie infrastructuurtests | 5 | `.goss/goss.yaml` en JUnit-artifact | Aangetoond |
| Pipelinebadges | 5 | README, werkende coverage- en security-endpoints | Aangetoond |
| Codekwaliteit in pipeline | 5 | Formatteringscontrole en flutter analyze | Aangetoond |
| Twee KPI's voor codeanalyse, waaronder security | 5 | Regelcoverage en Trivy-bevindingen | Aangetoond |
| Release met registry | 5 | GHCR latest, commit-tags en v1.0.0 | Aangetoond |
| Healthcheck | 5 | Docker HEALTHCHECK op /health, healthy-status | Aangetoond |
| Monitoring met drie KPI's | 10 | Grafana, Prometheus, blackbox en screenshots in `bewijs/` | Aangetoond |
| Reproduceerbaar beheersdocument | 30 | `beheersdocument.md`, schone clone en verificatieverslag | Volledige lokale reproduceerprocedure geslaagd |
| Peerfeedback verwerkt | 10 | `peerreview.md` bevat het formulier | Open, echte feedback en verwerking ontbreken |
| Onderbouwing keuzes | 20 | Hoofdstuk 5 en `keuzelog.md` | Uitgewerkt voor de gerealiseerde configuratie |

## Bewijs openen

- Repository op https://github.com/pmecpmec/devopsWindesheim.
- Volledige geslaagde main-run op https://github.com/pmecpmec/devopsWindesheim/actions/runs/49252911836.
- Versierelease op https://github.com/pmecpmec/devopsWindesheim/releases/tag/v1.0.0.
- Publieke webapp op https://pmecpmec.github.io/devopsWindesheim/.
- Monitoring starten en storing testen volgens `monitoring.md`.
- Lokale controles en beperkingen staan in `verificatie-2026-12-14.md`.

## Resterende bijdrage van Pedro

De menselijke peerreview en verwerking leveren nog bewijs voor een apart rubriccriterium. De individuele reflectie wordt afzonderlijk beoordeeld. Gebruik `reflectie-werkblad.md` om eigen ervaringen te beschrijven. Gebruik de onderbouwing om de keuzes bij de beoordeling toe te lichten. Deadline, inleverbak en acceptatie van de deploymentvorm zijn nog vragen voor Bram.
