---
title: Innsendingstjenester
slug: /anvendelsesomraader/skattemelding/skattemelding-innsending
folder: anvendelsesomraader
sidebar_position: 3
hide_table_of_contents: false
---

<Summary>Innsendingstjenester for innrapportering av skattemelding fra sluttbrukersystemer</Summary>

<Tabs underline={true} compact>
<TabItem headerText="Validering" itemKey="itemKey-1" default>

## Introduksjon
Før innsending av skattemelding med næringsspesifikasjon, validerer dere innsendingen ved bruk av valideringstjenesten for å sikre at skattemeldingen er korrekt og mest sannsynlig vil bli godkjent ved innsending.
Samme tjeneste benyttes av Skatteetatens mottak ved validering av innsendt skattemelding.

Dere kan velge å validere løpende etter hvert som sluttbruker fyller inn informasjon, eller som én samlet validering før innsending.
Dette avhenger av flyten i sluttbrukersystemet deres.

:::tip[Lagring av valideringsdata]
Skatteetaten vil ikke lagre eller følge opp informasjonen som sendes inn i valideringstjenesten på noen måte. Skatteetaten anser disse dataene som eid av den skattepliktige og ikke av Skatteetaten.
:::

Valideringen utfører følgende steg:
1. Kontroll av XML-meldingsformatet for skattemeldingen og næringsspesifikasjon mot de tilhørende XSD-filene.
2. Utføring av alle relevante beregninger for å finne Skatteetatens versjon av de kalkulerte verdiene.
   Beregningene hensyntar også ektefelle.
3. Sammenligning av Skatteetatens kalkulerte verdier mot de innsendte kalkulerte verdiene.
4. Validering av andre forretningsregler som ikke gjelder kalkyler.
5. Tilbakemelding som inneholder:
   <br/>  a. Skatteetatens skattemelding etter å ha kjørt interne beregninger.
   <br/>  b. Skatteetatens næringsspesifikasjon etter å ha kjørt interne beregninger.
   <br/>  c. Foreløpig beregnet skatt.
   <br/>  d. Summert skattegrunnlag for visning (nivå av inntekt, fradrag, formue, gjeld).
   Dette er de samme tallene som ligger i skatteoppgjøret for personlig skattepliktige som underlag for å kunne forstå grunnlagene i beregnet skatt.
   <br/>  e. Alle avvik som ble funnet på beregninger gruppert etter summer hvor det er avvik og summer Skatteetaten har beregnet hvor sluttbrukersystemet ikke sendte inn noen verdi.
   <br/>  f. Kontrollutslag på kontroller av innsendte oppgaver (noen obligatoriske, andre til info).
   <br/>  g. Valideringsresultat og eventuelle avvisningsårsaker.
   <br/>  h. Sentrale elementer fra skattesubjektet benyttet i skatteberegningen.

:::info[Foreløpig skatteberegning]
Merk at skatteberegningen kun er en foreløpig beregning. Den endelige skatteberegningen utføres i skatteoppgjøret.
:::

## Krav til næringsspesifikasjon
* Næringsspesifikasjon skal alltid sendes inn sammen med skattemelding for upersonlig skattepliktige.
  * Valideringsregel vil gi feil dersom dette ikke er gjort, og eventuell senere innsending uten vil bli avvist.
* Næringsspesifikasjon skal alltid sendes inn sammen med skattemelding personlig, når den skattepliktige er definert til å ha
  enkeltpersonforetak for det året i skatteetatens systemer.
  * Valideringsregel vil gi feil dersom dette ikke er gjort, og eventuell senere innsending uten vil bli avvist.
  * Ved opphør av næring må det i næringsspesifikasjon fastsettes '0' i inntekt, som vil gi 0 i årsresultat og beregnet fordelt.
  næringsinntekt. _Det er forskjell på å ikke fastsette næringsinntekt (da vil man bli skjønnsfastsatt) og fastsette 0 som næringsinntekt_.
* Næringsspesifikasjon kan sendes inn sammen med skattemelding personlig når den skattepliktige ikke er definert som å ha
  enkeltpersonforetak for det året i skatteetatens systemer.

## Validering ved endringsanmodning
Når treårsfristen for å endre skattemeldingen er passert, skal dere fortsatt benytte innsendingsformål egenfastsetting
ved nye endringer i skattemeldingen for inntektsåret. Den skattepliktige må da sende med et vedlegg med vedleggskategori
_endringsanmodning_. Vedlegget skal inneholde en begrunnelse for å sende inn endringen.
Hvis dette mangler, vil valideringsresultatet returneres med feil.

Det er ikke forventet at dere håndterer endringsanmodningsfristen i sluttbrukersystemet, men dere kan benytte kontrollutslaget
ved manglende vedlegg til endringsanmodningen for å informere den skattepliktige om at treårsfristen har passert
og at den skattepliktige må sende inn et vedlegg som dokumentasjon på hvorfor skattemeldingen sendes inn etter fristen.

Hvordan dere håndterer innsendingsformål og kontrollutslag ved endringsanmodning teknisk er nærmere beskrevet under [Informasjonsmodeller](?tab=Informasjonsmodeller).

## Avrundingsregler
For å unngå avvik i beregnede beløp må SBS og Skatteetatens valideringstjeneste benytte de samme prinsippene for avrunding av beløp.

* 2 desimaler er tillatt for opplysningene i XML for næringsspesifikasjon.
* Bruk av desimaler for opplysninger i XML for skattemelding tillates ikke.
* Alle beløp i XML for næringsspesifikasjon som skal overføres til XML for skattemelding skal avrundes til nærmeste kronebeløp iht. de alminnelige avrundingsreglene:
  * Ørebeløp som ender på 1 - 49 øre rundes ned til nærmeste kronebeløp.
  * Ørebeløp som ender på 50 - 99 øre rundes opp til nærmeste kronebeløp.

Bruk av desimaler for opplysninger i XML for skattemelding tillates ikke fordi det vil kunne skape utfordringer når summene skal
sendes videre til skatteberegning.

## API for valideringstjenesten
Endepunktet som benyttes for validering er `/api/skattemelding/v2/valider/{inntektsår}/{identifikator}`.
Teknisk spesifikasjon for tjenesten finner du på siden [Valider innsending](../../api/innrapportering-skattemelding-valider-innsending) under API-er for innrapportering.

Informasjonsmodellen for valideringstjenesten er beskrevet i fanen [Informasjonsmodeller](?tab=Informasjonsmodeller).

Endepunktet med informasjonsmodell er også dokumentert under _Skattemelding utfylling_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemelding/openapi.html).

## Neste steg
Når dere har integrert med valideringstjenesten og laget støtte for at brukerne kan rette opp eventuelle avvik, kan dere gå videre til prosessen for innsending av skattemelding med næringsspesifikasjon via Altinn3-appen i [neste fane](?tab=Altinn3-app).

</TabItem>
<TabItem headerText="Altinn3-app" itemKey="itemKey-2">

## Introduksjon
Resten av prosessen for innsending av skattemelding med næringsspesifikasjon skjer ved bruk av Altinn3.
Skatteetaten har opprettet en egen app i Altinn3 som håndterer innsendingen av skattemeldingen med næringsspesifikasjon,
opplasting av vedlegg, signering av skattepliktig og eventuell revisor, og å hente ut kvittering på innsendt skattemelding i ettertid.

Det er mulig å følge prosessen for innsending via en oppgave i innboksen i Altinn, og få opp en forenklet visningsklient
som lar sluttbrukerne se innholdet i XML-dokumentene som er lastet opp på Altinn-instansen i et lesbart format.
Signering av den skattepliktige og eventuell revisor kan også utføres via klienten.
Etter at skattemeldingen er sendt inn vil det være mulig å hente ut innholdet som ble sendt inn via klienten.

[![Forretningsprosess Altinn3](../../../static/download/skattemelding/BPMN%20Altinn3%20innrapportering%20skattemelding.png)](../../../static/download/skattemelding/BPMN%20Altinn3%20innrapportering%20skattemelding.png)
<br/>_Overordnet forretningsprosess for Altinn3-appen._

## API for Altinn3-appen
Autentisering mot Altinns API er beskrevet i [Tilgang til Altinn3 App API](skattemelding-introduksjon?tab=Introduksjon#tilgang-til-altinn3-app-api) med referanse til detaljert dokumentasjon på Altinns sider.
Det er det innvekslede Altinn-tokenet som benyttes for å opprette instansen i Altinn3 og øvrige kall til Altinn3-API.

API-ene for Altinn3-appen er nærmere dokumentert på siden [Innsending av skattemelding](../../api/innrapportering-skattemelding-innsending) under API-er for innrapportering.

XSD-ene er nærmere beskrevet i [Informasjonsmodeller](?tab=Informasjonsmodeller).

---

## Ikke-komplett innsending
Et sluttbrukersystem (SBS) kan sende inn endringer **kun i skattemeldingen** med
`innsendingstype` satt til `ikkeKomplett`, uten å sende med næringsspesifikasjonen. Dette er aktuelt for de som kun
sender inn skattemelding, for eksempel for en ektefelle av et ENK.
Det er også aktuelt for sluttbrukersystemer som kun leverer deler av skattemeldingen, for eksempel virtuelle eiendeler (kryptovaluta).

Ved `ikkeKomplett` er innsendingen ikke ferdig før den skattepliktige har logget inn i skattemeldingen på
skatteetaten.no, kontrollert opplysningene og sendt inn.  Hvis skattepliktig er ENK, så kan næringsspesifikasjonen fylles ut i skattemeldingsportalen uten at den blir låst.

Se [Informasjonsmodell for validering og innsending](?tab=Informasjonsmodeller) for beskrivelse av `innsendingsinformasjon`.

### Låsing av næringsspesifikasjon

Når en næringsspesifikasjon sendes inn fra sluttbrukersystemet, regnes den som levert fra et regnskapssystem. Næringsspesifikasjonen
låses da for redigering i skattemeldingen, og den skattepliktige må gjøre eventuelle endringer i regnskapssystemet og
rapportere inn på nytt.

[![nsp-laast-i-portal.png](../../../static/download/skattemelding/nsp-laast-i-portal.png)](../../../static/download/skattemelding/nsp-laast-i-portal.png)

Dette gjelder både for `komplett` og `ikkeKomplett` innsending.

Næringsspesifikasjon som den skattepliktige selv fyller ut i skattemeldingen etter en `ikkeKomplett` innsending uten
næringsspesifikasjon, låses ikke. Når næringsspesifikasjonen ikke sendes inn, forblir den redigerbar for den skattepliktige.

### Eksempel på flyt

#### Første innsending

1. Sluttbrukersystem [henter gjeldende skattemelding](../../api/innrapportering-skattemelding-hent-gjeldende-skattemelding). Gjeldende er et utkast
   uten næringsspesifikasjon.
2. Sluttbrukersystem legger til sine opplysninger i skattemeldingen, [validerer](../../api/innrapportering-skattemelding-valider-innsending) og
   [sender inn via Altinn](../../api/innrapportering-skattemelding-innsending) med `innsendingstype` satt til `ikkeKomplett`. Konvolutten inneholder kun skattemeldingen:

```xml
<skattemeldingOgNaeringsspesifikasjonRequest xmlns="no:skatteetaten:fastsetting:formueinntekt:skattemeldingognaeringsspesifikasjon:request:v2">
    <dokumenter>
        <dokument>
            <type>skattemeldingPersonlig</type>
            <encoding>utf-8</encoding>
            <content>{sme_base64}</content>
        </dokument>
    </dokumenter>
    <dokumentreferanseTilGjeldendeDokument>
        <dokumenttype>skattemeldingPersonlig</dokumenttype>
        <dokumentidentifikator>{dok_ref}</dokumentidentifikator>
    </dokumentreferanseTilGjeldendeDokument>
    <inntektsaar>2025</inntektsaar>
    <innsendingsinformasjon>
        <innsendingstype>ikkeKomplett</innsendingstype>
        <opprettetAv>sluttbrukersystem</opprettetAv>
        <innsendingsformaal>egenfastsetting</innsendingsformaal>
    </innsendingsinformasjon>
</skattemeldingOgNaeringsspesifikasjonRequest>
```

3. Den skattepliktige logger inn i skattemeldingen, fyller ut næringsspesifikasjonen og sender inn.
   Næringsspesifikasjonen er ikke levert fra SBS, og forblir redigerbar:

[![nsp-redigerbar-i-portal.png](../../../static/download/skattemelding/nsp-redigerbar-i-portal.png)](../../../static/download/skattemelding/nsp-redigerbar-i-portal.png)

#### Ny innsending

Når den skattepliktige senere starter en ny innsending fra sluttbrukersystem:

1. Sluttbrukersystemet henter gjeldende skattemelding på nytt. Gjeldende er nå fastsatt, og responsen inneholder både
   `skattemeldingdokument` og `naeringsspesifikasjondokument`.
2. Sluttbrukersystemet tar utgangspunkt i skattemeldingen fra gjeldende, oppdaterer sine opplysninger og sender inn en ny
   `ikkeKomplett`. Konvolutten skal inneholde **kun skattemeldingen**, på samme måte som ved første innsending.
   `dokumentreferanseTilGjeldendeDokument` skal peke på den fastsatte skattemeldingen fra steg 1.
3. Næringsspesifikasjonen fra forrige innsending benyttes videre, og forblir redigerbar for den skattepliktige.
   Tilbakemeldingen fra innsendingen inneholder `naeringsspesifikasjonEtterBeregning`, beregnet ut fra gjeldende
   næringsspesifikasjon.

### Viktig å vite

- Sendes næringsspesifikasjonen med i en `ikkeKomplett` konvolutt, regnes den som levert fra sluttbrukersystem og låses i
  skattemeldingen.
- Vi støtter ikke flere samtidige ikke-komplette innsendinger. Hvis skattepliktig har flere leverandører, så må hver ikke-komplett sendes inn som en egen innsending i portalen. Hvis det kommer en ny ikke-komplett på topp av den eksisterende, så vil innhold i den eksisterende bli forkastet.
- Mellomlagret næringsspesifikasjon som er fylt ut i portalen vil ikke bli overskrevet av en ikke-komplett skattemelding.
- Mellomlagret endringer i skattemeldingen *vil bli overskrevet* av en ikke-komplett skattemelding.

</TabItem>
<TabItem headerText="Informasjonsmodeller" itemKey="itemKey-3">

## Introduksjon
Valideringstjenesten og Altinn3-tjenesten for innsending av skattemelding med næringsspesifikasjon benytter samme XSD-filer.
Dette gjør at det er mulig å validere skattemeldingen med næringsspesifikasjon før innsending, og at det ikke er behov for å endre på XML-filen mellom validering og innsending.

Opplasting av skattedata til Altinn gjøres i en konvolutt som inneholder aktuelle dokumenter, dokumentreferanse,
inntektsår og innsendingsinformasjon.

Nedenfor beskrives de ulike XSD-filene overordnet.
Dokumentasjonen vil ikke ta for seg alle felter i XSD-ene, men det henvises til [veilederen](https://skattemelding-veileder.formueinntekt.skatt.skatteetaten.no/) og [begrepskatalogen](https://data.skatteetaten.no/web/datakatalog/begreper) for informasjon om de ulike feltene.

<div className="responsive-table">

## Oversikt over inntektsår og XSD-versjoner

| Inntektsår | Skattemelding personlig                                                                | Skattemelding upersonlig                                                                                 | Selskapsmeldingen                                                                                                                                  | Næringspesifikasjon                                                                                  | 
|------------|----------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 2026       | [skattemelding_v14_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemelding_v14_ekstern.xsd) | [skattemeldingUpersonlig_v6_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemeldingUpersonlig_v6_ekstern.xsd) | [selskapsmeldingSelskapMedDeltakerfastsetting_v5_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/selskapsmeldingSelskapMedDeltakerfastsetting_v5_ekstern.xsd) | [naeringsspesifikasjon_v7_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/naeringsspesifikasjon_v7_ekstern.xsd) |  
| 2025       | [skattemelding_v13_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemelding_v13_ekstern.xsd) | [skattemeldingUpersonlig_v5_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemeldingUpersonlig_v5_ekstern.xsd) | [selskapsmeldingSelskapMedDeltakerfastsetting_v4_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/selskapsmeldingSelskapMedDeltakerfastsetting_v4_ekstern.xsd) | [naeringsspesifikasjon_v6_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/naeringsspesifikasjon_v6_ekstern.xsd) |  
| 2024       | [skattemelding_v12_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemelding_v12_ekstern.xsd) | [skattemeldingUpersonlig_v4_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemeldingUpersonlig_v4_ekstern.xsd) | [selskapsmeldingSelskapMedDeltakerfastsetting_v3_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/selskapsmeldingSelskapMedDeltakerfastsetting_v3_ekstern.xsd) | [naeringsspesifikasjon_v5_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/naeringsspesifikasjon_v5_ekstern.xsd) |
| 2023       | [skattemelding_v11_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemelding_v11_ekstern.xsd) | [skattemeldingUpersonlig_v3_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemeldingUpersonlig_v3_ekstern.xsd) | [selskapsmeldingSelskapMedDeltakerfastsetting_v2_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/selskapsmeldingSelskapMedDeltakerfastsetting_v2_ekstern.xsd) | [naeringsspesifikasjon_v4_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/naeringsspesifikasjon_v4_ekstern.xsd) |  
| 2022       | [skattemelding_v10_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemelding_v10_ekstern.xsd) | [skattemeldingUpersonlig_v2_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemeldingUpersonlig_v2_ekstern.xsd) | [selskapsmeldingSelskapMedDeltakerfastsetting_v1_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/selskapsmeldingSelskapMedDeltakerfastsetting_v1_ekstern.xsd) | [naeringsspesifikasjon_v3_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/naeringsspesifikasjon_v3_ekstern.xsd) |  
| 2021       | [skattemelding_v9_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemelding_v9_ekstern.xsd)   | [skattemeldingUpersonlig_v1_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemeldingUpersonlig_v1_ekstern.xsd) | N/A                                                                                                                                                 | [naeringsspesifikasjon_v2_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/naeringsspesifikasjon_v2_ekstern.xsd) |
| 2020       | [skattemelding_v8_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skattemelding_v8_ekstern.xsd)   | N/A                                                                                                       | N/A                                                                                                                                                 | [naeringsopplysninger_v1_ekstern.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/naeringsopplysninger_v1_ekstern.xsd)   |

Modeller som kan komme i retur etter beregning. Hvilke modeller som kommer i retur avhenger av om det er personlig eller
upersonlig skattemelding som har blitt beregnet.

| Inntektsår | Beregnet skatt personlig                                               | Beregnet skatt upersonlig                                                                                    | Skatteberegningsgrunnlag                                                                     | Summert skattegrunnlag for visning upersonlig|
|------------|------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| 2026       | [beregnet_skatt_v8.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnet_skatt_v8.xsd) | [beregnetskatt_upersonlig_v6.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnetskatt_upersonlig_v6.xsd)                   | [skatteberegningsgrunnlag_v11.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skatteberegningsgrunnlag_v11.xsd) | [summertSkattegrunnlagForVisning_upersonligskattyter_v4.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/summertSkattegrunnlagForVisning_upersonligskattyter_v4.xsd) |
| 2025       | [beregnet_skatt_v7.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnet_skatt_v7.xsd) | [beregnetskatt_upersonlig_v6.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnetskatt_upersonlig_v6.xsd)                   | [skatteberegningsgrunnlag_v10.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skatteberegningsgrunnlag_v10.xsd) | [summertSkattegrunnlagForVisning_upersonligskattyter_v4.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/summertSkattegrunnlagForVisning_upersonligskattyter_v4.xsd) |
| 2024       | [beregnet_skatt_v6.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnet_skatt_v6.xsd) | [beregnetskatt_upersonlig_v5.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnetskatt_upersonlig_v5.xsd)                   | [skatteberegningsgrunnlag_v9.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skatteberegningsgrunnlag_v9.xsd)   | [summertSkattegrunnlagForVisning_upersonligskattyter_v3.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/summertSkattegrunnlagForVisning_upersonligskattyter_v3.xsd) |
| 2023       | [beregnet_skatt_v5.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnet_skatt_v5.xsd) | [beregnetskatt_upersonligskattyter_v4.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnetskatt_upersonligskattyter_v4.xsd) | [skatteberegningsgrunnlag_v8.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skatteberegningsgrunnlag_v8.xsd)   | [summertSkattegrunnlagForVisning_upersonligskattyter_v2.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/summertSkattegrunnlagForVisning_upersonligskattyter_v2.xsd) |
| 2022       | [beregnet_skatt_v4.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnet_skatt_v4.xsd) | [beregnetskatt_upersonligskattyter_v4.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnetskatt_upersonligskattyter_v4.xsd) | [skatteberegningsgrunnlag_v7.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skatteberegningsgrunnlag_v7.xsd)   | [summertSkattegrunnlagForVisning_upersonligskattyter_v2.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/summertSkattegrunnlagForVisning_upersonligskattyter_v2.xsd) | 
| 2021       | [beregnet_skatt_v3.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnet_skatt_v3.xsd) | [beregnetskatt_upersonligskattyter_v2.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnetskatt_upersonligskattyter_v2.xsd) | [skatteberegningsgrunnlag_v7.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skatteberegningsgrunnlag_v7.xsd)   | [summertSkattegrunnlagForVisning_upersonligskattyter_v1.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/summertSkattegrunnlagForVisning_upersonligskattyter_v1.xsd) |
| 2020       | [beregnet_skatt_v2.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/beregnet_skatt_v2.xsd) | N/A                                                                                                           | [skatteberegningsgrunnlag_v6.xsd](https://github.com/Skatteetaten/skattemeldingen/blob/master/src/resources/xsd/skatteberegningsgrunnlag_v6.xsd)   | N/A|

</div>

Tabellene over gjelder kun ved normal fastsetting. Se [forhåndsfastsetting](?tab=Forhåndsfastsetting) for hvilke regler som gjelder
for bruk av XSD-versjoner ved forhåndsfastsetting.

UML-diagrammer for de ulike XSD-ene per inntektsår finnes i [Skattemeldingen på GitHub](https://github.com/Skatteetaten/skattemeldingen/tree/master/docs/informasjonsmodell).

## Request-objekt
XSD for request-objektet er `skattemeldingognaeringsspesifikasjonrequest_{versjon}.xsd`.

Objektet inneholder følgende informasjon som må fylles ut av sluttbrukersystemet: <br/>
* `dokumenter`: De ulike dokumentene for skattemelding, selskapsmelding og næringsspesifikasjon er beskrevet over.
* `dokumentreferanseTilGjeldendeDokument`: Referanse til gjeldende skattemelding som skal endres. Dette er dokumentreferansen som ble returnert i responsen fra [hent gjeldende skattemelding](../../api/innrapportering-skattemelding-hent-gjeldende-skattemelding).
* `inntektsaar`: Aktuelt inntektsår skattemelding gjelder for
* `innsendingsinformasjon`:
  * `innsendingstype`: `komplett` eller `ikkeKomplett`
  * `opprettetAv`: navn på sluttbrukersystem
  * `tin`: fødselsnummer/d-nummer (Tax Identification Number) for den skattepliktige som sender inn skattemeldingen.
  * `innsendingsformaal`: Innsendingens formål. Gyldige typer er:
    * `egenfastsetting`: Skattemeldingen fastsettes på grunnlag av opplysningene den skattepliktige har innrapportert.
      Dette er verdien som benyttes ved ordinær innsending av skattemeldingen.
    * `endringsanmodning`: _Skal ikke benyttes_. Ved endringsanmodning skal dere benytte innsendingsformål `egenfastsetting`.
      Dere finner en beskrivelse av endringsanmodning under [validering ved endringsanmodning](#validering-ved-endringsanmodning).
    * `klage`: Les mer om klage i fanen [Innsending av klage](?tab=Innsending+av+klage).

## Respons-objekt
XSD for respons-objektet er `skattemeldingognaeringsspesifikasjonrespons_{versjon}.xsd`.

`dokumenter`-objektet kan inneholde flere av dokumenttypene i tabellen under basert på skattepliktstype som dokumentert
i tabellen for returmodeller over.

<div className="responsive-table">

| Dokumenttype i respons-XSD                                                                                                                                       | XSD-filnavn uten versjonsnummer                                                                                                                         | Beskrivelse                                                                                                                                                                             |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `summertskattegrunnlagforVisningPersonlig` <br/> `summertSkattegrunnlagForVisningPersonligSvalbard`                                                              | `skatteberegningsgrunnlag_{versjon}.xsd`                                                                                                                | Summert skatteberegningsgrunnlag for personlige skattepliktige (nivå av inntekt, fradrag, formue, gjeld som vises i skattemelding og skatteoppgjør) <br/> Underlag for beregnet skatt.  |
| `summertskattegrunnlagforVisningUpersonlig` <br/> `summertSkattegrunnlagForVisningUpersonligSvalbard` <br/> `summertSkattegrunnlagForVisningUpersonligPetroleum` | `summertSkatteGrunnlagForVisning_upersonligskattyter_{versjon}.xsd`                                                                                     | Summert skatteberegningsgrunnlag for upersonlige skattepliktige (nivå av inntekt, fradrag, formue, gjeld som vises i skattemelding og skatteoppgjør) <br/> Underlag for beregnet skatt. |
| `beregnetSkattPersonlig` <br/> `beregnetSkattPersonligSvalbard`                                                                                                  | `beregnet_skatt_{versjon}.xsd`                                                                                                                          | Beregnet skatt for personlige skattepliktige                                                                                                                                            |
| `beregnetSkattUpersonlig` <br/> `beregnetSkattUpersonligSvalbard`                                                                                                | `beregnetskatt_upersonlig_{versjon}_ekstern.xsd`                                                                                                        | Beregnet skatt for upersonlige skattepliktige                                                                                                                                           |
| `skattemeldingPersonligEtterBeregning`                                                                                                                           | `skattemelding_{versjon}_ekstern.xsd` <br/> `skattemelding_{versjon}_kompakt_ekstern.xsd`                                                               | Skattemelding for personlige skattepliktigemed og uten begrepsreferanser                                                                                                                |
| `skattemeldingUpersonligEtterBeregning`                                                                                                                          | `skattemeldingUpersonlig_{versjon}_ekstern.xsd` <br/> `skattemeldingUpersonlig_{versjon}_kompakt_ekstern.xsd`                                           | Skattemelding for upersonlige skattepliktige med og uten begrepsreferanser                                                                                                              |
| `selskapsmeldingSdfEtterBeregning`                                                                                                                               | `selskapsmeldingSelskapMedDeltakerFastsetting_{versjon}_ekstern.xsd` <br/> `selskapsmeldingSelskapMedDeltakerFastsetting_{versjon}_kompakt_ekstern.xsd` | Selskapsmelding for SDF med og uten begrepsreferanser                                                                                                                                   |
| `naeringsspesifikasjonEtterBeregning`                                                                                                                            | `naeringsspesifikasjon_{versjon}_ekstern.xsd` <br/> `naeringsspesifikasjon_{versjon}_kompakt_ekstern.xsd`                                               | Næringsspesifikasjon med og uten begrepsreferanser                                                                                                                                      |

</div>
`resultatAvValidering` sier om skattemeldingen med næringsspesifikasjon er `validertOK` eller `validertMedFeil`.
Hvis resultatet er `validertMedFeil`, vil det være én eller flere forekomster av `aarsakTilValidertMedFeil`.

Eksempler på årsaker til validert med feil kan være:
* Feil bruk av ID-er på forekomster i XML der det er satt eksplisitte krav til innhold på id, eksempelvis i næringsspesifikasjonen
* Summeringer samsvarer ikke med summeringsresultatet fra beregningstjenesten og summen er ikke angitt som overstyrt. Dette medfører at:
  * valideringstjenesten vil gi avvik der valideringstjenesten beregner en sum som avviker fra innsendt sum fra sluttbrukersystem (over grensen for avvik vi aksepterer) - innsending avvises
  * valideringstjenesten vil gi mangel der valideringstjenesten beregner en sum som ikke ble sendt inn fra sluttbrukersystem - innsending avvises ikke som følge av dette
* Veiledning inneholder forekomster med betjeningsstrategi `faktiskFeil`. Betjeningsstrategier er nærmere beskrevet nedenfor.
* Egenfastsatt informasjon som avviker fra tidligere myndighetsfastsatt informasjon
* Innsendt skattemelding er ikke basert på gjeldende skattemelding (utkast eller fastsatt)
* Parten har ikke tilgang den skattepliktiges skattemelding
* Parten sender inn en [endringsanmodning](#validering-ved-endringsanmodning) uten vedlegg med vedleggskategori `endringsanmodning`

En vesentlig forskjell i responsobjektet mellom valideringstjenesten og innsendingstjenesten er at 
i valideringstjenesten vil objektet `avvikVedValidering` returneres ved eventuelle avvik,
mens det etter innsending vil returneres eventuelle avvik i `avvikEtterBeregning`.
Objektene er like, og består av følgende felter:
* `avvikstype`: Avvikstype er definert fra kodelisten `{inntektsår}_avvikskodeVedValidertMedFeil.xml`.
* `forekomstidentifikator` – identifikator av felt i skattemeldingen
* `mottattVerdi` – verdien som ble sendt inn
* `beregnetVerdi` – verdien som ble beregnet
* `avvikIVerdi` – avviket mellom den innsendte verdien og den beregnede verdien
* `sti` – stien til elementet som har avvik 

`veiledningEtterKontroll` inneholder veiledningsforekomster avdekket etter kontroll. Veiledningsforekomstene
kommer fra Skatteetatens saksbehandlingssystemer (SMIA), og er definert i JSON-filen
[`kontrollDefinisjoner_eksterne_{inntektsår}.json` på GitHub](https://github.com/Skatteetaten/skattemeldingen/tree/master/docs/kontroller)
per inntektsår. Forekomstene inneholder følgende felter:
* `veiledningsType`: identifikator for veiledningen, mapper til feltet `kontrollnavn` i JSON-filen.
  
  Veiledningstyper som starter med `UGYLDIG_ENDRINGSANMODNING` betyr ofte at det er sendt inn en endringsanmodning etter treårsfristen for å endre skattemelding uten vedlegg av typen endringsanmodning.
  Les mer om dette under [endringsanmodning](#validering-ved-endringsanmodning).
* `hjelpetekst`: veiledningstekst som kan vises i sluttbrukersystem. Ligger inne som `hjelpetekstSME` per språk i JSON-filen.
* `forekomstidentifikator`: identifikator til felt i skattemeldingen
* `sti`: stien til elementet med veiledning
* `betjeningsstrategi`: strategi for hvordan veiledningen skal vises i sluttbrukersystem. Ettersom veiledningene kommer fra SMIA,
  listes ikke alle mulige strategier her. De ulike strategiene er derimot representert i JSON-filen.
  
  Det er likevel verdt å fremheve betjeningsstrategien `faktiskFeil`, da dette er en faktisk feil og forekomster av disse i responsen vil hindre innsending senere.
  Ugyldig endringsanmodning er eksempel på veiledningstyper som vil returnere faktiskFeil. <br/>
  Forekomster av `merknadDokumentasjon` krever at det legges til dokumentasjon for forekomsten, og bør korrigeres i SBS for å unngå at innsendingen havner i kontroll senere. <br/>
  Øvrige betjeningsstrategier er kun merknader på formatet `merknad*`, eksempelvis `merknadStandard`, og vil ikke hindre innsending.

`informasjonOmPersonligSkattesubjekt` og `informasjonOmUpersonligSkattesubjekt` inneholder sentrale skatteelementer tilknyttet hhv. personlig og upersonlig skattesubjekt.

## XSD for personlig skattemelding
XSD for skattemelding for personlige skattepliktige er `skattemelding_{versjon}_ekstern.xsd`, og `skattemelding_{versjon}_kompakt_ekstern.xsd` for kompakt versjon uten begrepsreferanser.

## XSD for upersonlig skattemelding
XSD for skattemelding for upersonlige skattepliktige er `skattemeldingUpersonlig_{versjon}_ekstern.xsd`, og `skattemeldingUpersonlig_{versjon}_kompakt_ekstern.xsd` for kompakt versjon uten begrepsreferanser.

## XSD for selskapsmelding for SDF
XSD for selskapsmelding for selskap med deltakerfastsetting (SDF) er `selskapsmeldingSelskapMedDeltakerFastsetting_{versjon}_ekstern.xsd`,
og `selskapsmeldingSelskapMedDeltakerFastsetting_{versjon}_kompakt_ekstern.xsd` for kompakt versjon uten begrepsreferanser.

## XSD for næringsspesifikasjon
XSD for næringsspesifikasjon er `naeringsspesifikasjon_{versjon}_ekstern.xsd`, og `naeringsspesifikasjon_{versjon}_kompakt_ekstern.xsd` for kompakt versjon uten begrepsreferanser.

Merk at informasjonen som skal sendes inn i næringsspesifikasjonen avhenger av hvilken `virksomhetstype` og `regnskapspliktstype` denne har.
Disse feltene finnes under `virksomhet`-objektet på rotnivået i næringsspesifikasjonen.
Ved å filtrere på virksomhets- og regnskapspliktstype i [veilederen](https://skattemelding-veileder.formueinntekt.skatt.skatteetaten.no/2025/naering),
skal det være mulig å se hvilke felter som skal fylles ut i næringsspesifikasjonen for den aktuelle virksomheten og skattepliktige.

`virksomhetstype` er definert av kodelisten `{inntektsår}_virksomhetstype.xml`. <br/>
`regnskapspliktstype` er definert av kodelisten `{inntektsår}_regnskapsplikttype.xml`. <br/>
I tillegg bruker feltet `regeltypeForAarsregnskap` kodelisten `{inntektsår}_regeltypeForAarsregnskap.xml`.
Denne er det foreløpig ikke mulig å filtrere på i veilederen.

### ID-er i næringsspesifikasjonen
Det er et par spesielle regler for `id`-feltene i næringsspesifikasjonen:

* For entitetene under `Resultat` og `Balanse` skal id ___alltid___ settes til __1__.
* For entitetene `Resultatregnskapsforekomst` og `Balanseregnskapsforekomst`  skal id settes lik teknisk navn på valgt type i samme objekt.
  Typen er kontonummeret som beløpet er ført på. Se kodeliste `{inntektsår}_resultatregnskapOgBalanse.xml` for hvilke typer som er tilgjengelige.

### Regnskapspliktstyper i næringsspesifikasjonen
Regnskapspliktstypene finnes som filtreringsmuligheter i veilederen, og i kodelisten `{inntektsår}_regnskapsplikttype.xml`.
I tillegg følger en kort beskrivelse av de ulike typene her:
* `ingenRegnskapsplikt`: næringsdrivende som har bokføringsplikt, men ikke regnskapsplikt. Disse rapporterer resultatregnskap og balanse
  basert på skattemessige prinsipper.
* `fullRegnskapsplikt`: næringsdrivende som har bokføringsplikt og full regnskapsplikt, og som må utarbeide Årsregnskap som sendes til
  Regnskapsregisteret. Disse rapporterer resultatregnskap og balanse basert på regnskapsmessige prinsipper.
* `begrensetRegnskapsplikt`: næringsdrivende som har bokføringsplikt og begrenset regnskapsplikt, og som må utarbeide Årsregnskap etter regel
  om begrenset regnskapsplikt som sendes til Regnskapsregisteret. Disse rapporterer resultatregnskap og balanse basert på skattemessige
  prinsipper.

## Vedlegg
XSD-ene for skattemelding, selskapsmelding, næringsspesifikasjon og revisors bekreftelse har et eget objekt for vedlegg.
Dette objektet kan inneholde en liste med vedlegg som skal sendes inn sammen med skattemeldingen.

Ved opplasting av vedlegg må `id`-feltet hentes ut fra responsen og legges inn i `id`-feltet i det respektive XML-dokumentet vedlegget er lastet opp for.

`vedleggstype` i XSD-ene har et felt `vedleggskategori` som benytter kodelisten [`/{inntektsår}/{inntektsår}_vedleggskategori.xml`](https://github.com/Skatteetaten/skattemeldingen/tree/master/src/resources/kodeliste)
til å definere gyldige verdier.

Andre elementer for vedlegg:
* `vedleggsnavn`: Navn på vedlegget
* `vedleggsfil`: Objekt for opprinnelig filnavn, filtype og dato/tid
* `informasjonselementidentifikator` (valgfri): sti/XPath til elementet vedlegget knytter seg til
* `forekomstidentifikator` (valgfri): `ìd` til forekomsten vedlegget knytter seg til

Vedlegg kan knyttes direkte til en forekomst ved hjelp av de to sistnevnte elementene i vedleggsobjektet. Dette er ikke påkrevd.

Binærfilen som lastes opp som vedlegg gjøres via Altinn3-appen, se [Laste opp vedlegg til skattemeldingen](../../api/innrapportering-skattemelding-innsending?tab=Om+tjenesten#2--laste-opp-vedlegg-til-skattemeldingen) for
fremgangsmåte.

Opplastede vedlegg fra fastsatt skattemelding kan lastes ned via tjenesten [Hent innsendte vedlegg](../../api/innrapportering-skattemelding-hent-innsendte-vedlegg).

#### Begrensninger
Det er noen begrensninger på antall vedlegg og størrelse på vedlegg som kan lastes opp via Altinn3-appen:
- Opptil 70 vedlegg per innsending
- Opptil 100 MB per vedlegg

Merk at disse begrensningene gjelder spesifikt for vedlegg til skattemeldingen. Næringsspesifikasjonen har en egen begrensning på 10 MB per innsending. Om dette er tilfellet må tjenestene for [Asynkron validering og innsending](../../api/innrapportering-skattemelding-innsending-asynkront) benyttes.

## Revisors bekreftelse
Om revisjonsplikt foreligger og det er forekomster i skattemeldingen eller næringsspesifikasjonen som skal bekreftes av revisor,
skal XSD-en `revisorsbekreftelse_{versjon}_ekstern.xsd` benyttes for å signere forekomster av revisor.

Hvilke forekomster i skattemeldingen og næringsspesifikasjonen som krever signatur av revisor er beskrevet i [Revisors plikter i forbindelse med signering av signaturpliktige opplysninger i næringsspesifikasjon og skattemelding](https://www.skatteetaten.no/rettskilder/type/skattedirektoratets-meldinger/revisors-plikter-i-forbindelse-med-signering-av-signaturpliktige-opplysninger-i-naringsspesifikasjon-og-skattemelding/).
Disse referansene vil også være tilgjengelig i [veilederen](https://skattemelding-veileder.formueinntekt.skatt.skatteetaten.no/2025/skattemelding).

I XSD-ene for skattemelding, selskapsmelding og næringsspesifikasjon vil aktuelle forekomster som kan signeres av revisor
ha et felt `*skalBekreftesAvRevisor` som settes til `true` for å indikere at forekomsten skal signeres av revisor.
`*` indikerer at feltet kan ha et prefiks, for eksempel `prosjektSkalBekreftesAvRevisor` for forsknings- og utviklingsprosjekter.
For næringsspesifikasjonen kan hele dokumentet signeres, så her ligger signeringselementet `skalBekreftesAvRevisor` på rotnoden av [XSD for næringsspesifikasjon](#xsd-for-næringsspesifikasjon)

`bekreftelse`-objektet i XSD-en for revisors bekreftelse inneholder følgende felter:
* `informasjonselementidentifikator`: XPath til elementet i XML-dokumentet som skal bekreftes 
* `forekomstidentifikator`: forekomstidentifikator til XPath-elementet
* `erBekreftetGodkjent`: true/false, om elementet er bekreftet av revisor eller ikke

Vedlegg til revisors bekreftelse legges til på samme måte som andre vedlegg, ref. [Vedlegg](#vedlegg).

## Spesielle forhold i skattemeldingen for personlig skattepliktige
### Preutfylling
* Eier man del av en eiendom, preutfylles hele eiendommens markedsverdi og tilhørende andel formuesverdi som den skattepliktige
  er skattepliktig for.
* Lønnsinntekt overført fra barn til foreldre preutfylles med den lønnsinntekten barnet hadde i begge foreldres skattemelding.
  Forsørgerprosenten styrer hvilken andel av inntekten de beskattes for.
* Ønsker man å overføre eksempelvis bank eller utleieinntekter, vil det være mulig å angi i prosent hvor stor del av totalen en selv skal
  være skattepliktig for og beregne tilhørende andel formue/inntekt som den skattepliktige er skattepliktig for.
* På foreldrefradrag for ektefeller/samboere vil begges kostnader og begges barn preutfylles i begges skattemelding og man vil
  deretter fordele foreldrefradraget andelsmessig.
### Innbo - prosentandel av bunnfradrag
Siden bunnfradraget gjelder for begge ektefeller, angis prosentandelen av bunnfradraget den enkelte skal benytte.
Denne brukes i fastsettingsberegningen for å komme frem til skattepliktig beløp.
### Foreldrefradag – økning skal kun tillegges en selv, ikke den andre
Man benytter som hovedregel ikke prosentfordeling av foreldrefradrag som beskrevet for innbo over. På foreldrefradrag vil man i stedet
angi andelen av totalfradraget som skal overføres til ektefelle, og resten vil i fastsettingsberegningen tilfalle en selv.
Årsaken er at det en ektefelle legger til (som mangler i utkast), skal i sin helhet legges til denne skattemelding.
### Gaver til frivillige – får ikke fradrag for det som ikke er innrapportert
Fastsettingsberegningen på gaver til frivillige sjekker hva det har blitt innrapportert grunnlagsdata på og det er kun det man får fradrag for uavhengig
av hva som er innrapportert. Det vil være mulig å redusere beløpet, men ikke øke det til over det vi har 3.parts data på.

## Spesielle forhold i skattemeldingen for upersonlig skattepliktige
### Beregning av verdsettingsrabatt for selskaper som hhv betaler og ikke betaler formuesskatt
Som hovedregel betaler ikke selskaper formuesskatt. For disse selskapene vil fastsettingsberegningene IKKE returnere verdier for
følgende avledede felter:

* formuesverdi
* verdsettingsrabatt

For å ikke få avvik i valideringstjenesten som gjør at innsending avvises er det viktig å ikke sende inn verdier på
verdsettingsrabatt og formuesverdi når selskapet ikke betaler formuesskatt.

Selskaper som betaler formuesskatt (og hvor valideringstjenesten da beregner verdsettingsrabatt og formuesverdi) er:
* Sparebank, gjensidig forsikringsselskap og samvirkeforetak betaler formuesskatt til kommunen etter reglene i skatteloven
* Annet selskap og sammenslutning betaler formuesskatt til staten etter reglene i skatteloven

## Overføring av tall i næringsspesifikasjonen
Det er tre "informasjonsgrupper" som overføres fra næringsspesifikasjon til skattemeldingene :
* FordelingAvNæringsinntekt
    * Næringstype, beløp, andel innehaver, både totalbeløpet og andel innehaver som overføres til skattemeldingen.
* Personinntekt fra enkeltpersonforetak (kun til skattemelding personlig)
    * Bruker samme id som på næringsinntekt for å klare å summere inn på samme forekomst i skattemeldingen (identifikatorForFordelingAvNæringsinntektOgPersoninntekt)
  * SamletGjeldOgFormuesobjekter (kun til skattemelding personlig)
      * Her summeres opp fra balanse det som skal overføres videre til skattemeldingen. Formuespostene er splittet på om formuen gir
        verdsettingsrabatt eller ikke og videre andelsmessig redusert med den andelen som skal overføres til innehaver

*På skattemelding upersonlig må eiendeler som inngår i samlet verdi bak aksjene i selskapet fastsettes direkte i skattemeldingen. Det overføres ikke
verdier fra balanseregnskapet inn i skattemeldingen.

## Overføring fra næringsspesifikasjonen til skattemeldingen
Følgende egenskap ligger på alle balansekontoer i næringsspesifikasjon: `ekskluderesFraSkattemeldingen`.
Dersom en formuespost ikke skal overføres til skattemeldingen (som regel fordi informasjonen allerede er preutfylt i skattemeldingen), så angis det
her. Da skal kontoen ikke summeres opp til samletGjeldOgFormuesobjekter og følgelig heller ikke bli summert til skattemeldingen.

Det ligger en endringsårsak på preutfylte kort i skattemeldingen som angir at "_Verdien i denne posten inngår i formue overført fra næringsspesifikasjon_".
Denne kan brukes dersom man setter preutfylte verdier til 0 som følge at av tallet er tatt inn fra næringsspesifikasjonen.

Det er opp til innsender/skattepliktig å velge hvordan man styrer formue fra næring - om man vil beholde preutfylling og markere at kontoen ikke skal
overføres eller omvendt.

</TabItem>
<TabItem headerText="Asynkron innsending" itemKey="itemKey-4">

Det asynkrone API-et er laget for beregninger som tar for lang tid til at dere kan bruke de synkrone endepunktene som er
beskrevet på de andre sidene for innrapportering av skattemelding.
Alle som har en næringsspesifikasjon som er større enn 10MB skal bruke API-ene beskrevet her.

Tjenestene og integrasjonsflyten er nærmere beskrevet i [Asynkron validering og innsending](../../api/innrapportering-skattemelding-innsending-asynkront)  under API-er for innrapportering.

Endepunktene med informasjonsmodell er også dokumentert under _Skattemelding innsending_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemelding/openapi.html).

</TabItem>
<TabItem headerText="Forhåndsfastsetting" itemKey="itemKey-5">

Det er mulig å be om forhåndsfastsetting for **upersonlig skattemelding** før ordinær fastsettingsperiode starter.
Eksempelvis skal et selskap kunne få forhåndsfastsetting i mars inneværende år. Da skal skattemeldingen for inneværende _og_ foregående år leveres dersom dette ikke er levert tidligere. Dette er for eksempel aktuelt for selskaper som er under avvikling.

Dersom det forhåndsfastsette før årets informasjonsmodeller er tilgjengelige, må skattemeldingen for inneværende og eventuelt
foregående inntektsår leveres på foregående års informasjonsmodell.

Slik ser den funksjonelle flyten for forhåndsfastsetting ut:

[![Forhåndsfastsetting](../../../static/download/skattemelding/forhaandsfastsetting.png)](../../../static/download/skattemelding/forhaandsfastsetting.png)[_Lenke til BPMN-diagram for forhåndsfastsetting_](../../../static/download/skattemelding/forhaandsfastsetting.bpmn)

### 1. Hent gjeldende skattemelding for inneværende år
For å forhåndsfastsette må først gjeldende skattemelding for året som skal forhåndsfastsettes hentes vha. [tjenesten for å hente gjeldende skattemelding](../../api/innrapportering-skattemelding-hent-gjeldende-skattemelding).

Dersom en skal forhåndsfastsette før skattemeldingen er tilgjengelig, vil tjenesten returnere en feilmelding med HTTP-status _403_,
og skattemeldingen må klargjøres for forhåndsfastsetting.

### 2. Klargjør part for forhåndsfastsetting
Bruk API-et [Klargjør part for forhåndsfastetting](../../api/innrapportering-skattemelding-klargjoer-for-forhaandsfastsetting). Når det er gjort, skal utkast kunne hentes for den skattepliktige.

### 3. Hent gjeldende skattemelding på nytt
Når part er klargjort for forhåndsfastsetting, kan gjeldende skattemelding hentes på nytt. Da vil tjenesten returnere et utkast til skattemelding for inneværende år. Denne skattemeldingen vil indikere at den gjelder forhåndsfastsetting.

### 4. Klargjør dokumentene for innsending
Når skattemeldingen er tilgjengelig, må skattemeldingen inneholde objektet `gjelderForhaandsfastsetting`.
`innsendingsformat` er definert fra kodelisten `forhaandsfassettingsformattype.xml`.<br/>
Om årets modeller og kodelister er tilgjengelig på forhåndsfastsettingstidspunktet, skal `aaretsSkattemelding` benyttes med gjeldende modeller for inntektsåret. <br/>
Om det forhåndsfastsettes før årets modeller og kodelister er tilgjengelig, skal `fjoraaretsSkattemelding` benyttes på fjorårets innsendingsformat.
Det er derimot noen unntak hvor inntektsårets kodelister skal benyttes. Disse er dokumentert i [informasjonsmodell/README.md på GitHub](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/informasjonsmodell/README.md).

I tillegg må en i `skattemeldingOgNaeringsspesifikasjonRequest` angi hvilket navnerom skattemeldingen
og eventuelt næringsspesifikasjonen er lagret på. Dette spesifiseres i `navneromVedForhaandsfastsetting` per `dokument`-objekt.
Navnerommet ligger som en attributt i XSD-en til skattemeldingen og næringsspesifikasjonen, og må inkludere versjonsnummeret.

### 5. Valider og send inn på vanlig måte
Når skattemeldingen og næringsspesifikasjonen er utfylt, valideres og sendes disse inn på vanlig måte som beskrevet i fanene
[Validering](?tab=Validering) og [Altinn3-app](?tab=Innsending).

## Forhåndsfastsetting på fjorårets format og kodelister
Hovedregelen for forhåndsfastsetting på "fjorårets format" er at kodelistene for det formatet en bruker er gjeldende.
Ingen regel uten unntak, det er kodelister som inneholder satser og kommunenummer. For eksempel:
Ved forhåndsfastsetting av 2027 på 2026-format, så skal følgende kodelister "overstyres":
- 2027_aktiveKommunenummer
- 2027_satserIFormuesOgInntektsskatt
- 2027_formuesobjekttypeUpersonligSkattepliktig
- 2027_grunnlagFraFastsetting
- 2027_prissoneOgKostnadssjablongPerKommunenummerVedFormuesfastsettingAvSkogeiendom

</TabItem>
<TabItem headerText="Innsending av klage" itemKey="itemKey-6">
For å sende inn en klage på et vedtak om myndighetsfastsetting eller skjønnsfastsetting fra Skatteetaten,
må det først finnes en fastsatt skattemelding for det aktuelle inntektsåret.

* Ved [myndighetsfastsetting](https://www.skatteetaten.no/rettskilder/type/handboker/skatteforvaltningshandboken/2020/kapittel-9-fastsetting/ID-9-0.002/ID-9-0.009/) endrer Skatteetaten den skattepliktiges fastsetting
  basert på avdekkede feil eller mangler i den innsendte skattemeldingen.
* Ved [skjønnsfastsetting](https://www.skatteetaten.no/rettskilder/type/handboker/skatteforvaltningshandboken/gjeldende/kapittel-12-endring-uten-klage/ID-12-2.001/), som er en særskilt form for myndighetsfastsetting, fastsetter Skatteetaten skattegrunnlaget ved skjønn basert på tilgjengelige opplysninger fordi den skattepliktige ikke har levert inn skattemelding innen fristen eller den innleverte skattemeldingen ikke gir et godt nok grunnlag å bygge fastsettingen på.

En klage må skje innen klagefristen i [skatteforvaltningsloven § 13-4](https://lovdata.no/dokument/NL/lov/2016-05-27-14/KAPITTEL_13#%C2%A713-4).

Ved klage på et myndighetsfastsatt vedtak, kreves det at det legges med vedlegg med vedleggskategori `klage`
som forklarer hvorfor den skattepliktige klager.
Sender dere ikke med et slikt vedlegg, vil innsendingen bli avvist med feilmelding om ugyldig klage.

Feltene som har blitt myndighetsfastsatt ligger som [låste felter](../../api/innrapportering-skattemelding-hent-gjeldende-skattemelding#låste-felter) ved uthenting av siste gjeldende skattemelding.
Ved innsending av klage er det mulig å endre hele skattemeldingen med næringsspesifikasjon, inklusive låste felter.

Ved skjønnsfastsetting krever valideringen at skattemeldingsobjektet som skal sendes inn
setter feltet `gjelderSkjoennsfastsetting` til `true`. Det er ikke påkrevd med vedlegg ved skjønnsfastsetting, det holder
å sende inn skattemeldingen med næringsspesifikasjon med endrede opplysninger.

Ved klage må `innsendingsformaal` i `skattemeldingOgNaeringsspesifikasjonRequest` settes til `klage`.

Deretter validerer dere og sender inn skattemeldingen med næringsspesifikasjon fra sluttbrukersystemet på vanlig måte som beskrevet tidligere.
Dersom dere sender inn en ikke-komplett skattemelding for en personlig skattepliktig, må den skattepliktige fullføre innsendingen i Skattemeldingsportalen.

### Endre fastsetting uten klage
Den skattepliktige kan selv endre på tidligere skattemeldinger uten å sende inn klage hvis det ikke foreligger et vedtak fra Skatteetaten
eller varsel om vedtak om myndighetsfastsetting. Endringer utenom klage kalles for _endringsmelding_, og er dokumentert i [skatteforvaltningshåndboken](https://www.skatteetaten.no/rettskilder/type/handboker/skatteforvaltningshandboken/skatteforvaltningshandboken-2024/kapittel-9-fastsetting/ID-9-5.001/),
inklusive frist for å sende inn en endringsmelding.

Ved varsel om skjønnsfastsetting får den skattepliktige mulighet til å endre på skattemeldingen før Skatteetaten gjør et vedtak om skjønnsfastsetting.
I varselet i Brev om skattemeldingen ligger det lenke til et utkast til skattemeldingen som den skattepliktige kan
endre på og sende inn fra _Skattemeldingsportalen_ for personlige skattepliktige, eller _Min Side_ for upersonlig skattepliktige.
Tjenesten [hent gjeldende skattemelding](../../api/innrapportering-skattemelding-hent-gjeldende-skattemelding)
vil returnere utkastet slik at dere kan tilrettelegge for utfylling og innsending av skattemeldingen fra sluttbrukersystemet.
Sender den skattepliktige inn en komplett innsending før fristen i varselet om skjønnsfastsetting, vil varselet kunne oppheves fra Skatteetaten.
Det vil da ikke være nødvendig å sende inn en klage, og den skattepliktige vil få en ny fastsetting basert på den endrede skattemeldingen.

</TabItem>
</Tabs>
