# Infrastructure réseau VLAN avec HSRP et supervision Elastic

## Contexte du projet

Ce projet a été réalisé dans le cadre de ma formation **BTS SIO option SISR**.

L'objectif était de concevoir et déployer une infrastructure réseau segmentée permettant d'améliorer la sécurité du réseau, d'assurer la haute disponibilité de la passerelle et de superviser le trafic réseau.

---

## Architecture

Le réseau est segmenté en plusieurs VLAN :

VLAN 10 : Employés  
VLAN 20 : Invités  
VLAN 30 : Équipements  
VLAN 999 : Administration

Cette segmentation permet d'isoler les différents types d'utilisateurs et de services.

---

## Technologies utilisées

- Cisco IOS
- VLAN
- HSRP
- Switch HP
- Elasticsearch
- Kibana
- Packetbeat

---

## Fonctionnalités

L'infrastructure permet :

- le routage inter-VLAN
- la redondance de passerelle avec **HSRP**
- la segmentation du réseau
- la supervision du trafic réseau

---

## Supervision

L'outil **Packetbeat** est utilisé pour collecter les données réseau et les envoyer vers **Elasticsearch**.

Les informations sont ensuite visualisées dans **Kibana** sous forme de tableaux de bord permettant d’analyser l’activité réseau.
