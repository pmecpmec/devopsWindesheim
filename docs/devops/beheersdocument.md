# DevOps-beheersdocument

Pedro Eduardo Cardoso — s1201832  
Vak DevOps (WFSDAD.DO.23)  
Concept, bijgewerkt op 14 december 2026

## 1. Project en doel

Dit project voegt een DevOps-proces toe aan Teamplanner, de Flutter-app uit Cross-Platform Development. De app ondersteunt teams, events, matches en QR-uitnodigingen. De bestaande REST-API valt buiten de ontwikkeling van dit project. De pipeline controleert wijzigingen en bouwt de webapp, Android-app en Docker-image.

De broncode staat op https://github.com/pmecpmec/devopsWindesheim. De beoordelingsbasis is de eindopdracht met de bijbehorende beoordelingsmatrix in de bovenliggende DevOps-map. Volgens de vastgelegde afspraken met Bram zijn vier oorspronkelijke knock-outcriteria vervallen. De toegankelijkheid van broncode en pipeline blijft vereist.

## 2. Status en bewijs

Op 14 december is PR #1 voor de GHCR-release en aangepaste Pages-deployment samengevoegd. De mergecommit is `5b9acbec2584603f176f8f7350dba86aa602cf70`. De volledige pipeline-run is https://github.com/pmecpmec/devopsWindesheim/actions/runs/49250218337. GitHub rapporteert een geslaagde pull-requestrun voor de laatste lokale commit van die branch. Release en deployment worden bij een pull request overgeslagen en moeten na samenvoegen afzonderlijk worden bewezen.

| Onderdeel | Bewijs in de repository | Nog te controleren |
|---|---|---|
| Build en test | `.github/workflows/pipeline.yml`, `test/` | Nieuwe run bij definitieve oplevercommit bewaren |
| Docker en healthcheck | `Dockerfile`, `docker/nginx.conf` | Schone build bij oplevering |
| Infrastructuurtests | `.goss/goss.yaml` | JUnit-artifact van opleverrun |
| Coverage en security | Pipeline en badges in README | Actuele meetwaarden en werkende badge-URL's |
| Release en deployment | PR https://github.com/pmecpmec/devopsWindesheim/pull/1 | Merge, GHCR-pull, Pages en versierelease |
| Monitoring | Gepland in `../../PLAN.md` | Grafana-configuratie, drie KPI's en meetbewijs |
| Peerreview | Open in `../../VRAGEN-devops.md` | Reviewer, feedback en verwerking |
| Reflectie | Afzonderlijk in te leveren | Persoonlijke ervaringen van Pedro |

De laatst vastgelegde lokale metingen van 19 november zijn 155 geslaagde unit- en widgettests, 66,5% regelcoverage en zeven geslaagde Goss-controles. De securitymeting vermeldt nul hoge of kritieke bevindingen na aanpassingen. Dit zijn historische meetwaarden. De definitieve oplevering moet de resultaten van een nieuwe pipeline-run bevatten.

## 3. Reproduceren vanaf een schone clone

Benodigd zijn Git, Flutter 3.44.9 en Docker. Voor Android is ook de Android-toolchain nodig. Docker voert de webbuild zelf uit, zodat daarvoor geen lokale Flutter-installatie nodig is. Voor het downloaden van dependencies en basisimages is internet nodig.

```sh
git clone https://github.com/pmecpmec/devopsWindesheim.git
cd devopsWindesheim
git rev-parse HEAD
flutter --version
flutter pub get
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test --coverage
flutter build web --release
flutter build apk --release
```

Leg de commit en uitvoer vast. Analyse en formattering moeten zonder fouten eindigen. De tests moeten slagen. De workflow stelt een ondergrens van 60% regelcoverage. De webbuild staat in `build/web` en de APK in `build/app/outputs/flutter-apk/app-release.apk`.

```sh
docker build -t teamplanner .
docker run -d --name teamplanner-controle -p 8080:8080 teamplanner
docker inspect --format '{{.State.Health.Status}}' teamplanner-controle
curl http://localhost:8080/health
```

Wacht tot de container `healthy` rapporteert. Het health-endpoint geeft HTTP 200 met de tekst `OK`. Open vervolgens http://localhost:8080 en controleer of het inlogscherm verschijnt. Ruim na de controle de gebruikte container op met `docker rm -f teamplanner-controle`.

De infrastructuurtests draaien in GitHub Actions met Goss 0.4.10 en dgoss. De workflow installeert deze hulpmiddelen en voert vanuit `.goss` het commando `dgoss run teamplanner:<commit>` uit. De controles bekijken poort 8080, het nginx-proces, het gebouwde JavaScript en de HTTP-antwoorden van de startpagina en healthcheck. Het resultaat wordt als JUnit-artifact bewaard.

Deze procedure is op 14 december beschreven vanuit de configuratie. De volledige controle vanaf een schone clone moet nog worden uitgevoerd.

## 4. Pipeline en foutafhandeling

De workflow start bij pushes en pull requests naar `main` en `dev`, bij versie-tags met het voorvoegsel `v` en handmatig via GitHub Actions. Eerst draaien formattering, statische analyse en tests. Daarna worden de webapp, APK en Docker-image gebouwd. De Docker-job wacht op de healthcheck en voert Goss uit. Trivy onderzoekt de image en dependencies.

De pipeline bewaart testresultaten, coverage, builds en scaninformatie als artifacts. Een mislukte afhankelijke job verhindert de daaropvolgende release of deployment. De securitypoort stopt bij kritieke kwetsbaarheden in de image waarvoor een oplossing beschikbaar is. De scan rapporteert ook hoge kwetsbaarheden. De dependency-scan rapporteert bevindingen, maar heeft geen eigen blokkerende stap. Deze beperking hoort bij de beoordeling van het beveiligingsniveau.

De release in PR #1 gebruikt precies de image die al door Goss en Trivy is gecontroleerd. De image gaat naar `ghcr.io/pmecpmec/devopswindesheim`, met een commit-tag en afhankelijk van de trigger `latest` of een versie-tag. Een versie-tag maakt ook een GitHub Release aan.

Pages haalt na een push naar `main` de webbestanden uit de GHCR-image. De workflow past de basis-URL aan voor het repositorypad. Pages serveert daardoor de gebouwde webbestanden. Het nginx-proces en de Docker-healthcheck draaien bij deze publieke hosting niet mee. De container wordt afzonderlijk getest. Of deze deploymentvorm voldoet aan de opdracht is als vraag voor Bram vastgelegd.

## 5. Onderbouwing van keuzes

| Keuze | Overwogen alternatief | Reden en gevolg |
|---|---|---|
| GitHub Actions | Losse lokale scripts | Wijzigingen krijgen dezelfde geautomatiseerde controles en de resultaten zijn bij de commit terug te vinden. |
| Multi-stage Docker-build | Alleen lokaal gebouwde bestanden kopiëren | Docker bouwt de app vanuit broncode. De uiteindelijke image bevat nginx en de webbestanden. |
| Flutter 3.44.9 vastzetten | Het veranderende stable-kanaal | Pipeline en Docker gebruiken dezelfde Flutter-versie. De vastlegging vermindert verschillen tussen builds. |
| nginx zonder root | nginx als root | Het serverproces draait met uid 101 en beperkte rechten. |
| dgoss buiten de image | Goss in de runtime-image | Het keuzelog rapporteert 49 hoge bevindingen in de toen gebruikte Goss-binary. De controles blijven in CI beschikbaar. |
| Alpine-pakketten bijwerken | Het basisimage ongewijzigd gebruiken | De eerdere scan vond kwetsbare pakketten. Omdat tags en pakketupdates veranderen, moet elke build opnieuw worden gescand. |
| Trivy | CodeQL voor de Dart-code | Trivy onderzoekt de image en dependencies. De gekozen controles omvatten geen volledige securityanalyse van de applicatielogica. |
| Coverage minimaal 60% | Coverage alleen rapporteren | Een daling onder de afgesproken grens laat de pipeline falen. Coverage bewijst op zichzelf niet dat alle bedrijfsregels goed getest zijn. |
| Eén workflow | Losse build- en deployworkflows | Afhankelijkheden zorgen ervoor dat deployment op de controles wacht. |
| GHCR | Docker Hub | De workflow kan authenticeren met het ingebouwde GitHub-token. Een apart registry-account is daardoor overbodig. |
| Geteste image releasen | Opnieuw bouwen tijdens release | Het gereleasede artifact komt overeen met de image die de controles heeft doorlopen. |
| Badges via Pages en Shields.io | Een externe coverage-dienst | Coverage en security worden zonder extra account gepubliceerd. De beschikbaarheid is afhankelijk van de Pages-deployment. |

Deze uitwerking komt uit `keuzelog.md`. De daarin als voorstel gemarkeerde keuzes moeten door Pedro inhoudelijk worden nagelopen voordat dit document definitief wordt ingeleverd.

## 6. Monitoring en beheer

De geplande opzet gebruikt Docker Compose met Grafana, Prometheus en de blackbox exporter. Het dashboard moet beschikbaarheid, gemiddelde responstijd en het percentage geslaagde probes tonen. De definitie en het tijdvenster van elke KPI moeten bij de grafiek staan. Een losse duurmeting is onvoldoende bewijs voor een gemiddelde responstijd.

De Compose-configuratie, datasource, dashboard en startinstructies zijn toegevoegd. De dashboard-API bevat de drie verwachte panelen en de publieke site levert een geslaagde probe op. Zie `monitoring.md` voor de controleprocedure. De storingstest heeft het verloop 1 naar 0 naar 1 aangetoond. Zie `verificatie-2026-12-14.md` voor het controlebewijs. Screenshots moeten nog worden toegevoegd. Beschrijf daarbij welke URL gemeten wordt, welk gedrag bij een storing zichtbaar is en hoe de beheerder die storing onderzoekt.

## 7. Peerreview en verbetering

Bewaar de naam en rol van de reviewer, datum, beoordeelde commit, oorspronkelijke feedback en de bijbehorende wijzigingen. Verwijs per opgelost punt naar een commit of pull request. Voor feedback die niet wordt overgenomen moet de reden worden vastgelegd. De reviewer en reviewdatum zijn nog open.

## 8. Backlog voor de eindoplevering

- [x] PR #1 samenvoegen. De volledige main-run moet nog worden gecontroleerd.
- [ ] Publieke GHCR-image downloaden en uitvoeren zonder registry-login.
- [ ] Pages, basis-URL en alle README-badges controleren.
- [ ] Versie-tag en GitHub Release maken en controleren.
- [ ] Grafana met drie KPI's bouwen en meetbewijs bewaren.
- [ ] Alle stappen uit dit document vanaf een schone clone uitvoeren.
- [ ] Meetwaarden, commit en links naar definitieve runs toevoegen.
- [ ] Peerfeedback ontvangen, verwerken en aantoonbaar vastleggen.
- [ ] Keuzes door Pedro laten nalopen en voorstellen definitief maken.
- [ ] Individuele reflectie schrijven vanuit de vier leeruitkomsten.
- [ ] Deadline, inleverbak en acceptatie van de deploymentvorm bij Bram bevestigen.


