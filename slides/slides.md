---
theme: default
title: Pit Assistant
info: |
  Übung 1 · Human-Centered AI – AI Tools · FH OÖ · WS 2026/27
colorSchema: dark
fonts:
  sans: Inter Tight
  weights: '200,300,400,500'
  italic: false
transition: fade
layout: none
---

<div class="cover">
  <h1 class="cover-title">Pit Assistant</h1>
  <p class="lead">Ein Agent, der für Konzertfotograf:innen Akkreditierungen vorbereitet. Die Anfrage sende ich selbst.</p>
  <p class="who">Anthony · Human-Centered Computing</p>
</div>

<style>
.cover { height: 552px; padding: 0 72px; display: flex; flex-direction: column; justify-content: center; }
.cover-title { font-size: 104px !important; font-weight: 200 !important; letter-spacing: -0.05em !important; line-height: .95 !important; margin-left: -6px !important; }
.who { margin-top: 56px !important; font-size: 13px; color: var(--text-3); font-weight: 400; }
</style>

<!--
Kurz vorstellen: Ich fotografiere selbst Konzerte. Pit Assistant löst ein Problem, das ich jede Woche habe.
-->

---

# Das Problem

<p class="sub">Für jede Akkreditierung recherchiere ich dieselben Dinge von vorn. Das betrifft Konzertfotograf:innen und Musikjournalist:innen, die viele Shows im Jahr anfragen.</p>

<div class="rows">
  <div><span>01</span>Wo spielt die Band, und habe ich an dem Tag Zeit?</div>
  <div><span>02</span>Wer veranstaltet: Promoter, Venue oder PR-Agentur?</div>
  <div><span>03</span>Wer ist der richtige Kontakt, und stimmt er noch?</div>
  <div><span>04</span>Was schreibe ich: Medium, Portfolio, Ton?</div>
  <div><span>05</span>Wann frage ich an, und wann fasse ich nach?</div>
</div>

<!--
Zielgruppe: freie Konzertfotograf:innen und solche, die für Magazine, Blogs und Online-Medien arbeiten (sekundär: Musikjournalist:innen).
Das Wissen ist über Mails, Tabs und Notizen verstreut. Shows gehen verloren, weil Fristen verstreichen.
-->

---

# Was Pit Assistant macht

<div class="three">
  <div><div class="t">Shows finden</div><p>Schlägt Konzerte vor: neue Touren, Programme meiner Veranstalter, ähnliche Bands. Jeder Vorschlag hat eine Begründung.</p></div>
  <div><div class="t">Kontakte merken</div><p>Speichert Kontakte pro Band, Venue und Veranstalter. Jede Anfrage erweitert das Kontaktbuch.</p></div>
  <div><div class="t">Anfragen vorbereiten</div><p>Sucht Kontakte, schreibt Entwürfe, erinnert an Anfragefenster und meldet sich, wenn keine Antwort kommt.</p></div>
</div>

<style>
.three { display: grid; grid-template-columns: repeat(3, 1fr); gap: 40px; margin-top: 72px; }
.three .t { font-size: 15px; font-weight: 500; margin-bottom: 8px; }
.three p { font-size: 14px; line-height: 1.55; color: var(--text-2); font-weight: 400; }
</style>

<!--
Der Unterschied zu einem generischen Chatbot: eigene Tools, echte Datenquellen (Tourdaten, Veranstalter-Programme, Kalender, Gmail, Kontaktbuch), ein mehrstufiger Ablauf, proaktives Arbeiten und eine Oberfläche, die nur für diese Aufgabe gemacht ist.
-->

---

# Ablauf einer Anfrage

<div class="flow">
  <div class="line" />
  <div class="st me"><i /><b>Show erfassen</b><span>Screenshot, Text oder Vorschlag annehmen</span></div>
  <div class="st"><i /><b>Termine lesen</b><span>Region filtern, Kalender abgleichen</span></div>
  <div class="st me"><i /><b>Show wählen</b><span>per Klick oder Taste</span></div>
  <div class="st"><i /><b>Kontakt finden</b><span>erst Kontaktbuch, dann Web</span></div>
  <div class="st"><i /><b>Entwurf schreiben</b><span>kurz, im Ton früherer Mails</span></div>
  <div class="st me"><i /><b>Prüfen und senden</b><span>in Gmail</span></div>
</div>

<p class="legend"><span class="dot g" />ich &nbsp;&nbsp;&nbsp; <span class="dot o" />Pit Assistant</p>

<style>
.flow { position: relative; display: grid; grid-template-columns: repeat(6, 1fr); margin-top: 88px; }
.flow .line { position: absolute; top: 6px; left: 6px; right: 0; height: 1px; background: var(--line); }
.st { position: relative; display: flex; flex-direction: column; gap: 6px; padding-right: 16px; }
.st i { width: 13px; height: 13px; border-radius: 50%; border: 1.5px solid var(--text-3); background: var(--bg); margin-bottom: 16px; box-sizing: border-box; }
.st.me i { background: var(--primary); border-color: var(--primary); }
.st b { font-size: 15px; font-weight: 500; }
.st.me b { color: var(--primary); }
.st span { font-size: 13px; color: var(--text-2); font-weight: 400; line-height: 1.4; }
.legend { margin-top: 72px !important; font-size: 13px; color: var(--text-3); font-weight: 400; }
.dot { display: inline-block; width: 9px; height: 9px; border-radius: 50%; margin-right: 6px; vertical-align: 0; box-sizing: border-box; }
.dot.g { background: var(--primary); }
.dot.o { border: 1.5px solid var(--text-3); }
</style>

<!--
Danach: Status verfolgen, nach einigen Tagen ohne Antwort Nachfassen vorschlagen.
Liegt eine Show noch zu weit in der Zukunft, setzt Pit Assistant eine Erinnerung im eigenen Kalender.
-->

---

# Kontaktgedächtnis

<div class="chains">
  <div class="chain">Casey · Health · Spiritbox<span class="arr">→</span>Starkult<span class="arr">→</span><span class="green">Eike Schmale</span></div>
  <div class="chain">Orthodox<span class="arr">→</span><span class="green">Oktober Promotion</span></div>
  <div class="chain">Veranstalter: Propeller · Barracuda · Dreamhouse</div>
</div>

<p class="lead" style="margin-top:32px !important;font-size:17px">Zu jedem Kontakt speichert Pit Assistant die Quelle, frühere Anfragen und den Ton der letzten Mails. Gespeichert wird nur, was ich bestätige.</p>

<style>
.chains { margin-top: 40px; border-top: 1px solid var(--line); }
.chain { display: flex; align-items: baseline; gap: 10px; padding: 14px 0; border-bottom: 1px solid var(--line); font-size: 20px; font-weight: 300; }
.chain .arr { color: var(--text-3); margin: 0 14px; }
</style>

<!--
Korrekturen gehen in normaler Sprache: „Für Orthodox ist jetzt jemand anderer bei Oktober Promotion zuständig.“
Bei einer neuen Anfrage schaut Pit Assistant zuerst im Kontaktbuch nach und sucht erst danach im Web, dann mit Quellenangabe.
-->

---

# Wer entscheidet was

<div class="cols">
  <div>
    <div class="ch">Pit Assistant macht selbst</div>
    <p>Passende Shows finden</p><p>Kalender abgleichen</p><p>Kontakt recherchieren</p><p>Mail entwerfen</p><p>Antworten in Gmail erkennen</p>
  </div>
  <div>
    <div class="ch green">Ich entscheide</div>
    <p>Ob ein Vorschlag auf meine Liste kommt</p><p>Ob ein neuer Kontakt gespeichert wird</p><p>Ob sich ein Status ändert</p><p>Was in der Mail steht</p><p>Ob und wann gesendet wird</p>
  </div>
</div>

<style>
.cols { display: grid; grid-template-columns: 1fr 1fr; gap: 64px; margin-top: 40px; }
.ch { font-size: 15px; font-weight: 500; color: var(--text); padding-bottom: 10px; border-bottom: 1px solid var(--line); }
.ch.green { color: var(--primary); }
.cols p { font-size: 17px; padding: 9px 0; border-bottom: 1px solid var(--line); }
</style>

<!--
Die Anfrage geht in meinem Namen an Menschen aus der Branche. Deshalb sendet Pit Assistant nie selbst.
Bei jedem Kontakt ist sichtbar, woher er stammt.
-->

---

# Was im Hintergrund passiert

<div class="loop">
  <div><span class="when">Täglich</span>Neue Touren und die Programme von Propeller, Barracuda und Dreamhouse prüfen. Passende Shows als Vorschlag mit Begründung.</div>
  <div><span class="when">Anfragefenster offen</span>Entwurf vorbereiten und die Show in der Liste nach oben setzen.</div>
  <div><span class="when">Keine Antwort</span>Nach ein paar Tagen Nachfassen vorschlagen.</div>
  <div><span class="when">Antwort da</span>Zusage in Gmail erkennen und die Statusänderung zur Bestätigung vorlegen.</div>
</div>

<style>
.loop { margin-top: 40px; border-top: 1px solid var(--line); }
.loop > div { display: grid; grid-template-columns: 190px 1fr; padding: 14px 0; border-bottom: 1px solid var(--line); font-size: 16px; font-weight: 300; line-height: 1.45; }
.loop .when { font-size: 15px; color: var(--primary); font-weight: 400; }
</style>

<!--
Unterschied zu einer App: Eine App wartet, bis ich etwas tue. Pit Assistant läuft einmal täglich im Hintergrund, wählt selbst Werkzeuge und Quellen und meldet sich, wenn etwas zu tun ist.
Alles, was nach außen geht oder Daten dauerhaft ändert, wartet auf meine Bestätigung.
-->

---

# Datenquellen

<div class="int">
  <div><span class="k">Kalender</span>Google Calendar<span class="dim">Verfügbarkeit prüfen, Erinnerungen eintragen</span></div>
  <div><span class="k">Mail</span>Gmail<span class="dim">Entwürfe ablegen, Zusagen erkennen, nie senden</span></div>
  <div><span class="k">Shows</span>Screenshot, Text, Kurzeingabe<span class="dim">Hauptweg: Announcement von Instagram</span></div>
  <div><span class="k">Zusätzlich</span>Ticketmaster, Bandsintown-Mails<span class="dim">für Vorschläge</span></div>
  <div><span class="k">Veranstalter</span>Propeller, Barracuda, Dreamhouse<span class="dim">Programmseiten auf neue Shows prüfen</span></div>
  <div><span class="k">Musik</span>Last.fm, Spotify<span class="dim">ähnliche Bands, Hörverhalten</span></div>
  <div><span class="k">Kontakte</span>Eigenes Kontaktbuch<span class="dim">Bands, Venues, Veranstalter, PR, Verlauf</span></div>
</div>

<style>
.int { margin-top: 40px; border-top: 1px solid var(--line); }
.int > div { display: grid; grid-template-columns: 130px 1fr 1.2fr; align-items: baseline; padding: 10px 0; border-bottom: 1px solid var(--line); font-size: 16px; font-weight: 300; }
.int .k { font-size: 14px; color: var(--text-3); font-weight: 400; }
.int .dim { font-size: 13px; font-weight: 400; }
</style>

<!--
Hauptweg ist die manuelle Erfassung per Screenshot, Text oder Kurzeingabe, weil Announcements meist auf Instagram kommen. Sie hängt von keiner fremden Schnittstelle ab.
Bandsintown: Die API braucht eine App-ID auf Antrag und ist für Artists gedacht, Scraping ist verboten. Stattdessen liest Pit Assistant die Bandsintown-Benachrichtigungen in meinem Gmail. Ticketmaster liefert zusätzliche Vorschläge.
Technik: LLM mit Tool Use, Hintergrund-Job einmal täglich, SQLite für Kontaktbuch und Timeline, Web-App in TypeScript.
-->

---

# Nielsens Heuristiken im Entwurf

<div class="heur">
  <div><span class="n">1</span><b>Status sichtbar</b><span>Überblick-Kacheln, farbiger Status je Show, Agent zeigt Schritte und Quellen</span></div>
  <div><span class="n">2</span><b>Sprache der Nutzer:innen</b><span>Fotopass, Anfragefenster, Fotoliste, Jänner</span></div>
  <div><span class="n">3</span><b>Kontrolle und Freiheit</b><span>„Stimmt nicht“, Stopp, Vorschläge ablehnen, nichts wird gesendet</span></div>
  <div><span class="n">4</span><b>Konsistenz</b><span>Chat-Seitenleiste und Eingabefeld wie bei anderen Agenten</span></div>
  <div><span class="n">5</span><b>Fehler vermeiden</b><span>Kalenderkonflikte vor der Wahl, „Fehlt noch“ vor dem Ablegen</span></div>
  <div><span class="n">6</span><b>Erkennen statt erinnern</b><span>Kontakt, Verlauf und Begründung im Kontext, Antwort-Chips</span></div>
  <div><span class="n">7</span><b>Effizienz</b><span>Tasten 1–3, normale Sprache, Arbeit im Hintergrund</span></div>
  <div><span class="n">8</span><b>Minimalismus</b><span>höchstens eine Aktion pro Show, zwei Ansichten</span></div>
  <div><span class="n">9</span><b>Fehler beheben</b><span>„Stimmt nicht“, Kontakt ändern, unsichere Quellen gekennzeichnet</span></div>
  <div><span class="n">10</span><b>Hilfe</b><span>Beispiele im Eingabefeld, „Was kannst du?“ jederzeit fragbar</span></div>
</div>

<style>
.heur { margin-top: 28px; display: grid; grid-template-columns: 1fr 1fr; column-gap: 48px; border-top: 1px solid var(--line); }
.heur > div { display: grid; grid-template-columns: 28px 1fr; grid-template-rows: auto auto; padding: 9px 0; border-bottom: 1px solid var(--line); }
.heur .n { grid-row: span 2; color: var(--primary); font-size: 13px; font-weight: 400; padding-top: 2px; }
.heur b { font-size: 14px; font-weight: 500; }
.heur span:not(.n) { font-size: 12.5px; color: var(--text-2); font-weight: 400; line-height: 1.4; }
</style>

<!--
Ergänzend zu Nielsen:
– Microsoft Guidelines for Human-AI Interaction (Amershi et al., CHI 2019): erklären, warum etwas vorgeschlagen wird; einfach ablehnen und korrigieren; aus dem Verhalten lernen.
– Freigaben nur dort, wo es Folgen hat (Senden, Status, neue Kontakte). Alles andere ist im Verlauf sichtbar, braucht aber keine Bestätigung.
-->

---
class: wfslide
---

## Startansicht: Arbeitsfläche und Chat

<p class="legend"><b>1</b> Überblick als Filter &nbsp;·&nbsp; <b>2</b> Timeline / Kalender &nbsp;·&nbsp; <b>3</b> Status in Farbe, Form, Wort &nbsp;·&nbsp; <b>4</b> Vorschläge mit Grund &nbsp;·&nbsp; <b>5</b> Morgen-Briefing &nbsp;·&nbsp; <b>6</b> Eingabefeld</p>

<WfWork />

<!--
Aufbau wie bei Copilot, Notion AI oder Cursor: links die strukturierten Daten, rechts der Chat. Beides ist immer sichtbar.
Die Kacheln (stehen an, bestätigt, noch anfragen, Vorschläge) filtern die Timeline.
Status: Vorschlag → Nicht angefragt → Angefragt → Bestätigt / Abgelehnt → Fotografiert.
Statusänderungen und Kalendereinträge legt Pit Assistant als Karte zur Bestätigung vor.
-->

---
class: wfslide
---

## Show per Screenshot erfassen

<p class="legend"><b>1</b> Shows und eigene Termine &nbsp;·&nbsp; <b>2</b> Konflikte sichtbar &nbsp;·&nbsp; <b>3</b> Tourposter von Instagram &nbsp;·&nbsp; <b>4</b> gelesene Termine &nbsp;·&nbsp; <b>5</b> Stopp</p>

<WfCal />

<!--
Der Kalender zeigt Shows als Status-Pills und Termine aus Google Calendar grau, so sind Konflikte sofort erkennbar.
Der häufigste Fall: Ich sehe ein Tour-Announcement auf Instagram und ziehe den Screenshot in den Chat. Pit Assistant liest die Termine, filtert auf meine Region, gleicht den Kalender ab und fragt, was auf die Liste soll.
Text aus der Caption oder eine Kurzeingabe wie „Knocked Loose 6.3. Zenith“ funktionieren genauso.
Solange Pit Assistant arbeitet, wird der Senden-Button zum Stopp-Button.
-->

---
class: wfslide
---

## Anfrage vorbereiten

<p class="legend"><b>1</b> Status &nbsp;·&nbsp; <b>2</b> Kontakt mit Begründung &nbsp;·&nbsp; <b>3</b> was noch fehlt &nbsp;·&nbsp; <b>4</b> Button sagt, was passiert &nbsp;·&nbsp; <b>5</b> Chat kennt die Show</p>

<WfDetail />

<!--
Die Detailansicht ersetzt links die Timeline, der Chat bleibt rechts. Den Entwurf kann ich im Chat ändern lassen.
Der Entwurf landet in Gmail und wird nicht gesendet.
-->

---
layout: none
---

<div class="end">
  <h1 class="end-title">Danke</h1>
  <p class="who">Pit Assistant · Anthony</p>
</div>

<style>
.end { height: 552px; padding: 0 72px; display: flex; flex-direction: column; justify-content: center; }
.end-title { font-size: 72px !important; font-weight: 200 !important; letter-spacing: -0.04em !important; line-height: 1 !important; }
.end .who { margin-top: 40px; font-size: 13px; color: var(--text-3); font-weight: 400; }
</style>

---

# User Stories

<div class="stories">
  <div>
    <div class="ch green">Must (MVP)</div>
    <p>… eine Show per Screenshot, Text oder Kurzeingabe hinzufügen</p>
    <p>… alle Shows in einer Timeline mit klarem Status sehen</p>
    <p>… sofort sehen, ob ich laut Kalender kann</p>
    <p>… eine Show mit einem Tastendruck wählen</p>
    <p>… den Pressekontakt samt Quelle sehen</p>
    <p>… einen kurzen Entwurf bekommen, den ich selbst sende</p>
    <p>… dass bestätigte Kontakte gespeichert werden</p>
  </div>
  <div>
    <div class="ch">Should / Could</div>
    <p>… passende Konzerte vorgeschlagen bekommen</p>
    <p>… ein Morgen-Briefing per Mail bekommen</p>
    <p>… Shows für später merken und rechtzeitig erinnert werden</p>
    <p>… dass Antworten in Gmail erkannt werden</p>
    <p>… einen Vorschlag zum Nachfassen bekommen</p>
    <p>… Kontakte in normaler Sprache korrigieren</p>
    <p class="faint">… mein Kontaktbuch aus dem Mailverlauf befüllen</p>
    <p class="faint">… Shows auf einer Karte sehen</p>
  </div>
</div>

<style>
.stories { display: grid; grid-template-columns: 1fr 1fr; gap: 56px; margin-top: 36px; }
.stories .ch { font-size: 15px; font-weight: 500; color: var(--text); padding-bottom: 8px; border-bottom: 1px solid var(--line); }
.stories .ch.green { color: var(--primary); }
.stories p { font-size: 14px; font-weight: 400; color: var(--text-2); padding: 8px 0; border-bottom: 1px solid var(--line); }
.stories p.faint { color: var(--text-3); }
</style>

<!--
Alle Stories im Format „Als Konzertfotograf:in möchte ich …, damit …“. Die vollständige Fassung steht in user-stories.md.
Tools des Agenten (Ausblick): read_announcement, find_shows, check_calendar, lookup_contact, web_search_contact, draft_email, create_reminder.
-->
