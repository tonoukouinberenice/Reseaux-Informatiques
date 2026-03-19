# Exposé : L'Adressage IP et les Protocoles Réseau

**Niveau :** Licence 1 SIL 
**Matière :** Fondamentaux du Réseaux Informatiques
**Réalisé par :** TONOUKOUIN Bérénice

---

## Introduction

Quand vous envoyez un message à un ami ou que vous ouvrez une page web, des dizaines d'échanges invisibles ont lieu en quelques millisecondes entre votre machine et d'autres machines dans le monde. Pour que ces échanges fonctionnent, chaque machine doit pouvoir être identifiée et les données doivent voyager selon des règles précises.

C'est exactement le rôle de deux concepts fondamentaux :
- **L'adressage IP** : donner une identité unique à chaque machine sur un réseau.
- **Les protocoles réseau** : définir les règles de communication entre ces machines.

Cet exposé présente ces deux notions de manière progressive et illustrée.

---

## Partie 1 — L'Adressage IP

### 1.1 Qu'est-ce qu'une adresse IP ?

Une **adresse IP** (*Internet Protocol Address*) est un numéro unique attribué à chaque appareil connecté à un réseau. On peut la comparer à une **adresse postale** : de même qu'une lettre a besoin d'une adresse pour arriver au bon destinataire, un paquet de données a besoin d'une adresse IP pour atteindre la bonne machine.

Il existe deux versions de ce système d'adressage :
- **IPv4** : la version historique, encore très utilisée aujourd'hui.
- **IPv6** : la version moderne, conçue pour remplacer IPv4.

---

### 1.2 IPv4 — La version classique

#### Format

Une adresse IPv4 est composée de **32 bits**, divisés en **4 groupes de 8 bits** (appelés octets), séparés par des points. Chaque octet est exprimé en **notation décimale**, et peut valoir entre `0` et `255`.

Ainsi :
Adresse IP :  192  .  168  .   1   .  10
En binaire : 11000000.10101000.00000001.00001010

Avec 32 bits, on obtient un espace théorique de **2^32 soit environ 4,3 milliards** d'adresses possibles.

#### Composition d'une adresse IPv4

Chaque adresse IPv4 est divisée en deux parties :
 Partie RESEAU (identifie le réseau)     
 Partie HOTE (identifie la machine)

La frontière entre ces deux parties est définie par le **masque de sous-réseau**.

---

### 1.3 Les Classes d'adresses IPv4

Pour organiser la distribution des adresses, IPv4 a été historiquement découpé en **classes** selon la valeur du premier octet :

| Classe | Plage du 1er octet | Masque par défaut | Usage typique |
|--------|--------------------|-------------------|---------------|
| **A** | 1 à 126 | 255.0.0.0 | Très grands réseaux (gouvernements, multinationales) |
| **B** | 128 à 191 | 255.255.0.0 | Réseaux de taille moyenne (universités, entreprises) |
| **C** | 192 à 223 | 255.255.255.0 | Petits réseaux (PME, domicile) |
| **D** | 224 à 239 | — | Multicast (envoi à un groupe de machines) |
| **E** | 240 à 255 | — | Réservé à la recherche |

> L'adresse `127.0.0.1` est spéciale : elle désigne toujours **la machine elle-même** (boucle locale ou *loopback*). Elle est utilisée pour tester la pile réseau d'un ordinateur sans passer par le réseau physique.

---

### 1.4 Le Masque de Sous-réseau

#### Définition

Le **masque de sous-réseau** est une suite de 32 bits composée d'une série de `1` (pour la partie réseau) suivie d'une série de `0` (pour la partie hôte).

Par exemple, le Masque de classe C :
**En Décimal :**  255  .  255  .  255  .   0
**En Binaire :**  11111111.11111111.11111111.00000000

#### Comment ça fonctionne ?

Pour trouver l'**adresse du réseau** auquel appartient une machine, on applique un **ET logique (AND)** entre l'adresse IP et le masque :

Adresse IP AND Masque = Adresse réseau

Par exemple :
(192.168.1.10)11000000.10101000.00000001.00001010 AND (255.255.255.0)11111111.11111111.11111111.00000000 = (192.168.1.0)11000000.10101000.00000001.00000000


La règle du ET logique est simple : `1 AND 1 = 1`, tout le reste donne `0`.

---

### 1.5 La Notation CIDR

Écrire un masque comme `255.255.255.0` peut s'avérer long. La notation **CIDR** (*Classless Inter-Domain Routing*) propose une version abrégée : on écrit l'adresse suivie d'un `/` et du **nombre de bits à 1** dans le masque.

**Par exemple :**
192.168.1.0/24    signifie   masque = 255.255.255.0   (24 bits à 1)
10.0.0.0/8        signifie   masque = 255.0.0.0        (8 bits à 1)
172.16.0.0/16     signifie   masque = 255.255.0.0      (16 bits à 1)

---

### 1.6 Le Sous-adressage (Subnetting)

#### Pourquoi sous-adresser ?

Imaginons une entreprise qui reçoit un bloc d'adresses de classe C (`/24`), soit 254 machines utilisables. Si elle a plusieurs départements (RH, Informatique, Direction), il est plus pratique et plus sécurisé de les **isoler dans des sous-réseaux distincts** plutôt que de tout mettre dans un même réseau.

#### Comment ça marche ?

On "emprunte" des bits à la partie hôte pour créer des sous-réseaux. L'adresse comporte alors **3 parties** :
Par exemple : Partie réseau  | Partie sous-réseau|   Partie hôte 

#### Exemple concret

On divise `192.168.1.0/24` en **4 sous-réseaux** en passant à `/26` (on emprunte 2 bits) :

| Sous-réseau | Adresse réseau | Hôtes utilisables | Broadcast |
|-------------|----------------|-------------------|-----------|
| Sous-réseau 1 | 192.168.1.0/26 | .1 à .62 | 192.168.1.63 |
| Sous-réseau 2 | 192.168.1.64/26 | .65 à .126 | 192.168.1.127 |
| Sous-réseau 3 | 192.168.1.128/26 | .129 à .190 | 192.168.1.191 |
| Sous-réseau 4 | 192.168.1.192/26 | .193 à .254 | 192.168.1.255 |

---

### 1.7 Adresses IP spéciales à connaître

| Adresse | Rôle |
|---------|------|
| `x.x.x.0` | Adresse du réseau (non attribuable à une machine) |
| `x.x.x.255` | Adresse de broadcast (envoi à toutes les machines du réseau) |
| `127.0.0.1` | Boucle locale (*loopback*) |
| `0.0.0.0` | Route par défaut (toutes les destinations) |
| `169.254.x.x` | Adresse auto-attribuée quand aucun serveur DHCP n'est disponible |

---

### 1.8 Adresses IP Privées

Certaines plages d'adresses sont réservées aux **réseaux internes** (non accessibles directement depuis Internet) :

| Plage | CIDR | Classe |
|-------|------|--------|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | A |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | B |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | C |

L'adresse `192.168.x.x` vous est sans doute familière : c'est celle que votre box internet attribue à vos appareils à la maison. Le mécanisme **NAT** (*Network Address Translation*) permet à ces machines d'accéder à Internet via une seule adresse publique partagée.

---

### 1.9 IPv6 — Pourquoi et comment ?

#### Le problème d'IPv4

Avec environ 4,3 milliards d'adresses IPv4 disponibles et des milliards d'appareils connectés (téléphones, objets connectés, serveurs...), le stock d'adresses IPv4 est **officiellement épuisé** depuis 2011.

#### La solution : IPv6

IPv6 utilise des adresses sur **128 bits**, représentées en **hexadécimal**, séparées par des `:` :

```
Adresse complète : 2001:0db8:85a3:0000:0000:8a2e:0370:7334
Forme abrégée    : 2001:db8:85a3::8a2e:370:7334
```

Les groupes de `0000` consécutifs peuvent être remplacés par `::` (une seule fois dans l'adresse).

#### Comparaison IPv4 / IPv6

| Critère | IPv4 | IPv6 |
|---------|------|------|
| Taille de l'adresse | 32 bits | 128 bits |
| Nombre d'adresses | ~4,3 milliards | ~3,4 x 10^38 |
| Notation | Décimale (ex: 192.168.1.1) | Hexadécimale (ex: 2001:db8::1) |
| Configuration automatique | Non native | Oui (SLAAC) |
| NAT nécessaire | Souvent | Non |
| Sécurité intégrée | Non | Oui (IPSec natif) |

---

## Partie 2 — Les Protocoles Réseau

### 2.1 Qu'est-ce qu'un protocole réseau ?

Un **protocole réseau** est un ensemble de règles que deux machines doivent respecter pour communiquer. C'est comme une langue commune : si deux personnes ne parlent pas la même langue, elles ne peuvent pas se comprendre. De même, deux machines utilisant des protocoles différents ne peuvent pas échanger de données.

Les protocoles sont organisés en **couches**, chaque couche ayant une responsabilité précise.

---

### 2.2 Les modèles de référence : OSI et TCP/IP

Deux modèles décrivent l'organisation des protocoles réseau :

| Couche | Modèle OSI | Modèle TCP/IP | Exemples de protocoles |
|--------|-----------|---------------|------------------------|
| 7 | Application | Application | HTTP, FTP, DNS, SMTP |
| 6 | Présentation | Application | SSL/TLS, MIME |
| 5 | Session | Application | NetBIOS |
| 4 | Transport | Transport | TCP, UDP |
| 3 | Réseau | Internet | IP, ICMP, ARP |
| 2 | Liaison | Accès réseau | Ethernet, Wi-Fi |
| 1 | Physique | Accès réseau | Câbles, fibres, ondes |

Le modèle **OSI** (7 couches) est surtout utilisé comme référence théorique. Le modèle **TCP/IP** (4 couches) est celui effectivement implémenté sur Internet.

---

### 2.3 Protocoles de la couche Transport

#### TCP — Transmission Control Protocol

TCP est un protocole **fiable** et **orienté connexion**. Avant d'envoyer des données, les deux machines établissent une connexion via un mécanisme en **3 étapes** appelé *Three-Way Handshake* : 
***SYN (je veux parler) ---> SYN-ACK (d'accord, moi aussi) ---> ACK (parfait, on y va)***

TCP garantit que :
- Chaque paquet est bien reçu (accusé de réception)
- Les paquets arrivés dans le désordre sont réassemblés correctement
- Les données perdues sont renvoyées

**Utilisé par :** navigation web (HTTP/HTTPS), email (SMTP), transfert de fichiers (FTP), connexion distante (SSH).

---

#### UDP — User Datagram Protocol

UDP est un protocole **rapide** mais **sans garantie**. Il envoie les données directement, sans établir de connexion préalable et sans vérifier si elles sont bien arrivées.

**Utilisé par :** appels vidéo, streaming (YouTube, Netflix), jeux en ligne, DNS.

> Perdre un paquet dans une conversation vidéo produit juste un léger artefact visuel. En revanche, perdre un paquet lors d'un téléchargement de fichier serait catastrophique. C'est pourquoi on choisit TCP ou UDP selon le besoin.

#### Comparatif TCP vs UDP

| Critère | TCP | UDP |
|---------|-----|-----|
| Connexion préalable | Oui | Non |
| Fiabilité | Garantie | Non garantie |
| Ordre des paquets | Respecté | Non respecté |
| Vitesse | Plus lent | Plus rapide |
| Usage typique | Web, email, FTP | Streaming, VoIP, DNS |

---

### 2.4 Protocoles de la couche Réseau (Internet)

#### IP — Internet Protocol

IP est le protocole central d'Internet. Il est responsable de :
- L'**adressage logique** des machines (adresses IP)
- Le **routage** des paquets de la source à la destination

IP est un protocole :
- **Sans connexion** : chaque paquet est acheminé indépendamment
- **Non fiable** : il ne garantit pas la livraison (c'est TCP qui s'en charge)
- ***Best-effort*** : il fait de son mieux pour acheminer les données

---

#### ICMP — Internet Control Message Protocol

ICMP est le protocole de **diagnostic et de signalisation** du réseau. Il est notamment utilisé par :
- La commande `ping` : teste si une machine est joignable
- La commande `traceroute` : affiche le chemin emprunté par les paquets

ICMP signale aussi les erreurs : hôte inaccessible, durée de vie d'un paquet dépassée (TTL expiré), etc.

---

#### ARP — Address Resolution Protocol

ARP fait le lien entre la couche réseau (adresse IP) et la couche liaison (adresse MAC). En effet, sur un réseau local, les machines communiquent via leurs **adresses MAC** (adresses physiques gravées dans la carte réseau), pas via leurs adresses IP.

---

### 2.5 Protocoles de la couche Application

#### DNS — Domain Name System

DNS est le "annuaire" d'Internet. Il traduit les **noms de domaine** lisibles par l'humain en **adresses IP** compréhensibles par les machines.

Sans DNS, il faudrait retenir les adresses IP de tous les sites visités. DNS utilise le **port 53**.

---

#### DHCP — Dynamic Host Configuration Protocol

DHCP permet à une machine de recevoir **automatiquement** une configuration réseau au démarrage, sans que l'administrateur n'ait à tout configurer à la main.

Il fournit notamment :
- Une adresse IP disponible
- Le masque de sous-réseau
- La passerelle par défaut (routeur)
- L'adresse du serveur DNS

---

#### HTTP / HTTPS — Protocole du Web

HTTP (*HyperText Transfer Protocol*) est le protocole utilisé pour échanger des pages web entre un navigateur (client) et un serveur web.

- **HTTP** utilise le port **80** — les données circulent en clair (non chiffré).
- **HTTPS** utilise le port **443** — les données sont **chiffrées avec TLS**, garantissant confidentialité et intégrité.

> Aujourd'hui, HTTPS est le standard. Un site en HTTP seul est considéré comme non sécurisé par les navigateurs modernes.

---

#### FTP — File Transfer Protocol

FTP est utilisé pour **transférer des fichiers** entre un client et un serveur.

- Port **21** : canal de contrôle (commandes)
- Port **20** : canal de données (transfert effectif)

Versions sécurisées :
- **SFTP** : FTP via SSH (port 22)
- **FTPS** : FTP avec chiffrement TLS

---

#### SMTP / POP3 / IMAP — La messagerie électronique

Trois protocoles interviennent dans l'email :

| Protocole | Rôle | Port standard | Port sécurisé |
|-----------|------|---------------|---------------|
| **SMTP** | Envoi d'e-mails (entre serveurs ou client vers serveur) | 25 / 587 | 465 |
| **POP3** | Réception : télécharge les e-mails puis les supprime du serveur | 110 | 995 |
| **IMAP** | Réception : synchronise les e-mails sans les supprimer du serveur | 143 | 993 |

> POP3 est adapté si vous lisez vos mails sur un seul appareil. IMAP est préférable si vous consultez vos mails depuis plusieurs appareils (téléphone, ordinateur, tablette).

---

#### SSH — Secure Shell

SSH permet de se **connecter à distance** à un serveur de façon **sécurisée et chiffrée**. Il remplace l'ancien protocole Telnet, qui transmettait tout en clair (y compris les mots de passe).

- Port **22**
- Permet aussi le transfert de fichiers (SFTP) et la création de tunnels chiffrés

---

## Conclusion

L'adressage IP et les protocoles réseau sont les deux piliers invisibles qui permettent à Internet de fonctionner. Pour résumer :

- Une **adresse IP** identifie chaque machine sur un réseau, grâce à une structure en 32 bits (IPv4) ou 128 bits (IPv6).
- Le **masque de sous-réseau** délimite la partie réseau et la partie hôte d'une adresse.
- Le **sous-adressage** permet de diviser un réseau en plusieurs sous-réseaux distincts.
- Les **protocoles** définissent les règles de communication à chaque étape : transport fiable (TCP), transport rapide (UDP), adressage et routage (IP), diagnostic (ICMP), résolution d'adresses (ARP/DNS), attribution d'adresses (DHCP), transfert de pages web (HTTP/HTTPS), emails (SMTP, POP3, IMAP), connexion distante sécurisée (SSH).

Maîtriser ces fondamentaux est la première étape indispensable pour tout informaticien souhaitant comprendre, configurer ou sécuriser un réseau.
