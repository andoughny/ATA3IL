<template>
  <WfShell>
    <div class="ws">
      <div class="ws-main det">
        <div class="ws-top">
          <span class="wf-meta">← Timeline</span>
          <span class="pill offen"><i />Nicht angefragt</span>
        </div>
        <div>
          <div class="t">Casey</div>
          <div class="dim">Sa 30.01.2027 · Szene Wien · Propeller · <span class="av free"><i />Kalender frei</span></div>
        </div>

        <div class="two">
          <div>
            <div class="col-h"><span>Kontakt</span><span class="link">Ändern</span></div>
            <div class="c-name">Eike Schmale</div>
            <div class="dim sm">Starkult · PR für Casey, Health, Spiritbox</div>
            <div class="why">Warum: aus deinem Kontaktbuch · hat dir für Health zugesagt</div>
            <div class="col-h" style="margin-top:16px"><span>Verlauf</span></div>
            <div class="hist"><span class="pill sm bestaetigt"><i />Health · Flex</span><span class="pill sm fotografiert"><i />Casey · 2025</span></div>
          </div>
          <div>
            <div class="col-h"><span>Entwurf</span><span>bearbeitbar</span></div>
            <div class="mail">
              <div class="subj">Fotopass · Casey · Szene Wien · 30.01.</div>
              <p>Hallo Eike,</p>
              <p>nach Health im Flex würde ich gern auch Casey am 30.01. in der Szene fotografieren, für Galerie plus Konzert-Essay.</p>
              <p>Portfolio: portfolio.link<br>Danke dir und liebe Grüße, Anthony</p>
            </div>
            <div class="missing"><span class="pill sm angefragt"><i />Fehlt noch</span>3 Referenzbilder <span class="link">Auswählen</span></div>
          </div>
        </div>

        <div class="foot">
          <span class="btn pri">Als Entwurf ablegen</span>
          <span class="dim sm">Wird nicht gesendet. Du schickst ihn aus Gmail ab.</span>
        </div>
      </div>

      <aside class="chat">
        <div class="chat-h"><span>Pit Assistant</span><span class="ctx">Kontext: Casey · Szene Wien</span></div>
        <div class="msgs">
          <div class="msg">Der Entwurf ist im Ton deiner letzten Mails an Eike geschrieben: per du, kurz.</div>
          <div class="me-b">Erwähn, dass ich Casey 2025 schon fotografiert hab</div>
          <div class="msg">Satz ergänzt. Die Änderung ist im Entwurf markiert. <span class="s2">Soll ich die 3 besten Bilder von 2025 als Referenz vorschlagen?</span></div>
          <div class="chips"><span class="chip">Ja, vorschlagen</span><span class="chip">Nein, danke</span></div>
        </div>
        <div class="composer"><span class="ph">Entwurf ändern oder fragen …</span><span class="send">↑</span></div>
      </aside>
    </div>

    <span class="ann" style="top:14px;left:712px">1</span>
    <span class="ann" style="top:170px;left:8px">2</span>
    <span class="ann" style="top:372px;left:284px">3</span>
    <span class="ann" style="top:520px;left:8px">4</span>
    <span class="ann" style="top:14px;left:885px">5</span>
  </WfShell>
</template>

<style scoped>
.det { gap: 16px; padding: 22px 32px; }
.t { font-size: 30px; font-weight: 200; letter-spacing: -0.02em; }
.dim { color: var(--text-2); font-size: 13.5px; display: flex; align-items: center; gap: 6px; }
.dim.sm { font-size: 12.5px; }
.two { display: grid; grid-template-columns: 250px 1fr; gap: 28px; flex: 1; }
.c-name { margin-top: 8px; font-size: 16px; }
.why { margin-top: 6px; font-size: 12px; color: var(--text-3); line-height: 1.4; }
.hist { display: flex; flex-direction: column; gap: 6px; margin-top: 8px; align-items: flex-start; }
.mail { margin-top: 8px; font-size: 14px; font-weight: 300; line-height: 1.5; border: 1px solid var(--line); border-radius: 16px; padding: 10px 14px; }
.mail .subj { color: var(--text-2); font-weight: 400; padding-bottom: 5px; margin-bottom: 5px; border-bottom: 1px solid var(--line); }
.mail p { margin: 0 0 4px; }
.missing { display: flex; align-items: center; gap: 8px; margin-top: 8px; font-size: 13px; color: var(--text-2); }
.missing .link { margin-left: auto; font-size: 13px; }
.foot { display: flex; align-items: center; gap: 14px; }
</style>
