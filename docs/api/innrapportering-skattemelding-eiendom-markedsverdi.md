---
title: Eiendom markedsverdi for innrapportering skattemelding API
slug: /api/innrapportering-skattemelding-eiendom-markedsverdi
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [API, Skattemelding, Eiendom]
keywords: [skattemelding, eiendom]
last_updated: Oct 22, 2026
hide_table_of_contents: true
unlisted: false
---

<Summary>Beregn markedsverdi for eiendom benyttet for innrapportering av skattemeldingen fra sluttbrukersystemer</Summary>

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
Du finner OpenAPI-spesifikasjonen for tjenesten under _Skattemelding utfylling_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html).
Her finner du også informasjonsmodellen for repsonsobjektet og eksempelrespons.

Det er to tjenester som benyttes for å beregne markedsverdi for eiendommer basert på eiendomstype:
* Selveid bolig, boenhet i boligselskap: tjenesten for beregning av markedsverdi for bolig
* Flerboligbygning: tjenesten for å beregne markedsverdi for flerbolig
* For andre eiendomstyper gjør valideringstjenesten nødvendige beregninger for å fastsette formuesverdien, og det er ikke nødvendig å kalle tjenestene for beregning av markedsverdi.
Eiendomstypene hentes fra tjenesten [hent formuesgrunnlag](innrapportering-skattemelding-eiendom-formuesgrunnlag?tab=Informasjonsmodell),
  og i informasjonsmodellen for tjenesten er de tekniske feltnavnene for de ulike eiendomstypene dokumentert.

For de ovennevnte eiendomstypene dere skal beregnes markedsverdi for, sendes formuesgrunnlaget fra [hent formuesgrunnlag](innrapportering-skattemelding-eiendom-formuesgrunnlag) som input til tjenesten.
Sender dere inn hele responsen fra hent formuesgrunnlag vil responsen til beregningen innholde alt som ble sendt inn pluss de beregnede feltene.

Det er også er mulig å oppgi dokumentert markedsverdi.
Ugyldig dokumentert markedsverdi i forhold til klagegrense vil ikke hensyntas. Klage er dokumentert under [innsending av klage](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Innsending+av+klage).
Om dokumentert markedsverdi har blitt hensyntatt vil responsen fra beregningstjenesten inkludere justert markedsverdi.

Eventuell opplasting av vedlegg for å dokumentere markedsverdi er dokumentert i API-et [Innsending av skattemelding](../api/innrapportering-skattemelding-innsending#2--laste-opp-vedlegg-til-skattemeldingen).

Informasjonsmodellene fra inntektsår 2024 er forskjellige fra tidligere inntektsår.
Blant annet er feltnavnene for dokumentert markedsverdi, justert markedsverdi og beregnet markedsverdi hhv. `dokumentertMarkedsverdi`, `justertMarkedsverdi` og `beregnetMarkedsverdi` før inntektsår 2024,
mens det er spesifikke feltnavn per boligtype fra inntektsår 2024 som er dokumentert nedenfor.

### 3.1 Beregning av markedsverdi for bolig
Beregningen er basert på sjablong fra SSB hvor boligegenskaper og inntektsår inngår i beregningen. Vi tilbyr også en
[kalkulator for beregning av markedsverdi og formuesverdi på bolig på våre nettsider](https://www.skatteetaten.no/person/skatt/hjelp-til-riktig-skatt/bolig-og-eiendeler/bolig-eiendom-tomt/formuesverdi/boligverdikalkulator/). Denne bruker samme beregninger som API-ene, så dere kan bruke kalkulatoren til å sammenligne resultatene.

Endepunktet `/api/skattemelding/v2/eiendom/markedsverdi/bolig/{inntektsår}/{eiendomsidentifikator}` benyttes for å beregne markedsverdi for bolig.
Feltet `beregnetMarkedsverdiForBolig` i responsen er den beregnede markedsverdien for boligen.

Skal det sendes med dokumentert markedsverdi for boligen, sendes feltet `dokumentertMarkedsverdiForBolig` med i request-objektet.
Fra inntektsår 2024 returneres justert eiendomsverdi i feltet `justertMarkedsverdiForBolig`.

### 3.2 Beregning av markedsverdi for flerbolig
Beregningen er basert på sjablong fra SSB hvor boligegenskaper og inntektsår inngår i beregningen.
Spesielt for flerboligbygning er at det også beregnes markedsverdi for hver useksjonerte boenhet. Denne beregningen gjøres uavhengig av om dokumentert markedsverdi er oppgitt for bygningen.

Endepunktet `/api/skattemelding/v2/eiendom/markedsverdi/flerbolig/{inntektsår}/{eiendomsidentifikator}` benyttes for å beregne markedsverdi for flerbolig og useksjonerte boenheter. `eiendomsIdentifikator` er `sergEiendomsidentifikator` for eiendommen fra tjenesten [Eiendom søk](../api/innrapportering-skattemelding-eiendom-soek).

I responsen returneres feltene `beregnetMarkedsverdiForFlerboligbygning` for hele boligen, og `boligverdi` for hver useksjonerte boenhet.

Skal det sendes med dokumentert markedsverdi for flerboligbygning, sendes feltet `dokumentertMarkedsverdiForFlerboligbygning` med i request-objektet sammen med `aarForMottattMarkedsverdiForFlerboligbygning`.
I responsen returneres justert markedsverdi for flerboligbygning i feltet `justertMarkedsverdiForFlerboligbygning`.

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
