---
title: Innrapportering Verdipapirfond API
slug: /api/innrapportering-verdipapirfond
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [ API, verdipapirfond,  tredjepartsopplysninger ]
keywords: [ grunnlagsdata ]
last_updated: Dec 03, 2026
hide_table_of_contents: true
---

<Summary>Tjeneste for innrapportering av Verdipapirfond (RF-1301)</Summary>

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

Følgende scope skal benyttes ved autentisering i Maskinporten: `skatteetaten:innrapporteringverdipapirfond`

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
                "value": "ske-innrapportering-verdipapirfond"
            }
        ]
    }
]
```

## Teknisk spesifikasjon

URL-er til API-et, beskrivelse av parametere, endepunkter og respons ligger i Open API spesifikasjonen på
[SwaggerHub](https://app.swaggerhub.com/apis/skatteetaten/innrapportering-verdipapirfond-api/)

Nødvendige åpninger i en evt. brannmur er beskrevet [her](../om/sikkerhet.md)

**Nye integrasjoner skal bruke `POST /v2/{inntektsaar}`.** V2 krever
`innsenderKontaktinformasjon` med navn og epost. Telefonnummer er valgfritt.
Selve meldingen legges i feltet `melding`. Innsenderens kontaktinformasjon er
adskilt fra oppgavegiverens kontaktinformasjon i leveransen.

API-et for innrapportering av verdipapirfond har følgende endepunkter

* __`POST /v2/{inntektsaar}`__: Mottar tredjepartsopplysninger om verdipapirfond. Et kall mot API-et er en rapportering for en
  organisasjon gitt av en oppgavegiver og som gjelder et inntektsår. Maksimal størrelse på request body er 10 mb. 
* __`POST /v1/{inntektsaar}`__: Innsending uten innsenderkontaktinformasjon for eksisterende integrasjoner.
* __GET uthenting_dokument__: Henter ut et spesifikt dokument knyttet til en forsendelse i dialogporten

API-et validerer mottatte data mot JSON schema beskrevet på SwaggerHub.
Se [feilkoder](innrapportering-verdipapirfond?tab=Feilkoder) for
relaterte feilmeldinger.

Se også [eksempler](innrapportering-verdipapirfond?tab=Eksempler) for de ulike endepunktene.

### Parameter: idempotencyKey

`idempotencyKey`-parameteren er påkrevet. Innholdet skal være en unik UUID. Hvert nye kall til API-et skal ha en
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
https://innrapporteringverdipapirfond.api.{env}.no/v2/{inntektsaar}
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
      "kildesystem": "SkatteSystemetX",
      "oppgavegiver": {
        "organisasjonsnummer": "123456789",
        "kontaktinformasjon": {
          "navn": "Ola Nordmann",
          "telefonnummer": "12345678",
          "varselEpostadresse": "ola@nordmann.no",
          "varselSmsMobilnummer": "98765432"
        }
      },
      "inntektsaar": 2024,
      "oppgavegiversLeveranseReferanse": "REF-XYZ-2024",
      "leveransetype": "ordinaer",
      "oppgave": [
        {
          "oppgaveeier": {
            "person": {
              "foedselsnummer": "01010112345",
              "fornavn": "Kari",
              "mellomnavn": "Ann",
              "etternavn": "Nordmann",
              "foedselsdato": "1990-05-14",
              "bostedsland": [
                "NO"
              ]
            },
            "alternativIdentifikator": "ALTID001",
            "internasjonalIdentifikator": {
              "identifikator": "INTID001",
              "identifikatortype": "GIIN",
              "utstedtAvLand": "NO"
            },
            "adresse": {
              "adresseStrukturert": {
                "byEllerStedsnavn": "Oslo"
              },
              "landkode": "NO",
              "adresseBrukstype": "bosted"
            }
          },
          "erForeningskonto": false,
          "fondetsOrganisasjonsnummer": "111222333",
          "fondetsNavn": "Global Invest Fond",
          "fondetsIsin": "NO0012345678",
          "fondetsGiin": "GIIN1234567890",
          "oppgavegiverErFondetsForvalter": true,
          "fondstype": "verdipapirfond",
          "aksjeandelForAaret": "75.5",
          "beholdning": {
            "antallAndeler": "100.00",
            "formuesverdiAksjedel": "25000.00",
            "formuesverdiRentedel": "15000.00",
            "formuesverdiUoppgjorteHandlerAksjedel": "500.00",
            "formuesverdiUoppgjorteHandlerRentedel": "300.00",
            "opphoerssaldoForFatca": "200.00"
          },
          "erverv": [
            {
              "ervervsid": "ERV001",
              "antallAndelerErvervet": "50.00",
              "ervervstidspunkt": "2024-01-05T12:00:00Z",
              "transaksjonstidspunkt": "2024-01-06T12:00:00Z",
              "inngangsverdi": "10000.00",
              "akkumulertRisk": "500.00",
              "skjermingsgrunnlag": "9800.00",
              "skjermingsfradrag": "200.00",
              "ubenyttetSkjermingsfradragTilFremfoering": "100.00",
              "ervervstype": "arvEllerGave",
              "overtakelse": {
                "overtattFraVedSkilsmisse": {
                  "andelseier": {
                    "navn": "Tidligere Partner",
                    "foedselsnummer": "12039412345"
                  }
                },
                "overtakelsestidspunkt": "2023-12-31T00:00:00Z",
                "aksjeandelForOvertattErverv": "60.0",
                "ubenyttetSkjermingsfradragFraTidligere": "150.00"
              }
            }
          ],
          "realisasjon": [
            {
              "realisasjonsid": "REAL123",
              "antallAndelerRealisert": "10.00",
              "realisasjonstype": "vanligRealisasjon",
              "realisasjonstidspunkt": "2024-02-01T12:00:00Z",
              "realisasjonsvederlag": "3000.00",
              "realisasjonskostnader": "100.00",
              "detaljrealisasjon": [
                {
                  "detaljrealisasjonsid": "DET123",
                  "ervervsid": "ERV123",
                  "ervervstidspunkt": "2023-01-15T10:00:00Z",
                  "antallAndelerRealisert": "10.00",
                  "inngangsverdi": "2000.00",
                  "aksjeandelPaaErvervstidspunkt": "75.0",
                  "akkumulertRisk": "100.00",
                  "ubenyttetSkjermingsfradragFraTidligere": "50.00",
                  "anvendtSkjermingForGevinst": "10.00",
                  "realisasjonsvederlag": "3000.00",
                  "realisasjonskostnader": "100.00",
                  "gevinstEllerTapPaaAksjer": {
                    "skattepliktigGevinst": "900.00"
                  },
                  "gevinstEllerTapPaaRenter": {
                    "fradragsberettigetTap": "50.00"
                  },
                  "overdragelse": {
                    "verdiVedOverdragelsestidspunkt": "3000.00",
                    "overdragelsestype": "overfoering",
                    "overdrattTilVedFisjonEllerFusjon": {
                      "fondetsIsin": "NO0012345678"
                    }
                  }
                }
              ]
            }
          ],
          "utbytteUtbetaling": [
            {
              "utdelingstidspunkt": "2024-03-01T00:00:00Z",
              "utbetaltBeloepPerAndel": "2.00",
              "utdeltUtbytte": "200.00",
              "trukketKildeskatt": "30.00",
              "detaljUtbytte": [
                {
                  "ervervsid": "ERV123",
                  "antallAndelerForUtbytte": "100.00",
                  "utdeltUtbytte": "200.00",
                  "inngangsverdi": "10000.00",
                  "akkumulertRisk": "500.00",
                  "ubenyttetSkjermingsfradragFraTidligere": "50.00",
                  "aaretsSkjermingsfradrag": "20.00",
                  "anvendtSkjermingPaaUtbytte": "10.00",
                  "skattepliktigUtbytte": "190.00"
                }
              ]
            }
          ],
          "erKunRentepapirer": false,
          "disponent": [
            {
              "organisasjon": {
                "organisasjonsnummer": "888888881",
                "organisasjonsnavn": "Disponent Org 1"
              },
              "internasjonalIdentifikator": {
                "identifikator": "DISPINTID1",
                "identifikatortype": "TIN",
                "utstedtAvLand": "NO"
              },
              "adresse": {
                "adresseStrukturert": {
                  "byEllerStedsnavn": "By1"
                },
                "landkode": "NO",
                "adresseBrukstype": "forretningsadresse"
              }
            }
          ],
          "reellRettighetshaver": [
            {
              "person": {
                "foedselsnummer": "29018812001",
                "fornavn": "Rett1",
                "mellomnavn": "Mellom",
                "etternavn": "Haver"
              },
              "internasjonalIdentifikator": {
                "identifikator": "RTHID1",
                "identifikatortype": "TIN",
                "utstedtAvLand": "NO"
              },
              "adresse": {
                "adresseStrukturert": {
                  "byEllerStedsnavn": "Sted1"
                },
                "landkode": "NO",
                "adresseBrukstype": "bosted"
              }
            }
          ],
          "forvaltersOrganisasjonsnummer": "999888777",
          "avkastningPaaRentedel": "1200.00",
          "returprovisjon": "500.00",
          "forvaltningskostnad": "750.00",
          "erRegistrertReselgerandel": true
        }
      ],
      "oppgaveoppsummering": {
        "antallOppgaver": 1,
        "sumBeholdningAntallAndeler": "100.00",
        "sumBeholdningFormuesverdiAksjedel": "25000.00",
        "sumBeholdningFormuesverdiRentedel": "15000.00",
        "sumBeholdningFormuesverdiUoppgjorteHandlerAksjedel": "500.00",
        "sumBeholdningFormuesverdiUoppgjorteHandlerRentedel": "300.00",
        "sumUtbytteKildeskattTrukketAvForvalter": "30.00",
        "sumErvervAntallAndeler": "50.00",
        "sumSkattepliktigUtbytte": "190.00",
        "sumAvkastningPaaRentedel": "1200.00",
        "sumRealisasjonAntallAndeler": "10.00",
        "sumRealisasjonGevinstPaaAksjer": "900.00",
        "sumRealisasjonTapPaaAksjer": "0.00",
        "sumRealisasjonGevinstPaaRenter": "0.00",
        "sumRealisasjonTapPaaRenter": "50.00"
      }
    }
  }
}
```

### Innsending med v1

#### Eksempel på request URL

```
https://innrapporteringverdipapirfond.api.{env}.no/v1/{inntektsaar}
```

#### JSON

#### Eksempel på innsending

```json
{
  "leveranse": {
    "kildesystem": "SkatteSystemetX",
    "oppgavegiver": {
      "organisasjonsnummer": "123456789",
      "kontaktinformasjon": {
        "navn": "Ola Nordmann",
        "telefonnummer": "12345678",
        "varselEpostadresse": "ola@nordmann.no",
        "varselSmsMobilnummer": "98765432"
      }
    },
    "inntektsaar": 2024,
    "oppgavegiversLeveranseReferanse": "REF-XYZ-2024",
    "leveransetype": "ordinaer",
    "oppgave": [
      {
        "oppgaveeier": {
          "person": {
            "foedselsnummer": "01010112345",
            "fornavn": "Kari",
            "mellomnavn": "Ann",
            "etternavn": "Nordmann",
            "foedselsdato": "1990-05-14",
            "bostedsland": [
              "NO"
            ]
          },
          "alternativIdentifikator": "ALTID001",
          "internasjonalIdentifikator": {
            "identifikator": "INTID001",
            "identifikatortype": "GIIN",
            "utstedtAvLand": "NO"
          },
          "adresse": {
            "adresseStrukturert": {
              "byEllerStedsnavn": "Oslo"
            },
            "landkode": "NO",
            "adresseBrukstype": "bosted"
          }
        },
        "erForeningskonto": false,
        "fondetsOrganisasjonsnummer": "111222333",
        "fondetsNavn": "Global Invest Fond",
        "fondetsIsin": "NO0012345678",
        "fondetsGiin": "GIIN1234567890",
        "oppgavegiverErFondetsForvalter": true,
        "fondstype": "verdipapirfond",
        "aksjeandelForAaret": "75.5",
        "beholdning": {
          "antallAndeler": "100.00",
          "formuesverdiAksjedel": "25000.00",
          "formuesverdiRentedel": "15000.00",
          "formuesverdiUoppgjorteHandlerAksjedel": "500.00",
          "formuesverdiUoppgjorteHandlerRentedel": "300.00",
          "opphoerssaldoForFatca": "200.00"
        },
        "erverv": [
          {
            "ervervsid": "ERV001",
            "antallAndelerErvervet": "50.00",
            "ervervstidspunkt": "2024-01-05T12:00:00Z",
            "transaksjonstidspunkt": "2024-01-06T12:00:00Z",
            "inngangsverdi": "10000.00",
            "akkumulertRisk": "500.00",
            "skjermingsgrunnlag": "9800.00",
            "skjermingsfradrag": "200.00",
            "ubenyttetSkjermingsfradragTilFremfoering": "100.00",
            "ervervstype": "arvEllerGave",
            "overtakelse": {
              "overtattFraVedSkilsmisse": {
                "andelseier": {
                  "navn": "Tidligere Partner",
                  "foedselsnummer": "12039412345"
                }
              },
              "overtakelsestidspunkt": "2023-12-31T00:00:00Z",
              "aksjeandelForOvertattErverv": "60.0",
              "ubenyttetSkjermingsfradragFraTidligere": "150.00"
            }
          }
        ],
        "realisasjon": [
          {
            "realisasjonsid": "REAL123",
            "antallAndelerRealisert": "10.00",
            "realisasjonstype": "vanligRealisasjon",
            "realisasjonstidspunkt": "2024-02-01T12:00:00Z",
            "realisasjonsvederlag": "3000.00",
            "realisasjonskostnader": "100.00",
            "detaljrealisasjon": [
              {
                "detaljrealisasjonsid": "DET123",
                "ervervsid": "ERV123",
                "ervervstidspunkt": "2023-01-15T10:00:00Z",
                "antallAndelerRealisert": "10.00",
                "inngangsverdi": "2000.00",
                "aksjeandelPaaErvervstidspunkt": "75.0",
                "akkumulertRisk": "100.00",
                "ubenyttetSkjermingsfradragFraTidligere": "50.00",
                "anvendtSkjermingForGevinst": "10.00",
                "realisasjonsvederlag": "3000.00",
                "realisasjonskostnader": "100.00",
                "gevinstEllerTapPaaAksjer": {
                  "skattepliktigGevinst": "900.00"
                },
                "gevinstEllerTapPaaRenter": {
                  "fradragsberettigetTap": "50.00"
                },
                "overdragelse": {
                  "verdiVedOverdragelsestidspunkt": "3000.00",
                  "overdragelsestype": "overfoering",
                  "overdrattTilVedFisjonEllerFusjon": {
                    "fondetsIsin": "NO0012345678"
                  }
                }
              }
            ]
          }
        ],
        "utbytteUtbetaling": [
          {
            "utdelingstidspunkt": "2024-03-01T00:00:00Z",
            "utbetaltBeloepPerAndel": "2.00",
            "utdeltUtbytte": "200.00",
            "trukketKildeskatt": "30.00",
            "detaljUtbytte": [
              {
                "ervervsid": "ERV123",
                "antallAndelerForUtbytte": "100.00",
                "utdeltUtbytte": "200.00",
                "inngangsverdi": "10000.00",
                "akkumulertRisk": "500.00",
                "ubenyttetSkjermingsfradragFraTidligere": "50.00",
                "aaretsSkjermingsfradrag": "20.00",
                "anvendtSkjermingPaaUtbytte": "10.00",
                "skattepliktigUtbytte": "190.00"
              }
            ]
          }
        ],
        "erKunRentepapirer": false,
        "disponent": [
          {
            "organisasjon": {
              "organisasjonsnummer": "888888881",
              "organisasjonsnavn": "Disponent Org 1"
            },
            "internasjonalIdentifikator": {
              "identifikator": "DISPINTID1",
              "identifikatortype": "TIN",
              "utstedtAvLand": "NO"
            },
            "adresse": {
              "adresseStrukturert": {
                "byEllerStedsnavn": "By1"
              },
              "landkode": "NO",
              "adresseBrukstype": "forretningsadresse"
            }
          }
        ],
        "reellRettighetshaver": [
          {
            "person": {
              "foedselsnummer": "29018812001",
              "fornavn": "Rett1",
              "mellomnavn": "Mellom",
              "etternavn": "Haver"
            },
            "internasjonalIdentifikator": {
              "identifikator": "RTHID1",
              "identifikatortype": "TIN",
              "utstedtAvLand": "NO"
            },
            "adresse": {
              "adresseStrukturert": {
                "byEllerStedsnavn": "Sted1"
              },
              "landkode": "NO",
              "adresseBrukstype": "bosted"
            }
          }
        ],
        "forvaltersOrganisasjonsnummer": "999888777",
        "avkastningPaaRentedel": "1200.00",
        "returprovisjon": "500.00",
        "forvaltningskostnad": "750.00",
        "erRegistrertReselgerandel": true
      }
    ],
    "oppgaveoppsummering": {
      "antallOppgaver": 1,
      "sumBeholdningAntallAndeler": "100.00",
      "sumBeholdningFormuesverdiAksjedel": "25000.00",
      "sumBeholdningFormuesverdiRentedel": "15000.00",
      "sumBeholdningFormuesverdiUoppgjorteHandlerAksjedel": "500.00",
      "sumBeholdningFormuesverdiUoppgjorteHandlerRentedel": "300.00",
      "sumUtbytteKildeskattTrukketAvForvalter": "30.00",
      "sumErvervAntallAndeler": "50.00",
      "sumSkattepliktigUtbytte": "190.00",
      "sumAvkastningPaaRentedel": "1200.00",
      "sumRealisasjonAntallAndeler": "10.00",
      "sumRealisasjonGevinstPaaAksjer": "900.00",
      "sumRealisasjonTapPaaAksjer": "0.00",
      "sumRealisasjonGevinstPaaRenter": "0.00",
      "sumRealisasjonTapPaaRenter": "50.00"
    }
  }
}
```

#### Eksempel på respons (v2 og v1)

```json
{
    "dialogId": "0193b5cd-cb85-7320-bd8c-6c78c88dc8af",
    "forsendelseId": "0193b5cd-cbce-7dbd-b188-1437db673767",
    "oppgavegiversLeveranseReferanse": "EksternReferanse_2013_1",
    "antallSletteoppgaver": 0,
    "antallOppgaver": 2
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

| Feilspesifiseringskode | Feilområde                                                                                  | Årsak                                                                                                                       |
|------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| GLD_1007               | Mangler Token                                                                               | Det er ikke lagt ved noen authorization header med token på request                                                         |
| GLD_1008               | Ugyldig token                                                                               | Token oppgitt i authorization header er ugyldig                                                                             |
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

![verdipapirfond](../../static/download/Informasjonsmodell_Verdipapirfond.png)
</TabItem>

<TabItem headerText="Test" itemKey="itemKey-5">

### Testmiljøer

For spesifikke URL-er til testmiljø hos Skatteetaten, se [SwaggerHub](https://app.swaggerhub.com/apis/skatteetaten/innrapportering-verdipapirfond-api/).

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
