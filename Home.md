# Automatisk backup Python-skript

Dette prosjektet er et enkelt Python-verktøy som brukes til å ta sikkerhetskopi av valgte mapper på en lokal server.

## Om prosjektet

Programmet er laget for å gjøre sikkerhetskopiering enklere. Det kan ta backup av filer og mapper og lagre sikkerhetskopien på en valgt plassering.

## Funksjoner

Programmet har følgende funksjoner:

* Automatisk komprimering med Python `zipfile`
<img width="347" height="103" alt="OIP (11)" src="https://github.com/user-attachments/assets/82b26ca0-4fa7-4b87-834a-53383fb4badd" />

* Sikkerhetskopiering av valgte mapper
* Logging av handlinger til en tekstfil

## Dokumentasjon

I denne Wiki-en finner du informasjon om hvordan du installerer og bruker programmet.

Du finner også et eksempel på hvordan programmet kan startes fra terminalen.

## Eksempel på kjøring

```bash
python backup.py --source /data --target /backup
```

For mer informasjon om Python kan du besøke [[Python.org](https://www.python.org/)]