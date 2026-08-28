# Automatisk backup Python-skript

Dette prosjektet er et enkelt Python-verktøy som brukes til å ta sikkerhetskopi av valgte mapper på en lokal server.

## Om prosjektet

Programmet gjør det enklere å ta sikkerhetskopi av filer og mapper. Sikkerhetskopien lagres på en valgt plassering.

## Funksjoner

Programmet har følgende funksjoner:

- Automatisk komprimering med Python `zipfile`
- Sikkerhetskopiering av valgte mapper
- Logging av handlinger til en tekstfil

<img width="347" height="103" alt="OIP (11)" src="https://github.com/user-attachments/assets/82b26ca0-4fa7-4b87-834a-53383fb4badd" />

## Installering

### 1. Klon kildekoden fra GitHub

Last ned kildekoden fra GitHub og åpne prosjektmappen.

### 2. Installer nødvendige avhengigheter

Sørg for at Python og nødvendige avhengigheter er installert før programmet kjøres.

### 3. Kjør skriptet fra terminalen

Start skriptet fra terminalen.

## Eksempel på kjøring

```bash
python backup.py --source /data --target /backup