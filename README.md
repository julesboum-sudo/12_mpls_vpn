cat << 'EOF' > README.md
# 🌐 Architecture MPLS L3VPN Multi-Sites

![Cisco IOS](https://img.shields.io/badge/Cisco_IOS-15.x-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![EVE-NG](https://img.shields.io/badge/Simulation-EVE--NG-00A86B?style=for-the-badge)
![Protocoles](https://img.shields.io/badge/Core-OSPFv2_%7C_LDP_%7C_MP--BGP-FF6B00?style=for-the-badge)
![Segmentation](https://img.shields.io/badge/VPN-MPLS_L3VPN_%2F_VRF-8A2BE2?style=for-the-badge)

Conception, implémentation et validation d'une infrastructure opérateur **MPLS Layer 3 VPN** à grande échelle sous **EVE-NG**, interconnectant **10 sites clients** (réseaux locaux, commutateurs d'accès, serveurs et postes clients) à travers un cœur de réseau opérateur composé de **20 routeurs Cisco IOS** (`P`, `PE` et `CE`).

---

## 🗺️ Topologie du Réseau

![Schéma de la topologie MPLS VPN](topologie.png)

---

## 🏗️ Architecture & Pile Protocolaire

L'infrastructure repose sur une séparation stricte entre le cœur de réseau opérateur (Backbone) et les réseaux locaux des sites clients :

* **IGP Sous-jacent (Underlay) :** Routage interne assuré par **OSPFv2 (Area 0)** avec annonce des interfaces Loopback (`/32`) pour garantir la joignabilité des sessions LDP et MP-BGP.
* **Commutation de Labels (MPLS) :** Distribution dynamique des labels de transport via **LDP** (*Label Distribution Protocol*) et activation de **CEF** (*Cisco Express Forwarding*) sur l'ensemble du cœur de réseau.
* **Plan de Contrôle VPN (Overlay) :** Sessions **MP-BGP (iBGP VPNv4)** établies entre les routeurs **PE** pour transporter les préfixes clients enrichis des *Route Distinguishers* (RD).
* **Segmentation Multi-Tenant (VRF) :** Isolation logique des tables de routage par client sur les PE à l'aide des **VRF** et contrôle fin des politiques d'import/export via les **Route-Targets (RT)**.
* **Réseaux d'Accès & Sites Clients :** Commutation L2/L3, VLANs et équipements terminaux (serveurs, postes utilisateurs) raccordés derrière les routeurs **CE**.

---

## 🖥️ Équipements de l'Infrastructure

L'architecture complète déployée dans **EVE-NG** comprend l'ensemble des équipements d'accès (commutateurs, serveurs, hôtes terminaux) ainsi que les **20 routeurs Cisco IOS** dont les configurations sont versionnées dans `config/` :

| Rôle | Nom d'hôte | Fichier de configuration | Fonction dans l'architecture |
| :--- | :--- | :--- | :--- |
| **Provider (Core)** | `P1_MENG` | `config/P1_MENG.ios` | Commutation de labels MPLS (LSR pur, sans table VPN) |
| **Provider (Core)** | `P2_SANAGA` | `config/P2_SANAGA.ios` | Commutation de labels MPLS (LSR pur) |
| **Provider (Core)** | `P3_LOM` | `config/P3_LOM.ios` | Commutation de labels MPLS (LSR pur) |
| **Provider (Core)** | `P4_MEKAY` | `config/P4_MEKAY.ios` | Commutation de labels MPLS (LSR pur) |
| **Provider (Core)** | `P5_AVEA` | `config/P5_AVEA.ios` | Commutation de labels MPLS (LSR pur) |
| **Provider Edge** | `PE1_PANGAR` | `config/PE1_PANGAR.ios` | Terminaison VRF, MP-BGP VPNv4 & encapsulation MPLS |
| **Provider Edge** | `PE2_MAOUOR` | `config/PE2_MAOUOR.ios` | Terminaison VRF, MP-BGP VPNv4 & encapsulation MPLS |
| **Provider Edge** | `PE3_VINA` | `config/PE3_VINA.ios` | Terminaison VRF, MP-BGP VPNv4 & encapsulation MPLS |
| **Provider Edge** | `PE4_TERE` | `config/PE4_TERE.ios` | Terminaison VRF, MP-BGP VPNv4 & encapsulation MPLS |
| **Provider Edge** | `PE5_KIM` | `config/PE5_KIM.ios` | Terminaison VRF, MP-BGP VPNv4 & encapsulation MPLS |
| **Customer Edge** | `CE1_SELE` | `config/CE1_SELE.ios` | Routeur d'accès site client 1 |
| **Customer Edge** | `CE2_NIANIANG` | `config/CE2_NIANIANG.ios` | Routeur d'accès site client 2 |
| **Customer Edge** | `CE3_NJEKE` | `config/CE3_NJEKE.ios` | Routeur d'accès site client 3 |
| **Customer Edge** | `CE4_MBAM` | `config/CE4_MBAM.ios` | Routeur d'accès site client 4 |
| **Customer Edge** | `CE5_MAPE` | `config/CE5_MAPE.ios` | Routeur d'accès site client 5 |
| **Customer Edge** | `CE6_METCHE` | `config/CE6_METCHE.ios` | Routeur d'accès site client 6 |
| **Customer Edge** | `CE7_NOUN` | `config/CE7_NOUN.ios` | Routeur d'accès site client 7 |
| **Customer Edge** | `CE8_MIFI` | `config/CE8_MIFI.ios` | Routeur d'accès site client 8 |
| **Customer Edge** | `CE9_NDJIM` | `config/CE9_NDJIM.ios` | Routeur d'accès site client 9 |
| **Customer Edge** | `CE10_WOURI` | `config/CE10_WOURI.ios` | Routeur d'accès site client 10 |

---

## 📂 Structure du Dépôt

```text
12_mpls_vpn/
├── 12_MPLS_VPN.unl         # Lab complet EVE-NG (tous les nœuds)
├── topologie.png           # Schéma global de l'architecture
├── TPE_n°12_MPLS_VPN.pdf   # Rapport technique et validations
├── README.md               # Documentation du projet
└── config/                 # Configurations IOS (20 routeurs)
    ├── P1_MENG.ios ... P5_AVEA.ios
    ├── PE1_PANGAR.ios ... PE5_KIM.ios
    └── CE1_SELE.ios ... CE10_WOURI.ios
