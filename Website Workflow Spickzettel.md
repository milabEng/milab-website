# MiLAB Website — Workflow-Spickzettel

## Jede Änderung: Der 3-Schritte-Zyklus

```powershell
git add .
git commit -m "Kurze Beschreibung der Änderung"
git push
```

Danach: ~1–2 Minuten warten (GitHub baut automatisch), dann Live-Check auf https://milab-engineering.ch mit **Ctrl+F5** (Cache umgehen!).

## Vor dem Start einer Arbeitssession

```powershell
git pull
```

Holt Änderungen vom Server (z. B. die CNAME-Datei von GitHub), damit der spätere Push nicht abgelehnt wird. Gewohnheit: **immer erst pullen, dann arbeiten.**

## Falls der Push abgelehnt wird (`! [rejected]`)

Remote hat Neuigkeiten, die du lokal fehlen:

```powershell
git pull     # führt zu einem automatischen Merge (ggf. Editor öffnet: einfach speichern & schliessen)
git push
```

⚠️ **CNAME-Datei niemals löschen** — sie speichert deine Domain-Einstellung!

## Lokal testen vor dem Push

```powershell
bundle exec jekyll serve
```

→ http://localhost:4000 im Browser.

- CSS/HTML/Includes-Änderungen: Seite einfach neu laden
- **`_config.yml` geändert → Server neu starten** (Ctrl+C, Befehl erneut)

## Häufige Stolperfallen (aus eigener Erfahrung 😄)

| Symptom | Ursache | Lösung |
|---|---|---|
| Änderung sichtbar am PC, nicht am Handy | Browser-Cache | Incognito/Private Mode am Handy testen |
| Link/Button tut nichts | `href="#"` Placeholder | echtes Ziel setzen (z. B. `#contact`) oder `a`→`div` |
| Bild breiter als Screen | fixe Pixelbreite / `width:auto` | `width:100%; max-width:100%; height:auto` |
| Bild wird beschnitten | `object-fit: cover` | `contain` oder Fotos selbst croppen |
| Weisse Ränder auf Ultrawide | `max-width: 650px` auf Box | `max-width: none` setzen |
| Google zeigt alten Text | Veraltetes Google-Index | Search Console: Indexierung beantragen |

## Kümmern (offene Punkte)

- [ ] **Enforce HTTPS** in GitHub Pages Settings aktivieren (DNS-Check muss grün sein)
- [ ] **Google Search Console** einrichten (Domain `milab-engineering.ch`, DNS-Verifikation bei Hostpoint) → Indexierung der Startseite beantragen
- [ ] Evtl. `Türknauf.jpg` → `tuerknauf.jpg` umbenennen (Umlaute in URLs meiden)
- [ ] Portfolio: alle Fotos auf max. ~1200px Breite skalieren (Ladezeit)
- [ ] Später evtl. kleine Datenschutzerklärung, falls Formulare/Tracking dazukommen

## Ordnerstruktur (wo was liegt)

```
milab-website\
├── _config.yml          → Firmen-Daten (Mail, Tel, Adresse, Titel)
├── _includes\           → Bausteine: head, nav, footer, Sektionen
├── _layouts\            → Seiten-Grundgerüst
├── _sass\_base.scss     → Theme-Styles (variablen OBEN, eigene Regeln UNTEN)
├── img\                 → Bilder (header.jpg, favicon.png, portfolio\)
└── CNAME                → Domain (nicht anfassen!)
```

## Depot & URLs

- Repo: https://github.com/milabEng/milab-website
- Live: https://milab-engineering.ch
- Build-Status: Repo → Tab **Actions** (grün = gut)
- Pages-Settings: Repo → Settings → Pages
