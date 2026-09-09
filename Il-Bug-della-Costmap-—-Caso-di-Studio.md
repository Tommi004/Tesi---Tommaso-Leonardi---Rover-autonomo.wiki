# Il Bug della Costmap — Caso di Studio

Durante lo sviluppo, la costmap di Nav2 (sia locale che globale) risultava sempre completamente vuota, nonostante il rover si muovesse regolarmente e il LiDAR fosse attivo. Il rover collideva fisicamente con gli ostacoli anziché pianificare un percorso alternativo. Questa pagina documenta il processo di debugging, utile come esempio di metodo oltre che come riferimento tecnico.

## Sintomo iniziale

- Il ciclo di aggiornamento della costmap girava regolarmente (nessun errore visibile)
- Il footprint del robot veniva pubblicato correttamente
- Ma `/local_costmap/costmap` e `/global_costmap/costmap` restituivano sempre array di soli zeri

## Cause identificate (tre, indipendenti)

### 1. Self-hit del LiDAR sul proprio corpo

Il LiDAR, montato in basso e vicino al bordo del telaio, rilevava le ruote e il caster come falsi ostacoli fissi, distorcendo la lettura in RViz2 e introducendo rumore nei dati grezzi.

**Diagnosi**: confronto di più scan a distanze diverse dal rover — alcuni gruppi di valori restavano costanti indipendentemente dalla posizione, segno di un oggetto solidale col rover stesso.

**Soluzione**: `laser_filters`/`LaserScanBoxFilter`, applicato tra il topic grezzo (`/scan_raw`) e quello finale (`/scan`), che azzera i settori angolari corrispondenti al proprio corpo.

### 2. `origin_z` e `z_voxels` del `voxel_layer` fuori range

**Soluzione**: `origin_z: -0.4`, mantenendo `z_voxels: 16` (limite hardcoded della libreria `nav2_voxel_grid`, che supporta al massimo 16 livelli verticali per colonna).

### 3. `mark_threshold` con semantica opposta all'intuizione

Analizzando il codice sorgente di `nav2_voxel_grid` (`voxel_grid.hpp`):

```cpp
inline bool bitsBelowThreshold(unsigned int n, unsigned int bit_threshold) {
  unsigned int bit_count;
  for (bit_count = 0; n; ) {
    ++bit_count;
    if (bit_count > bit_threshold) return false;
    n &= n - 1;
  }
  return true;
}
// markVoxelInMap ritorna: !bitsBelowThreshold(marked_bits, marked_threshold)
```
Una colonna viene marcata sulla costmap 2D solo se il numero di livelli z marcati è **strettamente maggiore** di `mark_threshold`. Con un LiDAR 2D puro (un solo livello z marcato per colonna), il valore `mark_threshold: 1` impedisce sempre la marcatura — serve il default `mark_threshold: 0`.

Un'ulteriore causa analoga, scoperta successivamente per `global_costmap`: `min_obstacle_height`/`max_obstacle_height` a **livello di layer** (non solo dentro il blocco `scan:` della sorgente) mancavano sia per `voxel_layer` che per `obstacle_layer`, con default di classe (`0.0`/`2.0`) che scartava ogni punto sotto lo zero — praticamente tutti i punti del LiDAR montato in basso.

## Metodo di verifica

Il processo di isolamento ha incluso:
- Pubblicazione di scan sintetici (tramite nodo Python dedicato) per eliminare variabili come TF reale, timing, rumore del sensore
- Ispezione diretta della griglia voxel grezza (`/local_costmap/voxel_grid`) per distinguere se il problema fosse nel marking o nella proiezione verso la costmap 2D finale
- Lettura del codice sorgente ufficiale (`navigation2` su GitHub)

## Verifica finale

Dopo le tre correzioni, un test sintetico con un "muro" di ostacoli a 360° ha prodotto correttamente celle marcate nella costmap (`Valore massimo: 100`). Il test end-to-end con `NavigateToPose` ha confermato il rover deviare attorno a un ostacolo reale invece di collidere.

Vedi [[Risultati e Verifica]] per i test end-to-end completi.