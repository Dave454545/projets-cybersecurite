# Projets cybersécurité et réseaux

Travaux réalisés par **David Coulibaly** pendant sa formation d'ingénieur en Réseaux Intelligents et Cybersécurité (ENSA Khouribga). Chaque projet a un rapport PDF, avec captures d'écran quand il y en a.

| Projet | Ce qui a été fait | Rapport |
|---|---|---|
| **Détection avec Wazuh et MITRE ATT&CK** | Serveur Wazuh sur Ubuntu, agent Windows, règles de détection personnalisées | [PDF](https://davidcoulibaly.kreativacademy.com/uploads/Rapport%20mini%20projet%20wazuh%20mitter%20%26%20Attack%20SOC.pdf) |
| **Active Directory et Kerberos** | Contrôleur de domaine Windows Server 2019, client Windows, client Linux avec Kerberos | [PDF](https://davidcoulibaly.kreativacademy.com/uploads/Rapport%20Kerberos%20avec%20Active%20directory%20windows%20serever.pdf) |
| **Pare-feu pfSense** | Installation en machine virtuelle, interfaces WAN et LAN, règles de filtrage | [PDF](https://davidcoulibaly.kreativacademy.com/uploads/Rapport%20mise%20en%20oeuvre%20d%27un%20pare%20feu%20PFsense.pdf) |
| **VPN IPsec site à site** | Tunnel entre deux réseaux avec des routeurs Cisco (ISAKMP, transform-set, crypto-map) | [PDF](https://davidcoulibaly.kreativacademy.com/uploads/Rapport%20ipsec%20avec%20packet%20tracer.pdf) |
| **Automatisation réseau avec Ansible** | Trois routeurs sur GNS3, accès SSH, inventaire et playbooks | [PDF](https://davidcoulibaly.kreativacademy.com/uploads/Rapport%20Ansible%20pour%20L%27automasition%20des%20reseaux%20.pdf) |

## Le projet Wazuh en détail

**Objectif :** transformer un rapport sur une attaque réelle (opération Soft Cell) en règles de détection utilisables par un SOC.

1. Relever les techniques des attaquants et les relier à MITRE ATT&CK.
2. Choisir les journaux Windows qui permettent de les voir, par exemple l'événement 4720 pour une création de compte.
3. Écrire les règles dans Wazuh, avec un niveau de gravité pour chacune.
4. Simuler des actions suspectes depuis la machine Windows : PowerShell encodé, création de compte, connexions suspectes.

**Résultat :** la majorité des règles ont fonctionné comme prévu. Certaines ont donné de faux positifs et demandent un réglage plus fin.

## Travail en binôme

- Wazuh, Active Directory et pfSense : avec Ahmed Chater
- Ansible : avec Moncef Wahid

Ces travaux ont été faits dans des laboratoires isolés, à but pédagogique.

[Portfolio](https://davidportfolio.kreativacademy.com) | [LinkedIn](https://www.linkedin.com/in/daouda-david-coulibaly-401b01242)
