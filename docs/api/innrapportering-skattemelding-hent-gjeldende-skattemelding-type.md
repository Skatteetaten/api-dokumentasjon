---
title: Hent gjeldende skattemelding (type) for innrapportering skattemelding API
slug: /api/innrapportering-skattemelding-hent-gjeldende-skattemelding-type
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [API, Skattemelding]
keywords: [skattemelding]
last_updated: Oct 22, 2026
hide_table_of_contents: true
unlisted: false
---

<Summary>Hent gjeldende skattemelding (type) for innrapportering av skattemeldingen fra sluttbrukersystemer</Summary>

<Tabs underline={true}>
<TabItem headerText="Om tjenesten" itemKey="itemKey-1" default>

For generell informasjon om tjenestene, se egne sider om:
* [Bruk av API-er for innrapportering](../om/bruk_innrapportering.md)
* [Sikkerhetsmekanismer](../om/sikkerhet.md)
* [Systembruker](../om/systembruker.md)
* [Feilhåndtering](../om/feil.md)
* [Versjonering](../om/versjoner.md)
* [Teknisk spesifikasjon](../om/tekniskspesifikasjon.md)


I noen tilfeller er det ønskelig å hente ut den siste gjeldende skattemeldingen for en gitt type, f.eks. for å hente ut siste gjeldende utkast av skattemeldingen etter fastsettelse.

Denne tjenesten er en utvidelse av [hent gjeldende skattemelding](innrapportering-skattemelding-hent-gjeldende-skattemelding?tab=Introduksjonsmodell).

## Tilgang til API-et
Se [Tilgang til API-ene](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Introduksjon#tilgang-til-api-ene) i onboardingsguiden til skattemeldingen for mer informasjon om hvordan dere får tilgang til tjenesten og hvilke scopes som kreves.

## Teknisk spesifikasjon
Endepunktet som benyttes til dette er `GET /api/skattemelding/v2/{type}/{inntektsår}/{identifikator}`, hvor `type` kan være `utkast` eller `fastsatt`.

Du finner OpenAPI-spesifikasjonen for tjenesten under _Skattemelding andre tjenester_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html).
Her finner du også informasjonsmodellen for repsonsobjektet og eksempelrespons.

</TabItem>
<TabItem headerText="Informasjonsmodell" itemKey="itemKey-2">

Se informasjonsmodell for [hent gjeldende skattemelding](innrapportering-skattemelding-hent-gjeldende-skattemelding?tab=Informasjonsmodell) for beskrivelse av responsobjektet.

</TabItem>
<TabItem headerText="Test" itemKey="itemKey-3">

Se [hvordan teste](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Hvordan+teste) for veiledning og lenke til demoapplikasjoner for å teste integrasjonene mot Maskinporten, ID-Porten og Skatteetatens API-er for utfylling og innrapportering av skattemeldingen.

</TabItem>
</Tabs>