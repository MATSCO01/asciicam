# Colore e Risoluzione — Alfoton ASCII Webcam

## Richiesta
- Colori casuali per ogni carattere (invece di bianco e nero)
- Maggiore definizione: 200 colonne invece di 120

## Decisioni

| Aspetto | Scelta |
|---|---|
| Colore | RGB completamente casuale per ogni carattere, indipendentemente dal pixel sottostante |
| Sfondo | Nero (`#000`) per far risaltare i colori |
| Carattere | Sempre scelto in base alla luminosità del pixel (stessa mappatura) |
| Colonne | 200 |
| Luci/Ombre | Preservate dalla mappatura caratteri — zone scure usano `@MW%`, zone chiare usano `:. ` |
| Background caratteri | Trasparente (colore singolo, non coppia fg/bg) |

## Rendering
- Ogni carattere avvolto in `<span style="color: rgb(r,g,b)">`
- `pre` usa `background: #000`
- Singola assegnazione `innerHTML` per frame
- Colori rigenerati a ogni frame (casuali, non cache)

## File interessati
- Solo `index.html`
