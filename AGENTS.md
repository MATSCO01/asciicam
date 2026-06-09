# Sintesi — Alfoton Webcam

## Obiettivo
Pagina HTML singola che attiva la webcam e trasforma il video in un effetto alfoton (fotomosaico) usando lettere al posto dei pixel. Funziona senza server.

## Decisioni prese

| Domanda | Scelta |
|---|---|
| Tempo reale o foto singola? | **Video in tempo reale** |
| Colore delle lettere? | **Bianco e nero** (scala di grigi) |
| Risoluzione? | **Media** (120 colonne) |
| Tipo di lettere? | **Mappatura luminosità** — lettere piene (M, W, @) per zone scure, lettere vuote (., spazio) per zone chiare |

## Come funziona
1. Webcam → video nascosto
2. Ogni frame viene ridotto a una griglia 120×N
3. Per ogni "pixel" si calcola la luminosità e si sceglie un carattere in base alla densità
4. I caratteri vengono renderizzati in un elemento `<pre>` con font monospace
5. La dimensione del font si adatta automaticamente alla finestra

## Utilizzo
- **Firefox** consigliato (Chrome blocca la webcam da `file://`)
- Cliccare **"Avvia"**
- Il file si trova in `index.html`

## Stack
- HTML + CSS + JS vanilla
- `getUserMedia` per la webcam
- Canvas per il downsampling
- `<pre>` per il rendering ASCII
