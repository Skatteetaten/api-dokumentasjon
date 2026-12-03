---
title: Hent gjeldende skatteoppgjør (PDF) for innrapportering skattemelding API
slug: /api/innrapportering-skattemelding-hent-gjeldende-skatteoppgjoer-pdf
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [API, Skattemelding, skatteoppgjør]
keywords: [skattemelding]
last_updated: Oct 22, 2026
hide_table_of_contents: true
unlisted: false
---

<Summary>Hent gjeldende skatteoppgjør (PDF) for innrapportering av skattemeldingen fra sluttbrukersystemer</Summary>

<Tabs underline={true}>
<TabItem headerText="Om tjenesten" itemKey="itemKey-1" default>

For generell informasjon om tjenestene, se egne sider om:
* [Bruk av API-er for innrapportering](../om/bruk_innrapportering.md)
* [Sikkerhetsmekanismer](../om/sikkerhet.md)
* [Systembruker](../om/systembruker.md)
* [Feilhåndtering](../om/feil.md)
* [Versjonering](../om/versjoner.md)
* [Teknisk spesifikasjon](../om/tekniskspesifikasjon.md)

## Tilgang til API-et
Se [Tilgang til API-ene](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Introduksjon#tilgang-til-api-ene) i onboardingsguiden til skattemeldingen for mer informasjon om hvordan dere får tilgang til tjenesten og hvilke scopes som kreves.

## Teknisk spesifikasjon
Du finner OpenAPI-spesifikasjonen for tjenesten under _Skattemelding andre tjenester_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html).

For å hente ut gjeldende skatteoppgjør i PDF-format kan følgende endepunkt benyttes:
`/api/skattemelding/v2/skatteoppgjoer/{inntektsår}/{identifikator}/{skatteoppgjoerType}/gjeldende.pdf`

`skatteoppgjoerType` er enten `fastland`, `svalbard` eller `petroleum`.

Språk i PDF-en for skatteoppgjøret vil utledes fra kommunikasjonsspråket til den skattepliktige.

Gjeldende skatteoppgjør vil også kunne hentes via tjenesten [Skatt dialogdokumenter](../api/skattdialogdokumenter) om dere har tilgang til den tjenesten.

</TabItem>
<TabItem headerText="Informasjonsmodell" itemKey="itemKey-2">

Se [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html).
Tjenesten returnerer PDF-en med `Content-Type` `application/pdf`.

</TabItem>
<TabItem headerText="Test" itemKey="itemKey-3">

Se [hvordan teste](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Hvordan+teste) for veiledning og lenke til demoapplikasjoner for å teste integrasjonene mot Maskinporten, ID-Porten og Skatteetatens API-er for utfylling og innrapportering av skattemeldingen.

</TabItem>
</Tabs>