---
title: Test av innrapportering skattemelding API
slug: /anvendelsesomraader/skattemelding-test
folder: anvendelsesomraader
sidebar: mydoc_sidebar
datatable: true
tags: [API, Skattemelding, test]
keywords: [skattemelding, test]
last_updated: Oct 22, 2026
hide_table_of_contents: true
unlisted: false
---

## Hvordan komme i gang

Formålet med testen er å verifisere uthenting av skattemelding, bruk av valideringstjenesten hos Skatteetaten, sende inn og få tilbakmelding.

Konkret må sluttbrukersystemet gjøre følgende:

1. Få etablert et kundeforhold hos Digitaliseringsdirektoratet (DigDir) og ta i bruk ID-porten.
2. Logge inn hos ID-porten for å få en sesjon (og token).
3. Utvikle en applikasjon/klient som:
   - Sender en request til Skatteetatens tjeneste for å hente ut skattemeldingen for en skattepliktig.
   - Sender en request til Skatteetatens tjeneste for å validere skattemelding med næringsinformasjon for en skattepliktig
   - Mottar og tolker resultatet fra valideringstjenesten.
   - Når det ikke er feil i retur fra valideringstjenesten kan man gå til neste punkt.
   - Kaller Altinn sin nye plattform for å instansiere opp App'en for innsending av skattemelding for næringsdrivende. 
   - Hvis nødvendig, kaller Altinn for å laste opp vedlegg til skattemeldingen eller næringsspesifikasjonen
   - Kaller Altinn for å laste opp skattemelding og næringsspesifikasjon på den instansierte App'en fra forrige punkt.
   - Kaller Altinn for å laste ned kvittering/tilbakemelding fra Skatteetaten.

Skatteetaten har tilgjengeliggjort en testapplikasjon skrevet i [Jupyter notebook-formatet](https://jupyter.org/) som viser hvordan trinnene beskrevet over kan utføres:

1. [Jupyter notebook demo for henting, validering og innsending](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/test/testinnsending/person-enk-med-vedlegg-2021.ipynb). Last ned katalogen testinnsending og kjør skriptet demo.ipynb (skriptet vil utføre alle trinn som inngår i prosessen: hente/validere skattemelding og innsending av skattemelding til Altinn)  
2. [Eksempel XML-er](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/eksempler)
3. Flere demoklienter finnes på [Skatteetatens GitHub](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/test)

Det er også laget en veiledning for å finne testdata som du finner [nederst på denne siden](#testdata-i-tenor-testdatasøk). Vi anbefaler at du leser denne før du starter med testingen.

## Ta i bruk ID-porten

Det første en konsument av skattemeldings-API må gjøre er å etablere et kundeforhold hos Digitaliseringsdirektoratet (DigDir). Detaljer rundt hvordan ta i bruk ID-porten er beskrevet her: https://samarbeid.digdir.no/id-porten/ta-i-bruk-id-porten/94. Denne prosessen er delvis manuell så det er lurt å starte prosessen tidlig slik at dere kan komme i gang med testingen. Ved bestilling må dere oppgi at dere ønsker tilgang til skattemeldings-API fra Skatteetaten.

Et kundeforhold hos DigDir gir tilgang til deres selvbetjeningsløsning som igjen gir tilgang til administrasjon av Kundens bruk av ID-porten. I selvbetjeningsløsning kan kunden genere et såkalt client_id og definere et callback-url:

- client_id: unik automatisk generert identifikator for tjenesten.
- callback-url: URI-en som klienten får lov å gå til etter innlogging. Etter en vellykket innlogging i ID-Porten vil denne URL-en bli kalt.
  Dersom det skulle ta for lang tid å få opprettet et kundeforhold hos DigDir kan sluttbrukersystemene i mellomtiden benytte Skatteetatens client_id. For denne testen har Skatteetaten opprettet følgende client_id som kan benyttes av sluttbrukersystemene:

      - `client_id: 38e634d9-5682-44ae-9b60-db636efe3156`
      - Callback-URL til denne client_id er satt til http://localhost:12345/token (Hvis det er konsumenter som ønsker andre callback-URL kan vi ordne det)

**Nyttige lenker:**
Se [Tilgang til API-ene](skattemelding-onboarding.md#tilgang-til-api-ene) for mer informasjon om hvordan dere etablerer tilgang til API-ene.

Andre nyttige lenker:
- Klienten bruker test-miljøet i DigDir, "verifikasjon 2": https://www.skatteetaten.no/skjema/testdata/.
- OIDC-integrasjonen er beskrevet her: https://docs.digdir.no/docs/idporten/oidc/oidc_guide_idporten
- Hvordan lage en klient i selvregistreringen: https://docs.digdir.no/docs/idporten/oidc/oidc_api_admin.html

## Logge inn hos ID-porten

Klienten må foreta følgende REST-kall mot ID-porten:

- Starte system browser og gjøre autorisasjonskall mot ID-porten. Les mer om det her: https://docs.digdir.no/docs/idporten/oidc/oidc_protocol_authorize
- Brukeren blir da sendt til ID-porten for innlogging. Dere kan benytte eksisterende testbrukere som dere benytter til test mot skattemeldingen i dag.
- Sette opp en webserver som venter på callback fra browseren. Etter vellykket pålogging i ID-porten sendes brukeren til denne webserveren. Denne webserveren må være satt til å lytte på callback-URL http://localhost:12345/token (ref. forrige kapittel).
- Gjøre et tokenforespørsel. Les mer om det her: https://docs.digdir.no/docs/idporten/oidc/oidc_protocol_token

Vi benytter følgende testmiljø hos ID-porten:

- /authorize endpoint: https://login.test.idporten.no/authorize
- /token endpoint: https://test.idporten.no/token

For detaljer rundt hvilke HTTP-parametere som må sendes med i kallet, se filen [skatteetaten_api.py](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/test/testinnsending/skatteetaten_api.py)

## Kalle skattemeldings-API

Når callback-URL blir kalt må klienten plukke ut JWT-tokenet fra responsen og legge det i header-feltet Authorization og kalle skattemeldings-API. For detaljer, se [demoklient](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/test/testinnsending/person-enk-2022.ipynb)

URL til skattemeldings-API i test er: https://idporten-api-test.sits.no/

Første testen bør være å teste at klienten når frem, dette kan gjøres ved å kalle ping-tjenesten:

- `GET https://<env>/api/skattemelding/v2/ping`
- `Eksempel: GET https://idporten-api-test.sits.no/api/skattemelding/v2/ping`

## Se skattemelding i portal

Hvis du gjør en ikke-komplett insending så dukker det opp en melding i innboksen i Altinn. Denne sier at du må logge på Skatteetatens sider for å fullføre innsendingen, med en lenke til "Min Skatt"-sidene i produksjon. 
Lenken i testmiljøet til "Min skatt"-sidene er: https://skatt-test.sits.no/web/mineskatteforhold/

Det er også mulig å gå direkte til Skattemeldingsportalen.  
Direkte URL til Skattemeldingsportalen: https://skatt-test.sits.no/web/skattemeldingen/2021

Bruk innlogging med TestID med fødselsnummeret til testbrukeren.

Merk at dere også kan endre/tilføye opplysninger og sende inn skattemelding. Fastsatt skattemelding (endret skattemelding) vil da også være tilgjengelig for nedlasting.

## Testdata i Tenor testdatasøk
Testdata kan søkes opp i Tenor testdatasøk. Dere kan lese mer om tjenesten under den [generelle siden for test](../../test/tenor.md).

### Pålogging til Tenor
Pålogging gjøres med personlig ID fra [Tenor testdata](https://www.skatteetaten.no/testdata/).

Har dere ikke norsk personlig ID, kan dere benytte TestID for innlogging. Fremgangsmåte for tilgang til TestID finner dere hos [DigDir](https://docs.digdir.no/docs/idporten/idporten/idporten_testbrukere.html). Dere må da benytte [skatt-test.sits.no/web/testnorge/](https://skatt-test.sits.no/web/testnorge/) for å logge på. Hvis dere får spørsmål om
kontaktinformasjon, vennligst ikke benytt eget telefonnummer eller e-postadresse med mindre dere må.
Ved førstegangspålogging er det også lurt å logge på Altinns tt02-miljø for å aktivere brukeren hos Altinn.

Vi anbefaler at dere bruker egen ID der mulig.

### Finn testpart i Tenor
* **Personlige testbrukere** bør være eldre enn 16 år.
* For **aksjeselskap** søker dere på organisasjonsform _Aksjeselskap_ under _Virksomhet_.
* For **selskaper med deltakerfastsetting** velger dere _Ansvarlig selskap med delt ansvar_.
For aksjeselskap og selskaper med deltakerfastsetting må dere finne en daglig leder dere kan logge dere på med og sende inn på vegne av.
Dette finner dere under fanen _Kildedata_ på selskapet i Tenor.

For å finne en ubrukt testpart kan dere filtrere på _Opplysninger fra Skatteetatens innsendingsmiljø_ i menyen på venstresiden
og finne en part som har eller ikke har utkast til skattemelding eller fastsatt skattemelding.

På grunn av to forskjellige testmiljøer hos Skatteetaten, fungerer ikke følgende søkekriterier i Tenor:
* Tjenestepensjonsavtale
* Skattemelding
* Inntekt A-ordningen
* Skatteplikt
* Tilleggsskatt
* Arbeidsforhold
* Beregnet skatt
* Summert skattegrunnlag
* Spesifisert summert skattegrunnlag

[![Tenor testdatasøk](../../../static/download/skattemeldingupersonlig/tenor-aksjeselskap.png)](../../../static/download/skattemeldingupersonlig/tenor-aksjeselskap.png)
_Skjermbilde av Tenor testdatasøk for aksjeselskap._

### Klargjøring av testbruker
For å opprette utkast til skattemelding for en testbruker, må dere opprette parten hos Skatteetaten ved å kalle
tjenesten [`POST /api/skattemelding/v2/opprettpart/{inntektsaar}/{identifikator}`](pathname:///download/skattemeldingupersonlig/openapi.html).
Se demoapplikasjonen [opprett part](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/test/testdata/opprett_part.ipynb) for fremgangsmåte.

For å teste eiendomstjenestene er det laget en oversikt over hvilke eiendommer som kan søkes opp i en [egen CSV-fil på Skatteetatens GitHub](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/test/testdata/Syntetiske_eiendommer_v5.csv).
