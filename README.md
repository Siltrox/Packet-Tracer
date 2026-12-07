# R1.03 - Guide de commandes Cisco pour Packet Tracer

Guide de révision pour l'examen de TP R1.03 (BUT RT 1re année) : VLAN, trunk, routage inter-VLAN, sécurisation d'un commutateur et d'un routeur. Basé sur les TP1 à TP3 (le TP4 STP est en annexe).

Compétences évaluées :

1. Configurer un VLAN et un trunk
2. Vérifier la configuration du VLAN et du trunk
3. Tester la connectivité entre les hôtes d'un VLAN
4. Tester l'étanchéité entre les VLAN
5. Configurer le routage inter-VLAN
6. Tester la connectivité entre hôtes de VLAN avec routage inter-VLAN
7. Sécuriser les accès d'un commutateur et d'un routeur

## Sommaire

1. [Méthode de travail et branchements](#1-méthode-de-travail-et-branchements)
2. [Modes de la CLI et erreurs courantes](#2-modes-de-la-cli-et-erreurs-courantes)
3. [Configuration de base d'un équipement](#3-configuration-de-base-dun-équipement)
4. [VLAN et trunk (TP2)](#4-vlan-et-trunk-tp2)
5. [Vérifications](#5-vérifications)
6. [Tests de connectivité et d'étanchéité](#6-tests-de-connectivité-et-détanchéité)
7. [Routage inter-VLAN (TP3)](#7-routage-inter-vlan-tp3)
8. [Sécurisation](#8-sécurisation)
9. [Modèle de compte rendu](#9-modèle-de-compte-rendu)
10. [Annexe : STP (TP4)](#10-annexe--stp-tp4)

---

## 1. Méthode de travail et branchements

1. Placer les équipements : commutateurs **2960**, routeur **2911** ou **1941** (ports `GigabitEthernet0/0`, pas `FastEthernet0/0` : adapter les noms du sujet), PC.
2. Choisir le câble (outil **Connections**) :
   - PC vers switch, switch vers routeur : cuivre **droit**.
   - Switch vers switch : cuivre **croisé** (le droit fonctionne souvent aussi, grâce à l'auto-MDIX).
   - Le câble automatique (éclair orange) choisit le type tout seul.
3. Cliquer sur le premier équipement, choisir le port, puis le second équipement et son port. Pour un PC, le port est `FastEthernet0`.
4. Couleur des liens : vert = actif, orange = STP en cours (attendre environ 30 s), rouge = coupé (port en `shutdown` ou mauvais port), aucun triangle = équipement éteint ou câble non relié. Activer *Options > Preferences > Show Link Lights* pour les voir.
5. Configurer les PC : clic sur le PC, *Desktop*, *IP Configuration* (IP, masque, passerelle).
6. Configurer en CLI, vérifier avec `show`, tester avec `ping` (PC, *Desktop*, *Command Prompt*).
7. **Sauvegarder** : `copy running-config startup-config` sur chaque équipement **et** Ctrl+S du fichier `.pkt`.
8. Faire des captures d'écran de chaque `show` et de chaque ping pour le compte rendu.

Exemple de branchement du TP2 (trunk sur Fa0/1) :

| Lien | Port SW1 | Port SW2 |
|---|---|---|
| Trunk SW1 vers SW2 | Fa0/1 | Fa0/1 |
| PC VLAN 10 | Fa0/11 | Fa0/11 |
| PC VLAN 20 | Fa0/18 | Fa0/18 |
| PC VLAN 30 | Fa0/6 | Fa0/6 |
| PC de gestion (VLAN 99) | Fa0/2 à Fa0/5 | |

Pour le TP3, le routeur se branche sur **Fa0/24** du switch.

## 2. Modes de la CLI et erreurs courantes

| Prompt | Mode | Commandes `show` ? |
|---|---|---|
| `SW1>` | Utilisateur | Oui, limitées |
| `SW1#` | Privilégié (après `enable`) | Oui |
| `SW1(config)#` | Configuration globale | Non, sauf avec `do` |
| `SW1(config-if)#` | Interface | Non, sauf avec `do` |
| `SW1(config-vlan)#` | VLAN | Non, sauf avec `do` |
| `SW1(config-line)#` | Ligne (console, vty) | Non, sauf avec `do` |

- `end` ou Ctrl+Z : revient directement en mode privilégié. `exit` : remonte d'un niveau.
- `do show vlan brief` : exécute un `show` depuis un mode de configuration.
- `?` : liste les commandes valides dans le mode courant.

Erreurs fréquentes :

| Message | Cause |
|---|---|
| `% Invalid input detected at '^' marker` | Mauvais mode ou commande mal tapée (`show` en mode config sans `do`, par exemple). Le `^` montre où ça bloque. |
| `% Incomplete command` | Il manque un paramètre. |
| `% Ambiguous command` | Abréviation trop courte. |

Piège : taper une adresse IP seule au prompt (`172.17.99.11`) lance un **telnet** vers cette adresse. Pour tester la connectivité, utiliser `ping 172.17.99.11`.

## 3. Configuration de base d'un équipement

```
enable
configure terminal
hostname SW1
no ip domain-lookup
enable secret class
line console 0
 password cisco
 login
 logging synchronous
exit
line vty 0 15
 password cisco
 login
exit
end
copy running-config startup-config
```

Un `enable secret` est haché, alors qu'un `enable password` est en clair ou en type 7 : ne pas utiliser ce dernier.

Désactiver les ports inutilisés (à faire avant d'activer les ports utiles) :

```
interface range fa0/1-24
 shutdown
interface range gi0/1-2
 shutdown
```

Réactiver les ports utilisés en mode accès :

```
interface range fa0/6, fa0/11, fa0/18
 switchport mode access
 no shutdown
```

## 4. VLAN et trunk (TP2)

Adressage du TP2 : VLAN 10 personnels (172.17.10.0/24), VLAN 20 étudiants (172.17.20.0/24), VLAN 30 invités (172.17.30.0/24), VLAN 99 gestion (172.17.99.0/24). SW1 = `.11`, SW2 = `.12` dans le VLAN 99. Ports : Fa0/2-5 VLAN 99, Fa0/6-10 VLAN 30, Fa0/11-17 VLAN 10, Fa0/18-24 VLAN 20, Fa0/1 trunk.

**SW1** (SW2 identique, avec `hostname SW2` et l'IP `.12`) :

```
enable
configure terminal
hostname SW1
!
vlan 10
 name personnels
vlan 20
 name etudiants
vlan 30
 name invites
vlan 99
 name gestion
exit
!
interface range fa0/2-5
 switchport mode access
 switchport access vlan 99
interface range fa0/6-10
 switchport mode access
 switchport access vlan 30
interface range fa0/11-17
 switchport mode access
 switchport access vlan 10
interface range fa0/18-24
 switchport mode access
 switchport access vlan 20
exit
!
interface fa0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,99
 no shutdown
exit
!
interface vlan 99
 ip address 172.17.99.11 255.255.255.0
 no shutdown
exit
ip default-gateway 172.17.99.254
end
copy running-config startup-config
```

Explication des commandes :

| Commande | Rôle |
|---|---|
| `vlan 10` puis `name personnels` | Crée le VLAN et lui donne un nom. |
| `interface range fa0/11-17` | Sélectionne plusieurs ports d'un coup. |
| `switchport mode access` | Port accès : un seul VLAN, trames non étiquetées vers l'hôte. |
| `switchport access vlan 10` | Place le port dans le VLAN 10. |
| `switchport mode trunk` | Port trunk : plusieurs VLAN, trames étiquetées 802.1Q. |
| `switchport trunk native vlan 99` | VLAN natif (trafic non étiqueté). Doit être **identique aux deux extrémités**. On évite le VLAN 1. |
| `switchport trunk allowed vlan 10,20,30,99` | VLAN autorisés sur le trunk. |
| `interface vlan 99` puis `ip address ...` | SVI : adresse IP de gestion du switch. |
| `ip default-gateway` | Passerelle du switch (utile si un routeur existe). |

Notes :

- Sur un 2960 de Packet Tracer, `switchport trunk encapsulation` n'existe pas (802.1Q seul). Sur un **3560**, il faut `switchport trunk encapsulation dot1q` avant `switchport mode trunk`.
- La SVI `Vlan99` n'est `up` que si au moins un port actif (trunk compris, si le VLAN 99 y est autorisé) est dans ce VLAN.
- Ne pas utiliser le VLAN 1 comme VLAN de gestion : c'est le VLAN par défaut de tous les ports.

## 5. Vérifications

| Objectif | Commande | Ce qu'on regarde |
|---|---|---|
| VLAN et ports | `show vlan brief` | Chaque port dans le bon VLAN (les ports trunk n'apparaissent pas) |
| Détail d'un VLAN | `show vlan id 10` | Ports membres |
| Mode d'un port | `show interfaces fa0/11 switchport` | Mode administratif, VLAN d'accès |
| Trunk | `show interfaces trunk` | Mode `on`, statut `trunking`, VLAN natif, VLAN autorisés et actifs |
| Interfaces et IP | `show ip interface brief` | `Vlan99` en `up/up` avec la bonne IP |
| Configuration | `show running-config` | Cohérence avec le sujet |
| Table MAC | `show mac address-table` | Port et VLAN associés à chaque MAC |
| Routes | `show ip route` | Réseaux connectés (`C`) sur le routeur |
| Ports | `show interfaces status` | connected, notconnect, disabled |

## 6. Tests de connectivité et d'étanchéité

Présenter les résultats en tableau dans le compte rendu :

| Source | Destination | Attendu | Obtenu | Explication |
|---|---|---|---|---|
| PC1 (VLAN 10) | PC4 (VLAN 10, autre switch) | Réussi | | Même VLAN, le trunk transporte le VLAN 10 |
| PC2 (VLAN 20) | PC1 (VLAN 10) | Échec sans routeur | | VLAN et sous-réseaux différents : étanchéité |
| PC2 | PC5 (VLAN 20) | Réussi | | Même VLAN |
| SW2 | SW1 (172.17.99.11) | Réussi | | VLAN de gestion via le trunk |

Règles pour justifier :

- Même VLAN **et** même sous-réseau : le ping marche (couche 2).
- VLAN différents sans routeur : échec, c'est le but des VLAN.
- Même VLAN mais sous-réseaux IP différents : échec.
- PC déplacé dans un autre VLAN sans changer d'IP : échec. Il faut changer les deux de façon cohérente.
- Un ou deux timeouts au premier ping sont normaux (résolution ARP).

Pour déplacer un PC dans un autre VLAN : `interface fa0/11` puis `switchport access vlan 20`.

Dépannage VLAN : `show vlan`, `show interfaces switchport`, `show interfaces trunk`, `show mac address-table`.

## 7. Routage inter-VLAN (TP3)

Adressage du TP3 : VLAN 10 administration (192.168.10.0/24), VLAN 20 étudiants (192.168.20.0/24), VLAN 99 gestion (192.168.99.0/24). Les PC ont comme passerelle le `.254` de leur réseau. Ports : Fa0/1-10 VLAN 10, Fa0/11-20 VLAN 20, Fa0/21-22 VLAN 99, Fa0/23-24 trunk.

### 7.1 Router-on-a-stick (un seul lien trunk)

Commutateur : le port relié au routeur est un trunk.

```
interface fa0/24
 switchport mode trunk
 no shutdown
exit
```

Routeur (adapter `gi0/0` ou `fa0/0` selon le modèle) :

```
enable
configure terminal
hostname R1
interface gi0/0
 no shutdown
exit
interface gi0/0.10
 encapsulation dot1q 10
 ip address 192.168.10.254 255.255.255.0
exit
interface gi0/0.20
 encapsulation dot1q 20
 ip address 192.168.20.254 255.255.255.0
exit
interface gi0/0.99
 encapsulation dot1q 99
 ip address 192.168.99.254 255.255.255.0
end
copy running-config startup-config
```

- Le numéro après `dot1q` est celui du VLAN.
- L'interface physique n'a **pas** d'adresse IP, juste `no shutdown`.
- Mot-clé `native` (`encapsulation dot1q 99 native`) uniquement si le VLAN natif du trunk est le 99 (`switchport trunk native vlan 99` côté switch).
- Vérifier : `show ip route` (lignes `C`), `show ip interface brief`, `show interfaces trunk` côté switch, puis pings entre PC de VLAN différents (ils doivent réussir).

### 7.2 Une interface physique du routeur par VLAN

```
interface gi0/0
 ip address 192.168.10.254 255.255.255.0
 no shutdown
interface gi0/1
 ip address 192.168.20.254 255.255.255.0
 no shutdown
```

Côté switch : ports **accès**, un dans le VLAN 10, un dans le VLAN 20 (pas de trunk).

### 7.3 Commutateur de niveau 3 (MLS, 3560)

```
enable
configure terminal
hostname MLS
ip routing
vlan 10
 name Personnel
vlan 20
 name Eleve
vlan 30
 name Enseignant
vlan 99
 name Gestion
exit
interface vlan 10
 ip address 192.168.10.254 255.255.255.0
 no shutdown
interface vlan 20
 ip address 192.168.20.254 255.255.255.0
 no shutdown
interface vlan 30
 ip address 192.168.30.254 255.255.255.0
 no shutdown
interface vlan 99
 ip address 192.168.99.254 255.255.255.0
 no shutdown
exit
interface g0/2
 no switchport
 ip address 209.165.200.225 255.255.255.252
 no shutdown
end
copy running-config startup-config
```

- `ip routing` est indispensable : sans lui, aucune route n'est active.
- Les liens vers les autres switchs sont des trunks (avec `switchport trunk encapsulation dot1q` sur un 3560).
- `no switchport` transforme un port en port routé de couche 3.

## 8. Sécurisation

### 8.1 Mots de passe et lignes (switch et routeur)

```
enable
configure terminal
enable secret class
service password-encryption
line console 0
 password cisco
 login
 logging synchronous
 exec-timeout 5 0
exit
line vty 0 15
 password cisco
 login
 exec-timeout 5 0
exit
banner motd #Acces reserve aux personnes autorisees#
end
copy running-config startup-config
```

- `login` active la demande du mot de passe. Sans mot de passe sur les vty, Telnet est refusé (la connexion s'ouvre puis se ferme : `closed by foreign host`).
- `service password-encryption` chiffre les mots de passe de lignes en **type 7**, un chiffrement réversible et cassable. La faiblesse vient de l'algorithme, pas du choix du mot de passe. `enable secret` est haché.

### 8.2 SSH à la place de Telnet

Telnet transmet tout en clair. SSH chiffre la session.

```
configure terminal
hostname SW1
ip domain-name r103.local
username admin secret Admin#2026
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
end
copy running-config startup-config
```

Test depuis un PC (*Desktop*, *Command Prompt*) : `ssh -l admin 172.17.99.11`. Si `crypto key generate rsa` refuse de s'exécuter, il manque un `hostname` personnalisé ou le `ip domain-name`. Avec `transport input ssh`, un `telnet` doit échouer : le montrer en capture.

### 8.3 Restreindre l'administration par ACL

N'autoriser que le VLAN de gestion :

```
access-list 1 permit 172.17.99.0 0.0.0.255
line vty 0 15
 access-class 1 in
```

`0.0.0.255` est un masque **générique** (wildcard). Un `deny any` implicite termine toute ACL. Test : accès depuis le VLAN 99 réussi, accès depuis les autres VLAN refusé. Pour le TP3, adapter avec `192.168.99.0 0.0.0.255`.

### 8.4 Port-security (commutateur)

```
interface fa0/18
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
exit
```

Vérifier : `show port-security interface fa0/18`. Modes de violation : `protect` (jette silencieusement), `restrict` (jette et journalise), `shutdown` (coupe le port, défaut). Réactiver un port err-disabled : `shutdown` puis `no shutdown`.

Attaque associée, le **MAC flooding** : l'attaquant sature la table d'adresses MAC avec de fausses adresses, le switch diffuse alors les trames sur tous ses ports et l'attaquant peut écouter le trafic. Parade : `port-security`.

Table MAC : `show mac address-table`, `clear mac address-table dynamic`, durée de vie `show mac address-table aging-time`, MAC statique `mac address-table static <MAC> vlan 1 interface fa0/18`.

### 8.5 Durcissement complémentaire

```
interface range fa0/12-17, gi0/1-2
 switchport mode access
 switchport access vlan 999
 shutdown
exit
```

- Désactiver les ports inutilisés, idéalement dans un VLAN « poubelle ».
- Ne pas utiliser le VLAN 1 pour la gestion ni comme VLAN natif.
- Limiter les VLAN autorisés sur les trunks.
- Forcer `switchport mode access` sur les ports d'accès (au besoin `switchport nonegotiate`).
- Routeur : mêmes blocs 8.1 à 8.3, et `no ip http server`.
- Bonus : `login block-for 120 attempts 3 within 60` contre le brute force (avec `login local`).

Vérifier : `show running-config | section line vty`, `show ip ssh`, `show users`, `show access-lists`.

## 9. Modèle de compte rendu

La rédaction compte dans la note : phrases complètes, justification de chaque résultat, captures légendées.

1. **En-tête** : nom, prénom, groupe, date, intitulé.
2. **Objectif** en 2 lignes.
3. **Topologie** : capture de Packet Tracer et tableau d'adressage (équipement, interface, VLAN, IP, masque, passerelle).
4. **Configuration réalisée**, par étape (VLAN, ports, trunk, routage, sécurité) : commandes principales et une phrase sur leur rôle.
5. **Vérifications** : captures de `show vlan brief`, `show interfaces trunk`, `show ip route`, `show port-security`, avec interprétation.
6. **Tests** : tableau Source / Destination / Attendu / Obtenu / Explication, avec captures des pings.
7. **Sécurisation** : mesures et justification de chacune, avec une preuve de refus d'accès.
8. **Conclusion** : ce qui fonctionne, problèmes rencontrés et corrections.
9. **Fichiers rendus** : nom du `.pkt`, configurations sauvegardées.

## 10. Annexe : STP (TP4)

- Élection du root bridge : plus petit **Bridge ID** (priorité puis adresse MAC). Priorité par défaut : 32768 + numéro de VLAN.
- Changer de racine : `spanning-tree vlan 1 priority 4096` (multiple de 4096), ou `spanning-tree vlan 1 root primary` / `root secondary`.
- Rôles de ports : racine, désigné, bloqué/alternatif (Altn, LED orange). Coût par défaut : 19 pour 100 Mbit/s, 4 pour 1 Gbit/s. À coût égal, le plus petit numéro de port l'emporte.
- Vérifier : `show spanning-tree`.
- Sécurité : `spanning-tree portfast` et `spanning-tree bpduguard enable` sur les ports connectés aux PC. Un BPDU reçu met le port en `err-disabled`.
