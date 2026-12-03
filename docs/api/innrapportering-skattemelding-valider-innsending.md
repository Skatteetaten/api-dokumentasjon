---
title: Valider innsending for innrapportering skattemelding API
slug: /api/innrapportering-skattemelding-valider-innsending
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [API, Skattemelding]
keywords: [skattemelding]
last_updated: Oct 22, 2026
hide_table_of_contents: false
unlisted: false
---

<Summary>Valider innsending i forbindelse med innrapportering av skattemeldingen fra sluttbrukersystemer</Summary>

<Tabs underline={true}>
<TabItem headerText="Om tjenesten" itemKey="itemKey-1" default>

For generell informasjon om tjenestene, se egne sider om:
* [Bruk av API-er for innrapportering](../om/bruk_innrapportering.md)
* [Sikkerhetsmekanismer](../om/sikkerhet.md)
* [Systembruker](../om/systembruker.md)
* [Feilhåndtering](../om/feil.md)
* [Versjonering](../om/versjoner.md)
* [Teknisk spesifikasjon](../om/tekniskspesifikasjon.md)

Funksjonell dokumentasjon for valideringstjenesten finner dere på [anvendelsesområdet for Skattemeldingen](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Validering).

## Scope
Se [Tilgang til API-ene](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Introduksjon#tilgang-til-api-ene) i onboardingsguiden til skattemeldingen for mer informasjon om hvordan dere får tilgang til tjenesten og hvilke scopes som kreves.

## Teknisk spesifikasjon
Endepunktet som benyttes for validering er `/api/skattemelding/v2/valider/{inntektsår}/{identifikator}`.
Endepunktet er dokumentert under _Skattemelding innsending_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html). 

Valideringen utfører følgende steg:
1. Kontroll av XML-meldingsformatet for skattemeldingen og næringsspesifikasjon mot de tilhørende XSD-filene.
2. Utføring av alle relevante beregninger for å finne Skatteetatens versjon av de kalkulerte verdiene.
   Beregningene hensyntar også ektefelle.
3. Sammenligning av Skatteetatens kalkulerte verdier mot de innsendte kalkulerte verdiene
4. Validering av andre forretningsregler som ikke gjelder kalkyler
5. Tilbakemelding som inneholder:
<br/>  a. Skatteetatens skattemelding etter å ha kjørt interne beregninger
<br/>  b. Skatteetatens næringsspesifikasjon etter å ha kjørt interne beregninger
<br/>  c. Foreløpig beregnet skatt
<br/>  d. Summert skattegrunnlag for visning (nivå av inntekt, fradrag, formue, gjeld)
          Dette er de samme tallene som ligger i skatteoppgjøret for personlig skattepliktige som underlag for å kunne forstå grunnlagene i beregnet skatt
<br/>  e. Alle avvik som ble funnet på beregninger gruppert etter summer hvor det er avvik og summer Skatteetaten har beregnet hvor sluttbrukersystemet ikke sendte inn noen verdi
<br/>  f. Kontrollutslag på kontroller av innsendte oppgaver (noen obligatoriske, andre til info)
<br/>  g. Valideringsresultat og eventuelle avvisningsårsaker
<br/>  h. Sentrale elementer fra skattesubjektet benyttet i skatteberegningen

## Kontrollutslag på kontroller av innsendte oppgaver
I forbindelse med validering kjøres eksterne kontroller i Skatteetatens saksbehandlingssystemer (SMIA). Kontroller som kjøres eksternt er benevnt som veiledning.
Alle veiledningsforekomster har en betjeningsstrategi som returneres i responsdokumentet. Noen få av disse hindrer innsending, de fleste ikke.

Objektet `veiledningEtterKontroll` i responsen til valideringstjenesten inneholder en liste med veiledningsforekomster som er funnet under valideringen.
Objektet inneholder betjeningsstrategi og tekstlig gjengivelse av veiledningen.
Disse er nærmere beskrevet i responsobjektet under [informasjonsmodeller på anvendendelsesområdet](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Informasjonsmodeller#respons-objekt).

## Valideringsresultat og eventuelle avvisningsårsaker
Valideringstjenesten vil inneholde eget felt som viser valideringsresultatet, slik at man før innsending kan se om innsendt skattemelding med
næringsspesifikasjon vil bli avvist eller ikke.

Feltet `resultatAvValidering` i responsen vil returnere `validertOK` om innsendingen ikke inneholder feil som vil medføre avvisning,
eller `validertMedFeil` om innsending vil medføre at skattemeldingen med næringsspesifikasjon blir avvist.

I tillegg returneres `aarsakTilValidertMedFeil` hvis valideringsresultatet er ´validertMedFeil´, gir en tekstkode for feilårsaken.
`avvikVedValidering` returnerer en liste med alle avvik som ble funnet under valideringen.

## Validering av låste felter
Skatteetaten har muligheten til å låse enkeltfelter eller hele skattemeldingen og/eller næringsspesifikasjonen.
Dette vil kun forekomme på en fastsatt skattemelding ved [myndighetsfastsetting](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Innsending+av+klage), og aldri utkast.

Ved validering av skattemelding som inneholder endringer på et felt som er låst vil følgende valideringsresultat returneres: `KanIkkeOverskriveMyndighetsfastsattVerdi` eller `KanIkkeSletteMyndighetsfastsattVerdi`
Dette skyldes at en forekomst som har blitt låst har blitt endret eller slettet.

[![myndighetsfastsatt_kort.png](../../static/download/skattemeldingupersonlig/myndighetsfastsatt_kort.png)](../../static/download/skattemeldingupersonlig/myndighetsfastsatt_kort.png)
<br/>_Eksempel på låst felt i Skattemeldingsportalen_.

</TabItem>

<TabItem headerText="Informasjonsmodell" itemKey="itemKey-2">

XSD-en for requestobjektet til tjenesten er `skattemeldingognaeringsspesifikasjonrequest_{versjon}.xsd`,
og XSD til responsobjektet er `skattemeldingognaeringsspesifikasjonresponse_{versjon}.xsd`.
XSD-ene er nærmere beskrevet i [Informasjonsmodeller for validering og innsending på anvendelsesområdet for Skattemeldingen](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Informasjonsmodeller).

</TabItem>

<TabItem headerText="Test" itemKey="itemKey-3">

Se [hvordan teste](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Hvordan+teste) for veiledning og lenke til demoapplikasjoner for å teste integrasjonene mot Maskinporten, ID-Porten og Skatteetatens API-er for utfylling og innrapportering av skattemeldingen.

## Valider skattemeldingen uten dokumentreferanseTilGjeldendeDokument
Hvis det er et behov for å gjøre beregninger fra sluttbrukersystemet før Skatteetaten har publisert utkast for et inntektsår,
kan denne tjenesten benyttes.
Den er helt lik som valideringstjenesten, men krever ikke `dokumentreferanseTilGjeldendeDokument`.

Denne tjenesten skal ikke brukes for validering før innsending, da det er en del kontroller som sjekker mot gjeldende utkast som denne tjenesten ikke utfører.

Endepunktet for denne tjenesten er `POST /api/skattemelding/v2/validertest/{inntektsår}/{identifikator}` og er dokumentert
under _Skattemelding innsending_ i [OpenAPI-spesifikasjonen](pathname:///download/skattemeldingupersonlig/openapi.html).

</TabItem>
</Tabs>
