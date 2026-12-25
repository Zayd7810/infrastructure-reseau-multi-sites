# Infrastructure réseau d'entreprise multi-sites

Maquette Cisco Packet Tracer d'une entreprise à deux sites (un siège et une succursale) reliée à Internet. Je l'ai montée pour préparer le CCNA 200-301 et faire cohabiter, dans une seule infrastructure, la commutation, le routage, les services et la sécurité de niveau 2.

**État :** les routeurs et les commutateurs sont configurés. Il reste à configurer les serveurs, les postes et le contrôleur Wi-Fi.

![Topologie du réseau](topologie.svg)

## Ce que la maquette met en œuvre

| Domaine | Mise en œuvre |
|---|---|
| Commutation | VLAN, trunks 802.1Q avec VLAN natif dédié (999), Rapid PVST+, EtherChannel LACP entre les deux commutateurs de niveau 3 |
| Redondance | HSRP sur chaque VLAN du siège : MLS1 actif (priorité 110, préemption), MLS2 en secours ; racine STP alignée sur MLS1 |
| Routage | OSPF aire 0 au siège, EIGRP 100 vers la succursale, redistribution entre les deux sur R1, route par défaut vers le FAI |
| Liaison WAN | Lien série R1–R2 en PPP avec authentification CHAP, QoS prioritaire pour la voix |
| IPv6 | Double pile partielle, avec routes statiques entre le VLAN 10 du siège et le VLAN 40 de la succursale |
| Services | DHCP sur R2 pour la succursale, relais DHCP au siège, NAT/PAT, clients NTP, Syslog et SNMP |
| Sécurité | Port Security, DHCP Snooping, Dynamic ARP Inspection, BPDU Guard, SSH v2 uniquement, ACL sur l'administration de R1 |
| Sans-fil | VLAN 50 dédié et raccordement d'un contrôleur WLC et d'un point d'accès léger (configuration du contrôleur à faire) |

## Plan d'adressage

### Siège

| VLAN | Réseau | Passerelle HSRP | MLS1 | MLS2 |
|---|---|---|---|---|
| 10 – Utilisateurs | 10.1.10.0/24 | .1 | .2 | .3 |
| 20 – Voix | 10.1.20.0/24 | .1 | .2 | .3 |
| 30 – Serveurs | 10.1.30.0/24 | .1 | .2 | .3 |
| 50 – Sans-fil | 10.1.50.0/24 | .1 | .2 | .3 |
| 99 – Administration | 10.1.99.0/24 | .1 | .2 | .3 |

### Succursale

| VLAN | Réseau | Passerelle (R2) |
|---|---|---|
| 40 – Utilisateurs | 10.2.40.0/24 | .1 |
| 99 – Administration | 10.2.99.0/24 | .1 |

### Liaisons

| Lien | Réseau |
|---|---|
| R1 – R2 (WAN) | 10.0.0.0/30 |
| R1 – MLS1 | 10.1.0.0/30 |
| R1 – MLS2 | 10.1.0.4/30 |
| R1 – FAI | 209.165.200.224/30 |

## Contenu du dépôt

- `infrastructure-multi-sites.pkt` : la maquette, à ouvrir avec Packet Tracer 9.0 ou plus récent.
- `configs/` : la configuration de chaque routeur et commutateur, lisible sans Packet Tracer. Les mots de passe y sont masqués.
- `topologie.svg` : le schéma ci-dessus.

La maquette contient des mots de passe de laboratoire, qui ne servent nulle part ailleurs.

## Limites connues et améliorations prévues

- Services des serveurs (DHCP et DNS du siège), adresses des postes et contrôleur Wi-Fi : à configurer, puis tests de bout en bout.
- Le VLAN natif 999 est défini sur les ports de l'EtherChannel mais pas sur l'interface `Port-channel1` : à aligner.
- L'accès SSH n'est filtré par ACL que sur R1 : à étendre à tous les équipements.
- SNMP utilise la version 2c : passer en SNMPv3 sur du matériel réel.
- IPv6 passe seulement par MLS1 : il n'a pas la redondance dont dispose IPv4.
