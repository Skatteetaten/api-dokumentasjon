---
title: Eiendom utleieverdi for innrapportering skattemelding API
slug: /api/innrapportering-skattemelding-eiendom-utleieverdi
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [API, Skattemelding, Eiendom]
keywords: [skattemelding, eiendom]
last_updated: Oct 22, 2026
hide_table_of_contents: true
unlisted: false
---

<Summary>Beregn utleieverdi for ikke-utleid eiendom benyttet for innrapportering av skattemeldingen fra sluttbrukersystemer</Summary>

<Tabs underline={true}>
<TabItem headerText="Om tjenesten" itemKey="itemKey-1" default>

For generell informasjon om tjenestene, se egne sider om:
* [Bruk av API-er for innrapportering](../om/bruk_innrapportering.md)
* [Sikkerhetsmekanismer](../om/sikkerhet.md)
* [Systembruker](../om/systembruker.md)
* [Feilhåndtering](../om/feil.md)
* [Versjonering](../om/versjoner.md)
* [Teknisk spesifikasjon](../om/tekniskspesifikasjon.md)

## Scope
Se [Tilgang til API-ene](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Introduksjon#tilgang-til-api-ene) i onboardingsguiden til skattemeldingen for mer informasjon om hvordan dere får tilgang til tjenesten og hvilke scopes som kreves.

For denne tjenesten trengs det et eget scope `skatteetaten:formueinntekt/skattemelding/eiendom` for å få tilgang.

## Teknisk spesifikasjon
Endepunktet `/api/skattemelding/v2/eiendom/utleieverdi/{inntektsår}/{eiendomsidentifikator}` benyttes for å beregne utleieverdi for næringseiendom.  `eiendomsIdentifikator` er `sergEiendomsidentifikator` for eiendommen fra tjenesten [Eiendom søk](../api/innrapportering-skattemelding-eiendom-soek).

Du finner OpenAPI-spesifikasjonen for tjenesten under _Skattemelding utfylling_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html).
Her finner du også informasjonsmodellen for repsonsobjektet og eksempelrespons.

For ikke-utleid næringseiendom det skal beregnes utleieverdi for, sendes formuesgrunnlaget fra tjenesten [hent formuesgrunnlag](../api/innrapportering-skattemelding-eiendom-formuesgrunnlag.md) som input til tjenesten.
Sender dere inn hele responsen fra hent formuesgrunnlag vil responsen til beregningen innholde alt som ble sendt inn pluss de beregnede feltene.

Som dokumentert i [hent formuesgrunnlag](innrapportering-skattemelding-eiendom-formuesgrunnlag?tab=Informasjonsmodell),
er det eiendomstypen `ikkeUtleidNaeringseiendomINorge` som skal sendes inn for beregning av utleieverdi.

Beregningen er basert på næringssjablong fra SSB hvor næringstype, areal, bystatus, sentralitet og skatteleggingsperiode inngår i beregningen. Vi tilbyr også en
[kalkulator for beregning av utleieverdi av ikke-utleid næringseiendom på våre nettsider](https://www.skatteetaten.no/bedrift-og-organisasjon/rapportering-og-bransjer/bransjer-med-egne-regler/eiendom-og-bolig/naringseiendomkalkulator/). Denne bruker samme beregninger som API-ene, så dere kan bruke kalkulatoren til å sammenligne resultatene.

Det er også er mulig å oppgi dokumentert utleieverdi.
Ugyldig dokumentert utleieverdi i forhold til klagegrense vil ikke hensyntas. Klage er dokumentert under [innsending av klage](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Innsending+av+klage).
Om dokumentert utleieverdi har blitt hensyntatt vil responsen fra beregningstjenesten inkludere justert utleieverdi.

Eventuell opplasting av vedlegg for å dokumentere utleieverdi er dokumentert i API-et [Innsending av skattemelding](../api/innrapportering-skattemelding-innsending#2--laste-opp-vedlegg-til-skattemeldingen).

Skal det sendes med dokumentert utleieverdi for næringseiendom, sendes feltet `dokumentertMarkedsverdiForIkkeUtleidNaeringseiendomINorge` med i request-objektet.
Beregnet utleieverdi returneres i feltet `beregnetUtleieverdiForIkkeUtleidNaeringseiendomINorge` i responsen fra inntektsår 2024.

</TabItem>

<TabItem headerText="Informasjonsmodell" itemKey="itemKey-2">

Se [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html) for informasjonsmodellen
med eksempler for forespørsels- og responsobjektet.

</TabItem>
<TabItem headerText="Test" itemKey="itemKey-3">

Se [hvordan teste](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Hvordan+teste) for veiledning og lenke til demoapplikasjoner for å teste integrasjonene mot Maskinporten, ID-Porten og Skatteetatens API-er for utfylling og innrapportering av skattemeldingen.

Demoklienten [eiendom.ipynb](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/test/testinnsending/eiendom.ipynb)
er laget spesifikt for å teste eiendomstjenester.

For å teste eiendomstjenestene er det laget en oversikt over hvilke eiendommer som kan søkes opp i en [egen CSV-fil på Skatteetatens GitHub](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/api-v2/Syntetiske_eiendommer_v5.csv).

</TabItem>
</Tabs>
