# Troubleshooting DNS - Situation 3

* Auteur(s) : Nicolas Van Mello
* Date : 26 novembre 2026
* Exercice : Situation 3
* Usage des IAG : Utilisation d'un assistant IA pour la vérification de la syntaxe BIND et la structuration du rapport selon le template.

## 1. Bug Report

* **Description du système :** Infrastructure réseau simulée sous **GNS3** (VM Ubuntu 64 bits) composée de conteneurs Docker Linux (noyau Linux, shell BusyBox v1.30.1, serveur DNS **BIND 9.18.28** et client `dig` 9.18.28).
* **Retour utilisateurs et circonstances :** Le directeur et les employés se plaignent de problèmes d'accès aux services internes de l'entreprise (`woodytoys.lab`) ainsi que de problèmes de connexion Internet. Le problème est reproductible en lançant la topologie GNS3 (`Labo-Admin-I-2024-troubleshooting-dns-3`) :
  * Démarrer tous les nœuds du réseau (`router`, `dhcp`, `resolver`, `soa`, `www`, `mail`, `direction`, `atelier`).
  * Sur le serveur `dhcp` (`192.168.0.1`) : démarrer le service avec `dhcpd -d` dans `/etc/dhcp/`.
  * Sur les serveurs DNS `resolver` (`192.168.0.2`) et `soa` (`192.168.0.3`) : démarrer le service avec `named -g` dans `/etc/bind/`.

Voici le schéma représentant l'infrastructure analysée, avec son adressage IP :


![Schéma de la topologie GNS3](https://github.com/user-attachments/assets/fb03e79d-cbbb-4b90-8d8d-e0420380b3d4)


* **Bug observé (attendu vs obtenu) :** En ouvrant une console sur le poste client `direction` et en testant la résolution du serveur web interne (`dig www.woodytoys.lab` ou `ping www.woodytoys.lab`), on s'attend à obtenir l'adresse IP `192.168.0.4` (`status: NOERROR`). Or, la requête échoue avec le statut **`NXDOMAIN`** (`Name or service not known`).

        root@direction:/# ping www.woodytoys.lab
        ping: www.woodytoys.lab: Name or service not known

## 2. Collecte des symptômes

Pour récolter un maximum d'indices sans consulter les fichiers de configuration, nous procédons couche par couche (Couche réseau, Couche transport, Couche applicative) en détaillant chaque outil utilisé.

### Couche réseau

* **Outils utilisés :** `ip a`, `ip route` et `ping -c 3 192.168.0.4` / `ping -c 3 8.8.8.8`
* **Machine et paramètres :** Exécutés sur le poste client `direction` (interface `eth0`).
* **Résultat attendu :** Attribution d'une adresse IP dans le sous-réseau `192.168.0.0/24`, route par défaut via la passerelle `192.168.0.254` et réponses ICMP Echo Reply (`0% packet loss`).
* **Résultat obtenu :** Après un premier échec DHCP au démarrage avant le lancement manuel de `dhcpd`, le client obtient bien l'IP `192.168.0.11/24` et les pings internes et externes aboutissent sans perte.

        root@direction:/# ip a
        10: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
            link/ether 7e:54:79:67:e4:32 brd ff:ff:ff:ff:ff:ff
            inet 192.168.0.11/24 scope global eth0
               valid_lft forever preferred_lft forever
        root@direction:/# ip route
        default via 192.168.0.254 dev eth0 metric 210
        192.168.0.0/24 dev eth0 proto kernel scope link src 192.168.0.11

* **Déduction :** Le service DHCP et le routage IP (couche 3) fonctionnent normalement. Le problème se situe aux couches supérieures.

### Couche Transport

* **Outil utilisé :** `netstat` avec les paramètres `-tuln` (sockets TCP/UDP en écoute, affichage numérique).
* **Machine :** Serveur `resolver` (`192.168.0.2`).
* **Résultat attendu :** Le processus DNS doit être en écoute (`LISTEN`) sur le port `53` en TCP et en UDP sur l'interface réseau `192.168.0.2` (ou `0.0.0.0`).
* **Résultat obtenu :**

        / # netstat -tuln
        Active Internet connections (only servers)
        Proto Recv-Q Send-Q Local Address           Foreign Address         State
        tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN
        tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN
        udp        0      0 192.168.0.2:53          0.0.0.0:*
        udp        0      0 127.0.0.1:53            0.0.0.0:*

> **[SCREENSHOT 2 : Sortie de `netstat -tuln` sur le serveur `resolver`]**
> *Glisser-déposer ici ta capture du terminal `resolver` montrant les ports `192.168.0.2:53` en écoute.*
![Sortie de netstat -tuln sur resolver](https://github.com/user-attachments/assets/cf26895d-482d-46f9-a0fe-606e579d90ac)


* **Déduction :** Le démon DNS est bien actif et joignable sur le port 53 en TCP et UDP depuis le réseau local. La couche transport est fonctionnelle.

### Couche applicative

#### 1. Vérification de la configuration DNS du client (`cat /etc/resolv.conf`)
* **Outil et machine :** Lecture du fichier système `/etc/resolv.conf` sur le client `direction`.
* **Résultat attendu :** Présence de `nameserver 192.168.0.2` (IP du serveur `resolver`).
* **Résultat obtenu :**

        root@direction:/# cat /etc/resolv.conf
        search woodytoys.lab
        nameserver 192.168.0.2

* **Déduction :** Le client interroge bien le bon résolveur DNS.

#### 2. Vérification des logs du serveur autoritaire `soa` (`named -g`)
* **Outil et machine :** Logs en direct de `named` (paramètre `-g` pour l'affichage sur la sortie standard) sur le serveur autoritaire `soa` (`192.168.0.3`).
* **Résultat attendu :** Écoute sur `192.168.0.3#53` et chargement sans erreur de la zone directe `woodytoys.lab` et de la zone inverse `0.168.192.in-addr.arpa`.
* **Résultat obtenu :**

        26-Nov-2026 17:17:55.046 listening on IPv4 interface eth0, 192.168.0.3#53
        26-Nov-2026 17:17:55.052 zone 0.168.192.in-addr.arpa/IN: loaded serial 2024111501
        26-Nov-2026 17:17:55.054 zone woodytoys.lab/IN: loaded serial 2024111501
        26-Nov-2026 17:17:55.055 all zones loaded
        26-Nov-2026 17:17:55.058 running

> **[SCREENSHOT 3 : Logs de démarrage `named -g` sur `soa`]**
> *Glisser-déposer ici ta capture de la console `soa` montrant le chargement des deux zones (`serial 2024111501`).*


![Logs de démarrage named -g sur soa](https://github.com/user-attachments/assets/9097da3f-370a-4b65-9a0b-1fc9a631e366)
* **Déduction :** L'hypothèse d'une erreur sur le serveur `soa` est écartée : ses zones sont valides et actives.

#### 3. Test de résolution avec `dig` sur le serveur `resolver`
* **Outil et machine :** Commande `dig google.com` puis `dig www.woodytoys.lab` exécutées directement sur le serveur `resolver` (`192.168.0.2`).
* **Résultat attendu :** Statut `NOERROR` avec une section `ANSWER` pour les deux requêtes.
* **Résultat obtenu :**

        / # dig google.com
        ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4105
        ;; ANSWER SECTION:
        google.com.             300     IN      A       142.251.168.113

        / # dig www.woodytoys.lab
        ;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 12855
        ;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
        ;; AUTHORITY SECTION:
        .                       10800   IN      SOA     a.root-servers.net. nstld.verisign-grs.com. 2026112600 1800 900 604800 86400

* **Déduction :** Le `resolver` résout correctement les noms publics via Internet (`google.com`), mais échoue sur le domaine interne `woodytoys.lab` (`NXDOMAIN`) en recevant une réponse négative d'un serveur racine public (`a.root-servers.net.`).

#### 4. Capture et analyse réseau avec Wireshark
* **Outil et lien :** Capture **Wireshark** lancée sur le lien entre le `Switch` et l'interface `eth0` du serveur `resolver` (`192.168.0.2`) pendant l'exécution de `dig www.woodytoys.lab` sur `direction`.
* **Résultat attendu :** Après réception de la requête du client (`192.168.0.11` $\rightarrow$ `192.168.0.2`), le `resolver` doit émettre une requête DNS vers le serveur autoritaire interne `soa` (`192.168.0.2` $\rightarrow$ `192.168.0.3`).
* **Résultat obtenu :**

> **[SCREENSHOT 4 : Capture Wireshark sur le lien du `resolver`]**
> *Glisser-déposer ici ta capture Wireshark montrant les trames 4 et 5 (`Standard query 0xfa69` et `No such name ... SOA a.root-servers.net`).*

![capture wireshark](https://github.com/user-attachments/assets/822b0c2f-4ff0-413e-8f9e-80dd93b05ab9)
* **Déduction :** Sur la trame 4, le client `192.168.0.11` interroge bien `192.168.0.2` pour `A www.woodytoys.lab`. Sur la trame 5, `192.168.0.2` répond immédiatement `No such name` avec l'autorité `a.root-servers.net`, **sans aucun échange vers `192.168.0.3`**. Le `resolver` traite donc `woodytoys.lab` comme un domaine Internet public.

#### 5. Inspection des logs du service DNS sur le `resolver` (`named -g`)
* **Outil et machine :** Logs de démarrage de `named -g` sur le serveur `resolver` (`192.168.0.2`).
* **Résultat attendu :** Chargement d'une zone de transfert (`forward` ou `stub`) pour `woodytoys.lab` et `0.168.192.in-addr.arpa`.
* **Résultat obtenu :** Seules les `automatic empty zone` (RFC 1918) et `managed-keys-zone` apparaissent au démarrage.

> **[SCREENSHOT 5 : Logs de démarrage `named -g` sur `resolver`]**
> *Glisser-déposer ici ta capture des logs `named -g` du `resolver` montrant les lignes `automatic empty zone` et `all zones loaded`.*


![Logs de démarrage named -g sur resolver](https://github.com/user-attachments/assets/4fe906c9-9517-4c38-9548-d5282faf4da5)

* **Déduction :** Aucune zone locale ou règle de transfert pour `woodytoys.lab` n'est chargée par `named` sur le `resolver`.

## 3. Identification et description du problème

1. **Synthèse et hypothèse :**
   * La connectivité IP (couche 3), l'attribution DHCP et l'écoute sur le port TCP/UDP 53 (couche 4) sont opérationnelles.
   * Le serveur autoritaire `soa` (`192.168.0.3`) héberge bien les zones `woodytoys.lab` et `0.168.192.in-addr.arpa`.
   * Les indices récoltés via `dig`, Wireshark et les logs `named -g` montrent que le serveur `resolver` (`192.168.0.2`) interroge les serveurs racines Internet (`.`) pour résoudre `woodytoys.lab` au lieu de transférer ces requêtes vers `192.168.0.3`.
   * **Hypothèse :** La configuration BIND du `resolver` ne déclare pas de transfert conditionnel (`type forward`) pour les zones `woodytoys.lab` et `0.168.192.in-addr.arpa` vers `192.168.0.3`.

2. **Vérification dans les fichiers de configuration :**
   En consultant `/etc/bind/named.conf.local`, `/etc/bind/named.conf` et `/etc/bind/named.conf.options` sur le `resolver`, on confirme le diagnostic et on relève trois problèmes :
   * Le fichier `/etc/bind/named.conf.local` est vierge (toutes les lignes sont commentées).
   * Le fichier principal `/etc/bind/named.conf` ne contient pas la directive `include "/etc/bind/named.conf.local";` (une première tentative d'ajout dans `named.conf.local` seul est donc restée sans effet tant que le fichier n'était pas inclus dans `named.conf`).
   * Dans `/etc/bind/named.conf.options`, `dnssec-validation auto;` est actif alors que la zone interne `woodytoys.lab` n'est pas signée.

        / # cat /etc/bind/named.conf
        options {
                directory "/var/cache/bind";
                allow-recursion {
                        192.168.0.0/24;
                        127.0.0.1/32;
                };
                listen-on { any; };
                listen-on-v6 { none; };
                pid-file "/var/run/named/named.pid";
                allow-transfer { none; };
                dnssec-validation auto;
        };

        zone "." IN {
                type hint;
                file "/usr/share/dns/root.hints";
        };
        // Absence de : include "/etc/bind/named.conf.local";

## 4. Proposition de solution

1. **Changements effectués sur le serveur `resolver` (`192.168.0.2`) :**
   * Déclaration des zones de transfert directe et inverse vers `192.168.0.3` dans `/etc/bind/named.conf.local` :

         zone "woodytoys.lab" {
             type forward;
             forward only;
             forwarders { 192.168.0.3; };
         };

         zone "0.168.192.in-addr.arpa" {
             type forward;
             forward only;
             forwarders { 192.168.0.3; };
         };

   * Désactivation de la validation DNSSEC dans `/etc/bind/named.conf.options` (`dnssec-validation no;`).
   * Ajout de l'inclusion `include "/etc/bind/named.conf.local";` à la fin de `/etc/bind/named.conf`.
   * Vérification de la syntaxe avec `named-checkconf` et redémarrage du service avec `named -g`.

2. **Validation de la résolution :**
   En reproduisant les requêtes DNS depuis le poste client `direction` (`192.168.0.11`), on obtient désormais le statut **`NOERROR`** pour la résolution directe interne (`dig www.woodytoys.lab`), la résolution inverse (`dig -x 192.168.0.4`) et la résolution externe (`dig google.com`) :

        root@direction:/# dig www.woodytoys.lab
        ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 10739
        ;; ANSWER SECTION:
        www.woodytoys.lab.      86400   IN      A       192.168.0.4

        root@direction:/# dig -x 192.168.0.4
        ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 57904
        ;; ANSWER SECTION:
        4.0.168.192.in-addr.arpa. 86400 IN      PTR     www.woodytoys.lab.

        root@direction:/# dig google.com
        ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 53104
        ;; ANSWER SECTION:
        google.com.             300     IN      A       142.251.168.102

> **[SCREENSHOT 6 : Validation finale des requêtes `dig` sur `direction`]**
> *Glisser-déposer ici tes captures du terminal `direction` montrant les trois commandes `dig` en statut `NOERROR`.*

![Validation résolution directe dig www.woodytoys.lab](https://github.com/user-attachments/assets/3d188b7a-a024-4c5f-b891-a82f1eef35fe)

![Validation résolution inverse ](https://github.com/user-attachments/assets/2aac7fea-f7a8-4599-8f66-0cfc30c6b336)



Le bug est résolu : les utilisateurs du réseau `woodytoys.lab` peuvent accéder aux services internes et naviguer sur Internet.


