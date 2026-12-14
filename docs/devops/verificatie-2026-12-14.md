# Verificatie op 14 december 2026

## App en pipeline

PR #1 is samengevoegd naar main met commit `5b9acbec2584603f176f8f7350dba86aa602cf70`. Run https://github.com/pmecpmec/devopsWindesheim/actions/runs/49250218337 bouwt en publiceert deze commit. De uiteindelijke runstatus wordt na afloop aangevuld.

Een aparte lokale clone van commit `5f9be1f2ebc0eb70b89a59753cffe95b1e2d7e24` is gecontroleerd met `flutter pub get`, `flutter analyze` en `flutter test --coverage`. Analyse meldt geen problemen en alle 155 tests slagen. De volledige web-, Android- en containerbuilds worden op GitHub gecontroleerd.

De publieke site geeft HTTP 200. De badge-endpoints geven 66,6% coverage en nul hoge of kritieke kwetsbaarheden. Een image-pull met een lege Docker-configuratiemap slaagt, waarmee downloaden zonder registry-login is aangetoond.

Image `ghcr.io/pmecpmec/devopswindesheim:latest` heeft digest `sha256:8fbf6e7d888ff8d656fa171d4bf04a6a72f45c599476b3f48ce8c2105aca46d0` en de lokale container rapporteert healthy.

## Monitoring

`docker compose config --quiet` slaagt. Promtool 3.5.0 accepteert `monitoring/prometheus.yml`. De Grafana-API levert dashboard `teamplanner` met de drie verwachte panelen. Prometheus rapporteert succesvolle probes voor de lokale container en publieke Pages-site.

De storingstest is uitgevoerd door `docker compose stop app` aan te roepen. De probe voor `http://app:8080/` veranderde van 1 naar 0. Na `docker compose start app` werd de probe weer 1. De dashboardweergave is via de API gecontroleerd. Visuele screenshots moeten nog aan het inleverbewijs worden toegevoegd.

## Open bewijs

De definitieve pipeline-uitkomsten, versierelease, screenshots, menselijke peerreview en individuele reflectie moeten nog worden toegevoegd. Dit verslag kent geen rubricpunten toe namens de docent.
