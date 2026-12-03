---
title: Klargjør for forhåndsfastsetting for innrapportering skattemelding API
slug: /api/innrapportering-skattemelding-klargjoer-for-forhaandsfastsetting
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [API, Skattemelding, forhåndsfastsetting]
keywords: [skattemelding, forhåndsfastsetting]
last_updated: Oct 22, 2026
hide_table_of_contents: true
unlisted: false
---

<Summary>Klargjør for forhåndsfastsetting for innrapportering av skattemeldingen fra sluttbrukersystemer</Summary>

<Tabs underline={true}>
<TabItem headerText="Om tjenesten" itemKey="itemKey-1" default>

For generell informasjon om tjenestene, se egne sider om:
* [Bruk av API-er for innrapportering](../om/bruk_innrapportering.md)
* [Sikkerhetsmekanismer](../om/sikkerhet.md)
* [Systembruker](../om/systembruker.md)
* [Feilhåndtering](../om/feil.md)
* [Versjonering](../om/versjoner.md)
* [Teknisk spesifikasjon](../om/tekniskspesifikasjon.md)

Se [forhåndsfastsetting](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Forhåndsfastsetting)
for funksjonell dokumentasjon av tjenesten.

## Tilgang til API-et
Se [Tilgang til API-ene](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Introduksjon#tilgang-til-api-ene) i onboardingsguiden til skattemeldingen for mer informasjon om hvordan dere får tilgang til tjenesten og hvilke scopes som kreves.

:::info
Tjenesten støtter kun autentisering med ID-Porten, ikke Maskinporten.
:::

## Teknisk spesifikasjon
Dersom skattemeldingen for inntektsåret ikke er klar på forhåndsfastsettingtidspunktet, må endepunktet
`POST /api/skattemelding/v2/klargjoerforhaandsfastsetting/{inntektsår}/{identifikator}` kalles for å klargjøre skattemeldingen for forhåndsfastsetting.

Når det er gjort, skal utkast kunne hentes for den skattepliktige. Utkastet vil da inneholde objektet `gjelderForhaandsfastsetting`.

Du finner OpenAPI-spesifikasjonen for tjenesten under _Skattemelding andre tjenester_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html).

</TabItem>
<TabItem headerText="Informasjonsmodell" itemKey="itemKey-2">

Se [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html) for informasjonsmodellen for responsobjektet.

</TabItem>
<TabItem headerText="Test" itemKey="itemKey-3">

Se [hvordan teste](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Hvordan+teste) for veiledning og lenke til demoapplikasjoner for å teste integrasjonene mot Maskinporten, ID-Porten og Skatteetatens API-er for utfylling og innrapportering av skattemeldingen.

Demoapplikasjonen [forhaandsfastsetting-upersonlig-ipynb](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/test/testinnsending/forhaandsfastsetting-upersonlig.ipynb) på GitHub viser hvordan du kan teste forhåndsfastsetting av upersonlig skattemelding.

</TabItem>
</Tabs>