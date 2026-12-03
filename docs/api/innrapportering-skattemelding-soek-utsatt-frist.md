---
title: Søk om utsatt frist for innrapportering skattemelding API
slug: /api/innrapportering-skattemelding-soek-utsatt-frist
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [API, Skattemelding, frist]
keywords: [skattemelding]
last_updated: Oct 22, 2026
hide_table_of_contents: true
unlisted: false
---

<Summary>Søk om utsatt frist for innrapportering av skattemeldingen fra sluttbrukersystemer</Summary>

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

:::info
Tjenestene for søknad om utsatt frist støtter kun autentisering med ID-Porten, ikke Maskinporten.
:::

## Teknisk spesifikasjon
Du finner OpenAPI-spesifikasjonen for tjenesten under _Skattemelding andre tjenester_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html).
Her finner du også informasjonsmodellen for repsonsobjektet og eksempelrespons.

Den skattepliktige kan søke om utsatt frist for levering av skattemeldingen før ordinær innleveringsfrist.
Informasjon og innleveringsfrister finnes på [Skatteetatens nettsider](https://www.skatteetaten.no/person/skatt/skattemelding/utsattfrist/).

Leverandører kan søke om utsettelse på vegne av inntil 10 prosent av klientmassen.

For å søke om utsatt frist fra sluttbrukersystem kan endepunktet `POST /api/skattemelding/v2/utsattfristsoeknad/{identifikator}` benyttes.
Informasjon om den skattepliktige sendes inn i request body.
Responsen inneholder en kvittering på at søknaden er mottatt, samt en unik `referanse` for å senere kunne polle status på søknaden.

Det kan også søkes for flere skattepliktige samtidig. Da benyttes `POST /api/skattemelding/v2/utsattfristsoeknad/bulk/{identifikator}`,
hvor det sendes inn en liste med klienter/skattepliktige i requesten.

Status på søknaden om utsatt frist kan følges opp ved å kalle `GET /api/skattemelding/v2/utsattfristsoeknad/innsendingstatus/{referanse}`.
Her er `referanse` den samme som ble sendt inn av sluttbrukersystemet i søknaden. Responsen vil inneholde eventuell ny `innvilgetFrist`.

</TabItem>
<TabItem headerText="Informasjonsmodell" itemKey="itemKey-2">

Se [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html) under _Andre tjenester_.

</TabItem>
<TabItem headerText="Test" itemKey="itemKey-3">

Se [hvordan teste](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Hvordan+teste) for veiledning og lenke til demoapplikasjoner for å teste integrasjonene mot Maskinporten, ID-Porten og Skatteetatens API-er for utfylling og innrapportering av skattemeldingen.

Demoapplikasjonen [utsatt_frist.ipynb](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/test/testinnsending/utsatt_frist.ipynb) på GitHub kan benyttes for å teste tjenestene.

</TabItem>
</Tabs>