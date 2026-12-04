---
title: Innrapportering internasjonal rapportering (CRS/FATCA) API
slug: /api/innrapportering-internasjonalrapportering
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [ API, internasjonalrapportering, internasjonal, rapportering, crs/fatca, crs, fatca, finans ]
keywords: [ grunnlagsdata ]
last_updated: Dec 03, 2026
hide_table_of_contents: true
---

<Summary>
Tjeneste for innrapportering av tredjepartsopplysninger om internasjonal rapportering (CRS/FATCA) (RF-1183)
</Summary>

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

Følgende scope skal benyttes ved autentisering i Maskinporten: `skatteetaten:innrapporteringinternasjonalrapportering`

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
                "value": "ske-innrapportering-internasjonal-rapportering"
            }
        ]
    }
]
```

## Teknisk spesifikasjon

URL-er til API-et, beskrivelse av parametere, endepunkter og responser ligger i Open API spesifikasjonen på
[SwaggerHub](https://app.swaggerhub.com/apis/skatteetaten/innrapportering-internasjonalrapportering-api/)

Nødvendige åpninger i en evt. brannmur er beskrevet [her](../om/sikkerhet.md)

**Nye integrasjoner skal bruke `POST /v2/{inntektsaar}`.** V2 krever
`innsenderKontaktinformasjon` med navn og epost. Telefonnummer er valgfritt.
Selve meldingen legges i feltet `melding`. Innsenderens kontaktinformasjon er
adskilt fra oppgavegiverens kontaktinformasjon i leveransen.

API-et for internasjonal rapportering har følgende endepunkter:

* __`POST /v2/{inntektsaar}`__: Mottar tredjepartsopplysninger om internasjonal rapportering. Et kall mot API-et sender inn
  internasjonal rapportering for én oppgavegiver på et gitt inntektsår. Maksimal størrelse på request body er 10 mb.
* __`POST /v1/{inntektsaar}`__: Innsending uten innsenderkontaktinformasjon for eksisterende integrasjoner.
* __GET uthenting_dokument__: Henter ut ett spesifikt dokument knyttet til en forsendelse i Dialogporten

API-et validerer mottatte data mot JSON schema beskrevet på SwaggerHub.
Se [feilkoder](innrapportering-internasjonalrapportering?tab=Feilkoder)
for relaterte feilmeldinger.

Se også [eksempler](innrapportering-internasjonalrapportering?tab=Eksempler) for de ulike endepunktene.

### Parameter: idempotencyKey

"idempotencyKey"-parameteren er påkrevet. Innholdet skal være en unik "UUID". Hvert nye kall til API-et skal ha en
tilsvarende ny "idempotencyKey". Flere etterfølgende "POST" kall med samme request-body og samme idempotencyKey vil gi
den samme responsen. Kun det første av denne rekken med like API kall vil behandles. IdempotencyKey muliggjør at man
trygt kan prøve innsendinger på nytt der man av ulike årsaker ikke har fått en tilbakemelding fra API-et.

## Datakatalog

Dette API-et er pt. ikke dokumentert i Felles datakatalog.

</TabItem>
<TabItem headerText="Eksempler" itemKey="itemKey-2"> 

## Innsending

### Innsending med v2 (anbefalt)

Nye integrasjoner skal bruke v2-endepunktet.

#### Eksempel på request URL

```
https://innrapporteringinternasjonalrapportering.api.{env}.no/v2/{inntektsaar}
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
        "organisasjonsnummer": "987654321",
        "organisasjonsnavn": "FINANSINSTITUSJON 2 ASA",
        "internasjonalIdentifikator": [
          {
            "identifikator": "456DEF.99999.ME.578",
            "identifikatortype": "GIIN",
            "utstedtAvLand": "US"
          }
        ],
        "kontaktinformasjon": {
          "navn": "Kari test",
          "telefonnummer": "80080000",
          "varselEpostadresse": "kari.kontaktperson@finansinstitusjon.no",
          "varselSmsMobilnummer": "80080000"
        }
      },
      "inntektsaar": 2024,
      "leveransetype": "ordinaer",
      "oppgave": [
        {
          "oppgaveeier": {
            "person": {
              "fornavn": "Scott",
              "etternavn": "Tiger",
              "foedselsnummer": "00000000000",
              "foedselsdato": "1980-05-10"
            },
            "alternativIdentifikator": "4545454545",
            "internasjonalIdentifikator": [
              {
                "identifikator": "454-54-5454",
                "identifikatortype": "TIN",
                "utstedtAvLand": "US"
              }
            ],
            "adresse": [
              {
                "landkode": "NO",
                "strukturertAdresse": {
                  "byEllerStedsnavn": "Bergen"
                }
              }
            ],
            "internasjonalRapportering": [
              {
                "rapporteringstype": "FATCA",
                "kontohavertype": "FATCA102",
                "mottakerland": [
                  "US"
                ]
              }
            ]
          },
          "konto": {
            "kontonummer": "NO0014437946",
            "kontonummertype": "ISIN"
          },
          "summerteVerdier": {
            "sumFormuesverdi": {
              "beloepINOK": "540000.0"
            },
            "sumUtbytte": {
              "beloepINOK": "4000.0"
            },
            "sumRenteinntekt": {
              "beloepINOK": "450.0"
            }
          }
        }
      ],
      "oppgaveoppsummering": {
        "antallOppgaver": 3,
        "sumAvSumFormuesverdi": "840000.0",
        "sumAvSumUtbytte": "14000.0",
        "sumAvSumRenteinntekt": "45450.0",
        "sumAvSumAnnenInntektEllerUtbetaling": "35000.0",
        "sumAvSumSalgsvederlag": "45000.0"
      }
    }
  }
}
```

### Innsending med v1

#### Eksempel på request URL

```
https://innrapporteringinternasjonalrapportering.api.{env}.no/v1/{inntektsaar}
```

#### JSON

#### Eksempel på innsending

```json
{
  "leveranse": {
    "kildesystem": "Kildesystemet v2.0.5",
    "oppgavegiver": {
      "organisasjonsnummer": "310027499",
      "organisasjonsnavn": "Organisasjon AS",
      "internasjonalIdentifikator": [
        {
          "identifikator": "456DEF.99999.ME.578",
          "identifikatortype": "GIIN",
          "utstedtAvLand": "US"
        }
      ],
      "kontaktinformasjon": {
        "navn": "Kari Kontaktperson",
        "telefonnummer": "80080000",
        "varselEpostadresse": "test3@skattetaten.no",
        "varselSmsMobilnummer": "80080000"
      },
      "adresse": [{
        "landkode": "NO",
        "adresseBrukstype": "bosted",
        "adresseTekst": "adressetekst"
      }]
    },
    "inntektsaar": 2024,
    "leveransetype": "ordinaer",
    "oppgavegiversLeveranseReferanse": "leveransereferanse",
    "oppgave": [
      {
        "oppgaveeier": {
          "adresse": [
            {
              "landkode": "NO",
              "adresseBrukstype": "bosted",
              "adresseTekst": "adressetekst"
            }
          ],
          "person": {
            "foedselsnummer": "00000000000",
            "fornavn": "Scott",
            "mellomnavn": "Brown",
            "etternavn": "Tiger",
            "bostedsland": [
              "US"
            ],
            "foedselsdato": "1980-05-10"
          },
          "internasjonalRapportering": [
            {
              "rapporteringstype": "FATCA",
              "mottakerland": [
                "US"
              ],
              "kontohavertype": "FATCA102",
              "egenerklaering": true,
              "egenkapitalinteressetype": [
                "CRS401",
                "CRS402"
              ]
            }
          ],
          "alternativIdentifikator": "4545454545",
          "internasjonalIdentifikator": [
            {
              "identifikator": "454-54-5454",
              "identifikatortype": "TIN",
              "utstedtAvLand": "US"
            }
          ]
        },
        "konto": {
          "kontonummer": "NO0014437946",
          "kontonummertype": "ISIN",
          "udokumentertKonto": true,
          "avsluttet": false,
          "opphoerssaldoForFatca": {
            "beloepINOK": "4128412.1",
            "beloepIAnnenValuta": "12903812.2",
            "valutakode": "USD"
          },
          "kontotype": "CRS1101",
          "felleskonto": true,
          "antallEiere": 2,
          "dueDiligenceProsedyre": "CRS1200"
        },
        "reellRettighetshaver": [
          {
            "adresse": [
              {
                "landkode": "NO",
                "adresseBrukstype": "bosted",
                "adresseTekst": "adressetekst"
              }
            ],
            "person": {
              "foedselsnummer": "00000000000",
              "fornavn": "Scott",
              "mellomnavn": "Brown",
              "etternavn": "Tiger",
              "bostedsland": [
                "US"
              ],
              "foedselsdato": "1980-05-10"
            },
            "internasjonalRapportering": [
              {
                "rapporteringstype": "FATCA",
                "mottakerland": [
                  "NO"
                ],
                "rettighetshavertype": "CRS801",
                "egenerklaering": true
              }
            ],
            "internasjonalIdentifikator": [
              {
                "identifikator": "id",
                "identifikatortype": "GIIN",
                "utstedtAvLand": "NO"
              }
            ]
          }
        ],
        "finansprodukt": [
          {
            "finansprodukttype": "type",
            "finansproduktnavn": "navn",
            "beholdning": {
              "formuesverdi": {
                "beloepINOK": "4128412.1",
                "beloepIAnnenValuta": "12903812.2",
                "valutakode": "USD"
              },
              "antallEnheter": "10.444"
            },
            "finansproduktID": "ID",
            "finansproduktIDType": "IdType",
            "finansproduktOrganisasjonsnummer": "123456789",
            "finansproduktGiin": "giin",
            "oppgavegiverErFinansproduktetsForvalter": true,
            "sluttsolgt": false,
            "utbytte": {
              "beloepINOK": "4128412.1",
              "beloepIAnnenValuta": "12903812.2",
              "valutakode": "USD"
            },
            "renteinntekt": {
              "beloepINOK": "4128412.1",
              "beloepIAnnenValuta": "12903812.2",
              "valutakode": "USD"
            },
            "annenInntektEllerUtbetaling": {
              "beloepINOK": "4128412.1",
              "beloepIAnnenValuta": "12903812.2",
              "valutakode": "USD"
            },
            "salgsvederlag": {
              "beloepINOK": "4128412.1",
              "beloepIAnnenValuta": "12903812.2",
              "valutakode": "USD"
            }
          },
          {
            "finansprodukttype": "type",
            "finansproduktnavn": "navn",
            "beholdning": {
              "formuesverdi": {
                "beloepINOK": "4128412.1",
                "beloepIAnnenValuta": "12903812.2",
                "valutakode": "USD"
              },
              "antallEnheter": "10.555"
            },
            "finansproduktID": "ID",
            "finansproduktIDType": "IdType",
            "finansproduktOrganisasjonsnummer": "123456789",
            "finansproduktGiin": "giin",
            "oppgavegiverErFinansproduktetsForvalter": true,
            "sluttsolgt": false,
            "utbytte": {
              "beloepINOK": "4128412.1",
              "beloepIAnnenValuta": "12903812.2",
              "valutakode": "USD"
            },
            "renteinntekt": {
              "beloepINOK": "4128412.1",
              "beloepIAnnenValuta": "12903812.2",
              "valutakode": "USD"
            },
            "annenInntektEllerUtbetaling": {
              "beloepINOK": "4128412.1",
              "beloepIAnnenValuta": "12903812.2",
              "valutakode": "USD"
            },
            "salgsvederlag": {
              "beloepINOK": "4128412.1",
              "beloepIAnnenValuta": "12903812.2",
              "valutakode": "USD"
            }
          }
        ]
      },
      {
        "oppgaveeier": {
          "organisasjon": {
            "organisasjonsnummer": "876542310",
            "organisasjonsnavn": "INVESTOR AS"
          },
          "adresse": [
            {
              "landkode": "NO",
              "adresseBrukstype": "bostedEllerVirksomhet",
              "strukturertAdresse": {
                "byEllerStedsnavn": "Oslo",
                "adressenavn": "Adressenavn 123",
                "adressenummer": "1234",
                "bygning": "Bygning A",
                "boenhet": "Boenhet A",
                "etasje": "5",
                "distriktsnavn": "Distriktet",
                "postboks": "postboks",
                "administrativEnhet": "Enheten",
                "adresseTekstForUtskrift": "abcd"
              }
            }
          ]
        },
        "konto": {
          "kontonummer": "420042004200",
          "kontonummertype": "OBAN",
          "kontotype": "CRS1102",
          "felleskonto": false,
          "antallEiere": 1,
          "dueDiligenceProsedyre": "CRS1201"
        },
        "summerteVerdier": {
          "sumFormuesverdi": {
            "beloepINOK": "540000.0",
            "beloepIAnnenValuta": "12312.1",
            "valutakode": "USD"
          },
          "sumUtbytte": {
            "beloepINOK": "540000.0",
            "beloepIAnnenValuta": "12312.1",
            "valutakode": "USD"
          },
          "sumRenteinntekt": {
            "beloepINOK": "540000.0",
            "beloepIAnnenValuta": "12312.1",
            "valutakode": "USD"
          },
          "sumAnnenInntektEllerUtbetaling": {
            "beloepINOK": "540000.0",
            "beloepIAnnenValuta": "12312.1",
            "valutakode": "USD"
          },
          "sumSalgsvederlag": {
            "beloepINOK": "540000.0",
            "beloepIAnnenValuta": "12312.1",
            "valutakode": "USD"
          }
        }
      },
      {
        "oppgaveeier": {
          "adresse": [
            {
              "landkode": "BE",
              "adresseBrukstype": "bosted",
              "adresseTekst": "adresse 1"
            }
          ],
          "organisasjon": {
            "organisasjonsnummer": "876542310",
            "organisasjonsnavn": "INVESTOR AS"
          },
          "alternativIdentifikator": "4545454545",
          "internasjonalIdentifikator": [
            {
              "identifikator": "454-54-5454",
              "identifikatortype": "TIN",
              "utstedtAvLand": "US"
            }
          ],
          "internasjonalRapportering": [
            {
              "rapporteringstype": "FATCA",
              "kontohavertype": "FATCA102",
              "mottakerland": [
                "US"
              ]
            }
          ]
        },
        "konto": {
          "kontonummer": "NO0014437946",
          "kontonummertype": "ISIN",
          "kontotype": "CRS1100"
        },
        "summerteVerdier": {
          "sumFormuesverdi": {
            "beloepINOK": "540000.0"
          }
        }
      },
      {
        "oppgaveeier": {
          "person": {
            "fornavn": "John",
            "etternavn": "Normann",
            "foedselsnummer": "30108512345",
            "foedselsdato": "1985-10-30"
          },
          "internasjonalIdentifikator": [
            {
              "identifikator": "454-54-5545",
              "identifikatortype": "TIN",
              "utstedtAvLand": "US"
            }
          ],
          "adresse": [
            {
              "landkode": "NO",
              "strukturertAdresse": {
                "adressenavn": "Nevadaplassen",
                "adressenummer": "1",
                "postkode": "1212 Stedet",
                "byEllerStedsnavn": "Stedet"
              },
              "adresseBrukstype": "virksomhet"
            }
          ],
          "internasjonalRapportering": [
            {
              "rapporteringstype": "FATCA",
              "kontohavertype": "FATCA102",
              "mottakerland": [
                "US"
              ]
            }
          ]
        },
        "konto": {
          "kontonummer": "420042004201",
          "kontonummertype": "OBAN",
          "kontotype": "CRS1103",
          "felleskonto": true,
          "antallEiere": 3,
          "dueDiligenceProsedyre": "CRS1202"
        },
        "finansprodukt": [
          {
            "finansprodukttype": "ETN",
            "finansproduktnavn": "bytteavtale1",
            "oppgavegiverErFinansproduktetsForvalter": false,
            "beholdning": {
              "formuesverdi": {
                "beloepINOK": "100000",
                "beloepIAnnenValuta": "12067.86",
                "valutakode": "EUR"
              },
              "antallEnheter": "5.666"
            },
            "renteinntekt": {
              "beloepINOK": "35000",
              "beloepIAnnenValuta": "4223.75",
              "valutakode": "EUR"
            },
            "annenInntektEllerUtbetaling": {
              "beloepINOK": "35000",
              "beloepIAnnenValuta": "4223.75",
              "valutakode": "EUR"
            },
            "salgsvederlag": {
              "beloepINOK": "45000",
              "beloepIAnnenValuta": "5430.53",
              "valutakode": "EUR"
            }
          }
        ]
      }
    ],
    "oppgaveoppsummering": {
      "antallOppgaver": 3,
      "sumAvSumFormuesverdi": "840000.0",
      "sumAvSumUtbytte": "14000.0",
      "sumAvSumRenteinntekt": "45450.0",
      "sumAvSumAnnenInntektEllerUtbetaling": "35000.0",
      "sumAvSumSalgsvederlag": "45000.0"
    }
  }
}
```

#### Eksempel på respons (v2 og v1)

```json
{
  "dialogId": "018b3d0f-d57e-7f5c-8a04-76dbc7e2fed2",
  "forsendelseId": "018f521e-5488-79e3-8817-48e94cb75455",
  "oppgavegiversLeveranseReferanse": "leveranse-1",
  "antallSletteoppgaver": 2,
  "antallOppgaver": 23
}
```

#### Eksempel på sletteoppgave

```json
{
  "leveranse": {
    "kildesystem": "Kildesystemet v2.0.5",
    "oppgavegiver": {
      "organisasjonsnummer": "310027499",
      "organisasjonsnavn": "Organisasjon AS",
      "internasjonalIdentifikator": [
        {
          "identifikator": "456DEF.99999.ME.578",
          "identifikatortype": "GIIN",
          "utstedtAvLand": "US"
        }
      ],
      "kontaktinformasjon": {
        "navn": "Kari Kontaktperson",
        "telefonnummer": "80080000",
        "varselEpostadresse": "test3@skattetaten.no",
        "varselSmsMobilnummer": "80080000"
      },
      "adresse": [{
        "landkode": "NO",
        "adresseBrukstype": "bosted",
        "adresseTekst": "adressetekst"
      }]
    },
    "inntektsaar": 2024,
    "leveransetype": "ordinaer",
    "oppgavegiversLeveranseReferanse": "leveransereferanse",
    "oppgaveoppsummering": {
      "antallOppgaver": 0,
      "sumAvSumFormuesverdi": "0.0",
      "sumAvSumUtbytte": "0.0",
      "sumAvSumRenteinntekt": "0.0",
      "sumAvSumAnnenInntektEllerUtbetaling": "0.0",
      "sumAvSumSalgsvederlag": "0.0"
    },
    "sletteoppgave": [
      {
        "kontonummer": "123456789",
        "oppgaveeierFoedselsnummer": "12345678901",
        "oppgaveeierAlternativIdentifikator": "alternativ id"
      }
    ]
  }
}
```

</TabItem>
<TabItem headerText="Feilkoder" itemKey="itemKey-3">

Se egen side for generell info om [feilhåndtering i tjenestene](../om/feil.md).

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

| Feilspesifiseringskode | Feilområde                                                                                    | Årsak                                                                                                                       |
|------------------------|-----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| GLD_1007               | Mangler Token                                                                                 | Det er ikke lagt ved noen authorization header med token på request                                                         |
| GLD_1008               | Ugyldig token                                                                                 | Token oppgitt i authorization header er ugyldig                                                                             |
| GLD_1015               | Ikke autorisert for å levere på denne dialogen                                                | Organisasjonen som leverer har ikke rettighet til å levere for denne oppgavegiveren                                         |
| GLD_1022               | Feil i parametre                                                                              | Diverse feil med parametre i request. Mer detaljert beskrivelse ligger i melding, sti og angitt verdi dersom det er aktuelt |
| GLD_1023               | Finner ingen ressurs for denne URL-en                                                         | Det er ikke noe innhold tilgjengelig på denne URL-en                                                                        |
| GLD_1027               | Inntektsår er ikke støttet                                                                    | Det er ikke tillatt å levere på oppgitt inntektsår                                                                          |
| GLD_1028               | Header mangler                                                                                | Påkrevd header er ikke med i requesten                                                                                      |
| GLD_1030               | Accept-header må være av type application/json                                                | Accept header er feil. APIet har kun støtte for json i response                                                             |
| GLD_1032               | Feil i JSON-innhold                                                                           | Innhold i JSON er ikke i henhold til spesifikasjonen                                                                        |
| GLD_1047               | Content type må være application/json                                                         | Content-type header er feil. APIet har kun støtte for json i request body                                                   |
| GLD_1050               | Finner ikke et dokument med denne IDen på denne forsendelsen                                  | Det finnes ikke noe dokument med gitt id på angitt forsendelse                                                              |
| GLD_1052               | Inntektsår i path og i innsending er ulike                                                    | Inntektsår i innsending i JSON body og inntektsår i path må være like                                                       |
| GLD_1053               | Uventet feil i et bakenforliggende system, vennligst prøv igjen senere                        |                                                                                                                             |
| GLD_1054               | Det finnes ingen dialog for denne kombinasjonen av inntektsår, organisasjonsnummer og ordning | Det har blitt forsøkt å hente ut dokument på en dialog som ikke finnes                                                      |

</TabItem>
<TabItem headerText="Informasjonsmodell" itemKey="itemKey-4">

![internasjonalrapportering](../../static/download/Informasjonsmodell_Internasjonalrapportering.png)

</TabItem>

<TabItem headerText="Test" itemKey="itemKey-5">

### Testmiljøer

For spesifikke URL-er til testmiljø hos Skatteetaten, se [SwaggerHub](https://app.swaggerhub.com/apis/skatteetaten/innrapportering-internasjonalrapportering-api/).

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
