<script setup lang="ts">
// December 2026 starts on a Tuesday (Mon-first grid → 1 empty cell)
const ev: Record<number, { t: string; st?: string; busy?: boolean }[]> = {
  4: [{ t: 'Orthodox', st: 'bestaetigt' }],
  9: [{ t: 'Uni · Präsentation', busy: true }],
  11: [{ t: 'Health', st: 'bestaetigt' }],
  16: [{ t: 'Spiritbox', st: 'abgelehnt' }],
  18: [{ t: 'Arbeit bis 20:00', busy: true }],
}
const cells = Array.from({ length: 35 }, (_, i) => i - 0) // index 0 = Mon 30.11.
const dayOf = (i: number) => (i === 0 ? 0 : i)
</script>

<template>
  <WfShell>
    <div class="ws">
      <div class="ws-main">
        <WfStats />
        <div class="bar2">
          <div class="seg"><span>Timeline</span><span class="on">Kalender</span></div>
          <span class="wf-meta">‹ Dezember 2026 ›</span>
        </div>
        <div class="cal">
          <span v-for="w in ['Mo','Di','Mi','Do','Fr','Sa','So']" :key="w" class="wd">{{ w }}</span>
          <div v-for="i in cells" :key="i" class="cell" :class="{ out: i === 0 || i > 31 }">
            <span class="dn">{{ i === 0 ? 30 : i > 31 ? i - 31 : i }}</span>
            <template v-if="i > 0 && i <= 31">
              <span v-for="e in ev[dayOf(i)] || []" :key="e.t" :class="e.busy ? 'evbusy' : 'pill sm ' + e.st"><i v-if="!e.busy" />{{ e.t }}</span>
            </template>
          </div>
        </div>
      </div>

      <aside class="chat">
        <div class="chat-h"><span>Pit Assistant</span><span class="agent-line" style="font-size:12px"><span class="pulse" />liest Poster …</span></div>
        <div class="msgs">
          <div class="att">
            <div class="poster"><span class="pt">KNOCKED LOOSE</span><span class="pl" /><span class="pl" /><span class="pl s" /><span class="pl" /><span class="pl s" /></div>
            <div class="me-b">Gerade auf Insta gesehen</div>
          </div>
          <div class="steps"><span class="ok">✓</span> Poster gelesen <span class="src">18 Termine</span></div>
          <div class="steps"><span class="ok">✓</span> Deine Region <span class="src">3 Termine</span> <span class="ok">✓</span> Kalender</div>
          <div class="msg">3 Shows in deiner Nähe. Welche soll ich auf die Liste setzen?</div>
          <div class="opt3">
            <div class="o on"><span class="n">1</span><span>Fr 06.03. München</span><span class="av free"><i />frei</span></div>
            <div class="o"><span class="n">2</span><span class="strike">So 08.03. Wien</span><span class="av busy"><i />belegt</span></div>
            <div class="o"><span class="n">3</span><span>Di 10.03. Linz</span><span class="av tight"><i />knapp</span></div>
          </div>
          <span class="keys"><span class="kbd">1</span>–<span class="kbd">3</span> wählen · <span class="kbd">↵</span> auf die Liste</span>
        </div>
        <div class="composer"><span class="ph">Antworten oder nachfragen …</span><span class="send stop" /></div>
      </aside>
    </div>

    <span class="ann" style="top:190px;left:8px">1</span>
    <span class="ann" style="top:300px;left:8px">2</span>
    <span class="ann" style="top:56px;left:885px">3</span>
    <span class="ann" style="top:300px;left:885px">4</span>
    <span class="ann" style="top:552px;left:885px">5</span>
  </WfShell>
</template>

<style scoped>
.cal { display: grid; grid-template-columns: repeat(7, 1fr); grid-auto-rows: auto; gap: 4px; flex: 1; }
.wd { font-size: 12px; color: var(--text-3); padding: 0 6px 2px; }
.cell { border: 1px solid var(--line); border-radius: 12px; padding: 5px 6px; min-height: 58px; display: flex; flex-direction: column; gap: 3px; overflow: hidden; }
.cell.out { opacity: .3; }
.dn { font-size: 12px; color: var(--text-2); }
.cell .pill { align-self: flex-start; max-width: 100%; }
.evbusy { font-size: 11px; color: var(--text-3); border-left: 2px solid var(--text-3); padding-left: 5px; line-height: 1.3; }
.steps { font-size: 12.5px; color: var(--text-2); display: flex; gap: 6px; }
.steps .ok { color: var(--primary); }
.steps .src { color: var(--text-3); }
.opt3 { border: 1px solid var(--line); border-radius: 16px; background: var(--bg); overflow: hidden; }
.o { display: grid; grid-template-columns: 20px 1fr auto; align-items: center; gap: 6px; padding: 8px 12px; font-size: 13px; border-bottom: 1px solid var(--line); }
.o:last-child { border-bottom: 0; }
.o .n { color: var(--text-3); font-size: 12px; }
.o.on { background: rgba(82,174,50,.10); }
.o.on .n { color: var(--primary); }
.o .av { font-size: 12px; }
.keys { font-size: 11.5px; color: var(--text-3); }
.att { align-self: flex-end; display: flex; flex-direction: column; align-items: flex-end; gap: 6px; }
.poster { width: 92px; height: 112px; border-radius: 12px; background: linear-gradient(160deg,#2b2b2b,#151515); border: 1px solid #333; padding: 9px 8px; display: flex; flex-direction: column; gap: 5px; }
.pt { font-size: 9px; font-weight: 600; letter-spacing: .06em; color: var(--text); }
.pl { height: 3px; border-radius: 2px; background: #444; width: 100%; }
.pl.s { width: 60%; }
</style>
