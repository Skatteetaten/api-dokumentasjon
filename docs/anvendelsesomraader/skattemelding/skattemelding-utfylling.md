---
title: Utfyllingstjenester
slug: /anvendelsesomraader/skattemelding/skattemelding-utfylling
folder: anvendelsesomraader
datatable: true
tags: [Skattemelding]
sidebar_position: 2
hide_table_of_contents: true
---

<Summary>Utfyllingstjenester for innrapportering av skattemeldingen fra sluttbrukersystemer</Summary>

<Tabs underline={true}>
<TabItem headerText="Generelt" itemKey="itemKey-1" default>

## Introduksjon
Denne siden beskriver tjenestene for utfylling av skattemeldingen. I denne fanen tar vi for oss generelle konsepter som
gjelder for XSD-filene som brukes for skattemeldingen og næringsspesifikasjonen.

I fanen [Hent gjeldende skattemelding](?tab=Hent+gjeldende+skattemelding) beskriver vi hvordan dere henter ut den siste gjeldende skattemeldingen som danner grunnlaget for videre utfylling og senere innsending av skattemeldingen.

Fanen [Eiendomstjenester](?tab=Eiendomstjenester) beskriver hvordan eiendomsinformasjon skal fylles inn i skattemeldingen slik at Skatteetaten kan beregne korrekt formuesverdi for den skattepliktiges eiendommer som inngår i skattemeldingen.

Fanen [Oppholds- og arbeidsperioder](?tab=Oppholds-+og+arbeidsperioder) beskriver hvordan dere
kan tilrettelege for skattepliktige med begrenset skatteplikt. Dette er ikke en del av hovedflyten for innsending.

Utfyllingstjenestene vil til slutt lede til [valideringstjenesten](../../api/innrapportering-skattemelding-innsending) og videre innsending av skattemeldingen med næringsspesifikasjon.

Merk at dere har anledning til å foreta løpende valideringer underveis i utfyllingsprosessen, og at dere derfor ikke må
vente med å integrere valideringstjenesten til utfylling er fullført.

## Generelle konsepter i XSD-filene
Noen typer og egenskaper brukes på tvers av informasjonsmodellene dokumentert i [onboardingsguiden](../skattemelding/skattemelding-introduksjon#informasjonsmodell-onboarding). XSD-ene angir hvilke egenskaper som er tilgjengelige på det enkelte objektet eller feltet.

### ID-er
Objekter i skattemeldingen har en `id` som identifiserer den enkelte forekomsten. Når et objekt kommer fra et utkast,
bør samme `id` videreføres når objektet endres. Feltene på objektet kan endres uten at objektet får en ny `id`.
Når sluttbrukersystemet oppretter et nytt objekt, må det også opprette en `id`. ID-en må være unik innenfor skattemeldingen.
Den kan for eksempel være en GUID eller en annen unik identifikator.

Det er noen unntak for håndtering av id i [næringsspesifikasjonen](skattemelding-innsending?tab=informasjonsmodeller#id-er-i-næringsspesifikasjonen).

## Egenskaper på objekter og felter
Objekter og felter i skattemeldingen kan ha egenskaper i tillegg til selve opplysningen som rapporteres. Hvilke egenskaper som kan brukes på den enkelte forekomsten, er definert i informasjonsmodellen.

### Egenskaper på objekter
Enkelte forhold angis som egenskaper på objektet de gjelder, og rapporteres ikke som egne objekter i skattemeldingen.
Dette gjelder blant annet:
* utenlandsforhold, som angis med `landkode`
* kommunetilhørighet, som angis med `kommunenummer`

Det finnes altså ikke egne objekter for eksempelvis et utenlandsforhold eller en kommunetilhørighet. Egenskapen angis på objektet som forholdet gjelder.

For personlig skattepliktige fremgår hvilke egenskaper som kan brukes på de ulike forekomstene av kodelisten `{inntektsår}_egenskaperPerForekomstISkattemelding.xml` hvor `{inntektsår}` er inntektsåret for skattemeldingen.

### Egenskaper på felter
Enkelte felt kan ha egenskaper i tillegg til feltets verdi. Hvilke egenskaper som kan angis, bestemmes av typen til feltet i XSD-en.
For eksempel kan et beløpsfelt ha skattemessige egenskaper knyttet til beløpet. Slike egenskaper skal bare brukes på felt der den aktuelle typen i XSD-en åpner for det.

Bruk XSD-en for samtlige, og i tillegg kodelisten `{inntektsår}_egenskaperPerForekomstISkattemelding.xml` for personlig skattepliktige, for å avgjøre hvilke egenskaper som kan brukes på den aktuelle forekomsten.

### Fastsettingsberegninger
En del steder i skattemeldingen er det laget beregningsstøtte for å komme frem til skattemessige verdier. Slike beregninger kalles
fastsettingsberegninger.

I XSD-ene for skattemeldingen er det mulig å se hvilke felt som har fastsettingsberegninger og som beregnes med utgangspunkt i andre felt. Dette
vises slik i XSD (merket rødt):

<pre>
<code>
&lt;xsd:complexType name="FormueOgGjeld"&gt;
{"  "}&lt;xsd:sequence&gt;
{"    "}&lt;xsd:element maxOccurs="unbounded" minOccurs="0" name="formuesobjekt" type="Formuesobjekt"/&gt;
{"    "}&lt;xsd:element name="id" type="Tekst"/&gt;
{"    "}&lt;xsd:element minOccurs="0" name="gjeld" type="Gjeld"/&gt;
{"    "}&lt;xsd:element minOccurs="0" name="samletVerdiFoerEventuellVerdsettingsrabatt" <span style={{ color: "red" }}>skatt:erAvledet="true"</span> type="BeloepSomHeltallMedOverstyring"/&gt;
{"    "}&lt;xsd:element minOccurs="0" name="samletGjeld" <span style={{ color: "red" }}>skatt:erAvledet="true"</span> type="BeloepSomHeltallMedOverstyring"/&gt;
{"    "}&lt;xsd:element minOccurs="0" name="samletVerdiBakAksjeneISelskapet" <span style={{ color: "red" }}>skatt:erAvledet="true"</span> type="BeloepSomHeltallMedOverstyring"/&gt;
{"    "}&lt;xsd:element minOccurs="0" name="fasteEiendommer" type="FasteEiendommer"/&gt;
{"  "}&lt;/xsd:sequence&gt;
&lt;/xsd:complexType&gt;
</code>
</pre>

Alle felt som er avledet vil bli reberegnet i mottak av skattemeldingen, og hvis verdien som er sendt inn ikke er lik verdien den beregnes til vil
innsendingen bli avvist.

Det er mulig å ikke sende inn avledede felter - disse vil da bli beregnet ved mottak og dermed bli en del av fastsettingen
(det blir markert som et avvik i valideringstjenesten, men vil ikke bli avvist).

#### Overstyring av fastsettingsberegninger
Avledede felt har en tilhørende type som tillater overstyring (eks:`BeløpSomHeltallMedSkattemessigeEgenskaperMedOverstyring`).
Denne typen vil ha en egenskap `erOverstyrt` som gjør at det kan fastsettes at verdien i dette sumfeltet er overstyrt.
Det betyr at en sum kan fastsettes og denne vil gjelde selv om skatteetatens interne summeringer returnerer et annet beløp.
Slike avvik blir ikke avvist i valideringstjenesten.

## Neste steg
Gå videre til fanen [Hent gjeldende skattemelding](?tab=Hent+gjeldende+skattemelding)
for å lese hvordan man henter ut den siste gjeldende skattemeldingen som danner grunnlaget for videre utfylling og senere innsending av skattemeldingen.

</TabItem>
<TabItem headerText="Hent gjeldende skattemelding" itemKey="itemKey-2">

Første steg i innsendingsprosessen er å hente ut den siste gjeldende skattemeldingen.
Siste gjeldende skattemelding kan ha status utkast eller fastsatt:

* Utkast er en preutfylt skattemelding Skatteetaten har laget for den skattepliktige basert på innrapporterte data og data fra skattemeldingen tidligere år. Utkastet danner grunnlaget for videre utfylling og senere innsending av skattemeldingen.
* Fastsatt betyr at skattemeldingen er egenfastsatt av den skattepliktige eller skjønnsfastsatt av Skatteetaten ved utløp av innleveringsfrist.
  Den fastsatte skattemeldingen kan også inneholde ett eller flere myndighetsfastsatte felter.
  Myndighetsfastsatte felter er låst i den fastsatte skattemeldingen, og kan kun endres ved å sende inn en [klage](skattemelding-innsending?tab=Innsending+av+klage).

## API for hent gjeldende skattemelding
Se [Hent gjeldende skattemelding](../../api/innrapportering-skattemelding-hent-gjeldende-skattemelding) under API-er for innrapportering
for beskrivelse av tjenesten.

Du finner OpenAPI-spesifikasjonen for tjenesten under _Skattemelding utfylling_ i [OpenAPI-spesifikasjonen](pathname:///download/skattemeldingupersonlig/openapi.html).
Endepunktet som benyttes for å hente ut den siste gjeldende skattemeldingen er `GET /api/skattemelding/v2/{inntektsår}/{identifikator}`.

## Neste steg
Gå videre til fanen [Eiendomstjenester](?tab=Eiendomstjenester) for å lese
hvordan disse tjenestene brukes til å hente og fylle inn eiendomsinformasjon i utkastet til skattemeldingen slik at Skatteetaten kan
beregne korrekt formuesverdi for den skattepliktiges eiendommer som inngår i skattemeldingen.

</TabItem>
<TabItem headerText="Eiendomstjenester" itemKey="eiendom">

| Begrep          | Beskrivelse                                                                                                |
|-----------------|------------------------------------------------------------------------------------------------------------|
| SBS             | Sluttbrukersystem                                                                                          |
| SERG            | Betegnelse på Eiendomsregisteret                                                                           |
| Markedsverdi    | Markedsverdien som sluttbrukersystem beregner ved hjelp av eiendomstjenestene                              |
| Formuesverdi    | Formuesverdien som Skatteetaten beregner basert på markedsverdien ved innsending av skattemeldingen        |
| Egenfastsetting | Verdier som fastsettes av den skattepliktige selv, i motsetning til verdier fylt inn av Skatteetaten       |

Skatteetaten har utviklet egne tjenester for å hente eiendomsinformasjon og formuesgrunnlag fra Eiendomsregisteret, og beregne korrekt **markedsverdi**.
Eiendomsdataene som hentes ut og beregnes sendes inn til valideringstjenesten som en del av skattemeldingen slik at Skatteetaten kan beregne korrekt **formuesverdi** for eiendommene.
Valideringstjenesten beregner og returnerer også formuesverdien for hele eiendommene, formuesverdien for den skattepliktiges formuesandel av
eiendommene, og verdi før verdsettingsrabatt for den skattepliktiges formuesandel av eiendommene. Dette er verdier som skal benyttes ved innsending av skattemeldingen.

Eiendomsopplysninger preutfylles i utkastet til gjeldende skattemelding for personlige skattepliktige, men må egenfastsettes for upersonlige.

[![Funksjonell flyt eiendom](../../../static/download/skattemeldingupersonlig/eiendom_oversikt.png)](../../../static/download/skattemeldingupersonlig/eiendom_oversikt.png)
<br/> _Funksjonell flyt for beregning av markedsverdi for eiendommer som inngår i skattemeldingen_

## Scope
Som beskrevet under [_Tilgang til API-ene_ i introduksjonen](skattemelding-introduksjon#scopes)
trengs det et eget scope `skatteetaten:formueinntekt/skattemelding/eiendom` for å få tilgang til eiendomstjenestene.

## API-er for eiendom
Under API-er for innrapportering er API-ene for eiendom dokumentert. Flyten for bruk av eiendomstjenestene er som følger:
1. [Eiendom søk](../../api/innrapportering-skattemelding-eiendom-soek) - Hent ut eiendomsinformasjon fra Eiendomsregisteret for den skattepliktige.
2. [Eiendom formuesgrunnlag](../../api/innrapportering-skattemelding-eiendom-formuesgrunnlag) - Hent ut formuesgrunnlag for eiendommene som er hentet ut i forrige steg.
3. [Eiendom markedsverdi](../../api/innrapportering-skattemelding-eiendom-markedsverdi) - Beregn markedsverdi for boliger og flerboligbygninger som er hentet ut i forrige steg.
4. [Eiendom utleieverdi](../../api/innrapportering-skattemelding-eiendom-utleieverdi) - Beregn utleieverdi for ikke-utleid næringseiendom som er hentet ut i steg 2.

I tjenestene for å beregne markedsverdi og utleieverdi er det definerte hvilke eiendomstyper disse tjenestene skal benyttes for.
For andre eiendomstyper gjør valideringstjenesten nødvendige beregninger for å fastsette formuesverdien, og det er ikke nødvendig å kalle tjenestene for beregning av markedsverdi.

Endepunktene med informasjonsmodeller er ytterligere dokumentert under _Skattemelding utfylling_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html).

## Neste steg
Når dere har beregnet markedsverdien og fylt inn eiendomsinformasjonen i skattemeldingsobjektet, kan dere gå videre til [valideringstjenesten](skattemelding-innsending?tab=Validering) under _Innsendingstjenester_ for å sende inn den utfylte
skattemeldingen med beregnet markeds- og utleieverdi for validering og beregning av formuesverdi før endelig innsending til Skatteetaten.

For informasjon om hvordan dere kan tilrettelegge for skattepliktige med begrenset skatteplikt, se fanen [Oppholds- og arbeidsperioder](?tab=Oppholds-+og+arbeidsperioder).

</TabItem>
<TabItem headerText="Oppholds- og arbeidsperioder" itemKey="itemKey-3">

API-ene er rettet mot brukere av sluttbrukersystemer som bistår skattepliktige med begrenset skatteplikt, med leveringen av skattemeldingen.

API-ene gir tilgang til å hente, vurdere og lagre periodegrunnlaget med hensikten å korrigere tolvdeler og skatteplikt for den skattepliktige.
Tolvdeler og skatteplikt kan ikke registreres eller overstyres manuelt, de beregnes automatisk basert på den skattepliktiges registrerte oppholdsperioder og arbeidsforholdsperioder.

Funksjonaliteten tilsvarer det som er tilgjengelig i Min skatt under «Arbeid og opphold i Norge», der skattepliktige selv kan logge inn og registrere eller endre oppholds- og arbeidsforholdsperioder.

Tjenestene er dokumentert på siden [Oppholds- og arbeidsperioder](../../api/innrapportering-skattemelding-perioder) 
under API-er for innrapportering. 

Endepunktene med informasjonsmodeller er nærmere dokumentert under _Skattemelding utfylling_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html). 

</TabItem>
</Tabs>
