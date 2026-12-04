# Pit Assistant – User Stories

Persona: Konzertfotograf:in (z. B. Anthony), freiberuflich oder für ein Medium. Viele Shows pro Monat in Wien, München und Umgebung, Schwerpunkt Hardcore/Metal (Knocked Loose, Boundaries, Casey, Orthodox), wenig Zeit für Organisation.
Format: *Als Konzertfotograf:in möchte ich …, damit …*. Priorität nach MoSCoW.

## Must (MVP)

| # | Story | Akzeptanzkriterium |
|---|---|---|
| 1 | … eine Show per **Screenshot** (z. B. Tourposter von Instagram), eingefügtem Text oder Kurzeingabe („Knocked Loose 6.3. Zenith“) hinzufügen, **damit** ich ein Announcement in Sekunden erfassen kann. | Pit Assistant liest alle Termine aus dem Bild, filtert auf meine Region, gleicht den Kalender ab und fragt, welche auf die Liste sollen. Funktioniert ohne fremde Schnittstelle. |
| 1b | … einen Bandnamen eintippen und bekannte Shows in meiner Region sehen, **damit** ich nicht mehrere Seiten durchsuchen muss. | Ergebnisse aus Ticketmaster und bereits erfassten Announcements, mit Quelle. |
| 2 | … bei jeder Show sofort sehen, ob ich laut Kalender kann, **damit** ich nicht selbst abgleichen muss. | Jede Show zeigt frei / belegt (mit Terminname) / knapp, unterscheidbar per Form *und* Farbe. |
| 3 | … eine Show mit einem Klick oder Tastendruck wählen, **damit** die Entscheidung schnell bei mir bleibt. | Tasten 1–n und Enter funktionieren, ohne Maus. |
| 4 | … den passenden Pressekontakt samt Quelle sehen, **damit** ich ihm vertrauen oder ihn korrigieren kann. | Kontakt zeigt Herkunft (Kontaktbuch / Web), Datum der Bestätigung und frühere Anfragen. |
| 5 | … einen fertigen, kurzen Mail-Entwurf bekommen, den ich prüfe und selbst absende, **damit** nichts ungeprüft in meinem Namen rausgeht. | Entwurf enthält Medium, Portfolio und Daten und landet in meinen Gmail-Entwürfen. Pit Assistant hat keine Sendefunktion. |
| 6 | … dass bestätigte Kontakte pro Band, Venue und Veranstalter gespeichert werden, **damit** ich sie nie wieder suchen muss. | Bei der nächsten Anfrage zu Casey, Health oder Spiritbox wird Eike Schmale (Starkult) ohne Websuche vorgeschlagen. |
| 7 | … einen Überblick (wie viele stehen an, sind bestätigt, noch anzufragen, Vorschläge) und alle Shows als Timeline oder Kalender sehen, **damit** ich auf einen Blick weiß, wo ich stehe. | Die Kacheln filtern die Ansicht. Der Status ist eine farbige Pill mit Form und Wort: Vorschlag · Nicht angefragt · Angefragt · Bestätigt · Abgelehnt · Fotografiert. Der Kalender zeigt auch eigene Termine. |
| 7b | … neben der Arbeitsfläche jederzeit mit Pit Assistant chatten können, **damit** ich nicht zwischen Ansichten wechseln muss. | Der Chat ist dauerhaft rechts sichtbar und kennt die gerade geöffnete Show. |

## Should

| # | Story | Akzeptanzkriterium |
|---|---|---|
| 8 | … passende Konzerte vorgeschlagen bekommen und mit einem Klick hinzufügen oder ablehnen, **damit** ich keine Show verpasse, die mich interessiert. | Vorschläge stammen aus: Bands, die ich schon fotografiert oder angefragt habe, Bandsintown-Benachrichtigungen in meinem Gmail, Ticketmaster, Programmen von Propeller, Barracuda und Dreamhouse, ähnlichen Bands (Last.fm) und meinem Hörverhalten (Spotify/Last.fm). Jeder Vorschlag nennt seinen Grund. Ein „Nein“ fließt in künftige Vorschläge ein. |
| 9 | … eine Show „für später“ merken und zur richtigen Zeit erinnert werden, **damit** ich Anfragefenster in Monaten nicht verpasse. | Pit Assistant schlägt ein Erinnerungsdatum mit Begründung vor. Nach Bestätigung steht ein Eintrag im eigenen Kalender. |
| 10 | … dass Antworten in meinem Gmail erkannt werden, **damit** der Status ohne Abtippen stimmt. | Eine Zusage-Mail führt zum Vorschlag „Status → Bestätigt?“. Erst nach meiner Bestätigung wird er geändert. |
| 11 | … einen Nachfass-Vorschlag bekommen, wenn keine Antwort kommt, **damit** keine Show verloren geht. | Nach X Tagen ohne Antwort zeigt die Show in der Timeline die Aktion „Nachfassen“. |
| 12a | … jeden Morgen ein kurzes Briefing per Mail bekommen, **damit** ich Pit Assistant nicht öffnen muss, um zu wissen, was ansteht. | Mail an mich selbst: neue Vorschläge, erkannte Antworten, was heute zu tun ist. |
| 12b | … mit ⌘K schnell Aktionen ausführen, **damit** ich ohne Maus und ohne Chat schnell bin. | ⌘K öffnet eine Befehlsleiste: Show hinzufügen, zu Show springen, Ansicht wechseln. |
| 12 | … Kontakte in normaler Sprache korrigieren, **damit** Pflege kein Extra-Aufwand ist. | „Bei Oktober Promotion ist jetzt jemand anderer für Orthodox zuständig“ aktualisiert den Kontakt nach Rückfrage. |

## Could

| # | Story |
|---|---|
| 13 | … vor knappen Akkreditierungsfristen gewarnt werden. |
| 13a | … mein Kontaktbuch einmalig aus meinem bisherigen Mailverlauf mit Promotern befüllen lassen, um nicht bei null zu starten. |
| 13b | … meine Shows auf einer Karte sehen, um Touren über Wien, München und Linz zu planen. |
| 14 | … Fotoregeln („first 3 songs, no flash“) und frühere Setlists zur Show sehen, um mich vorzubereiten. |

## Won't (bewusst nicht)

- Automatisches Senden von Mails
- Eigene Kontaktverwaltungs-Oberfläche im MVP (Kontakte erscheinen dort, wo man sie braucht)
- Eigene Benachrichtigungs-App (Erinnerungen laufen über den vorhandenen Kalender)
