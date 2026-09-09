# Wiki — Simulazione Rover Planetario Autonomo

Documentazione tecnica del progetto di tesi. Per una panoramica rapida, vedere il [README](https://github.com/Tommi004/Tesi---Tommaso-Leonardi---Rover-autonomo).

## Indice

- [[Architettura del Sistema]]
- [[Il Bug della Costmap — Caso di Studio]]
- [[Risultati e Verifica]]

## Panoramica del progetto

Il sistema simula un rover planetario autonomo capace di:
1. Navigare evitando ostacoli tramite percezione LiDAR e Nav2
2. Raggiungere in sequenza una lista di waypoint
3. Eseguire una scansione dell'area (foto a 360° + nuvola di punti 3D) ad ogni tappa

Sviluppato in ROS 2 Jazzy / Gazebo Harmonic, organizzato in tre package: `descrizione_rover`, `configurazione_nav2`, `nodo_missione`.