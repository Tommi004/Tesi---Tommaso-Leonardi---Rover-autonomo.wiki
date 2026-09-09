# Architettura del Sistema

Il sistema è organizzato in tre package ROS 2, ciascuno con una responsabilità delimitata.

## `descrizione_rover`

Contiene il modello del rover (URDF/Xacro), il mondo Gazebo e la configurazione dei sensori.

- **URDF**: telaio, ruote, caster, LiDAR (2D, 360°, `laser_filters` per rimuovere il self-hit sulle ruote), camera RGB
- **Mondo Gazebo**: 4 ostacoli principali, 50 rocce sparse, terreno piano con texture color marziano
- **Bridge**: `ros_gz_bridge` per `cmd_vel`, `odom`, `clock`, `scan_raw`, camera, TF
- **Filtro self-hit**: `laser_filters`/`LaserScanBoxFilter`, elimina i falsi ostacoli dovuti a ruote e caster nel campo visivo del LiDAR

## `configurazione_nav2`

Contiene l'intero stack di navigazione Nav2: `planner_server`, `controller_server`, `behavior_server`, `bt_navigator`, `lifecycle_manager`, costmap locale (`voxel_layer`) e globale (`obstacle_layer`).

Vedi [[Il Bug della Costmap — Caso di Studio]] per la cronologia della risoluzione dei problemi di configurazione che inizialmente impedivano il marking degli ostacoli.

## `nodo_missione`

Nodo Python (`navigatore_missione`) che:
1. Invia una sequenza di waypoint al server `NavigateToPose`, uno alla volta
2. Ad ogni arrivo, esegue una rotazione di scansione a 360° (velocità angolare costante)
3. Durante la rotazione, scatta una fotografia ogni 90° (4 immagini totali) tramite `cv_bridge`
4. Accumula i punti del LiDAR (trasformati in coordinate globali via TF) in una nuvola di punti 3D, filtrata per escludere il rumore di fondo oltre i 6m
5. Salva foto (`.png`) e nuvola di punti (`.pcd`) in `~/rover_ws/scansioni/`
