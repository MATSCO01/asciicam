# Colore e Risoluzione — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Aggiungere colori casuali a ogni carattere e aumentare la risoluzione a 200 colonne.

**Architecture:** Modifica solo `index.html` — CSS per sfondo nero, JS per COLS=200, rendering con `<span>` colorati.

**Tech Stack:** HTML + CSS + JS vanilla

---

### Task 1: Modificare index.html

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Aggiornare stili CSS**

Cambiare lo sfondo del `<pre>` da bianco a nero e rimuovere il `color:#000` forzato:

```css
pre{
  font-family:inherit;
  line-height:1;
  background:#000;
  white-space:pre;
  letter-spacing:0;
  font-kerning:none
}
```

- [ ] **Step 2: Aggiornare COLS a 200**

Cambiare la costante da 120 a 200:

```js
const COLS = 200;
```

- [ ] **Step 3: Modificare la funzione `process` per colori casuali con spans**

Sostituire il loop di rendering. Per ogni carattere:
- Calcolare la luminosità come prima per scegliere il carattere
- Generare un colore RGB casuale
- Avvolgere in `<span style="color: rgb(r,g,b)">`

```js
function process() {
  if (!running) return;
  sampleCtx.drawImage(video, 0, 0, COLS, ROWS);
  const d = sampleCtx.getImageData(0, 0, COLS, ROWS).data;
  let out = '';
  const n = CHARS.length - 1;
  for (let y = 0; y < ROWS; y++) {
    for (let x = 0; x < COLS; x++) {
      const i = (y * COLS + x) << 2;
      const lum = .299 * d[i] + .587 * d[i+1] + .114 * d[i+2];
      const char = CHARS[Math.floor(lum / 255 * n)];
      const r = Math.random() * 256 | 0;
      const g = Math.random() * 256 | 0;
      const b = Math.random() * 256 | 0;
      out += `<span style="color:rgb(${r},${g},${b})">${char}</span>`;
    }
    out += '\n';
  }
  ascii.innerHTML = out;
  requestAnimationFrame(process);
}
```

- [ ] **Step 4: Verificare che non ci siano conflitti**

Controllare che:
- `ascii.textContent = out;` sia stato sostituito con `ascii.innerHTML = out;`
- Non ci siano altri `color: #000` o `background: #fff` residui nel CSS per `pre` o `#container`

- [ ] **Step 5: Test manuale**

Aprire il file con Firefox o un server locale. Verificare:
- Caratteri colorati con colori casuali
- 200 colonne di larghezza
- Sfondo nero
- Luminosità ancora determina la scelta del carattere

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: colored letters and 200 columns"
```
