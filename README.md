# GCPD Archiv

Fallakten-Leseprotokoll für Comic-Runs als installierbare PWA. Die App startet
leer – eigene Leselisten („Akten“) entstehen im Editor, per Markdown-Import
oder durch Einspielen eines Backups.

## Features

- **Tracking auf Heft-Ebene**: Jedes Heft ist ein antippbarer Chip.
  Tippen = einzeln umschalten, gedrückt halten = „bis hierher gelesen“.
- **Fortschritt & Prognose**: Gesamtbalken, Balken pro Phase, Lesetempo
  (automatisch gemessen oder manuell) und voraussichtliches Abschlussdatum.
- **Mehrere Akten**: Runs anlegen, umbenennen, löschen – jede Akte hat eigenen
  Fortschritt. Phasen und Einträge sind frei editierbar („1–12“, „1, 3, Annual 1“).
- **Gemini-Chat**: Fragen zu Heften mit Spoiler-Schutz – die App teilt Gemini die
  aktuelle Leseposition mit und verbietet Spoiler darüber hinaus. Optional mit
  Google-Search-Grounding für Community-Meinungen.
- **Offline-fähig**: Service Worker cacht die App; nur der Chat braucht Netz.
- **Privat**: Fortschritt und API-Key liegen ausschließlich im localStorage des
  Geräts. Backups (ohne API-Key) lassen sich als Text kopieren und übertragen.

## Entwicklung

Statisches HTML ohne Build-Schritt. Lokal testen:

```bash
python3 -m http.server 8619
```

## Deployment

Als GitHub-Pages-Site gedacht: Repo pushen, Pages auf den `main`-Branch zeigen
lassen, fertig. Auf dem iPhone in Safari öffnen → Teilen → „Zum Home-Bildschirm“.

Der Gemini-API-Key wird in der App unter „⚙︎ Gemini einrichten“ eingetragen
(kostenlos: https://aistudio.google.com/apikey) und landet nie im Repo.
