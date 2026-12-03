---
title: Innsending av skattemelding for innrapportering skattemelding API
slug: /api/innrapportering-skattemelding-innsending
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [API, Skattemelding]
keywords: [skattemelding]
last_updated: Oct 22, 2026
hide_table_of_contents: false
unlisted: false
---

<Summary>Innsendingstjenester for innrapportering av skattemeldingen fra sluttbrukersystemer</Summary>

<Tabs underline={true}>
<TabItem headerText="Om tjenesten" itemKey="itemKey-1">

For generell informasjon om tjenestene, se egne sider om:
* [Bruk av API-er for innrapportering](../om/bruk_innrapportering.md)
* [Sikkerhetsmekanismer](../om/sikkerhet.md)
* [Systembruker](../om/systembruker.md)
* [Feilhåndtering](../om/feil.md)
* [Versjonering](../om/versjoner.md)
* [Teknisk spesifikasjon](../om/tekniskspesifikasjon.md)

Funksjonell dokumentasjon for innsending via Altinn3 finner dere på [anvendelsesområdet for Skattemeldingen](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Innsending).

## Tilgang til API-ene
Innsending av skattemeldingen med næringsspesisfikasjon skjer via Altinn3-appen for skattemeldingen.
Altinn3-appen krever spesifikke scopes dokumentert under [scopes for Altinn3-appen](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Introduksjon#altinn3-api).

Access-tokenet fra ID-porten eller Maskinporten må veksles til et Altinn-token for å autentisere seg mot Altinn3 API-et for innsending av skattemeldingen.
Mer informasjon om autentisering med ID-porten finnes på
[Altinns side for autentisering med ID-porten](https://docs.altinn.studio/nb/authorization/getting-started/authentication/id-porten/).
En mer teknisk dokumentasjon finnes i [Altinns API-dokumentasjon](https://docs.altinn.studio/nb/api/scenarios/authentication/).

### Tilgangspakker og rettigheter i Altinn3
I [introduksjonen på anvendelsesområdet for skattemeldingen](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Introduksjon#Tilgangspakker) viser vi en oversikt
over de ulike tilgangspakkene som er støttet i Altinn3-appen. I tabellen under viser vi hvilke roller i Altinn som gir
de ulike tilgangspakkene, og hvilke rettigheter de gir i de ulike stegene i innsendingen av skattemeldingen med næringsspesifikasjon i Altinn3-appen.

| Rolle i Altinn | Tilgangspakke | [Klargjøre innsendingen](#1--opprettelse-av-instans-i-altinn3) (Utfylling) | [Signere skattemeldingen](#4--sende-skattemeldingen-til-signering) (Bekreftelse) | [Signere som revisor](#5--sende-videre-til-revisors-signering) (BekreftelseRevisor) | [Hente tilbakemelding](#7--opprettelse-av-gjeldende-fastsetting-og-kvittering-på-innsendt-skattemelding) (Tilbakemelding) |
|---|---|---|---|---|---|
| Regnskapsfører med signeringsrettighet (`urn:altinn:rolecode:a0239`)| Regnskapsfører med signeringsrettighet  | Lese, skrive, slette, sende videre | Lese, skrive, slette, bekrefte | Lese, slette | Lese |
| Regnskapsfører uten signeringsrettighet (`urn:altinn:rolecode:a0240`)| Regnskapsfører uten signeringsrettighet  | Lese, skrive, slette, sende videre | Lese, slette | Lese, slette | Lese |
| Ansvarlig revisor (`urn:altinn:rolecode:a0237`)| Ansvarlig revisor  | Lese, skrive, slette, sende videre | Lese, slette | Lese, skrive, slette, bekrefte | Lese |
| Revisormedarbeider (`urn:altinn:rolecode:a0238`)| Revisormedarbeider  | Lese, skrive, slette, sende videre | Lese, slette | Lese, slette | Lese |
| Kontaktperson NUF (`urn:altinn:rolecode:knuf`)| Skatt næring  | Lese, skrive, slette, sende videre | Lese, skrive, slette, bekrefte | Lese, slette | Lese |
| Revisorattesterer (`urn:altinn:rolecode:a0298`) | Revisorattesterer  | Lese, skrive, slette, sende videre | Lese, slette | Lese, skrive, slette, bekrefte | Lese |
| Skatteforhold for privatpersoner (`urn:altinn:rolecode:a0282`) | Skatteforhold for privatpersoner  | Lese, skrive, slette, sende videre | Lese, skrive, slette, bekrefte | Lese, slette | Lese |
| Begrenset signeringsrettighet (`urn:altinn:rolecode:siskd`)| _Ingen tilhørende tilgangspakke_  | Lese, skrive, slette, sende videre | Lese, skrive, slette, bekrefte | Lese, slette | Lese |

Alle tilgangspakkene og rollene i tabellen gir rett til å opprette en instans. «Sende videre» under `Utfylling` betyr å fullføre dette steget slik at instansen går til Bekreftelse, som beskrevet i [steg 4](#4--sende-skattemeldingen-til-signering). «Bekrefte» i signeringsstegene sender instansen videre til neste steg,
som enten er `BekreftelseRevisor` eller `Tilbakemelding` avhengig av om revisor skal signere eller ikke.

## Teknisk spesifikasjon
Endepunkter med beskrivelse av parametre og respons ligger i [OpenAPI-spesifikasjonen til Altinn3-appen for skattemeldingen](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).
Denne genereres og administreres av Altinn basert på appen utviklet av Skatteetaten.
Altinn har også tilgjengeliggjort en [generisk OpenAPI-spesifikasjon](https://docs.altinn.studio/nb/api/apps/spec/) for Altinn3-API-et som er relevant ved uthenting/oppdatering/sletting av elemeter på instansen.

Nedenfor følger sekvensen av API-kall for å sende inn skattemeldingen med næringsspesifikasjon og eventuelle vedlegg.
For den fullstendige sekvensen av API-kall for innsending av skattemeldingen med næringsspesifikasjon, se [Sekvensdiagram for innsending av skattemelding med næringsspesifikasjon](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Introduksjon#sekvensdiagram-for-innsending-av-skattemelding-med-naeringsspesifikasjon).

## 1 &nbsp; Opprettelse av instans i Altinn3
Første steg i innsendingen er å opprette en instans i Altinn3. En instans brukes av Altinn for å bevare tilstanden til innsendingen av skattemeldingen med næringsspesifikasjon, inklusive alle dokumenter og vedlegg.
Detaljert dokumentasjon for hva en instans er og hvordan den brukes finnes i [Altinns API-dokumentasjon](https://docs.altinn.studio/nb/api/apps/instances/).
* `org` i Altinns dokumentasjon er `skd`
* `appname` er `formueinntekt-skattemelding-v2`.

Spesifikt for Skatteetatens app er at `ìnntektsaar` skattemeldingen gjelder for må spesifiseres ved opprettelse av intansen.

Endepunktet i Altinn3-API-et som benyttes for å opprette instansen er [`POST /skd/formueinntekt-skattemelding-v2/instances`](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).
Når instansen er opprettet får prosessen status `Utfylling`, og det er klart for å laste opp skattemeldingen med næringsspesifikasjon og eventuelle vedlegg. Status på prosessen ser slik ut i responsen til instansen. Noen felt er fjernet for å gjøre det mer lesbart, men `name`-feltet viser at prosessen er i status `Utfylling`:

<pre>
<code>
"process": &#123;
    {"  "}"currentTask": &#123;
    {"  "}"flow": 2,
    {"  "}"elementId": "Task_1",
    {"  "}<span style={{ color: "red" }}>"name": "Utfylling", </span>
    {"  "}"altinnTaskType": "data",
    {"  "}"ended": null,
    {"  "}"validated": null,
    {"  "}"flowType": "CompleteCurrentMoveToNext"
    {"  "}&#125;
  &#125;
</code>
</pre>

### 1.1 &nbsp; Revisors signering
Om revisjonsplikt foreligger og det er forekomster som skal bekreftes av revisor, må også `skalBekreftesavRevisor` settes til `true` ved opprettelse av instansen.
Disse parameterne sendes inn i et `dataValues`-objekt som en del av requesten til Altinn3-API-et som vist i eksempelet under:

```
{
  "appId": "skd/formueinntekt-skattemelding-v2",
  "instanceOwner": { ... },
  "dataValues": 
    {
      "inntektsaar": 2023,
      "skalBekreftesavRevisor": true
    }
}
```

Regnskapspliktige som ikke er revisjonspliktige kan også velge å engasjere en revisor. Feltet `skalBekreftesavRevisor` må da også settes til `true` ved opprettelse av instansen,
og revisor skal senere signere de signaturpliktige forekomstene som er angitt i skattemeldingen og næringsspesifikasjonen.

I kapittel [5 Sende videre til revisors signering](#5--sende-videre-til-revisors-signering) beskrives flyten ved signering av revisor.

## 2 &nbsp; Laste opp vedlegg til skattemeldingen
Ved behov for å laste opp vedlegg gjøres dette etter at instansen er opprettet og før innsending av skattemeldingen.

Vedlegg til skattemeldingen lastes opp til instansen ved å benytte endepunktet [`POST /skd/formueinntekt-skattemelding-v2/instances/{instanceOwnerPartyId}/{instanceGuid}/data/type/skattemelding-vedlegg`](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).
Tillatte vedleggstyper er PDF, JPEG, PNG og Excel (xlsx). Det er ikke mulig å laste opp andre filtyper, og må spesifiseres i `Content-Type`-headeren i requesten.
Filen som lastes opp må ha et filnavn som spesifiseres i `Content-Disposition`-headeren i requesten på formatet `attachment; filename={filnavn}`.

Når vedlegget er lastet opp på instansen må `id` hentes ut fra responsen og legges inn som en vedleggsreferanse i XML-objektet for skattemeldingen.
Det anbefales å sende skattemeldingsdokumentet til valideringstjenesten på nytt etter at dette har blitt oppdatert med vedleggsreferanser, for å sikre at alle vedleggene er korrekt referert i skattemeldingen.
En oversikt over vedleggstyper og hvordan disse legges til skattemeldingen i henhold til XSD er beskrevet i [informasjonsmodellen på avnendelsesområdet](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Informasjonsmodeller#vedlegg).

## 3 &nbsp; Laste opp skattemelding med næringsspesifikasjon
Når de foregående stegene i prosessen er utført og skattemeldingen og næringsspesifikasjonen skal sendes videre til bekreftelse,
må skattemeldingensdokumentet for personlig, upersonlig eller selskapsmelding med næringsspesifikasjonen først lastes opp på instansen.

Dette gjøres ved å benytte endepunktet [`POST /skd/formueinntekt-skattemelding-v2/instances/{instanceOwnerPartyId}/{instanceGuid}/data/type/skattemeldingOgNaeringsspesifikasjon`](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).

Dokumentenene skal lastes opp i henhold til XSD-filen `skattemeldingognaeringsspesifikasjonrequest_{versjon}.xsd`.
Dette er samme format som benyttes i valideringstjenesten.

Filnavnet som spesifiseres i `Content-Disposition` skal være `attachment; filename=skattemelding.xml` __uten double quotes__.

Responsen vil inneholde metadata om objektet som ble opprettet, inkludet en `id` som kan brukes til å oppdatere, hente ut og slette dokumentet ved behov senere.

### 3.1 &nbsp; Oppdatere skattemeldingen
Det er mulig å gjøre oppdateringer på den opplastede skattemeldingen med næringsspesifikasjon før den [sendes til behandling hos Skatteetaten](#6--innsending-av-skattemelding-med-næringsspesifikasjon-til-skatteetaten).

For å gjøre det trengs `id` til dataelementet for typen `skattemeldingOgNaeringsspesifikasjon` som ble sendt inn i steget over.
Hvis SBS har lagret `id` fra forrige respons, kan denne brukes. Hvis ikke må `id` hentes ut fra instansen ved å gjøre følgende:
1. Hent ut instansdata fra endepunktet [`GET /skd/formueinntekt-skattemelding-v2/instances/{instanceOwnerPartyId}/{instanceGuid}`](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).
2. Hent ut `id`-feltet fra vedlegget `skattemeldingOgNaeringsspesifikasjon` i responsen

Når nødvendige oppdateringer er gjort, sendes `id` i `dataGuid`-parameteren i endepunktet [`PUT /skd/formueinntekt-skattemelding-v2/instances/{instanceOwnerPartyId}/{instanceGuid}/data/{dataGuid}`](https://docs.altinn.studio/nb/api/apps/spec/)
sammen med oppdaterte dokumenter i requesten.

## 4 &nbsp; Sende skattemeldingen til signering
Når skattemeldingen med næringsspesifikasjon er lastet opp på instansen, og eventuelle vedlegg er lastet opp, kan skattemeldingen sendes til signering.
Dette gjøres ved å benytte endepunktet [`PUT /skd/formueinntekt-skattemelding-v2/instances/{instanceOwnerPartyId}/{instanceGuid}/process/next`](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).
Dette setter prosessen til instansen i status `Bekreftelse`.

Når prosessen har blitt sendt til signering, vil den skattepliktige få tilgang til å se gjennom og signere skattemeldingen med næringsspesifikasjon
gjennom Skatteetatens visningsklient. Visningsklienten er tilgjengelig på URL `https://skatt.skatteetaten.no/web/skattemelding-visning/altinn?appId=skd/formueinntekt-skattemelding-v2&instansId={instanceGuid}`
slik at SBS kan lenke direkte til klienten, eller via innboksen i Altinn.

Hele signeringsprosessen kan håndteres direkte fra SBS uten å gå via Altinn eller visningsklienten.

:::info
For å sende instansen videre etter signering av den skattepliktige og eventuelt revisor, må  ID-Porten benyttes for autentisering da Skatteetaten er avhengig av å vite hvem som har utført handlingen.
:::

## 5 &nbsp; Sende videre til revisors signering
Hvis det er spesifisert i instansen at forekomster i skattemeldingen eller næringsspesifikasjonen skal signeres av revisor,
vil instansen etter at den skattepliktige har signert gå videre til revisors signering. Hvis den skattepliktige har signert
i visningsklienten vil denne håndtere endring av status til revisors signering.
Hvis SBS håndterer signeringen direkte, må SBS selv endre status til revisors signering etter at den skattepliktige har signert
ved å benytte endepunktet [`PUT /skd/formueinntekt-skattemelding-v2/instances/{instanceOwnerPartyId}/{instanceGuid}/process/next`](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).
Prosessen i instansen settes da til status `BekreftelseRevisor`.

Revisor signerer på samme måte som den skattepliktige som beskrevet i [kapittel 4](#4--sende-skattemeldingen-til-signering),
enten via visningsklienten eller direkte fra SBS.

### 5.1 &nbsp; Revisors vedlegg
Det kan være tilfeller hvor revisor har behov for å laste opp vedlegg i forbindelse med revisjonen.
Dette kan eksempelvis være hvis revisor avslår en forekomst i skattemeldingen eller næringsspesifikasjonen.

Ved opplasting av vedlegg fra revisor benyttes endepunktet [`POST /skd/formueinntekt-skattemelding-v2/instances/{instanceOwnerPartyId}/{instanceGuid}/data/type/revisor-vedlegg`](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).
`id`-feltet i responsen til opplastingen av vedlegget må legges inn i XML-dokumentet for revisors bekreftelse som er beskrevet under.

#### 5.2 &nbsp; Revisors bekreftelse
Revisors bekreftelse er en egen XSD-fil som skal lastes opp på instansen etter at revisor har signert.
Ved signering i visningsklienten er det ikke behov for å laste opp revisors bekreftelse, da visningsklienten håndterer dette.

XSD-filen for revisors bekreftelse er `revisorsbekreftelse_{versjon}_ekstern.xsd`.
For hvert av elementene som revisor signerer på, skal det opprettes et bekreftelseselement i henhold til XSD-en.
Denne må inneholde om revisor bekrefter eller ikke, samt referanser til informasjonselementet og forekomsten i skattemeldingen eller næringsspesifikasjonen som revisor signerer på.

XSD-en beskrives nærmere under [revisors bekreftelse i Informasjonsmodeller på anvendelsesområdet](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Informasjonsmodeller#revisors-bekreftelse).

Når revisor har godkjent/avslått de aktuelle forekomstene og XML-dokumentet er utfylt av SBS med eventuelle vedleggsreferanser,
skal dette lastes opp på instansen ved å benytte endepunktet
[`POST /skd/formueinntekt-skattemelding-v2/instances/{instanceOwnerPartyId}/{instanceGuid}/data/type/revisor-bekreftelse`](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).

## 6 &nbsp; Innsending av skattemelding med næringsspesifikasjon til Skatteetaten
Når både den skattepliktige og eventuell revisor har signert, kan skattemeldingen med næringsspesifikasjon sendes videre til behandling hos Skatteetaten.
Dette trigges av nok et kall til [`PUT /skd/formueinntekt-skattemelding-v2/instances/{instanceOwnerPartyId}/{instanceGuid}/process/next`](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).
Prosessen i instansen vil da settes til status `Tilbakemelding`.

## 7 &nbsp; Opprettelse av gjeldende fastsetting og kvittering på innsendt skattemelding
:::info
Ny flyt for arkivering er under utvikling. Denne seksjonen vil derfor bli oppdatert når ny prosess er klar.
:::

Etter at Skatteetaten har mottatt skattemeldingen med næringsspesifikasjon vil det sendes en kvittering i XML-format tilbake til Altinn3-appen.
Denne kan hentes ut på følgende måte:
1. Hent ut instansdata fra endepunktet [`GET /skd/formueinntekt-skattemelding-v2/instances/{instanceOwnerPartyId}/{instanceGuid}`](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).
2. Hent ut `id`-feltet fra vedlegget `tilbakemelding` i responsen, og send denne i `dataGuid`-parameteren i endepunktet
[`GET /skd/formueinntekt-skattemelding-v2/instances/{instanceOwnerPartyId}/{instanceGuid}/data/{dataGuid}`](https://skd.apps.altinn.no/skd/formueinntekt-skattemelding-v2/swagger/index.html?urls.primaryName=End+user+app+API+for+skd%2Fformueinntekt-skattemelding-v2).

Når Skatteetaten har ferdigbehandlet innsendingen, vil instansen i Altinn3-appen bli satt til status `arkivert`.
* Hvis sluttbrukersystemet har sendt inn en komplett skattemelding og den er validert OK, vil Altinn3-instansen bli satt til `arkivert` direkte ved innsending fra slutbrukersystemet.
* Hvis sluttbrukersystemet har sendt inn en ikke-komplett skattemelding, vil Altinn3-instansen bli ha status `feedback` inntil den skattepliktige har sendt inn i Skattemeldingsportalen (SME).
* Hvis skattemeldingen er validert til _Ikke OK_, blir status satt til `arkivert` direkte med melding om resultatet uavhengig av om den er komplett eller ikke-komplett.

Den skattepliktige kan sende inn skattemelding gjentatte ganger. For hver nye innsending må Altinn3-prosessen startes på nytt med en ny instans.

Skatteetaten oppdaterer innboksen i Altinn med oppdatert status på innsendingen. Dere kan benytte Dialogporten til å spørre
om nye meldinger fra Skatteetaten for den skattepliktige og dermed utlede når en ikke-komplett innsending er fullført.
Se [Skatt Dialogdokumenter API](skattdialogdokumenter) for mer informasjon.

:::info
Skatt Dialogdokumenter er et separat API fra skattemeldingen, og dere må derfor etablere tilgang til tjenesten separat. 
:::

## Asynkront API for innsending
Det tilbys et eget API for asynkron innsending av skattemeldinger med næringsspesifikasjoner større enn 10 MB.
I disse tilfellene er det påkrevd å bruke de asynkrone tjenestene for innsending.

Det asynkrone API-et er dokumentert i [Asynkron validering og innsending](innrapportering-skattemelding-innsending-asynkront).

</TabItem>

<TabItem headerText="Informasjonsmodell" itemKey="itemKey-2">

XSD-en for requestobjektet til tjenesten er `skattemeldingognaeringsspesifikasjonrequest_{versjon}.xsd`,
og XSD til responsobjektet er `skattemeldingognaeringsspesifikasjonresponse_{versjon}.xsd`.
XSD-ene er nærmere beskrevet i [Informasjonsmodeller for validering og innsending på anvendelsesområdet for Skattemeldingen](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Informasjonsmodeller).

</TabItem>

<TabItem headerText="Test" itemKey="itemKey-3">

Se [hvordan teste](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Hvordan+teste) for veiledning og lenke til demoapplikasjoner for å teste integrasjonene mot Maskinporten, ID-Porten og Skatteetatens API-er for utfylling og innrapportering av skattemeldingen.

## Lagre skattemelding for midlertidig visning
Ved behov for å vise skattemeldingen i visningsklienten før innsending, kan denne lastes opp til Skatteetaten.
Tjenesten skiller på personlige og upersonlige skattepliktige, og det er derfor to endepunkter for dette:
* Personlig skattepliktig: `POST /api/skattemelding/v2/til-midlertidig-lagret-skattemelding-for-visning`
* Upersonlig skattepliktig: `POST /api/skattemelding/v2/til-midlertidig-lagret-skattemelding-for-visning-upersonlig/{identifikator}`<br/>
  Identifikator er organisasjonsnummer for upersonlig skattepliktig.

Request body er skattemeldingen med næringsspesifikasjon på samme format som i validerings- og innsendingstjenesten.

Skattemeldingen vil bli lagret i 24 timer for visning via `url`-feltet som returneres i responsen.

Tjenesten er dokumentert under _Skattemelding innsending_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html).

:::info
Tjenesten støtter kun autentisering med ID-Porten, ikke Maskinporten.
:::

</TabItem>
</Tabs>
