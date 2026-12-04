<script setup lang="ts">
const rows = [
  { d: 'Sa 07.11.', band: 'Knocked Loose', venue: 'Arena Wien', st: 'fotografiert', stl: 'Fotografiert', past: true },
  { d: 'Fr 04.12.', band: 'Orthodox', venue: 'Arena Wien · Oktober Promotion', st: 'angefragt', stl: 'Angefragt', act: 'Zusage prüfen' },
  { d: 'Fr 11.12.', band: 'Health', venue: 'Flex Wien · Starkult', st: 'bestaetigt', stl: 'Bestätigt' },
  { d: 'Mi 16.12.', band: 'Spiritbox', venue: 'Stadthalle Wien', st: 'abgelehnt', stl: 'Abgelehnt' },
  { d: 'Sa 30.01.', band: 'Casey', venue: 'Szene Wien · Propeller', st: 'offen', stl: 'Nicht angefragt', act: 'Entwurf ansehen' },
  { d: 'Fr 06.03.', band: 'Knocked Loose', venue: 'Zenith München', st: 'offen', stl: 'Nicht angefragt', note: 'ab 23.01.' },
]
</script>

<template>
  <WfShell>
    <div class="ws">
      <div class="ws-main">
        <WfStats />
        <div class="bar2">
          <div class="seg"><span class="on">Timeline</span><span>Kalender</span></div>
          <span class="wf-meta">Alle · Wien, München, Linz</span>
        </div>
        <div class="split">
          <div>
            <div class="col-h"><span>Meine Shows</span><span>chronologisch</span></div>
            <div v-for="r in rows" :key="r.band + r.d" class="trow" :class="{ past: r.past }">
              <span class="d">{{ r.d }}</span>
              <span class="who"><b>{{ r.band }}</b><span>{{ r.venue }}</span></span>
              <span class="pill sm" :class="r.st"><i />{{ r.stl }}</span>
              <span style="justify-self:end;min-width:120px;text-align:right">
                <span v-if="r.act" class="btn pri">{{ r.act }}</span>
                <span v-else-if="r.note" class="wf-meta">{{ r.note }}</span>
              </span>
            </div>
          </div>
          <div>
            <div class="col-h"><span>Vorschläge</span><span>2 neu</span></div>
            <div class="sugg">
              <b>Boundaries</b>
              <span class="m">Fr 22.01. · Backstage München</span>
              <span class="why">Warum: du hast Boundaries 2025 angefragt</span>
              <div class="acts"><span class="btn pri">Hinzufügen</span><span class="btn">Nein</span></div>
            </div>
            <div class="sugg">
              <b>Spiritbox</b>
              <span class="m">So 14.03. · Gasometer Wien</span>
              <span class="why">Warum: neu im Programm von Barracuda</span>
              <div class="acts"><span class="btn pri">Hinzufügen</span><span class="btn">Nein</span></div>
            </div>
          </div>
        </div>
      </div>

      <aside class="chat">
        <div class="chat-h"><span>Pit Assistant</span><span class="agent-line" style="font-size:12px"><span class="pulse" />aktiv · 07:00</span></div>
        <div class="msgs">
          <div class="msg">Guten Morgen, Anthony. <span class="s2">Ich habe 14 Quellen geprüft und 2 Vorschläge gefunden. Außerdem kam eine Antwort:</span></div>
          <div class="card">
            <b style="font-weight:500">Oktober Promotion · Orthodox</b>
            <q>Passt, du stehst auf der Fotoliste. First 3 songs, kein Blitz. Pass ab 19:00 an der Abendkassa.</q>
            <div class="chg"><span class="pill sm angefragt"><i />Angefragt</span>→<span class="pill sm bestaetigt"><i />Bestätigt</span></div>
            <span class="s2" style="font-size:12px;color:var(--text-2)">+ Abholung 04.12., 19:00 in den Kalender</span>
            <div class="acts"><span class="btn pri">Übernehmen</span><span class="btn">Stimmt nicht</span></div>
          </div>
        </div>
        <div class="chips"><span class="chip">Was steht diese Woche an?</span><span class="chip">Neue Band anfragen</span></div>
        <div class="composer"><span class="ph">Nachricht an Pit Assistant …</span><span class="send">↑</span></div>
      </aside>
    </div>

    <span class="ann" style="top:62px;left:8px">1</span>
    <span class="ann" style="top:142px;left:8px">2</span>
    <span class="ann" style="top:192px;left:8px">3</span>
    <span class="ann" style="top:142px;left:612px">4</span>
    <span class="ann" style="top:100px;left:885px">5</span>
    <span class="ann" style="top:500px;left:885px">6</span>
  </WfShell>
</template>
