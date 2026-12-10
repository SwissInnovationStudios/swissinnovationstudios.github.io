# swissinnovationstudios.github.io — Briefing für Claude Code

> Startseite von Swiss Innovation Studios auf GitHub Pages (`https://swissinnovationstudios.github.io/`).
> **Sie ist Gabriels Auftritt nach aussen: das Portfolio und Exposé aller Apps, der Einstieg für alle,
> die Swiss Innovation Studios kennenlernen.** Darum zählt hier die Gestaltung so viel wie der Inhalt.
> Daneben liefert die Seite die Dateien, die Google-Dienste an der Wurzel der Domain suchen. Ein
> Entwickler (Gabriel); Gespräch, Seitentexte und Commits auf Deutsch, die README bleibt englisch.

## ⚠️ Alles hier ist öffentlich

Das Repo ist öffentlich, und wegen `.nojekyll` liefert GitHub Pages **jede Datei unverändert aus**, auch
diese (`…/CLAUDE.md`). Darum nichts Internes hineinschreiben: keine Konten oder Mailadressen, keine
Kennzahlen, keine Stände von Prüfungen und Freigaben, keine unfertigen Pläne. Das gehört in die Roadmaps
der Apps (z. B. Lilyword WEB-6, MON-7).

## Ziel: ein Portfolio, kein Linkverzeichnis

- **Jede App hat einen richtigen Auftritt:** Icon, Bildschirmfotos, ein, zwei Sätze, die Lust machen,
  Plattformen, Sprachen und Links (Website, Stores, direkt spielen). Lieber wenige Apps gross zeigen
  als alle gleich klein.
- **Swiss Innovation Studios vorstellen:** wer dahintersteht und wofür die Apps stehen. Nur Aussagen,
  die für alle Apps stimmen; neue Aussagen zur Haltung mit Gabriel abstimmen.
- **Gestaltung mit eigener Handschrift:** modern, ruhig, hochwertig, nicht nach Baukasten. Hell und
  dunkel, auf Handy, Tablet und grossem Bildschirm gleich gut, schnell geladen, barrierefrei (Kontrast
  mindestens 4.5:1, Tastatur, Screenreader, reduzierte Bewegung).
- **Grössere Änderungen an der Gestaltung:** zuerst Richtungen mit Empfehlung vorlegen, dann bauen;
  Gabriel sieht den Entwurf im Browser. Nichts geht live, bevor er ihn abgenommen hat.

## Aufbau der Startseite

- `index.html` (Deutsch, `/`) und `en/index.html` (Englisch, `/en/`): gleicher Aufbau, gemeinsames
  `css/site.css`, gegenseitige `hreflang`-Verweise. **Jede inhaltliche Änderung in beiden Sprachen.**
- Reihenfolge: Auftakt mit den App-Symbolen, Verzeichnis, Kapitel **Spiele** (Teide, Lilyword,
  Truth Dare Sip) gross im Wechsel links/rechts, Kapitel **Werkzeuge** (OnlyTime,
  Priorisierungs-Assistent) als Paar, **Studio** (Porträt, Leitsatz, drei Grundsätze, Kontakt), Fuss
  mit Impressum und den Datenschutzerklärungen der Apps.
- Gestaltung «Katalog»: Papier `#F4F1E8`, Tinte `#22292E`, Akzent Schweizer Rot `#C51312` aus dem
  Logo; dunkel `#15191C`, `#ECE7DB`, Akzent `#F0675C` (helleres Rot für genug Kontrast). Jede App steht
  auf einer «Bühne» in ihren eigenen Farben. Schriften Fraunces
  (Titel) und Instrument Sans (Text) in `fonts/`, verkleinert auf Latein und die genutzten Achsen,
  Lizenzen `fonts/OFL-*.txt`.
- Kein JavaScript. Bewegung nur per CSS und nur ohne `prefers-reduced-motion`; das Einblenden beim
  Scrollen nur, wo der Browser `animation-timeline` kann (sonst ist alles sofort sichtbar).
- Bilder in `img/`, Namen `<app>-<motiv>-<breite>.<avif|webp>`, je AVIF und WebP in zwei Breiten, per
  `<picture>` mit `srcset` eingebunden. Lilyword und OnlyTime haben helle und dunkle Bildschirmfotos, die
  mit dem Farbschema wechseln. `img/og-image.jpg` und `og-image-en.jpg` (1200×630) sind die Vorschau beim
  Teilen.
- **Logo** aus Gabriels Brand-Kit, unverändert übernommen (nie nachzeichnen oder umfärben):
  `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` und `img/sis-symbol.svg` (rotes Quadrat mit
  weissem Kreuz, im Kopf), `img/sis-logo.svg` (gestapelt, transparent mit ausgestanztem Kreuz, im Fuss,
  in hell und dunkel ohne Hintergrund), `img/sis-logo.png` (Logo für die strukturierten Daten). Beim
  Logo-SVG ist nur die `viewBox` enger gefasst.
- Studio-Teil: Gabriel nur mit Vornamen, ohne Titel und Arbeitgeber.
- Bildschirmfotos aus den laufenden Apps mit neutralen Beispieldaten. Der eingebaute Demo-Generator von
  OnlyTime nennt Ladenketten, darum nicht für Bilder hier verwenden.
- Kommt eine App in einen weiteren Store oder ändert sich eine Plattform, auf beiden Startseiten
  nachtragen (Fakten-Liste und Knöpfe).

## Die Apps

| App | Auf dieser Domain | Quelle (lokal, neben diesem Ordner) | Grafiken |
|---|---|---|---|
| **Teide** — Papierflieger-Gleitspiel über den Kanarischen Inseln | `/teide/` Website, `/teide-game/` Spiel (`noindex`) | `../paper-glider` (Website aus `website/`) | `branding/` (App-Symbol), `website/assets/` (Icon, `og-image.jpg`, `screens/`, Archipel, Flieger) |
| **Lilyword** — Wortspiel für den Tisch | `/lilyword/` Website, `/lilyword-game/` Spiel (`noindex`) | `../Wortbluete` (Website aus `website/`) | `branding/` (Icon, Logo 5:1, Feature-Grafik); Bildschirmfotos aus dem Web-Spiel |
| **Truth Dare Sip** — Partyspiel, **ab 18** | `/truth-dare-sip/` Website | `../Truth-Dare-Sip` (Website aus `website/`) | `assets/` (App-Symbol, `screenshots/`, `backgrounds/`), `website/public/assets/` (Tablet-Mockup) |
| **OnlyTime** — rechnet Ausgaben in Arbeitszeit um | `/only-time/` (die Web-App selbst) | `../Only-Time` | `src/assets/AppLogo_OnlyTime.svg`; Bildschirmfotos aus der laufenden App |
| **Priorisierungs-Assistent** — nachvollziehbare Prioritäten im Team, in Gebrauch | `/priorisierungs-assistent/` (`noindex`) | kein lokaler Quellordner; Quelle ist das Repo `SwissInnovationStudios/priorisierungs-assistent` selbst | `assets/` in jenem Repo, Bildschirmfotos aus der laufenden App, Geräte-Mockups von Gabriel |

Texte für die Kurzbeschreibungen: Store-Texte (`release-notes/store-listing.json` in Teide und Lilyword),
die Startseiten der App-Websites, README bzw. CLAUDE.md der Apps. Store-Links stehen in den
App-Websites (z. B. Truth Dare Sip in `website/src/pages/HomePage.tsx`).

Die App-Repos werden per GitHub Action aus den Quellordnern befüllt, nie von Hand. Was an der Wurzel der
Domain liegen muss (`robots.txt`, Sitemap, `ads.txt`, `.well-known/`), liegt hier, nie in einem App-Repo.
**Neue App** = Auftritt auf beiden Startseiten (Deutsch und Englisch), Zeile in dieser Tabelle,
Einträge in `sitemap.xml`.

## Nie löschen oder umbenennen

| Datei | Wer sie liest | Wofür |
|---|---|---|
| `app-ads.txt` | AdMob | Werbung in den Apps (gilt für alle Apps desselben Publishers) |
| `ads.txt` | AdSense | Werbung in den Web-Spielen |
| Meta-Tag `google-adsense-account` in `index.html` | AdSense | Bestätigung der Website |
| `googlef8b821adee809ea5.html` | Search Console | Eigentum der Property `https://swissinnovationstudios.github.io/` |
| `robots.txt` | alle Crawler | sperrt nichts, zeigt nur auf die Sitemap; die einzige `robots.txt`, die für die ganze Domain zählt |
| `sitemap.xml` | Search Console | öffentliche Seiten aller Apps |
| `.nojekyll` | GitHub Pages | Dateien unverändert ausliefern, auch Punkt-Ordner wie `.well-known/` |

Fehlt eine davon, merkt man es nicht sofort: AdMob bzw. AdSense drosseln still die Auslieferung, die
Property verliert ihren Eigentümer.

## Suche

- **In der Suche:** die Startseite (`/` und `/en/`) und die App-Websites (Schaufenster mit
  Store-Links). **Nicht:** Seiten mit `noindex` (die Web-Spiele von Teide und Lilyword, der
  Priorisierungs-Assistent). Sie fehlen in der Sitemap; verlinken darf die Startseite sie trotzdem.
- **Seite aus der Suche nehmen:** `noindex` in die Seite und aus der Sitemap streichen, **nicht**
  zusätzlich in `robots.txt` sperren, sonst sieht Google das `noindex` nie.
- Beide Startseiten haben `<title>`, `<meta name="description">`, `<link rel="canonical">`,
  `hreflang`, Open-Graph-Bild und Favicon; bei Änderungen beide pflegen.

## Regeln für die Startseite

- **Schweizer Schreibweise** (ss statt ß), Anführungszeichen «». Englisch britisch.
- **Nichts von Dritten laden:** keine Skripte, CDNs, Web-Fonts von fremden Servern, Analyse-Dienste
  oder eingebetteten Inhalte. Die Seite setzt keine Cookies und hat darum keine eigene
  Datenschutzerklärung; die Fusszeile verlinkt die der Apps. Wer das ändert, braucht zuerst eine
  Datenschutzerklärung für die Startseite. Schriften nur als eigene Dateien hier, mit Lizenz im Repo.
- **Statisch:** HTML und CSS, kein Build. Braucht die Gestaltung doch JavaScript oder einen Build,
  zuerst Gabriel fragen (Optionen mit Empfehlung).
- Keine fremden Marken, keine Bezüge zu Vorbildern der Spiele, auch nicht in Bildschirmfotos.
  Store-Links als Textknöpfe; offizielle Store-Abzeichen nur nach den Vorgaben von Apple bzw. Google
  und erst, wenn die App im Store ist.
- **Truth Dare Sip ist ab 18:** so kennzeichnen (Zeichen «18+» und Hinweis), nicht an erster Stelle.

## Prüfen und ausliefern

- Kein Build. Zum Ansehen im Ordner `python -m http.server 8000` starten und `http://localhost:8000/`
  öffnen (die Sprachlinks zeigen auf Ordner). Auf Handy-Breite, Tablet und breitem Fenster prüfen,
  hell und dunkel, beide Sprachen.
- Nur Branch `main`. **Ein Push auf `main` ist nach etwa einer Minute live** — es gibt keinen
  `test`-Branch, darum vor dem Push lokal prüfen und Gabriel zeigen.
- Nach dem Push online prüfen (`curl -sI https://swissinnovationstudios.github.io/<datei>`: Status 200,
  neuer Inhalt).
- Pushen nur, wenn Gabriel es will.

## Commits

- Subject auf Deutsch im bestehenden Stil (`feat: …`, `fix: …`, `docs: …`), Body mit dem **Warum**,
  Co-Author-Zeile laut Systemvorgabe.
- Pfade einzeln stagen (nie `git add -A`), kein `--amend` nach dem Push, kein `--no-verify`.
- Doku-Check vor jedem Commit: Ändert sich eine Aussage in `README.md` oder hier, im selben Commit
  nachziehen. Führt eine App-Roadmap das Thema, dort den Stand nachtragen (im App-Repo).

## Wie Gabriel arbeitet

- Deutsch, knapp, visuelles Feedback: Er beurteilt Entwürfe im Browser.
- **Ein ansprechendes Design ist ihm hier besonders wichtig**, die Seite steht für ihn und seine Apps.
- Will Entscheidungen mit Empfehlung (Optionen + Empfehlung, nicht offen fragen).
- Schätzt eine Warnung, wenn ein Schritt ein externes Konto oder Wartezeit braucht. Alle Dienste laufen
  über das Konto der Firma, nie über ein privates.
- Keine Secret-Dateien lesen oder anlegen, auch nicht in den Quellordnern der Apps (`.env`, Keystores,
  Dienstkonto-JSON).

## Später, bei Bedarf

- `.well-known/apple-app-site-association` und `.well-known/assetlinks.json`, falls eine App Universal
  Links bzw. App Links bekommt (QR-Code öffnet die App statt des Browsers).
