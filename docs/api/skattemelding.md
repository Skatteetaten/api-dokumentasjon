---
title: Skattemelding API
slug: /api/skattemelding
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [ API, Skattemelding ]
keywords: [ skattemelding ]
last_updated: Mar 10, 2026
hide_table_of_contents: true
---

<Summary>Tjenesten leverer informasjon som fremkommer i skattemelding for en person. Tjenester for å sende inn skattemeldingen finner du på <a href="https://skatteetaten.github.io/api-dokumentasjon/anvendelsesomraader/skattemelding/skattemelding-introduksjon">Skattemeldingen</a>.</Summary>

<Tabs underline={true}>
<TabItem headerText="Om tjenesten" itemKey="itemKey-1" default>

For generell informasjon om tjenestene se egne sider om:

* [Bruk av tjenestene](../om/bruk.md)
* [Sikkerhetsmekanismer](../om/sikkerhet.md)
* [Feilhåndtering](../om/feil.md)
* [Teknisk spesifikasjon](../om/tekniskspesifikasjon.md)

## Teknisk spesifikasjon

Skattemelding API v5 leverer skattemelding for inntektsåret 2024 og 2025.

URL-er til API-et, beskrivelsen av parameterne, endepunkter og respons ligger i [Open API spesifikasjonen](https://app.swaggerhub.com/apis/skatteetaten/skattemelding-api) på SwaggerHub.

## Tilgang

Tjenesten inneholder taushetsbelagte opplysninger om alle skattepliktige personer og/eller virksomheter, og krever eksplisitt lovregulering for tilgang. Tjenesten er ikke tilrettelagt for systembrukerløsningen og visning i sluttbrukersystem.
 
For å få tilgang til dette API-et, for videre bruk av opplysninger om andre personer eller virksomheter i annen oppgaveløsning, må den som ber om tilgang ha et behandlingsgrunnlag for mottak og bruk som er bygget på hjemmel i lov, ikke samtykke, og Skatteetaten må ha grunnlag som opphever vår taushetsplikt for utlevering.

### Skatteetaten må gi tilgang
For å kunne bruke dette API-et må Skatteetaten gi din virksomhet tilgang til en rettighetspakke. Les mer om [hvordan du får tilgang til opplysninger fra Skatteetaten](https://www.skatteetaten.no/deling/).

### Scope
Følgende scope skal benyttes ved autentisering i Maskinporten: `skatteetaten:skattemelding`

### Delegering
Tilgang til dette API-et kan delegeres i Altinn, f.eks. dersom leverandør benyttes for den tekniske oppkoblingen. Søk opp følgende tjeneste i Altinn for å delegere tilgangen: `Skattemelding API - På vegne av`

### Rettighetspakker
Hvilke data en virksomhet får tilgang til i API-et bestemmes av [rettighetspakken](../om/rettighetspakker.md).

Skatteetaten har laget en selvbetjeningsløsning som gir virksomheter [innsyn i egne rettighetspakker](https://rettighetspakke-innsyn.skatteetaten.no/), og lister derfor ikke lengre rettighetspakkene på Github. Se egen dokumentasjon om [hvordan logge inn](https://skatteetaten.github.io/api-dokumentasjon/anvendelsesomraader/deling-skatteetaten#innsyn-i-rettighetspakker).
  
## Støttetjenester

For å følge med på endringer tilbyr vi to [støttetjeneste for hendelsesliste](./hendelser.md):

* `Skattemelding utkast hendelser API`
* `Skattemelding fastsatt hendelser API`

## Datakatalog

[Datatjenestebeskrivelse](https://data.norge.no/dataservices/899c9a8d-0778-3472-9654-f6acd4e7f9ff) i Felles datakatalog.

</TabItem>
<TabItem headerText="Eksempler" itemKey="itemKey-2">

## JSON

```json
{
  "skjermet": false,
  "norskPersonidentifikator": "12857097600",
  "registreringstidspunkt": "2026-02-09T10:32:44.4+01:00",
  "inntektsaar": "2025",
  "bankLaanOgForsikring": {
    "konto": [
      {
        "id": "aa18441793d029328924b101a9bd2d4baf39d8e9",
        "bankensNavn": "UBESTIKKELIG RAKRYGGET APE",
        "organisasjonsnummer": "314017773",
        "kontonummer": "55209310928",
        "prosentandelAvGjeldInnskuddOgRente": 100.0,
        "innskudd": {
          "beloep": 128168.0
        },
        "andelAvInnskudd": {
          "beloep": 128168
        },
        "opptjenteRenter": {
          "beloep": 2563.0
        },
        "andelAvOpptjenteRenter": {
          "beloep": 2563
        },
        "gjeld": {
          "beloep": 365562.0
        },
        "andelAvGjeld": {
          "beloep": 365562
        },
        "paaloepteRenter": {
          "fradragsberettigetBeloep": 10967.0,
          "beloepUtenHensynTilValgtPrioritertFradragstype": 10967.0
        },
        "andelAvPaaloepteRenter": {
          "beloep": 10967
        }
      }
    ]
  },
  "arbeidTrygdOgPensjon": {
    "loennOgTilsvarendeYtelser": {
      "arbeidsgiver": [
        {
          "id": "2bd6df0bee913a278cfb623feb3b407cb17ab392",
          "navn": "REFLEKTERENDE OVERNATURLIG PIGGSVIN",
          "samledeYtelserFraArbeidsgiverPerBehandlingsart": [
            {
              "id": "68d3b8e75a0d9f3513edd5374e16eb9452c6b3ee",
              "beloep": {
                "beloep": 37875.0
              },
              "behandlingsart": "SYKEPENGER"
            }
          ],
          "organisasjonsnummer": "311169254"
        },
        {
          "id": "71be51a81e35ec85677e04187d8435ddb098b53c",
          "navn": "AVANSERT DEMOKRATISK TIGER AS",
          "samledeYtelserFraArbeidsgiverPerBehandlingsart": [
            {
              "id": "59cbd617aac01e72b041907eb277f998852f03a9",
              "beloep": {
                "beloep": 237970.0
              },
              "behandlingsart": "LONN"
            }
          ],
          "organisasjonsnummer": "312955342"
        },
        {
          "id": "afe1c4a6fc523d3641a3a240db9854de808ebcba",
          "navn": "AVANSERT DEMOKRATISK TIGER AS",
          "samledeYtelserFraArbeidsgiverPerBehandlingsart": [
            {
              "id": "3f5a7e1ede6e30394268dbcde02a5eba50b01b0c",
              "beloep": {
                "beloep": 628593.0
              },
              "behandlingsart": "HYRE"
            }
          ],
          "organisasjonsnummer": "312955342",
          "girRettTilSaerskiltFradragForSjoefolk": true
        }
      ],
      "avkortetFordelVedElektroniskKommunikasjon": [
        {
          "id": "fe769cdd2ebe473abc590494b2dff7471ba81de7",
          "beloep": {
            "beloep": 1500
          },
          "elektroniskKommunikasjonPerArbeidsgiver": [
            {
              "id": "c27d337160a5f53532d87669a75d488717ce1c78",
              "organisasjonsnavn": "AVANSERT DEMOKRATISK TIGER AS",
              "organisasjonsnummer": "312955342",
              "innberettetBeloep": {
                "beloep": 1500.0
              }
            }
          ]
        }
      ]
    },
    "fagforeningskontingent": {
      "samletBetaltFagforeningskontingentPerSkattleggingsperiode": {
        "beloep": 5292.0
      },
      "inntektsfradragForFagforeningskontingent": {
        "fradragsberettigetBeloep": 5292.0,
        "beloepUtenHensynTilValgtPrioritertFradragstype": 5292.0
      }
    },
    "minstefradragOgKostnader": [
      {
        "id": "MINSTEFRADRAG_OG_KOSTNADER_KNYTTET_TIL_ARBEID_OG_ANNEN_INNTEKT",
        "minstefradragIInntekt": {
          "fradragsberettigetBeloep": 92000.0,
          "beloepUtenHensynTilValgtPrioritertFradragstype": 92000.0
        }
      }
    ],
    "saerskiltFradragForSjoefolk": {
      "grunnlagForSaerskiltFradragForSjoefolk": {
        "beloep": 628593
      },
      "saerskiltFradrag": {
        "fradragsberettigetBeloep": 83000.0,
        "beloepUtenHensynTilValgtPrioritertFradragstype": 83000.0
      }
    }
  },
  "opprettetDato": "2026-02-09T09:32:44.4+01:00",
  "ajourholdstidspunkt": "2026-02-09T09:32:44.4Z"
}
```

</TabItem>
<TabItem headerText="Feilkoder" itemKey="itemKey-3">

Se egen side for generell info om [feilhåndtering i tjenestene](../om/feil.md).

Tabellen under viser en oversikt over hvilke spesifikke feilkoder denne applikasjonen kan gi. Feilmeldingen vil kunne variere selv om samme feilkode returneres. Dette er for å kunne gi en så presis beskrivelse av feilen som mulig.

| Feilkode | HTTP Statuskode | Feilområde                                                              |
|----------|-----------------|-------------------------------------------------------------------------|
| SM-001   | 500             | Uventet feil på tjenesten                                               |
| SM-002   | 500             | Uventet feil i et bakenforliggende system                               |
| SM-003   | 404             | Ukjent url benyttet                                                     |
| SM-004   | 401             | Feil i forbindelse med autentisering                                    |
| SM-005   | 403             | Feil i forbindelse med autorisering                                     |
| SM-006   | 400             | Feil i forbindelse med validering av inputdata                          |
| SM-007   | 404             | Ingen skattemelding funnet på oppgitt gitt inntektsår og identifikator  |
| SM-008   | 406             | Feil tilknyttet dataformat. Kun json eller xml er støttet               |
| SM-009   | 404             | Ingen person funnet med oppgitt identifikator                           |
| SM-010   | 410             | Skattemeldingen finnes ikke lenger                                      |

</TabItem>
<TabItem headerText="Informasjonsmodell" itemKey="itemKey-4">

Se [Open API spesifikasjonen](https://app.swaggerhub.com/apis/skatteetaten/skattemelding-api).

Obs. Hvis modellene på denne siden avviker fra Open API spesifikasjonen på Swaggerhub, er det Open API spesifikasjonen som er mest oppdatert.

## Toppnivå

![Toppnivå](../../static/download/skattemelding/2025/Skattemelding_Oversikt.png)

## Andre forhold

![AndreForhold](../../static/download/skattemelding/2025/AndreForhold.png)
![AndreForhold_Utflyttingsskatt](../../static/download/skattemelding/2025/AndreForhold_Utflyttingsskatt.png)
![AndreForhold_Utland](../../static/download/skattemelding/2025/AndreForhold_Utland.png)

## Arbeid, trygd og pensjon

![ArbeidTrygdOgPensjon](../../static/download/skattemelding/2025/ArbeidTrygdOgPensjon.png)

## Bank, lån og forsikring

![BankLånOgForsikring](../../static/download/skattemelding/2025/BankLaanOgForsikring.png)

## Bolig og eiendeler

![BoligOgEiendeler](../../static/download/skattemelding/2025/BoligOgEiendeler_Oversikt.png)
![BoligOgEiendeler_FasteEiendommer_Oversikt](../../static/download/skattemelding/2025/BoligOgEiendeler_FasteEiendommer_oversikt.png)
![BoligOgEiendeler_FasteEiendommer_FastEiendom](../../static/download/skattemelding/2025/BoligOgEiendeler_FasteEiendommer_FastEiendom.png)
![BoligOgEiendeler_FastEiendom_OevrigeRoller](../../static/download/skattemelding/2025/BoligOgEiendeler_FastEiendom_OevrigeRoller.png)
![BoligOgEiendeler_FastEiendomSomFormuesobjekt](../../static/download/skattemelding/2025/BoligOgEiendeler_FastEiendomSomFormuesobjekt.png)
![BoligOgEiendeler_FastEiendomSomUtleieobjekt](../../static/download/skattemelding/2025/BoligOgEiendeler_FastEiendomSomUtleieobjekt.png)

## Familie og helse

![FamilieOgHelse](../../static/download/skattemelding/2025/FamilieOgHelse.png)

## Finans

![Finans](../../static/download/skattemelding/2025/Finans.png)

## Formue og inntekt i selskap med deltakerfastsetting

![FormueOgInntektISelskapMedDeltakerfastsetting](../../static/download/skattemelding/2025/FormueOgInntektISelskapMedDeltakerfastsetting.png)

## Gave og arv

![GaveOgArv](../../static/download/skattemelding/2025/GaveOgArv.png)

## Metode for å unngå dobbeltbeskatning

![MetodeForÅUnngåDobbeltbeskatning](../../static/download/skattemelding/2025/MetodeForAaUnngaaDobbeltbeskatning.png)

## Næring

![Næring](../../static/download/skattemelding/2025/Naering.png)
![Næring_FiskeOgFangst](../../static/download/skattemelding/2025/Naering_FiskeOgFangst.png)
![Næring_Primærnæring](../../static/download/skattemelding/2025/Naering_Primaernaering.png)

## Spesifikasjon av skattefradrag for kostnader til forskning og utvikling

![SpesifikasjonAvSkattefradragForKostnaderTilForskningOgUtvikling](../../static/download/skattemelding/2025/SpesifikasjonAvSkattefradragForKostnaderTilForskningOgUtvikling.png)

</TabItem>
<TabItem headerText="Test" itemKey="itemKey-5">

## Tenor testdatasøk

Testdata for tjenesten kan finnes i [Tenor](../test/tenor.md) med søket for "Skattemelding".

</TabItem>
</Tabs>
