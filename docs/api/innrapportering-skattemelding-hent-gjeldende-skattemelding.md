---
title: Hent gjeldende skattemelding for innrapportering skattemelding API
slug: /api/innrapportering-skattemelding-hent-gjeldende-skattemelding
folder: api
sidebar: mydoc_sidebar
datatable: true
tags: [API, Skattemelding]
keywords: [skattemelding]
last_updated: Oct 22, 2026
hide_table_of_contents: true
unlisted: false
---

<Summary>Hent gjeldende skattemelding for innrapportering av skattemeldingen fra sluttbrukersystemer</Summary>

<Tabs underline={true}>
<TabItem headerText="Om tjenesten" itemKey="itemKey-1" default>

For generell informasjon om tjenestene, se egne sider om:
* [Bruk av API-er for innrapportering](../om/bruk_innrapportering.md)
* [Sikkerhetsmekanismer](../om/sikkerhet.md)
* [Systembruker](../om/systembruker.md)
* [Feilhåndtering](../om/feil.md)
* [Versjonering](../om/versjoner.md)
* [Teknisk spesifikasjon](../om/tekniskspesifikasjon.md)

## Tilgang til API-et
Se [Tilgang til API-ene](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Introduksjon#tilgang-til-api-ene) i onboardingsguiden til skattemeldingen for mer informasjon om hvordan dere får tilgang til tjenesten og hvilke scopes som kreves.

## Teknisk spesifikasjon
Tjenesten som benyttes for å hente ut den siste gjeldende skattemeldingen er `GET /api/skattemelding/v2/{inntektsår}/{identifikator}`.

Du finner OpenAPI-spesifikasjonen for tjenesten under _Skattemelding utfylling_ i [OpenAPI-spesifikasjonen for skattemeldingen](pathname:///download/skattemeldingupersonlig/openapi.html).
Her finner du også informasjonsmodellen for repsonsobjektet og eksempelrespons.

Den siste gjeldende skattemeldingen er enten et utkast som benyttes til utfylling og innsending, eller en fastsatt skattemelding som er resultatet av en tidligere innsending.

### Utvidet veiledning
Det er mulig å etterspørre eventuelle ubesvarte utvidede veiledninger som del av dette API-et.

En utvidet veiledning representerer opplysninger som Skatteetaten har om skatteyter som muligens burde vært oppgitt i skattmeldingen, men som ikke er det.
Disse opplysningene er gjerne ikke fullstendige, og kan derfor ikke forhåndsutfylles.
Opplysningene vil trolig heller ikke validere mot valideringstjenesten senere i prosessen uten å ha blitt besvart.

Bare "ubesvarte" utvidede veiledninger returneres i responsen. En veiledning kan besvares på to måter:
* Gjennom Skatteetatens innleveringsportal for personlig skattepliktige, der de kan velge å avvise eller legge til opplysningene.
* Ved innsending av `komplett` skattemelding fra et sluttbrukersystem. Når en slik innsending er fullført og fører til fastsetting, vil alle ubesvarte veiledninger _på fastsettingstidspunktet_ bli besvart som at de er "hentet av SBS".
  * Siden nye utvidede veiledninger kan oppstå fortløpende, så finnes det en risiko for at det har kommet nye mellom tidspunktet hvor SBS henter veiledningene og fastsetting utføres. Det er derfor en risiko for at veiledninger som ikke har blitt hentet av SBSen og fremvist bruker blir besvart som det.

For å etterspørre utvidet veiledning, sendes query-parameteren `ìnkluderUtvidetVeiledning=true` med i kallet til tjenesten.
Parameteren støttes fra inntektsår 2022. Hvis request-parameteren sendes med for tidligere år vil den ignoreres.

Det kan være mange `utvidetVeiledningdokument` i responsen, én per opplysning Skattetaten ønsker at den skattepliktige skal ta stilling til.
`content`-delen av `utvidetVeiledningdokument` inneholder et skattemeldingsdokument med foreslått tillegg for den skattepliktige.
Dette er ikke en fullstendig XML iht. skattemelding-XSD.
I de tilfeller det er flere opplysninger per veiledningsdokument, er anbefalingen at én av entitetene skal legges til, ikke alle.

### Låste felter
Skatteetaten har muligheten til å låse enkeltfelter eller hele skattemeldingen og/eller næringsspesifikasjonen.
Dette vil kun forekomme på en fastsatt skattemelding ved [myndighetsfastsetting](../anvendelsesomraader/skattemelding/skattemelding-innsending?tab=Innsending+av+klage), og aldri utkast.

Responsen til hent gjeldende skattemelding vil inneholde en liste over eventuelle låste felter for en fastsatt skattemelding.
Disse returneres i objektet `laasteFelt`, og er delt inn i hhv. `laastFeltSkattemelding` og `laastFeltNaeringsspesifikasjon`.

</TabItem>
<TabItem headerText="Informasjonsmodell" itemKey="itemKey-2">

## Informasjonsmodell
XSD for responsobjektet til hent gjeldende skattemelding er `skattemeldingognaeringsspesifikasjonforespoerselrespons_{versjon}_kompakt.xsd`.
Merk at denne XSD-en kun kommer i kompakt versjon uten begrepsreferanser. 

På rotnivå er det to objekter, `dokumenter` og `laasteFelt`.

`skattemeldingdokument` i `dokumenter`-objektet har en `type` og `content` som inneholder Base64-encodet XML for skattemeldingen.
`naeringsspesifikasjondokument` i `dokumenter`-objektet inneholder `content` som Base64-encodet XML for næringsspesifikasjonen.
Tabellen under viser hvilke typer som kan returneres i responsen, og hvilken XSD som beskriver innholdet i `content`-feltet:

<div className="responsive-table">

| Dokumenttype i respons-XSD                                               | XSD-filnavn uten versjonsnummer                                                 | Beskrivelse                                  |
|--------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| `skattemeldingPersonligUtkast` <br /> `skattemeldingPersonligFastsatt`   | [`skattemelding_{versjon}_ekstern.xsd`](../api/innrapportering-skattemelding-innsending#xsd-for-personlig-skattemelding)                                | Skattemelding for personlige skattepliktige  |
| `skattemeldingUpersonligUtkast` <br /> `skattemeldingUpersonligFastsatt` | [`skattemeldingUpersonlig_{versjon}_ekstern.xsd`](../api/innrapportering-skattemelding-innsending#xsd-for-upersonlig-skattemelding)                     | Skattemelding for upersonlige skattepliktige |
| `selskapsmeldingSdfUtkast` <br /> `selskapsmeldingSdfFastsatt`           | [`selskapsmeldingSelskapMedDeltakerFastsetting_{versjon}_ekstern.xsd`](../api/innrapportering-skattemelding-innsending#xsd-for-selskapsmelding-for-sdf) | Selskapsmelding for selskaper med deltakerfastsettelse                      |
| `naeringsspesifikasjondokument`                                           | [`naeringsspesifikasjon_{versjon}_ekstern.xsd`](../api/innrapportering-skattemelding-innsending#xsd-for-næringsspesifikasjon)                     | Næringsspesifikasjonen |

</div>

Begge dokumentene har et `id`-felt. Disse må hentes ut og brukes som `dokumentreferanseTilGjeldendeDokument`
i skattemeldings- og næringsspesifikasjonsdokumentene som sendes inn for validering og innsending.

Som nevnt er det responsen fra denne tjenesten som danner grunnlaget for videre utfylling og senere innsending av skattemeldingen.
De ulike XSD-filnavnene i tabellen over lenker til [informasjonsmodell for validering og innsending](../api/innrapportering-skattemelding-innsending?tab=Informasjonsmodell+for+validering+og+innsending).
Her går vi mer i detalj på innholdet i skattemeldingen og næringsspesifikasjonen, og hvilke felter som kan fylles ut av sluttbrukersystemet.
Den viktigste kilden til utover XSD-filene i seg selv vil være [veilederen for skattemeldingen og næringsspesifikasjonen](https://skattemelding-veileder.formueinntekt.skatt.skatteetaten.no/).

</TabItem>
<TabItem headerText="Test" itemKey="itemKey-3">

Se [hvordan teste](../anvendelsesomraader/skattemelding/skattemelding-introduksjon?tab=Hvordan+teste) for veiledning og lenke til demoapplikasjoner for å teste integrasjonene mot Maskinporten, ID-Porten og Skatteetatens API-er for utfylling og innrapportering av skattemeldingen.

### Opprett part for test av skattemeldingen
Tjenesten `POST /api/skattemelding/v2/opprettpart/{inntektsaar}/{identifikator}` kan benyttes for å klargjøre en part som kan brukes for test av skattemeldingen. Se demoapplikasjonen [opprett part](https://github.com/Skatteetaten/skattemeldingen/blob/master/docs/test/testdata/opprett_part.ipynb) for fremgangsmåte.

</TabItem>
</Tabs>