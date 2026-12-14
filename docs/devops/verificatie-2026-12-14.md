# Verificatie op 14 december 2026

## App en pipeline

PR #1 is samengevoegd naar main met commit `5b9acbec2584603f176f8f7350dba86aa602cf70`. Run https://github.com/pmecpmec/devopsWindesheim/actions/runs/49250218337 bouwt en publiceert deze commit. Deze run is volledig geslaagd. Na PR #2 is ook eindrun https://github.com/pmecpmec/devopsWindesheim/actions/runs/49252911836 volledig geslaagd, op commit `6b56c0934c348726c085db1d083f19dc19cd6ac1`.

Een aparte lokale clone van commit `5f9be1f2ebc0eb70b89a59753cffe95b1e2d7e24` is gecontroleerd met `flutter pub get`, `flutter analyze` en `flutter test --coverage`. Analyse meldt geen problemen en alle 155 tests slagen. De volledige web-, Android- en containerbuilds worden op GitHub gecontroleerd.

De publieke site geeft HTTP 200. De badge-endpoints geven 66,6% coverage en nul hoge of kritieke kwetsbaarheden. Een image-pull met een lege Docker-configuratiemap slaagt, waarmee downloaden zonder registry-login is aangetoond.

Image `ghcr.io/pmecpmec/devopswindesheim:latest` heeft digest `sha256:8fbf6e7d888ff8d656fa171d4bf04a6a72f45c599476b3f48ce8c2105aca46d0` en de lokale container rapporteert healthy.

## Monitoring

`docker compose config --quiet` slaagt. Promtool 3.5.0 accepteert `monitoring/prometheus.yml`. De Grafana-API levert dashboard `teamplanner` met de drie verwachte panelen. Prometheus rapporteert succesvolle probes voor de lokale container en publieke Pages-site.

De storingstest is uitgevoerd door `docker compose stop app` aan te roepen. De probe voor `http://app:8080/` veranderde van 1 naar 0. Na `docker compose start app` werd de probe weer 1. De dashboardweergave is via de API gecontroleerd. Visuele screenshots van normale werking, storing en herstel staan in `bewijs/README.md`.

## Open bewijs

Release v1.0.0 is gepubliceerd en versierun https://github.com/pmecpmec/devopsWindesheim/actions/runs/49251360080 is volledig geslaagd. Menselijke peerreview en individuele reflectie blijven open. Dit verslag kent geen rubricpunten toe namens de docent.

## Volledige lokale reproduceercontrole

Een nieuwe clone van commit `6b56c0934c348726c085db1d083f19dc19cd6ac1` is met Flutter 3.44.9 en Dart 3.12.2 gecontroleerd. Alle onderstaande commando's eindigen met exitcode 0.

| Controle | Uitkomst |
|---|---|
| flutter pub get | Geslaagd |
| dart format --output=none --set-exit-if-changed . | Geslaagd |
| flutter analyze | Geen problemen |
| flutter test --coverage | 155 tests geslaagd |
| flutter build web --release | build/web aangemaakt |
| flutter build apk --release | app-release.apk aangemaakt, 66,7 MB |
| docker build -t teamplanner:eindcontrole . | Image gebouwd |
| Container starten en healthcheck | healthy, /health geeft OK, startpagina HTTP 200 |

De Androidbuild meldt waarschuwingen over toekomstige Kotlin-pluginondersteuning van mobile_scanner en verschillende SDK XML-versies. De huidige build slaagt. Deze waarschuwingen moeten bij een toekomstige Flutter- of toolchain-upgrade opnieuw worden beoordeeld.

De dependency-securitypoort is lokaal gecontroleerd met Trivy 0.69.3, severity CRITICAL, ignore-unfixed en exit-code 1. De scan herkent pubspec.lock en vindt nul kritieke kwetsbaarheden. Actionlint accepteert de aangepaste workflow. De GitHub-controle van de nieuwe stap volgt in de PR-run.

De buildlogs staan als controlebewijs in `bewijs/reproduceercontrole/`. De eerdere pipeline-runs blijven bewijs voor de referentiecommit. Een nieuwe afrondingsrun moet de laatste workflowwijziging bevestigen.
