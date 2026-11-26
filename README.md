# TPE 12 : Architecture MPLS L3VPN Multi-Sites

Ce dépôt contient les fichiers de simulation, les configurations Cisco IOS et le rapport technique du projet **12_MPLS_VPN**.

## Contenu du dépôt
* `12_MPLS_VPN.unl` : Fichier de topologie réseau pour **EVE-NG**.
* `config/` : Configurations complètes des 20 routeurs (`P1`–`P5`, `PE1`–`PE5`, `CE1`–`CE10`).
* `topologie.png` : Schéma global de l'architecture réseau.
* `TPE_n°12_MPLS_VPN.pdf` : Rapport détaillé d'implémentation et de tests.

## Architecture technique
* **Backbone MPLS :** 5 routeurs Provider (`P1` à `P5`) et 5 routeurs Provider Edge (`PE1` à `PE5`).
* **Sites Clients :** 10 routeurs Customer Edge (`CE1` à `CE10`).
* **Protocoles :** OSPFv2, LDP (Label Distribution Protocol), MP-BGP (VPNv4) et VRF.
