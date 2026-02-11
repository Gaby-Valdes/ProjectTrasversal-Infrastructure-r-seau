# Virtualisation d’Infrastructure - Systèmes et Réseaux

## Contexte du Projet

Ce projet a été réalisé dans le cadre d’un projet de virtualisation en Systèmes et Réseaux visant à concevoir et déployer une infrastructure réseau complète sous VirtualBox.

L’objectif principal est de simuler un réseau local fonctionnel composé de plusieurs machines interconnectées, sécurisé par un pare-feu pfSense et capable de permettre la communication entre différents systèmes d’exploitation.

## Fonctionnalités

Le projet met en place une infrastructure réseau virtualisée composée de trois machines principales :

### Infrastructure Réseau

- Mise en place d’un pare-feu/routeur pfSense
- Attribution automatique des adresses IP via DHCP
- Configuration d’un DNS interne
- Routage du trafic entre les machines
- Tests de connectivité réseau (ping entre machines)

### Sécurité Réseau

- Création et gestion de règles firewall
- Blocage sélectif des communications entre machines

## Architecture du Réseau

L’infrastructure repose sur trois machines virtuelles interconnectées :

- **pfSense** : Pare-feu et routeur principal
- **Windows** : Poste client utilisateur
- **Linux (Ubuntu Server)** : Serveur sans interface graphique

### Schéma logique

```text
INTERNET (NAT VirtualBox)
        |
 [ pfSense WAN - DHCP ]
        |
 [ pfSense LAN - 192.168.1.1/24 ]
        |
   -------------------------
   |                       |
[Windows]             [Linux]
192.168.1.101        192.168.1.102

