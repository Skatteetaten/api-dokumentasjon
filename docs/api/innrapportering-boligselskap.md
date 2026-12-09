---
title: Innrapportering boligselskap API
slug: /api/innrapportering-boligselskap
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [ API, Boligselskap ]
keywords: [ grunnlagsdata ]
last_updated: Dec 03, 2026
hide_table_of_contents: true
---

<Summary>Tjeneste for innrapportering av tredjepartsopplysninger for boligselskap (RF-1139)</Summary>

<Tabs underline={true}>
<TabItem headerText="Om tjenesten" itemKey="itemKey-1" default>

For generell informasjon om tjenestene se egne sider om:

* [Bruk av API-er for innrapportering](../om/bruk_innrapportering.md)
* [Sikkerhetsmekanismer](../om/sikkerhet.md)
* [Systembruker](../om/systembruker.md)
* [Feilhåndtering](../om/feil.md)
* [Versjonering](../om/versjoner.md)
* [Teknisk spesifikasjon](../om/tekniskspesifikasjon.md)

## Scope

Følgende scope skal benyttes ved autentisering i Maskinporten: `skatteetaten:innrapporteringboligselskap`

Skatteetaten må gi tilgang til scope. Søk om dette [her](https://www.skatteetaten.no/samarbeidspartnere/sluttbrukersystemer/tredjepartsopplysninger-sbs/#bestill-tilgang-til-tjenesten-krever-innlogging).

## Delegering

Tilgang til dette API-et kan delegeres i Altinn, f.eks. dersom leverandør benyttes for den tekniske oppkoblingen. 

## Systemtilgang med systembruker

Bruk av API-et krever systemtilgang med systembruker, som er ny funksjonalitet i Maskinporten levert av Digdir.
Informasjon vedr. dette finnes [her](../om/systembruker.md).

For systembruker for klientsystemer anbefaler vi å ikke kombinere tilgangspakker på tvers av fullmaktsområder, da det kan medføre at bruker ikke kan utføre [klientdelegering](https://docs.altinn.studio/nb/authorization/guides/end-user/system-user/delegate-clients/). Se fullmaktsområder [her](https://docs.altinn.studio/nb/authorization/what-do-you-get/accessgroups/accessgroups/)

Dette API-et krever at systemet og dets systembrukere har tilgang til én eller flere av følgende tilgangspakker:

```json
"accessPackages": [
    {
        "urn": "urn:altinn:accesspackage:regnskapsforer-med-signeringsrettighet"
    },
    {
        "urn": "urn:altinn:accesspackage:regnskapsforer-uten-signeringsrettighet"
    },
    {
        "urn": "urn:altinn:accesspackage:ansvarlig-revisor"
    },
    {
        "urn": "urn:altinn:accesspackage:revisormedarbeider"
    },
    {
        "urn": "urn:altinn:accesspackage:forretningsforer-eiendom"
    },
    {
        "urn": "urn:altinn:accesspackage:skattegrunnlag"
    }
]
```

Ved bruk av standard systembruker kan man også benytte enkeltrettighet for tilgang til tjenesten:

```json
"rights": [
    {
        "resource": [
            {
                "id": "urn:altinn:resource",
                "value": "ske-innrapportering-boligselskap"
            }
        ]
    }
]
```

## Teknisk spesifikasjon

URL-er til API-et, beskrivelsen av parameterne, endepunkter og respons ligger i Open API spesifikasjonen på
[SwaggerHub](https://app.swaggerhub.com/apis/skatteetaten/boligselskap-api/)

Nødvendige åpninger i en evt. brannmur er beskrevet [her](../om/sikkerhet.md)

**Nye integrasjoner skal bruke `POST /v2/{inntektsaar}`.** V2 krever
`innsenderKontaktinformasjon` med navn og epost. Telefonnummer er valgfritt.
Selve meldingen legges i feltet `melding`. Innsenderens kontaktinformasjon er
adskilt fra oppgavegiverens kontaktinformasjon i leveransen.

API-et for innrapportering av tredjepartsopplysninger for boligselskap har følgende endepunkter

* __`POST /v2/{inntektsaar}`__: Mottar tredjepartsopplysninger for boligselskap. Ett kall mot API-et er en rapportering for en
  person gitt av en oppgavegiver og som gjelder et inntektsår. Maksimal størrelse på request body er 10 mb. 
* __`POST /v1/{inntektsaar}`__: Innsending uten innsenderkontaktinformasjon for eksisterende integrasjoner.
* __GET uthenting_dokument__: Henter ut ett spesifikt dokument knyttet til en forsendelse i dialogporten

API-et validerer mottatte data mot JSON schema beskrevet på SwaggerHub. Se [feilkoder](innrapportering-boligselskap?tab=Feilkoder) for
relaterte feilmeldinger.

Se også [eksempler](innrapportering-boligselskap?tab=Eksempler) for de ulike endepunktene.

### Parameter: idempotencyKey

idempotencyKey parameteren er påkrevet. Innholdet skal være en unik UUID. Hvert nye kall til API-et skal ha en
tilsvarende ny idempotencyKey. Flere etterfølgende POST kall med samme request-body og samme idempotencyKey vil gi den
samme responsen. Kun det første av denne rekken med like API kall vil behandles. IdempotencyKey muliggjør at man trygt
kan prøve innsendinger på nytt der man av ulike årsaker ikke har fått en tilbakemelding fra API-et.

## Datakatalog

Dette API-et er pt. ikke dokumentert i Felles datakatalog.

</TabItem>
<TabItem headerText="Eksempler" itemKey="itemKey-2"> 

## Innsending

### Innsending med v2 (anbefalt)

Nye integrasjoner skal bruke v2-endepunktet.

#### Eksempel på request URL

```
https://innrapporteringboligselskap.api.{env}.no/v2/{inntektsaar}
```

#### Eksempel på innsending

```json
{
  "innsenderKontaktinformasjon": {
    "navn": "Kari Kontakt",
    "telefonnummer": "80080000",
    "epost": "test@skatteetaten.no"
  },
  "melding": {
    "leveranse": [
      {
        "oppgavegiversLeveranseReferanse": "Leveranse-1",
        "inntektsaar": 2023,
        "oppgavegiver": {
          "organisasjonsnummer": "932061899",
          "kontaktinformasjon": {
            "navn": "Realt Testutvikling",
            "telefonnummer": "00000000",
            "varselEpostadresse": "anonym.varsel@skatteetaten.no",
            "varselSmsMobilnummer": "00000000"
          }
        },
        "boligselskapFormaal": "bolig",
        "oppgaveoppsummering": {
          "antallOppgaver": 2,
          "sumAndelLikningsverdiBoenhet": 70000,
          "sumAndelSkattepliktigeInntekter": 2500,
          "sumAndelFradragsberettigedeKostnader": 0,
          "sumAndelFormue": 1500,
          "sumAndelGjeld": 39500
        },
        "leveransetype": "ordinaer",
        "kildesystem": "SBS-1",
        "oppgave": [
          {
            "oppgaveeier": {
              "foedselsnummer": "00000000000",
              "navn": "LJILJANA BORLAUG"
            },
            "eiertid": {
              "start": "0101",
              "slutt": "3112"
            },
            "eierandel": {
              "eierandelTeller": 2,
              "eierandelNevner": 10
            },
            "boenhet": {
              "aksjeboenhetsnummer": 11,
              "kommunenummer": "0301",
              "bolignummer": "U1111",
              "gatenavnOgHusnummer": "Øvre Sveig 799 Å"
            },
            "bruksoverlatt": false,
            "andelLikningsverdiBoenhet": 20000,
            "andelSkattepliktigeInntekter": 1000,
            "andelFradragsberettigedeKostnader": 1500,
            "andelFormue": 135183,
            "andelGjeld": 6500
          },
          {
            "oppgaveeier": {
              "foedselsnummer": "00000000000",
              "navn": "ODD TORE JOSEPH"
            },
            "eiertid": {
              "start": "0101",
              "slutt": "3112"
            },
            "eierandel": {
              "eierandelTeller": 8,
              "eierandelNevner": 10
            },
            "boenhet": {
              "aksjeboenhetsnummer": 11,
              "kommunenummer": "0301",
              "bolignummer": "U1111",
              "gatenavnOgHusnummer": "Øvre Sveig 799 Å"
            },
            "bruksoverlatt": false,
            "andelLikningsverdiBoenhet": 50000,
            "andelSkattepliktigeInntekter": 1500,
            "andelFradragsberettigedeKostnader": 0,
            "andelFormue": 540731,
            "andelGjeld": 33000
          }
        ],
        "sletteoppgave": []
      }
    ]
  }
}
```

### Innsending med v1

#### Eksempel på request URL

```
https://innrapporteringboligselskap.api.{env}.no/v1/{inntektsaar}
```

#### JSON

#### Eksempel på innsending

```json
{
  "leveranse": [
    {
      "oppgavegiversLeveranseReferanse": "Leveranse-1",
      "inntektsaar": 2023,
      "oppgavegiver": {
        "organisasjonsnummer": "932061899",     
        "kontaktinformasjon": {
          "navn": "Realt Testutvikling",
          "telefonnummer": "00000000",
          "varselEpostadresse": "anonym.varsel@skatteetaten.no",
          "varselSmsMobilnummer": "00000000"
        }
      },
      "boligselskapFormaal": "bolig",
      "oppgaveoppsummering": {
        "antallOppgaver": 2,
        "sumAndelLikningsverdiBoenhet": 70000,
        "sumAndelSkattepliktigeInntekter": 2500,
        "sumAndelFradragsberettigedeKostnader": 0,
        "sumAndelFormue": 1500,
        "sumAndelGjeld": 39500
      },
      "leveransetype": "ordinaer",
      "kildesystem": "SBS-1",
      "oppgave": [
        {
          "oppgaveeier": {
            "foedselsnummer": "00000000000",
            "navn": "LJILJANA BORLAUG"
          },
          "eiertid": {
            "start": "0101",
            "slutt": "3112"
          },
          "eierandel": {
            "eierandelTeller": 2,
            "eierandelNevner": 10
          },
          "boenhet": {
            "aksjeboenhetsnummer": 11,
            "kommunenummer": "0301",
            "bolignummer": "U1111",
            "gatenavnOgHusnummer": "Øvre Sveig 799 Å"
          },
          "bruksoverlatt": false,
          "andelLikningsverdiBoenhet": 20000,
          "andelSkattepliktigeInntekter": 1000,
          "andelFradragsberettigedeKostnader": 1500,
          "andelFormue": 135183,
          "andelGjeld": 6500
        },
        {
          "oppgaveeier": {
            "foedselsnummer": "00000000000",
            "navn": "ODD TORE JOSEPH"
          },
          "eiertid": {
            "start": "0101",
            "slutt": "3112"
          },
          "eierandel": {
            "eierandelTeller": 8,
            "eierandelNevner": 10
          },
          "boenhet": {
            "aksjeboenhetsnummer": 11,
            "kommunenummer": "0301",
            "bolignummer": "U1111",
            "gatenavnOgHusnummer": "Øvre Sveig 799 Å"
          },
          "bruksoverlatt": false,
          "andelLikningsverdiBoenhet": 50000,
          "andelSkattepliktigeInntekter": 1500,
          "andelFradragsberettigedeKostnader": 0,
          "andelFormue": 540731,
          "andelGjeld": 33000
        }
      ],
      "sletteoppgave": []
    }
  ]
}
```

#### Eksempel på respons (v2 og v1)

```json
{
  "dialogId": "018b3d0f-d57e-7f5c-8a04-76dbc7e2fed2",
  "forsendelseId": "018f5297-fde1-7301-af34-df1bc3fff6b5",
  "leveranseformaal": [
    {
      "boligselskapFormaal": "fritidsboligNorge",
      "oppgavegiversLeveranseReferanse": "string",
      "antallSletteoppgaver": 5,
      "antallOppgaver": 10
    }
  ]
}
```

</TabItem>
<TabItem headerText="Feilkoder" itemKey="itemKey-3">

Tabellen under viser en oversikt over hvilke spesifikke feilkoder denne applikasjonen kan gi.

| Feilkode | HTTP Statuskode | Feilområde                                   |
|----------|-----------------|----------------------------------------------|
| GLD_001  | 500             | Uventet feil på tjenesten                    |
| GLD_005  | 403             | Feil i forbindelse med autorisering          |
| GLD_006  | 400             | Feil i request                               |
| GLD_008  | 400             | Strukturell feil i tilknyttet dataformat     |
| GLD_010  | 400             | Feil i forbindelse med validering av payload |
| GLD_011  | 400             | Feil i metadata                              |
| GLD_017  | 500             | Uspesifisert systemfeil                      |
| GLD_019  | 409             | Idempotensnøkkel er benyttet tidligere       |
| GLD_021  | 404             | Finner ikke forespurt ressurs                |
| GLD_022  | 405             | HTTP-metode ikke støttet                     |

Feilresponsene kan også inneholde en feilspesifiseringskode som presiserer feilen ytterligere.
Tabellen under viser hvilke feilspesifiseringskoder applikasjonen kan gi.
Dersom det finnes mer detaljert feilinformasjon enn generelt feilområde vil det beskrives i melding, sti og angitt verdi
feltene.

| Feilspesifiseringskode | Feilområde                                     | Årsak                                                                                                                       |
|------------------------|------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| GLD_1022               | Feil i parametre                               | Diverse feil med parametre i request. Mer detaljert beskrivelse ligger i melding, sti og angitt verdi dersom det er aktuelt |
| GLD_1023               | Finner ingen ressurs for denne urlen           | Det er ikke noe innhold tilgjengelig på denne URLen                                                                         |
| GLD_1027               | Inntektsår er ikke støttet                     | Det er ikke tillatt å levere på oppgitt inntektsår                                                                          |
| GLD_1028               | Header mangler                                 | Påkrevd header er ikke med i requesten                                                                                      |
| GLD_1030               | Accept-header må være av type application/json | Accept header er feil. APIet har kun støtte for json i response                                                             |
| GLD_1047               | Content type må være application/json          | Content-type header er feil. APIet har kun støtte for json i request body                                                   |

</TabItem>
<TabItem headerText="Informasjonsmodell" itemKey="itemKey-4">

![informasjonsmodell](../../static/download/Informasjonsmodell_Boligselskap.png)

</TabItem>
<TabItem headerText="Test" itemKey="itemKey-5">

### Testmiljøer

For spesifikke URL-er til testmiljø hos Skatteetaten, se [SwaggerHub](https://app.swaggerhub.com/apis/skatteetaten/boligselskap-api/).

Skatteetaten [innboks](https://skatt-test.sits.no/web/innboks/)

Altinn benytter TT02 som testmiljø, hvor følgende tilbys:
* Dialogporten - [Swagger](https://platform.tt02.altinn.no/dialogporten/swagger/index.html#/)
* API for å registere system og systembrukere
* Brukerflate for tilgangsstyring og administrasjon av systembrukere - [Id-porten login](https://am.ui.tt02.altinn.no/accessmanagement/ui/systemuser/overview)
* Altinn Autorisasjon - tilgangskontroll
* Altinn innboks - [Id-porten login](https://af.tt.altinn.no/)

Maskinporten tilbyr eget [testmiljø](https://docs.digdir.no/docs/Maskinporten/maskinporten_func_wellknown). Maskinporten klient skal opprettes på reellt organisasjonsnummer, også i testmiljø.

Konsumenter må ha egne testmiljøer som kan kobles mot testmiljøer hos Skatteetaten og Digdir.

### Tenor testdatasøk

Skatteetaten og Altinn krever syntetiske testdata, og dette kan finnes i [Tenor](https://github.com/Skatteetaten/api-dokumentasjon/blob/main/docs/test/tenor.md).
For å logge inn i Tenor, benyttes egen personlig BankID.

Her kan man filtrere søket etter behov, om man f.eks. ønsker å finne organiasjoner med regnskapsfører eller finne organiasjoner som er registrert i Skatteetatens manntall for gitte ordninger.

![Tenor søk](../../static/img/tenor_skjermbilde.png)

For å finne personer med roller i valgt organisasjon, se kildedata.

![Tenor kildedata](../../static/img/tenor_skjermbilde_kildedata.png)


### Testdata

Det skal utelukkende benyttes syntetiske testdata ved test av tjenesten. Tenor testdatasøk tilbyr dette.
Det er ikke tillatt å bruke/sende skarpe data i test pga krav fra GDPR-regelverket.

### Oppskrift for test

* Opprett integrasjon med Maskinporten test. Benytt reellt organisasjonsnummer i denne integrasjonen, da vi kun gir scope-tilgang til klienter koblet til reelle organisasjoner.
* Opprett integrasjon med API-er hos Digdir (kontakt Digdir for scope-tilganger) for å:
    * Opprette system i systemregisteret. Systemet kobles til reell organiasjon og Maskinporten klient.
    * Opprette systembrukere. Systembrukere i test skal registreres på syntetiske organisasjoner funnet i Tenor.
    * Godkjenne systembrukere. Login på mottatt url fra opprett systembruker forespørsel med person med rolle hos den syntetiske organisasjoner funnet i Tenor. F.eks. daglig leder.
* Søk om scope-tilgang for tjenesten hos Skatteetaten som beskrevet.
* Da er du klar til å sende inn syntetiske testdata i test.


</TabItem>
<TabItem headerText="Kontakt oss" itemKey="itemKey-6">
  
Trenger du faglig eller teknisk brukerstøtte knyttet til integrasjon mot innrapportering av tredjepartsopplysninger kan du kontakte oss via [Brukerstøttetjenesten](https://eksternjira.sits.no/servicedesk/customer/user/login?destination=plugins/servlet/desk/site/global)
  
</TabItem>

</Tabs>
