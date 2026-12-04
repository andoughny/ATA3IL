# Pit Assistant – ein Akkreditierungsagent für Konzertfotograf:innen

*Übung 1 · Human-Centered AI – AI Tools · WS 2026/27 · Anthony*

---

## 1 · Problem und Zielgruppe

**Das Problem:** Wer Konzerte fotografieren will, braucht für jede Show eine Akkreditierung (Fotopass). Der Weg dorthin ist mühsam und läuft jedes Mal gleich ab:

1. Herausfinden, wo und wann eine Band spielt, und ob überhaupt eine interessante Show ansteht
2. Prüfen, ob man an diesem Tag Zeit hat
3. Herausfinden, wer die Show veranstaltet (Veranstalter, Promoter, PR-Agentur …)
4. Den richtigen Pressekontakt finden, oft versteckt, oft veraltet
5. Eine passende Anfrage schreiben (mit Medium, Portfolio und Daten)
6. Daran denken, nachzufassen oder sich zu melden, *sobald das Anfragefenster öffnet*

Das Wissen dazu steckt verteilt in Mails, Notizen, Browser-Tabs und im Kopf. Dass Eike Schmale von Starkult die PR für Casey, Health und Spiritbox macht oder Oktober Promotion für Orthodox zuständig ist, weiß man irgendwann. Aufgeschrieben ist es nirgends. Gute Shows gehen verloren, weil man sie nicht mitbekommt oder die Frist verpasst.

**Zielgruppe:** Konzert- und Musikfotograf:innen, freiberuflich oder für Magazine, Blogs und Online-Medien. Dazu kommen Musikjournalist:innen, die Presseplätze anfragen. Ausgangspunkt ist meine eigene Praxis: Ich fotografiere Konzerte in Wien, München und Umgebung, vor allem Hardcore und Metal (Knocked Loose, Boundaries, Casey, Orthodox). Ich will Pit Assistant danach selbst im Alltag nutzen.

---

## 2 · Funktionsweise

### Agent, nicht App
Eine App wartet, bis ich etwas tue. Pit Assistant **arbeitet von sich aus**, **plant seine Schritte selbst** und **lernt aus Ergebnissen**. Die Oberfläche ist nur die Übergabestelle: Dort berichtet der Agent, und dort entscheide ich.

**Im Hintergrund, ohne dass ich frage (täglicher Durchlauf):**

| Auslöser | Was Pit Assistant tut |
|---|---|
| Täglich | Prüft neue Tourdaten und die Programme von Propeller, Barracuda und Dreamhouse. Passende Shows legt er als **Vorschlag** mit Begründung in meine Timeline („Neue Tour, du hast Boundaries 2025 angefragt“). |
| Anfragefenster öffnet | Bereitet den Entwurf vor und holt die Show nach vorne |
| Keine Antwort nach X Tagen | Schlägt Nachfassen vor |
| Antwort in Gmail | Erkennt Zu- oder Absage und legt mir die Statusänderung und neue Kontaktdaten zur Bestätigung vor |

**Der häufigste Fall: Announcement auf Instagram**

> **Ich:** ziehe einen Screenshot des Tourposters in den Chat: „Gerade auf Insta gesehen“
> **Pit Assistant:** „Poster gelesen, 18 Termine. 3 davon in deiner Region: Fr 06.03. München (frei), So 08.03. Wien (belegt), Di 10.03. Linz (knapp). Welche soll ich auf die Liste setzen?“

Genauso funktioniert Text aus der Caption oder eine Kurzeingabe wie „Knocked Loose 6.3. Zenith“.

**Auf Zuruf (Beispiel):**

> **Ich:** „Knocked Loose“
> **Pit Assistant:** „3 Shows in deiner Region: Fr 06.03. Zenith München (frei), So 08.03. Gasometer Wien (belegt: Projektpräsentation), Di 10.03. Posthof Linz (frei, Rückfahrt knapp). Welche?“
> **Ich:** „1“
> **Pit Assistant:** „Anfragen sind meist ab 6 Wochen vorher möglich. Ich erinnere dich am 23.01. und lege den Entwurf dann bereit.“

> **Ich:** Klick auf „Entwurf ansehen“ bei *Casey, Szene Wien, 30.01.*
> **Pit Assistant:** „Kontakt laut deinem Kontaktbuch: Eike Schmale, Starkult. Er hat dir für Health zugesagt. Der Entwurf liegt in deinen Gmail-Entwürfen, es fehlen noch 3 Referenzbilder.“

### Werkzeuge und Datenquellen

| Tool | Was es tut | Quelle |
|---|---|---|
| `read_announcement` | **Hauptweg:** Termine aus Screenshot, Text oder Kurzeingabe lesen | Bild- und Texterkennung des Sprachmodells, keine fremde Schnittstelle |
| `find_shows` | Kommende Shows einer Band in meiner Region | Ticketmaster Discovery API, Bandsintown-Benachrichtigungen in Gmail |
| `watch_promoters` | Neue Shows im Programm meiner Veranstalter | Programmseiten von Propeller, Barracuda, Dreamhouse |
| `suggest_shows` | Passende Konzerte vorschlagen | Meine Timeline-Historie, ähnliche Bands (Last.fm), Hörverhalten (Spotify / Last.fm) |
| `check_calendar` | Verfügbarkeit prüfen, Erinnerungen eintragen | Google Calendar |
| `lookup_contact` / `web_search_contact` | Zuerst Kontaktbuch, dann Websuche mit Quelle | Eigene Datenbank, Websuche |
| `draft_email` | Kurze Anfrage im passenden Ton | LLM, Kontakt-Notizen, mein Profil |
| `save_draft` / `read_replies` | Entwurf in Gmail ablegen, Antworten erkennen | Gmail (Entwürfe, Lesezugriff), **niemals Senden** |

**Zu Bandsintown:** Die API braucht eine persönliche App-ID, die Bandsintown nur auf Antrag vergibt. Offiziell ist sie für Artists und Leute gedacht, die für sie arbeiten. Scraping verbieten die Nutzungsbedingungen. Stattdessen folge ich meinen Bands in der Bandsintown-App, und Pit Assistant liest die Benachrichtigungsmails in meinem Gmail. Der Hauptweg bleibt aber die Erfassung per Screenshot oder Text, weil Announcements meist auf Instagram kommen. So hängt der Kern von keiner fremden Schnittstelle ab.

---

## 3 · Das Besondere: warum kein generischer Chatbot

- **Proaktiv:** Pit Assistant findet Shows, bevor ich danach suche, und merkt, wenn etwas zu tun ist.
- **Eigene Tools und echte Datenquellen:** Tourdaten, Veranstalter-Programme, Kalender und Gmail. Er ruft sie mehrstufig auf, statt eine einzelne Antwort zu geben.
- **Kontaktgedächtnis (Kernfeature):** Kontakte pro **Band, Veranstalter, Promoter/PR und Venue**, verknüpft. Zum Beispiel *Casey · Health · Spiritbox → Starkult → Eike Schmale* oder *Orthodox → Oktober Promotion*. Dazu kommen Quelle, Historie, Notizen und der Ton der Mails. Das Wissen wächst mit jeder Anfrage.
- **Zuschnitt auf die Aufgabe:** Überblick, Timeline und Kalender mit klarem Status neben dem Gespräch, statt nur ein Chatverlauf.

---

## 4 · Mensch und Agent: wer entscheidet was?

Leitprinzip: **Pit Assistant schlägt vor, ich entscheide. Alles, was nach außen geht oder Daten dauerhaft ändert, bestätige ich.**

| Entscheidung | Agent | Mensch |
|---|:---:|:---:|
| Shows finden, Vorschläge machen, Kalender abgleichen | ✅ selbstständig | |
| Vorschlag auf die Liste übernehmen | schlägt vor (mit Grund) | ✅ hinzufügen / nein |
| Kontakt aus dem Kontaktbuch verwenden | ✅ selbstständig (mit Quelle) | kann korrigieren |
| **Neuen** Kontakt speichern | schlägt vor | ✅ bestätigt |
| Mail-Entwurf schreiben und als Entwurf ablegen | ✅ selbstständig | überarbeitet |
| **Mail abschicken** | ❌ nie | ✅ immer |
| Erinnerung eintragen | berechnet Datum | ✅ bestätigt |
| Status ändern (Antwort erkannt) | schlägt vor | ✅ bestätigt |

**Warum so:** Die Anfrage geht in meinem Namen an echte Menschen in der Branche, meine Reputation hängt daran. Transparenz schafft Vertrauen: Jeder Vorschlag nennt seinen Grund, jeder Kontakt seine Herkunft.

---

## 5 · UI/UX-Entwurf: Arbeitsfläche links, Agent rechts

Muster: **Workspace mit Agent-Seitenleiste**, wie bei Copilot, Notion AI oder Cursor. Links stehen die strukturierten Daten, rechts das Gespräch. Beides ist immer sichtbar. Desktop first, komplett per Tastatur bedienbar.

**Links: Arbeitsfläche**
1. **Überblick** als vier Kacheln: *Stehen an · Bestätigt · Noch anfragen · Vorschläge*. Jede Kachel ist zugleich Filter.
2. **Timeline oder Kalender** per Umschalter.
   - Die Timeline listet alle Shows chronologisch.
   - Der Kalender zeigt Shows *und* meine Google-Calendar-Termine, damit Konflikte sofort sichtbar sind.
3. **Status als farbige Pill** mit Form und Wort, damit auch farbenblind-tauglich:
   ◌ Vorschlag (violett) · ○ Nicht angefragt (grau) · ◐ Angefragt (gelb) · ● Bestätigt (grün) · ⊘ Abgelehnt (rot) · ● Fotografiert (blau)
4. **Vorschläge** als eigene Spalte, jeweils mit Begründung und „Hinzufügen / Nein“.
5. **Show-Detail**: Kontakt mit Begründung, Verlauf, Entwurf, „Fehlt noch“ und „Als Entwurf ablegen (wird nicht gesendet)“.

**Rechts: Pit Assistant**
6. **Meldet sich von selbst**, z. B. mit dem Morgen-Briefing oder „Antwort erkannt“ als Karte mit Original-Zitat. Die vorgeschlagene Statusänderung bestätige ich mit „Übernehmen“ oder „Stimmt nicht“.
7. **Zeigt seine Schritte und Quellen**, während er arbeitet („✓ Tourdaten: Ticketmaster, Barracuda“). Solange er arbeitet, wird der Senden-Button zum Stopp-Button.
8. **Kennt den Kontext.** Ist eine Show offen, bezieht sich der Chat auf sie („Erwähn, dass ich Casey 2025 schon fotografiert hab“).
9. **Eingabe als Pill** wie bei anderen Agenten, mit Vorschlags-Chips statt leerem Feld.

### Nielsens 10 Heuristiken, konkret
| # | Heuristik | Umsetzung in Pit Assistant |
|---|---|---|
| 1 | Sichtbarkeit des Systemstatus | Überblick-Kacheln, Status-Pills, „aktiv · 07:00“, sichtbare Schritte und Quellen |
| 2 | Übereinstimmung mit der realen Welt | Sprache der Szene: Fotopass, Anfragefenster, Fotoliste, Jänner |
| 3 | Kontrolle und Freiheit | „Stimmt nicht“, Stopp, Nein bei Vorschlägen, nichts wird gesendet |
| 4 | Konsistenz und Standards | Agent-Seitenleiste und Eingabe-Pill wie bei anderen Agenten |
| 5 | Fehlervermeidung | Kalenderkonflikte vor der Wahl, „Fehlt noch“ vor dem Ablegen |
| 6 | Erkennen statt Erinnern | Kontakt, Historie und Begründung im Kontext, Vorschlags-Chips |
| 7 | Flexibilität und Effizienz | Tasten 1–3, natürliche Sprache, Arbeit im Hintergrund |
| 8 | Ästhetik und Minimalismus | Höchstens eine Aktion pro Show, nur zwei Ansichten |
| 9 | Fehler erkennen und beheben | „Stimmt nicht“, Kontakt ändern, unsichere Quellen gekennzeichnet |
| 10 | Hilfe und Dokumentation | Beispiele im Eingabefeld, „Was kannst du?“ jederzeit fragbar |

Ergänzend gelten Prinzipien speziell für KI-Systeme:
- **Microsoft Guidelines for Human-AI Interaction** (Amershi et al., CHI 2019): erklären, warum; effizient ablehnen und korrigieren; aus Verhalten lernen; globale Kontrollen.
- **Agent-UX-Praxis:** Nicht alles braucht eine Freigabe, aber alles, was passiert, muss sichtbar sein. Freigaben gibt es nur dort, wo es Folgen hat, sonst entsteht „Approval Theater“.

**Designsystem:** Dark Mode, Inter Tight in dünnen Schnitten, Primärfarbe #52ae32 für Aktionen. Buttons und Eingabe sind voll gerundet, die Status-Pills farbig.

→ Wireframes: siehe Präsentation (`slides/`). User Stories: siehe `user-stories.md`.

### User Stories (Kurzfassung)
*Als Konzertfotograf:in möchte ich …*
- **Must:** Show per Screenshot, Text oder Kurzeingabe hinzufügen · eine Band eintippen und Shows sehen · Verfügbarkeit sofort sehen · mit einem Tastendruck wählen · den Kontakt samt Quelle sehen · einen Entwurf bekommen, den ich selbst sende · dass bestätigte Kontakte gespeichert werden · Überblick und Timeline/Kalender mit klarem Status
- **Should:** passende Konzerte vorgeschlagen bekommen · Morgen-Briefing per Mail · ⌘K-Befehlsleiste · für später merken und erinnert werden · Antworten in Gmail erkannt bekommen · Nachfass-Vorschläge · Kontakte in normaler Sprache korrigieren
- **Could:** Fristwarnungen · Fotoregeln und Setlists · Kontaktbuch aus dem Mailverlauf · Kartenansicht

---

## Ausblick: technische Umsetzung (Gesamtprojekt)

- **Agent:** LLM mit Tool Use, dazu ein täglicher Hintergrund-Job für Vorschläge, Fenster, Nachfassen und Antworten
- **Daten:** SQLite für Kontaktbuch, Timeline und Vorschlags-Feedback
- **Anbindungen:** Google Calendar API, Gmail API (Entwürfe und Lesen), Ticketmaster Discovery API, Last.fm und Spotify API, Veranstalter-Seiten
- **Frontend:** Web-App in TypeScript
- **Mail und Kalender:** alles über Google (Gmail + Google Calendar), ein Login.
