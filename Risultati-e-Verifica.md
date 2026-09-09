# Risultati e Verifica

Questa pagina raccoglie i test end-to-end effettuati per validare il sistema completo, in ordine cronologico.

## 1. Evitamento ostacoli — test singolo

Con un target posizionato oltre un ostacolo noto (`ostacolo_blocco_1`, a `(2.0, 0.8)`), il rover ha deviato visibilmente il percorso per aggirarlo, confermato sia dal risultato `SUCCEEDED` dell'azione `NavigateToPose`, sia dall'osservazione diretta in Gazebo/RViz2.

## 2. Missione completa — 4 waypoint

Sequenza di navigazione autonoma su 4 waypoint, ciascuno seguito da una routine di scansione (rotazione 360°, 4 foto, nuvola di punti 3D):

| Waypoint | Coordinate | Esito |
|---|---|---|
| 1 | (-3.0, 1.0) | SUCCEEDED |
| 2 | (1.0, -2.8) | SUCCEEDED |
| 3 | (3.7, -1.8) | SUCCEEDED |
| 4 | (3.5, 1.4) | SUCCEEDED |

Risultato: 4/4 waypoint raggiunti, 16/16 foto salvate, 4/4 nuvole di punti salvate (20 file totali).

## 3. Missione completa in ambiente denso

Stesso test ripetuto dopo l'aggiunta di 50 rocce sparse sulla mappa. Risultato: 4/4 waypoint raggiunti, nessun errore, nessun blocco. Costmap locale con 620 celle marcate al termine della missione, a conferma della percezione attiva anche in condizioni di maggiore affollamento.

## 4. Recovery behaviors

Mai osservati nei test precedenti (il planner trovava sempre un percorso al primo tentativo). Per verificarne il funzionamento, è stato costruito uno scenario artificiale: una "gabbia" di 8 rocce disposte in cerchio attorno a un punto, rendendolo geometricamente irraggiungibile.

Risultato: `number_of_recoveries: 10` nel feedback dell'azione — il `behavior_server` ha tentato ripetutamente le strategie di recupero configurate, senza generare errori o comportamenti pericolosi, prima di essere interrotto manualmente (comportamento atteso per un target reso deliberatamente impossibile).

## Limiti noti

- **LiDAR 2D puro**: la "scansione 3D" è un accumulo di dati 2D nel tempo durante la rotazione, non un'acquisizione volumetrica reale (nessuna variazione di quota nei punti raccolti)
- **Terreno heightmap non renderizzabile**: l'ambiente grafico (WSL2) non supporta lo shader richiesto da Gazebo Harmonic per terreni non piani; il terreno è quindi piano.