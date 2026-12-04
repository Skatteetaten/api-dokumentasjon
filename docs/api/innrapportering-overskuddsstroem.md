---
title: Innrapportering overskuddsstrøm API
slug: /api/innrapportering-overskuddsstroem
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [ API, overskuddsstroem]
keywords: [ grunnlagsdata ]
last_updated: Dec 03, 2026
hide_table_of_contents: true
---

<Summary>Tjeneste for innrapportering av tredjepartsopplysninger om overskuddsstrøm</Summary>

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

Følgende scope skal benyttes ved autentisering i Maskinporten: `skatteetaten:innrapporteringoverskuddsstroem`

Skatteetaten må gi tilgang til scope. Søk om dette [her](https://www.skatteetaten.no/samarbeidspartnere/sluttbrukersystemer/tredjepartsopplysninger-sbs/#bestill-tilgang-til-tjenesten-krever-innlogging).

## Delegering

Tilgang til dette API-et kan delegeres i Altinn, f.eks. dersom leverandør benyttes for den tekniske oppkoblingen.

## Systemtilgang

Bruk av API-et krever systemtilgang, som er ny funksjonalitet i Maskinporten levert av Digdir.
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
                "value": "ske-innrapportering-overskuddsstroem"
            }
        ]
    }
]
```

## Teknisk spesifikasjon

URL-er til API-et, beskrivelse av parametre, endepunkter og respons ligger i Open API-spesifikasjonen på
[SwaggerHub](https://app.swaggerhub.com/apis/skatteetaten/innrapportering-overskuddsstroem-api/)

Nødvendige åpninger i en evt. brannmur er beskrevet [her](../om/sikkerhet.md)

**Nye integrasjoner skal bruke `POST /v2/{inntektsaar}`.** V2 krever
`innsenderKontaktinformasjon` med navn og epost. Telefonnummer er valgfritt.
Selve meldingen legges i feltet `melding`. Innsenderens kontaktinformasjon er
adskilt fra oppgavegiverens kontaktinformasjon i leveransen.

API-et for innrapportering av tredjepartsopplysninger om overskuddsstrøm til offentlige myndigheter har følgende endepunkter:

* __`POST /v2/{inntektsaar}`__: Innsending av tredjepartsopplysninger om overskuddsstrøm til offentlige myndigheter. Et kall mot API-et er en rapportering for en organisasjon gitt av en oppgavegiver og som gjelder et inntektsår. Maksimal størrelse på request body er 10 mb.
* __`POST /v1/{inntektsaar}`__: Innsending uten innsenderkontaktinformasjon for eksisterende integrasjoner.
* __GET uthenting_dokument__: Henter ut et spesifikt dokument knyttet til en forsendelse i Dialogporten

API-et validerer mottatte data mot JSON-schema beskrevet på SwaggerHub. Se [feilkoder](innrapportering-overskuddsstroem?tab=Feilkoder) for
relaterte feilmeldinger.

Se også [eksempler](innrapportering-overskuddsstroem?tab=Eksempler) for de ulike endepunktene.

### Parameter: idempotencyKey

`idempotencyKey`-parameteren er påkrevet. Innholdet skal være en unik `UUID`. Hvert nye kall til API-et skal ha en
tilsvarende ny idempotencyKey. Flere etterfølgende `POST` kall med samme request-body og samme `idempotencyKey` vil gi den
samme responsen. Kun det første av denne rekken med like API kall vil behandles. `idempotencyKey` muliggjør at man trygt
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
https://innrapporteringoverskuddsstroem.api.{env}.no/v2/{inntektsaar}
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
    "leveranse": {
      "kildesystem": "Norsk Sluttstrøm 0.1.1 BETA",
      "oppgavegiver": {
        "organisasjonsnummer": "987546231",
        "kontaktinformasjon": {
          "navn": "Kari Kontaktperson",
          "telefonnummer": "80080000",
          "varselEpostadresse": "kari.kontaktperson@sluttstroem.no",
          "varselSmsMobilnummer": "80080000"
        }
      },
      "inntektsaar": 2025,
      "leveransetype": "ordinaer",
      "oppgavegiversLeveranseReferanse": "EksternLeveranseRef12345",
      "oppgaveOverskuddsstroem": [
        {
          "oppgaveeier": {
            "foedselsnummer": "00000000000",
            "vegadresse": {
              "adressenavn": "Apalveien",
              "adressenummer": {
                "husnummer": "111"
              },
              "poststed": {
                "poststedsnavn": "Andeby",
                "postnummer": "1313"
              },
              "kommunenummer": "0001"
            },
            "maalepunktID": "000000000000000001"
          },
          "bruttoBeloep": "1000.00",
          "vederlagNegativtEnergiledd": "0.00"
        },
        {
          "oppgaveeier": {
            "foedselsnummer": "00000000000",
            "matrikkeladresse": {
              "matrikkelnummer": {
                "kommunenummer": "0001",
                "gaardsnummer": 2,
                "bruksnummer": 2
              }
            },
            "maalepunktID": "000000000000000002"
          },
          "bruttoBeloep": "500.00",
          "vederlagNegativtEnergiledd": "0.00"
        }
      ],
      "oppgaveOppsummering": {
        "sumBruttoBeloep": "1500.00",
        "sumVederlagNegativtEnergiledd": "0.00",
        "antallOppgaver": 2
      }
    }
  }
}
```

### Innsending med v1

#### Eksempel på request-URL

```
https://innrapporteringoverskuddsstroem.api.{env}.no/v1/{inntektsaar}
```

#### JSON

#### Eksempel på innsending

```json
{
    "leveranse": {
        "kildesystem": "Norsk Sluttstrøm 0.1.1 BETA",
        "oppgavegiver": {
            "organisasjonsnummer": "987546231",
            "kontaktinformasjon": {
                "navn": "Kari Kontaktperson",
                "telefonnummer": "80080000",
                "varselEpostadresse": "kari.kontaktperson@sluttstroem.no",
                "varselSmsMobilnummer": "80080000"
            }
        },
        "inntektsaar": 2025,
        "leveransetype": "ordinaer",
        "oppgavegiversLeveranseReferanse": "EksternLeveranseRef12345",
        "oppgaveOverskuddsstroem": [
            {
                "oppgaveeier": {
                    "foedselsnummer": "00000000000",
                    "vegadresse": {
                        "adressenavn": "Apalveien",
                        "adressenummer": {
                            "husnummer": "111"
                        },
                        "poststed": {
                            "poststedsnavn": "Andeby",
                            "postnummer": "1313"
                        },
                        "kommunenummer": "0001"
                    },
                    "maalepunktID": "000000000000000001"
                },
                "bruttoBeloep": "1000.00",
                "vederlagNegativtEnergiledd": "0.00"
            },
            {
                "oppgaveeier": {
                    "foedselsnummer": "00000000000",
                    "matrikkeladresse": {
                        "matrikkelnummer": {
                            "kommunenummer": "0001",
                            "gaardsnummer": 2,
                            "bruksnummer": 2
                        }
                    },
                    "maalepunktID": "000000000000000002"
                },
                "bruttoBeloep": "500.00",
                "vederlagNegativtEnergiledd": "0.00"
            }
        ],
        "oppgaveOppsummering": {
            "sumBruttoBeloep": "1500.00",
            "sumVederlagNegativtEnergiledd": "0.00",
            "antallOppgaver": 2
        }
    }
}
```

#### Eksempel på respons (v2 og v1)

```json
{
    "dialogId": "0193b5cd-cb85-7320-bd8c-6c78c88dc8af",
    "forsendelseId": "0193b5cd-cbce-7dbd-b188-1437db673767",
    "oppgavegiversLeveranseReferanse": "EksternLeveranseRef12345",
    "antallOppgaver": 2
}
```

</TabItem>
<TabItem headerText="Feilkoder" itemKey="itemKey-3">

Se egen side for generell info om [feilhåndtering i tjenestene](../om/feil.md).

Tabellen under viser en oversikt over hvilke spesifikke feilkoder denne tjenesten kan gi.

| Feilkode | HTTP Statuskode | Feilområde                                   |
|----------|-----------------|----------------------------------------------|
| GLD_001  | 500             | Uventet feil på tjenesten                    |
| GLD_004  | 401             | Feil i forbindelse med autentisering         |
| GLD_005  | 403             | Feil i forbindelse med autorisering          |
| GLD_006  | 400             | Feil i request                               |
| GLD_008  | 400             | Strukturell feil i tilknyttet dataformat     |
| GLD_010  | 400             | Feil i forbindelse med validering av payload |
| GLD_011  | 400             | Feil i metadata                              |
| GLD_017  | 500             | Uspesifisert systemfeil                      |
| GLD_019  | 409             | Idempotensnøkkel er benyttet tidligere       |
| GLD_021  | 404             | Finner ikke forespurt ressurs                |
| GLD_022  | 405             | HTTP-metode ikke støttet                     |
| GLD_023  | 500             | Uventet feil i et bakenforliggende system    |

Feilresponsene kan også inneholde en feilspesifiseringskode som presiserer feilen ytterligere.
Tabellen under viser hvilke feilspesifiseringskoder tjenesten kan gi.
Dersom det finnes mer detaljert feilinformasjon enn generelt feilområde vil det beskrives i melding, sti og 
angitt verdi-feltene.

| Feilspesifiseringskode | Feilområde                                                                                  | Årsak                                                                                                                       |
|------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| GLD_1007               | Mangler Token                                                                               | Det er ikke lagt ved noen Authorization header med token på request                                                         |
| GLD_1008               | Ugyldig token                                                                               | Token oppgitt i Authorization header er ugyldig                                                                             |
| GLD_1015               | Ikke autorisert for å levere på denne dialogen                                              | Organisasjonen som leverer har ikke rettighet til å levere for denne oppgavegiveren                                         |
| GLD_1022               | Feil i parametre                                                                            | Diverse feil med parametre i request. Mer detaljert beskrivelse ligger i melding, sti og angitt verdi dersom det er aktuelt |
| GLD_1023               | Finner ingen ressurs for denne URL-en                                                       | Det er ikke noe innhold tilgjengelig på denne URL-en                                                                        |
| GLD_1027               | Inntektsår er ikke støttet                                                                  | Det er ikke tillatt å levere på oppgitt inntektsår                                                                          |
| GLD_1028               | Header mangler                                                                              | Påkrevd header er ikke med i requesten                                                                                      |
| GLD_1030               | Accept-header må være av type application/json                                              | Accept header er feil. API-et har kun støtte for JSON i respons                                                             |
| GLD_1050               | Finner ikke et dokument med denne IDen på denne forsendelsen                                | Det finnes ikke noe dokument med gitt id på angitt forsendelse                                                              |
| GLD_1052               | Inntektsår i path og i innsending er ulike                                                  | Inntektsår i innsending i JSON body og inntektsår i path må være like                                                       |
| GLD_1053               | Uventet feil i et bakenforliggende system, vennligst prøv igjen senere                      |                                                                                                                             |
| GLD_1054               | Det finnes ingen dialog for denne kombinasjonen av inntektsår, organisjonsnummer og ordning |                                                                                                                             |

</TabItem>
<TabItem headerText="Informasjonsmodell" itemKey="itemKey-4">

![Informasjonsmodell Overskuddsstrøm](../../static/download/Infomasjonsmodell_Overskuddsstroem.png)

</TabItem>

<TabItem headerText="Test" itemKey="itemKey-5">

### Testmiljøer

For spesifikke URL-er til testmiljø hos Skatteetaten, se [SwaggerHub](https://app.swaggerhub.com/apis/skatteetaten/innrapportering-overskuddsstroem-api/).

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
