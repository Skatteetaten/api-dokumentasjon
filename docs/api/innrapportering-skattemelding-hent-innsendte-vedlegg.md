---
title: Hent innsendte vedlegg for innrapportering skattemelding API
slug: /api/innrapportering-skattemelding-hent-innsendte-vedlegg
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [API, Skattemelding, vedlegg]
keywords: [skattemelding]
last_updated: Oct 22, 2026
hide_table_of_contents: true
unlisted: false
---

<Summary>Hent innsendte vedlegg for innrapportering av skattemeldingen fra sluttbrukersystemer</Summary>

<Tabs underline={true}>
<TabItem headerText="Om tjenesten" itemKey="itemKey-1" default>

For generell informasjon om tjenestene, se egne sider om:
* [Bruk av API-er for innrapportering](../om/bruk_innrapportering.md)
* [Sikkerhetsmekanismer](../om/sikkerhet.md)
* [Systembruker](../om/systembruker.md)
* [Feilhåndtering](../om/feil.md)
* [Versjonering](../om/versjoner.md)
* [Teknisk spesifikasjon](../om/tekniskspesifikasjon.md)

Tjeneste for å hente ut tidligere innsendte vedlegg til fastsatte skattemeldinger, enten fastsatt i gjeldende/nyeste skattemelding eller fra tidligere fastsettinger,

## Tilgang til API-et
Se [Tilgang til API-ene](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Introduksjon#tilgang-til-api-ene) i onboardingsguiden til skattemeldingen for mer informasjon om hvordan dere får tilgang til tjenesten og hvilke scopes som kreves.

:::info
Tjenesten støtter kun autentisering med ID-Porten, ikke Maskinporten.
:::

## Teknisk spesifikasjon

Følgende endepunkt benyttes for å hente ut innsendte vedlegg: `GET /api/skattemelding/v2/{inntektsår}/{identifikator}/vedlegg/{vedleggId}`.

`vedleggId` er ID fra stien "/skattemelding/vedlegg/id" til den aktuelle skattemelding-XML-en. Dette er ID-en som ble
returnert fra Altinn3-appen ved opplasting av vedlegget, og referert til i skattemeldingen. Se [innending av skattemelding](innrapportering-skattemelding-innsending#2--laste-opp-vedlegg-til-skattemeldingen) for informasjon om
opplasting av vedlegg.

Du finner OpenAPI-spesifikasjonen for tjenesten under _Skattemelding andre tjenester_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html).
Her finner du også informasjonsmodellen for repsonsobjektet og eksempelrespons.

</TabItem>
<TabItem headerText="Informasjonsmodell" itemKey="itemKey-2">

Tjenesten returnerer vedlegget med `Content-Type` `application/octet-stream` i responsen.

</TabItem>
<TabItem headerText="Test" itemKey="itemKey-3">

Se [hvordan teste](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Hvordan+teste) for veiledning og lenke til demoapplikasjoner for å teste integrasjonene mot Maskinporten, ID-Porten og Skatteetatens API-er for utfylling og innrapportering av skattemeldingen.

Demoapplikasjon på GitHub som inkluderer test av vedlegg er [person-enk-med-vedlegg-2021-ipynb](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/test/testinnsending/person-enk-med-vedlegg-2021.ipynb).

</TabItem>
</Tabs>