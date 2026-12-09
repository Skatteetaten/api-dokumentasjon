---
title: Innrapportering fondskonto API
slug: /api/innrapportering-fondskonto
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [ API, fondskonto, fond ]
keywords: [ grunnlagsdata ]
last_updated: Dec 03, 2026
hide_table_of_contents: true
---

<Summary>Tjeneste for innrapportering av tredjepartsopplysninger om fondskonto</Summary>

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

Følgende scope skal benyttes ved autentisering i Maskinporten: `skatteetaten:innrapporteringfondskonto`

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
                "value": "ske-innrapportering-fondskonto"
            }
        ]
    }
]
```

## Teknisk spesifikasjon

URL-er til API-et, beskrivelsen av parameterne, endepunkter og respons ligger i Open API spesifikasjonen på
[SwaggerHub](https://app.swaggerhub.com/apis/skatteetaten/innrapportering-fondskonto-api/)

Nødvendige åpninger i en evt. brannmur er beskrevet [her](../om/sikkerhet.md)

**Nye integrasjoner skal bruke `POST /v2/{inntektsaar}`.** V2 krever
`innsenderKontaktinformasjon` med navn og epost. Telefonnummer er valgfritt.
Selve meldingen legges i feltet `melding`. Innsenderens kontaktinformasjon er
adskilt fra oppgavegiverens kontaktinformasjon i leveransen.

API-et for innrapportering for fondskonto har følgende endepunkter

* __`POST /v2/{inntektsaar}`__: Mottar tredjepartsopplysninger om fondskonto. Et kall mot API-et er en rapportering for en
  organisasjon gitt av en oppgavegiver og som gjelder et inntektsår. Maksimal størrelse på request body er 10 mb. 
* __`POST /v1/{inntektsaar}`__: Innsending uten innsenderkontaktinformasjon for eksisterende integrasjoner.
* __GET uthenting_dokument__: Henter ut ett spesifikt dokument knyttet til en forsendelse i dialogporten

API-et validerer mottatte data mot JSON schema beskrevet på SwaggerHub. Se [feilkoder](innrapportering-fondskonto?tab=Feilkoder) for
relaterte feilmeldinger.

Se også [eksempler](innrapportering-fondskonto?tab=Eksempler) for de ulike endepunktene.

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
https://innrapporteringfondskonto.api.{env}.no/v2/{inntektsaar}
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
      "kildesystem": "Kildesystemet v2.0.5",
      "oppgavegiver": {
        "organisasjonsnummer": "314246624",
        "kontaktinformasjon": {
          "navn": "Kari Kontakt",
          "telefonnummer": "80080000",
          "varselEpostadresse": "kontakt@frivilligorganisasjon.no",
          "varselSmsMobilnummer": "80080000"
        }
      },
      "inntektsaar": 2024,
      "oppgavegiversLeveranseReferanse": "EksternReferanse_2013_1",
      "leveransetype": "ordinaer",
      "oppgave": [
        {
          "oppgaveeier": {
            "person": {
              "foedselsnummer": "01234567890",
              "bostedsland": "NO",
              "fornavn": "Ole",
              "mellomnavn": "Grunnar",
              "etternavn": "Olsen",
              "foedselsdato": "1990-01-02"
            },
            "alternativIdentifikator": "alternativ identifikator",
            "adresse": {
              "adresseStrukturert": {
                "adressenavn": "adressenavn",
                "adressenummer": "adressenummer",
                "bygning": "bygning",
                "boenhet": "boenhet",
                "etasje": "etasje",
                "distriktsnavn": "distriktsnavn",
                "postboks": "postboks",
                "postkode": "postkode",
                "byEllerStedsnavn": "byEllerStedsnavn",
                "administrativEnhet": "administrativEnhet",
                "adresseTekstForUtskrift": "adresseTekstForUtskrift"
              },
              "landkode": "UK",
              "adresseBrukstype": "bosted"
            },
            "internasjonalIdentifikator": {
              "identifikator": "Identifikator",
              "identifikatortype": "TIN",
              "utstedtAvLand": "ZZ"
            }
          },
          "reellRettighetshaver": [],
          "fondskonto": {
            "kontonummer": "12345678901",
            "kontonummertype": "IBAN",
            "saldo": "10.0",
            "forsikringsandel": "20.0",
            "aksjeandel": "30.0",
            "skjermingsgrunnlag": "40.0",
            "ubenyttetSkjermingsfradragTilFremfoering": "50",
            "innskuttKapital": "60.0",
            "faktiskUttak": "70.0",
            "skattefrittUttak": "80.0",
            "anvendtSkjerming": "90.0",
            "returprovisjon": "100",
            "forvaltningskostnad": "110",
            "skattepliktigGevinstTapAksjedel": "120.0",
            "skattepliktigGevinstTapRentedel": "130.0",
            "formuesverdiKontantdel": "140.0",
            "formuesverdiAksjedel": "150.0",
            "spesifiktForAar": {
              "andelFraOgMed20221006": {
                "skattepliktigGevinstTapAksjedel": "150.0"
              }
            }
          },
          "produkt": [
            {
              "produkttype": "Produkttype 1",
              "navn": "Navn",
              "antall": "100.0",
              "formuesverdi": "200.0",
              "isin": "ISIN12345678"
            },
            {
              "produkttype": "Produkttype 2",
              "navn": "Navn",
              "antall": "100.0",
              "formuesverdi": "200.0",
              "isin": "ISIN12345678"
            }
          ],
          "disponent": [
            {
              "person": {
                "foedselsnummer": "01234567890",
                "fornavn": "Ole",
                "mellomnavn": "Grunnar",
                "etternavn": "Olsen",
                "foedselsdato": "1990-01-02"
              },
              "internasjonalIdentifikator": {
                "identifikator": "Identifikator",
                "identifikatortype": "TIN",
                "utstedtAvLand": "ZZ"
              },
              "adresse": {
                "adresseStrukturert": {
                  "adressenavn": "adressenavn",
                  "adressenummer": "adressenummer",
                  "bygning": "bygning",
                  "boenhet": "boenhet",
                  "etasje": "etasje",
                  "distriktsnavn": "distriktsnavn",
                  "postboks": "postboks",
                  "postkode": "postkode",
                  "byEllerStedsnavn": "byEllerStedsnavn",
                  "administrativEnhet": "administrativEnhet",
                  "adresseTekstForUtskrift": "adresseTekstForUtskrift"
                },
                "landkode": "SE",
                "adresseBrukstype": "bosted"
              }
            },
            {
              "organisasjon": {
                "organisasjonsnummer": "987654322",
                "organisasjonsnavn": "Bedrift AS"
              },
              "internasjonalIdentifikator": {
                "identifikator": "Identifikator",
                "identifikatortype": "TIN",
                "utstedtAvLand": "ZZ"
              },
              "adresse": {
                "adresseStrukturert": {
                  "adressenavn": "adressenavn",
                  "adressenummer": "adressenummer",
                  "bygning": "bygning",
                  "boenhet": "boenhet",
                  "etasje": "etasje",
                  "distriktsnavn": "distriktsnavn",
                  "postboks": "postboks",
                  "postkode": "postkode",
                  "byEllerStedsnavn": "byEllerStedsnavn",
                  "administrativEnhet": "administrativEnhet",
                  "adresseTekstForUtskrift": "adresseTekstForUtskrift"
                },
                "landkode": "SE",
                "adresseBrukstype": "bosted"
              }
            }
          ]
        }
      ],
      "sletteoppgave": [
        {
          "oppgaveeierFoedselsnummer": "01234567890",
          "oppgaveeierAlternativIdentifikator": "Ole Olsen",
          "kontonummer": "Kontonummer1"
        },
        {
          "oppgaveeierFoedselsnummer": "01234567891",
          "oppgaveeierAlternativIdentifikator": "Kari Nordmann",
          "kontonummer": "Kontonummer2"
        }
      ],
      "oppgaveoppsummering": {
        "antallOppgaver": 1,
        "sumFaktiskUttak": "70.0",
        "sumAnvendtSkjerming": "90.0",
        "sumSkattepliktigGevinstTapAksjedel": "120.0",
        "sumFormuesverdiKontantdel": "140.0",
        "sumSaldo": "10.0",
        "sumSkjermingsgrunnlag": "40.0",
        "sumInnskuttKapital": "60.0",
        "sumSkattefrittUttak": "80.0",
        "sumSkattepliktigGevinstTapRentedel": "130.0",
        "sumFormuesverdiAksjedel": "150.0"
      }
    }
  }
}
```

### Innsending med v1

#### Eksempel på request URL

```
https://innrapporteringfondskonto.api.{env}.no/v1/{inntektsaar}
```

#### JSON

#### Eksempel på innsending

```JSON
{
  "leveranse": {
    "kildesystem": "Kildesystemet v2.0.5",
    "oppgavegiver": {
      "organisasjonsnummer": "314246624",
      "kontaktinformasjon": {
        "navn": "Kari Kontakt",
        "telefonnummer": "80080000",
        "varselEpostadresse": "kontakt@frivilligorganisasjon.no",
        "varselSmsMobilnummer": "80080000"
      }
    },
    "inntektsaar" : 2024,
    "oppgavegiversLeveranseReferanse" : "EksternReferanse_2013_1",
    "leveransetype" : "ordinaer",
    "oppgave" : [ {
      "oppgaveeier" : {
        "person" : {
          "foedselsnummer" : "01234567890",
          "bostedsland" : "NO",
          "fornavn" : "Ole",
          "mellomnavn" : "Grunnar",
          "etternavn" : "Olsen",
          "foedselsdato" : "1990-01-02"
        },
        "alternativIdentifikator" : "alternativ identifikator",
        "adresse" : {
          "adresseStrukturert" : {
            "adressenavn" : "adressenavn",
            "adressenummer" : "adressenummer",
            "bygning" : "bygning",
            "boenhet" : "boenhet",
            "etasje" : "etasje",
            "distriktsnavn" : "distriktsnavn",
            "postboks" : "postboks",
            "postkode" : "postkode",
            "byEllerStedsnavn" : "byEllerStedsnavn",
            "administrativEnhet" : "administrativEnhet",
            "adresseTekstForUtskrift" : "adresseTekstForUtskrift"
          },
          "landkode" : "UK",
          "adresseBrukstype" : "bosted"
        },
        "internasjonalIdentifikator" : {
          "identifikator" : "Identifikator",
          "identifikatortype" : "TIN",
          "utstedtAvLand" : "ZZ"
        }
      },
      "reellRettighetshaver" : [ ],
      "fondskonto" : {
        "kontonummer" : "12345678901",
        "kontonummertype" : "IBAN",
        "saldo" : "10.0",
        "forsikringsandel" : "20.0",
        "aksjeandel" : "30.0",
        "skjermingsgrunnlag" : "40.0",
        "ubenyttetSkjermingsfradragTilFremfoering" : "50",
        "innskuttKapital" : "60.0",
        "faktiskUttak" : "70.0",
        "skattefrittUttak" : "80.0",
        "anvendtSkjerming" : "90.0",
        "returprovisjon" : "100",
        "forvaltningskostnad" : "110",
        "skattepliktigGevinstTapAksjedel" : "120.0",
        "skattepliktigGevinstTapRentedel" : "130.0",
        "formuesverdiKontantdel" : "140.0",
        "formuesverdiAksjedel" : "150.0",
        "spesifiktForAar" : {
          "andelFraOgMed20221006" : {
            "skattepliktigGevinstTapAksjedel" : "150.0"
          }
        }
      },
      "produkt" : [ {
        "produkttype" : "Produkttype 1",
        "navn" : "Navn",
        "antall" : "100.0",
        "formuesverdi" : "200.0",
        "isin" : "ISIN12345678"
      }, {
        "produkttype" : "Produkttype 2",
        "navn" : "Navn",
        "antall" : "100.0",
        "formuesverdi" : "200.0",
        "isin" : "ISIN12345678"
      } ],
      "disponent" : [ {
        "person" : {
          "foedselsnummer" : "01234567890",
          "fornavn" : "Ole",
          "mellomnavn" : "Grunnar",
          "etternavn" : "Olsen",
          "foedselsdato" : "1990-01-02"
        },
        "internasjonalIdentifikator" : {
          "identifikator" : "Identifikator",
          "identifikatortype" : "TIN",
          "utstedtAvLand" : "ZZ"
        },
        "adresse" : {
          "adresseStrukturert" : {
            "adressenavn" : "adressenavn",
            "adressenummer" : "adressenummer",
            "bygning" : "bygning",
            "boenhet" : "boenhet",
            "etasje" : "etasje",
            "distriktsnavn" : "distriktsnavn",
            "postboks" : "postboks",
            "postkode" : "postkode",
            "byEllerStedsnavn" : "byEllerStedsnavn",
            "administrativEnhet" : "administrativEnhet",
            "adresseTekstForUtskrift" : "adresseTekstForUtskrift"
          },
          "landkode" : "SE",
          "adresseBrukstype" : "bosted"
        }
      }, {
        "organisasjon" : {
          "organisasjonsnummer" : "987654322",
          "organisasjonsnavn" : "Bedrift AS"
        },
        "internasjonalIdentifikator" : {
          "identifikator" : "Identifikator",
          "identifikatortype" : "TIN",
          "utstedtAvLand" : "ZZ"
        },
        "adresse" : {
          "adresseStrukturert" : {
            "adressenavn" : "adressenavn",
            "adressenummer" : "adressenummer",
            "bygning" : "bygning",
            "boenhet" : "boenhet",
            "etasje" : "etasje",
            "distriktsnavn" : "distriktsnavn",
            "postboks" : "postboks",
            "postkode" : "postkode",
            "byEllerStedsnavn" : "byEllerStedsnavn",
            "administrativEnhet" : "administrativEnhet",
            "adresseTekstForUtskrift" : "adresseTekstForUtskrift"
          },
          "landkode" : "SE",
          "adresseBrukstype" : "bosted"
        }
      } ]
    } ],
    "sletteoppgave" : [ {
      "oppgaveeierFoedselsnummer" : "01234567890",
      "oppgaveeierAlternativIdentifikator" : "Ole Olsen",
      "kontonummer" : "Kontonummer1"
    }, {
      "oppgaveeierFoedselsnummer" : "01234567891",
      "oppgaveeierAlternativIdentifikator" : "Kari Nordmann",
      "kontonummer" : "Kontonummer2"
    } ],
    "oppgaveoppsummering" : {
      "antallOppgaver" : 1,
      "sumFaktiskUttak" : "70.0",
      "sumAnvendtSkjerming" : "90.0",
      "sumSkattepliktigGevinstTapAksjedel" : "120.0",
      "sumFormuesverdiKontantdel" : "140.0",
      "sumSaldo" : "10.0",
      "sumSkjermingsgrunnlag" : "40.0",
      "sumInnskuttKapital" : "60.0",
      "sumSkattefrittUttak" : "80.0",
      "sumSkattepliktigGevinstTapRentedel" : "130.0",
      "sumFormuesverdiAksjedel" : "150.0"
    }
  }
}
```

#### Eksempel på respons (v2 og v1)

```JSON
{
    "dialogId": "0193b5cd-cb85-7320-bd8c-6c78c88dc8af",
    "forsendelseId": "0193b5cd-cbce-7dbd-b188-1437db673767",
    "oppgavegiversLeveranseReferanse": "EksternReferanse_2013_1",
    "antallOppgaver": 2,
    "antallSletteoppgaver": 2
}
```

</TabItem>
<TabItem headerText="Feilkoder" itemKey="itemKey-3">

Se egen side for generell info om [feilhåndtering i tjenestene](../om/feil.md).

Tabellen under viser en oversikt over hvilke spesifikke feilkoder denne applikasjonen kan gi.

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
Tabellen under viser hvilke feilspesifiseringskoder applikasjonen kan gi.
Dersom det finnes mer detaljert feilinformasjon enn generelt feilområde vil det beskrives i melding, sti og angitt verdi
feltene.

| Feilspesifiseringskode | Feilområde                                                             | Årsak                                                                                                                       |
|------------------------|------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| GLD_1007               | Mangler Token                                                          | Det er ikke lagt ved noen authorization header med token på request                                                         |
| GLD_1008               | Ugyldig token                                                          | Token oppgitt i authorization header er ugyldig                                                                             |
| GLD_1015               | Ikke autorisert for å levere på denne dialogen                         | Organisasjonen som leverer har ikke rettighet til å levere for denne oppgavegiveren                                         |
| GLD_1022               | Feil i parametre                                                       | Diverse feil med parametre i request. Mer detaljert beskrivelse ligger i melding, sti og angitt verdi dersom det er aktuelt |
| GLD_1023               | Finner ingen ressurs for denne urlen                                   | Det er ikke noe innhold tilgjengelig på denne URLen                                                                         |
| GLD_1027               | Inntektsår er ikke støttet                                             | Det er ikke tillatt å levere på oppgitt inntektsår                                                                          |
| GLD_1028               | Header mangler                                                         | Påkrevd header er ikke med i requesten                                                                                      |
| GLD_1030               | Accept-header må være av type application/json                         | Accept header er feil. APIet har kun støtte for json i response                                                             |
| GLD_1050               | Finner ikke et dokument med denne IDen på denne forsendelsen           | Det finnes ikke noe dokument med gitt id på angitt forsendelse                                                              |
| GLD_1052               | Inntektsår i path og i innsending er ulike                             | Inntektsår i innsending i JSON body og inntektsår i path må være like                                                       |
| GLD_1053               | Uventet feil i et bakenforliggende system, vennligst prøv igjen senere |                                                                                                                             |
| GLD_1061               | Det finnes ingen forsendelse med denne IDen for denne ordningen        |                                                                                                                             |

</TabItem>
<TabItem headerText="Informasjonsmodell" itemKey="itemKey-4">

![fondskonto](../../static/download/Informasjonsmodell_fondskonto.png)
</TabItem>

<TabItem headerText="Test" itemKey="itemKey-5">

### Testmiljøer

For spesifikke URL-er til testmiljø hos Skatteetaten, se [SwaggerHub](https://app.swaggerhub.com/apis/skatteetaten/innrapportering-fondskonto-api/).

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
