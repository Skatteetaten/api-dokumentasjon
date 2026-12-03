---
title: Skattemeldingen
sidebar_label: Introduksjon
sidebar_position: 1
slug: /anvendelsesomraader/skattemelding/skattemelding-introduksjon
folder: anvendelsesomraader
datatable: true
tags: [Skattemelding]
last_updated: July 10, 2023
hide_table_of_contents: false
---

import Onboarding from './skattemelding-onboarding.md';
import Oversikt from './skattemelding-oversikt.md';
import Test from './skattemelding-test.md';

<Summary>API-er for innrapportering og deling for skattemeldingen</Summary>

<Tabs underline="true">
<TabItem headerText = "Introduksjon" itemKey="itemKey-1">

## Om tjenesten
På dette området finner du tjenester for innrapportering av
skattemeldingen og næringsspesifikasjon for personlige og upersonlige skattepliktige.

Den primære målgruppen er systemleverandører av årsoppgjørsprogram eller regnskapssystem for
innrapportering av skattemeldingen og næringsopplysninger. Slike systemer kalles heretter
sluttbrukersystemer (SBS).

Denne siden er delt inn på følgende måte:
* Fanen [Introduksjon](?tab=Introduksjon) er laget for nye leverandører som skal etablere tilgang til skattemeldingstjenester. Den tar deg gjennom de nødvendige stegene for å etablere tilganger og den funksjonelle og tekniske flyten for å integrere innrapportering av skattemeldingen i sluttbrukersystemet.
* Har du en etablert integrasjon mot Skatteetatens API-er for innrapportering av skattemeldingen og ser etter spesifikke detaljer,
  kan du gå til fanen [Oversikt over tjenestene](?tab=Oversikt+over+tjenestene).
* Under fanen [Hvordan teste](?tab=Hvordan+teste) finner du veiledning og lenke til demoapplikasjoner for å teste
  integrasjonene mot Maskinporten, ID-Porten og Skatteetatens API-er for utfylling og innrapportering av skattemeldingen.

Under anvendelsesområdet for Skattemeldingen er det også to egne sider som samlet beskriver den funksjonelle flyten for innrapportering av skattemeldingen:
* [Utfyllingstjenester](skattemelding-utfylling) beskriver den funksjonelle flyten for å hente ut utkast til skattemeldingen for inntektsåret og fylle inn eiendomsforhold og eventuelle oppholds- og arbeidsperioder for den skattepliktige.
* [Innsendingstjenester](skattemelding-innsending) beskriver den funksjonelle flyten for å validere og sende inn skattemeldingen og næringsspesifikasjonen for den skattepliktige.

## API-er for innrapportering av skattemeldingen
I tillegg til å dokumentere den funksjonelle flyten for bruk av API-ene for innrapportering under anvendelsesområdene [Utfyllingstjenester](skattemelding-utfylling) og [Innsendingstjenester](skattemelding-innsending), har vi laget en oversikt over API-ene som inngår i innrapportering av skattemeldingen:
* __Skattemelding utfylling:__
  * [Hent gjeldende skattemelding](../../api/innrapportering-skattemelding-hent-gjeldende-skattemelding)
  * [Eiendom søk](../../api/innrapportering-skattemelding-eiendom-soek)
  * [Eiendom formuesgrunnlag](../../api/innrapportering-skattemelding-eiendom-formuesgrunnlag)
  * [Eiendom markedsverdi](../../api/innrapportering-skattemelding-eiendom-markedsverdi)
  * [Eiendom utleieverdi](../../api/innrapportering-skattemelding-eiendom-utleieverdi)
  * [Oppholds- og arbeidsperioder](../../api/innrapportering-skattemelding-perioder)
* __Skattemelding innsending:__
  * [Valider innsending](../../api/innrapportering-skattemelding-valider-innsending)
  * [Innsending av skattemelding](../../api/innrapportering-skattemelding-innsending)
  * [Asynkron validering og innsending](../../api/innrapportering-skattemelding-innsending-asynkront.md)
* __Skattemelding andre tjenester:__
  * [Hent gjeldende skattemelding (type)](../../api/innrapportering-skattemelding-hent-gjeldende-skattemelding-type)
  * [Hent innsendt skattemelding](../../api/innrapportering-skattemelding-hent-innsendt-skattemelding)
  * [Hent innsendte vedlegg](../../api/innrapportering-skattemelding-hent-innsendte-vedlegg)
  * [Klargjør for forhåndsfastsetting](../../api/innrapportering-skattemelding-klargjoer-for-forhaandsfastsetting)
  * [Klargjør part som mangler utkast](../../api/innrapportering-skattemelding-klargjoer-part)
  * [Foreløpig avregning](../../api/innrapportering-skattemelding-foreloepig-avregning)
  * [Søk om utsatt frist](../../api/innrapportering-skattemelding-soek-utsatt-frist)
  * [Hent gjeldende fastsetting](../../api/innrapportering-skattemelding-hent-gjeldende-fastsetting-pdf)
  * [Hent gjeldende skatteoppgjør](../../api/innrapportering-skattemelding-hent-gjeldende-skatteoppgjoer-pdf)
  * [Hent lenke til publikumsportaler](../../api/innrapportering-skattemelding-hent-lenke-til-publikumsportaler)

## API-er for deling for skattemeldingen
I tillegg til API-ene knyttet til innsending av skattemeldingen, har vi laget noen klassiske delingstjenester for SSB og enkelte andre partnere med hjemmel for innsyn i skattemeldingsdata:
* [Næringsspesifikasjon API](../../api/naeringsspesifikasjon)
* [Skattemelding API](../../api/skattemelding)
* [Skattemelding upersonlig API](../../api/skattemeldingupersonlig)
* [Tilleggsskatt API](../../api/tilleggsskatt)

Leverandører som skal integrere skattemeldingstjenester i sine sluttbrukersystemer,
skal benytte seg av API-ene for innrapportering og ikke deling. API-er for deling for skattemeldingen er ikke omtalt
andre steder i denne guiden.

## Andre relevante API-er for skattemeldingen
Her oppgis andre API-er som kan være relevante for skattemeldingen, men ikke er knyttet til selve skattemeldingen.

Skatteetaten tilbyr tjenesten [Skatt dialogdokumenter](../../api/skattdialogdokumenter)
for å hente ut dokumenter som tilgjengeliggjøres i dialoger for formues- og inntektsskatt, blant annet skatteoppgjør og brev om skattemeldingen. Denne tjenesten krever separate tilganger og er ikke en del av innsendingsløpet for skattemeldingen.

---

<Onboarding />
</TabItem>

<TabItem headerText = "Oversikt over tjenestene" itemKey="itemKey-2">
<Oversikt />
</TabItem>

<TabItem headerText ="Hvordan teste" itemKey="itemKey-3">
<Test />
</TabItem>
</Tabs>
