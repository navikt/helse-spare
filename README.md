# Spare
![Bygg og deploy](https://github.com/navikt/helse-spare/actions/workflows/main.yml/badge.svg)

Sparer på utvalgte meldinger fra rapiden ved å lagre dem i en database.

## Hva appen gjør

Appen lagrer meldingene `utbetaling_utbetalt`, `utbetaling_annullert` og `vedtak_fattet` i sin egen Postgres-database, med fødselsnummer og tidspunkt. I prod kan databasen leses fra BigQuery gjennom federated query.

Databasen har også meldingen `utbetalt` fram til 16. mars 2022. Da sluttet Spleis å sende den.

## Integrasjoner

- **Mottar** meldingene fra Spleis på rapiden.
- **Lagrer** dem i databasen, som BigQuery leser fra i prod.

## Spørre i databasen

Kolonnen json i tabellen melding har snål formatering. Dette må til for å få gyldig JSON:
`replace(replace(replace(json::text, '\"', '"'), '"{', '{'), '}"', '}')::json`.

For spørringer via federated query (BigQuery) gjøres det slik:
`replace(replace(replace(replace(json::text, chr(92) || chr(92) || chr(92) || '"', ''), chr(92) || '"', '"'), '"{', '{'), '}"', '}')::json`

## Oppgradering av gradle wrapper
Finn nyeste versjon av gradle her: https://gradle.org/releases/

```./gradlew wrapper --gradle-version $gradleVersjon```

# Henvendelser
Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

## For NAV-ansatte
Interne henvendelser kan sendes via Slack i kanalen #sykepenger-værsågod.
