# Hinweise für die Arbeit an diesem Projekt

Statische Website für MedAT-Mentoring, gehostet auf GitHub Pages unter
`medathunter.at`. Kein Build, kein Framework: Die HTML-Dateien im
Wurzelverzeichnis **sind** die Website.

Diese Datei beschreibt Entscheidungen, die man dem Code nicht ansieht.
Mehrere davon sehen nach Fehlern aus und sind keine.

## Testen

Es gibt keine Testsuite. Geprüft wird im Browser:

```bash
python3 -m http.server 8099     # im Wurzelverzeichnis
```

Dann die Seiten unter `http://localhost:8099/<name>.html` öffnen.
Chromium liegt unter `/opt/pw-browsers/chromium-*/chrome-linux64/chrome`
und lässt sich mit Playwright ansteuern (`npm install playwright`,
`executablePath` setzen — die mitgelieferte Browserversion passt nicht
immer zur installierten Playwright-Version).

Jede Änderung mindestens bei **1280 px und 390 px** ansehen und auf
JS- und Konsolenfehler prüfen. Am Handy ist schon mehrfach etwas
übergelaufen, was am Rechner gut aussah.

**`/impressum` ohne `.html` gibt lokal 404.** Das ist kein Fehler:
GitHub Pages liefert die Kurzform aus, der lokale Testserver nicht.

## Fallstricke

### Preise stehen an genau einer Stelle

`PAKETE` in `index.html` ist die einzige Wahrheitsquelle. Stundensätze,
Monatsbeträge und die Prozentangabe auf dem Buddy-Reiter werden daraus
berechnet.

`ersparnisProzent()` nimmt den größten Abstand zwischen Einzel- und
Buddy-Satz. Wer einen Preis woanders fest einträgt, bringt diese Zahl
zum Lügen — genau das war schon einmal der Fall ("bis 35% günstiger"
bei tatsächlich 27%).

### Die Passwortschranke ist Absicht

`#tor` in `index.html` verdeckt die Startseite. Sie ist **per CSS**
sichtbar, nicht per Skript: Sonst blitzt der Inhalt beim Laden auf, und
wer JavaScript abschaltet, käme ohne Wort durch.

Das Wort steht nicht im Quelltext, nur seine SHA-256-Prüfsumme.

Das ist **kein Schutz**, sondern ein Vorhang: Der Seiteninhalt wird
mitgeladen und lässt sich mit den Entwicklerwerkzeugen lesen. Auf einem
statischen Hoster gibt es niemanden, der ein Passwort prüfen könnte.

### noindex ja, robots.txt nein

`impressum.html`, `datenschutz.html`, `danke.html` und `widerruf.html`
tragen `<meta name="robots" content="noindex, follow">` und stehen
nicht in der Sitemap.

Sie sind **bewusst nicht** in `robots.txt` gesperrt: Wer das Crawlen
verbietet, verhindert, dass die Suchmaschine das `noindex` überhaupt
liest — die Seite kann dann trotzdem als nackter Treffer erscheinen.
Die beiden Werkzeuge schließen einander aus.

In `robots.txt` gesperrt sind `kff-trainingstest.pdf` und
`/kff-quelle/`. Beim PDF geht es nicht anders, weil sich dort kein
Meta-Tag setzen lässt — und wäre es auffindbar, bekäme man den Test
ohne Newsletter-Anmeldung. `/kff-quelle/` enthält die Lösungen.

### Die Widerrufsbelehrung ist amtlicher Wortlaut

Der Block `.belehrung` in `widerruf.html` steht so in Anhang I Teil A
FAGG. **Nicht umformulieren, nicht kürzen, nicht auf "du" umstellen.**
Die Rechtssicherheit hängt daran, dass es das unveränderte Muster ist.
Der Rest der Seite duzt, die Belehrung siezt — das ist kein Versehen.

Die Belehrung nennt bewusst **keine Telefonnummer**, obwohl § 4 Abs. 1
Z 2 FAGG eine verlangt. Das ist eine Entscheidung des Betreibers, kein
Versehen — keine erfinden.

### Formular-Ziele nicht anfassen

`index.html` postet an zwei fremde Dienste:

- Newsletter → Brevo (`*.sibforms.com`), in einen versteckten Rahmen.
  Bewusst **kein** `preventDefault()`: Ein `fetch()` wäre fremder
  Herkunft und könnte die Antwort nicht lesen.
- Kontaktformular → Formspree.

Beide Adressen sind lang und sehen nach Müll aus. Sie sind es nicht.

### Schriften liegen lokal

`fonts/` enthält selbst gehostete woff2-Dateien mit `unicode-range`.
Keine Google-Fonts-Einbindung ergänzen — die Datenschutzerklärung sagt
ausdrücklich, dass keine Skripte oder Schriften von fremden Servern
geladen werden.

### Jahreszahl und Countdown rechnen selbst

`<span class="jahr">2026</span>` wird per Skript auf das laufende Jahr
gesetzt. Die 2026 ist der Rückfall ohne JavaScript, kein vergessener
Wert.

`MEDAT` in `index.html` hält den Testtermin (2. Juli 2027). Der
Countdown schweigt von selbst, sobald der Termin vorbei ist.

### google49c9c0b375ff6f72.html nicht löschen

Nachweis für die Google Search Console. Sieht nach Müll aus, ist der
Schlüssel zum Konto.

## KFF-Trainingstest

`kff-quelle/` erzeugt `kff-trainingstest.pdf`. Reihenfolge:

```bash
cd kff-quelle
node pruefen.js && node bauen.js && node rendern.js
```

`pruefen.js` ist eine Selbstkontrolle und bricht ab, wenn eine Aufgabe
mehrdeutig ist oder die Zeitangaben nicht zur Summe der Untertests
passen. Beides ist schon vorgekommen.

## intern/

Vorlagen für den Geschäftsablauf, nicht Teil der Website. In
`robots.txt` gesperrt.

`buchungsbestaetigung.md` ist die E-Mail, die nach einer Zusage
rausgeht. Sie enthält die Widerrufsbelehrung im Volltext und die zwei
Erklärungen nach § 10 FAGG, die der Kunde aktiv bestätigen muss. Beides
nicht kürzen: Die Belehrung muss den Kunden auf einem dauerhaften
Datenträger erreichen, ein Link genügt dafür nicht.

Sie hat zwei Fassungen des Einstiegs. Ein Grossteil der Zielgruppe ist
noch nicht 18 und damit nur beschränkt geschäftsfähig — bei diesen geht
die Mail an einen Erziehungsberechtigten, nicht an den Schüler.

## Offene Punkte

- KFF-Test inhaltlich korrekturlesen
- Passwortschranke entfernen, wenn die Seite öffentlich werden soll
