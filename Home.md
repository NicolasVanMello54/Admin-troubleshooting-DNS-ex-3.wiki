# Troubleshooting DNS - Situation 3

* Auteur(s) : Nicolas Van Mello
* Date : 26 novembre 2026
* Exercice : Situation 3
* Usage des IAG : Utilisation d'un assistant IA pour la vérification de la syntaxe BIND et la structuration du rapport selon le template.

## 1. Bug Report

* Retour utilisateurs : le directeur et les employés se plaignent de problèmes de connexion Internet et d'accès aux services internes de l'entreprise (`woodytoys.lab`).
* Le bug est reproductible en utilisant la simulation GNS3 fournie (`Labo-Admin-I-2024-troubleshooting-dns-3`). Pour cela :
  * Démarrer le logiciel GNS3 et la VM fournie, en s'assurant que cette dernière dispose d'une connectivité Internet.
  * Démarrer les deux postes clients (`direction`, `atelier`) et les cinq serveurs (`dhcp`, `resolver`, `soa`, `www`, `mail`).
  * Sur le serveur DHCP : lancer la commande `dhcpd -d` dans le répertoire `/etc/dhcp/`.
  * Sur les serveurs DNS (`resolver` et `soa`) : lancer la commande `named -g` dans le répertoire `/etc/bind/`.

Voici le schéma représentant l'infrastructure analysée, avec son adressage IP :

> **[SCREENSHOT 1 : Schéma de la topologie GNS3 (`woodytoys.lab`)]**
> *Glisser-déposer ici ta capture complète du réseau GNS3 avec tous les nœuds allumés en vert.*

* Pour mettre en évidence le bug, ouvrir une console sur le poste `direction` et tester l'accès au site web interne de l'entreprise via `ping www.woodytoys.lab` (ou `dig www.woodytoys.lab`) : la résolution échoue.

        root@direction:/# ping www.woodytoys.lab
        ping: www.woodytoys.lab: Name or service not known

## 2. Collecte des symptômes

Pour les symptômes, nous allons procéder couche par couche : Couche réseau, couche transport puis couche applicative.

### Connectivité réseau

Pour vérifier la connectivité IP interne et Internet, on effectue un `ping` vers le serveur web interne (`192.168.0.4`) et vers un hôte distant (`8.8.8.8`), après avoir vérifié que le client a bien reçu son bail DHCP (`192.168.0.11/24`, passerelle `192.168.0.254`).

=> Résultat attendu : Réception de messages ICMP Echo Reply.

=> Résultat obtenu : Les machines répondent bien aux sondes Ping, cfr ci-dessous.

        root@direction:/# ip a
        10: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
            link/ether 7e:54:79:67:e4:32 brd ff:ff:ff:ff:ff:ff
            inet 192.168.0.11/24 scope global eth0
               valid_lft forever preferred_lft forever
        root@direction:/# ip route
        default via 192.168.0.254 dev eth0 metric 210
        192.168.0.0/24 dev eth0 proto kernel scope link src 192.168.0.11

**Conclusion : les postes clients disposent bien d'une connectivité IP et le routage fonctionne.**

### Couche Transport

Comme nous soupçonnons que le problème se situe au niveau du service DNS, on va s'assurer que les serveurs DNS répondent bien au niveau de la couche transport. Pour cela :

* On vérifie sur le serveur `resolver` (`192.168.0.2`) si le logiciel `named` est bien à l'écoute sur le port TCP/UDP 53, avec la commande `netstat -tuln` (BusyBox) :

        / # netstat -tuln
        Active Internet connections (only servers)
        Proto Recv-Q Send-Q Local Address           Foreign Address         State
        tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN
        tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN
        udp        0      0 192.168.0.2:53          0.0.0.0:*
        udp        0      0 127.0.0.1:53            0.0.0.0:*

> **[SCREENSHOT 2 : Sortie de `netstat -tuln` sur le serveur `resolver`]**
> *Glisser-déposer ici ta capture du terminal `resolver` montrant les ports `192.168.0.2:53` en écoute.*

Le serveur DNS (`named`) est bien à l'écoute sur le port TCP et UDP 53 sur son interface réseau (`192.168.0.2:53`). Il est donc joignable par les postes clients.

**Conclusion : la couche transport semble fonctionner comme attendu.**

### Couche applicative

Puisque les couches 3 et 4 sont fonctionnelles, le problème se situe au niveau applicatif (DNS).

#### Vérification de la configuration du client

On vérifie d'abord que le client `direction` interroge bien le bon serveur DNS en consultant `/etc/resolv.conf` :

        root@direction:/# cat /etc/resolv.conf
        search woodytoys.lab
        nameserver 192.168.0.2

Le client pointe bien vers `192.168.0.2` (`resolver`). Le service DHCP a donc transmis la bonne configuration DNS.

#### Vérification du serveur autoritaire `soa` (`192.168.0.3`)

On soupçonne dans un premier temps que le serveur autoritaire `soa` (`192.168.0.3`), qui héberge la zone interne `woodytoys.lab`, présente une erreur de syntaxe empêchant le chargement de la zone. On inspecte ses logs de démarrage en direct via `named -g` :

        26-Nov-2026 17:17:55.046 listening on IPv4 interface eth0, 192.168.0.3#53
        26-Nov-2026 17:17:55.052 zone 0.168.192.in-addr.arpa/IN: loaded serial 2024111501
        26-Nov-2026 17:17:55.054 zone woodytoys.lab/IN: loaded serial 2024111501
        26-Nov-2026 17:17:55.055 all zones loaded
        26-Nov-2026 17:17:55.058 running

> **[SCREENSHOT 3 : Logs de démarrage `named -g` sur `soa`]**
> *Glisser-déposer ici ta capture de la console `soa` montrant le chargement des deux zones (`serial 2024111501`).*

**Conclusion : le serveur autoritaire `soa` a chargé ses zones directe et inverse sans aucune erreur. Le problème ne vient pas de `soa`.**

#### Vérification du fonctionnement du résolveur DNS (`192.168.0.2`)

On teste maintenant la résolution de noms directement depuis le `resolver` vers un domaine externe (`google.com`) puis vers le domaine interne (`www.woodytoys.lab`) à l'aide de l'outil `dig` :

        / # dig google.com
        ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4105
        ;; flags: qr rd ra; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 1
        ;; ANSWER SECTION:
        google.com.             300     IN      A       142.251.168.113

        / # dig www.woodytoys.lab
        ;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 12855
        ;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
        ;; AUTHORITY SECTION:
        .                       10800   IN      SOA     a.root-servers.net. nstld.verisign-grs.com. 2026112600 1800 900 604800 86400

On constate que `google.com` est résolu sans erreur (`NOERROR`), alors que `www.woodytoys.lab` renvoie `NXDOMAIN` avec comme autorité `a.root-servers.net.` (les serveurs racines Internet).

Pour confirmer ce comportement sur le réseau, on lance une capture **Wireshark** sur le lien entre le switch et le `resolver` lors d'un `dig www.woodytoys.lab` depuis `direction` :

> **[SCREENSHOT 4 : Capture Wireshark sur le lien du `resolver`]**
> *Glisser-déposer ici ta capture Wireshark montrant la trame 4 (`Standard query 0xfa69 A www.woodytoys.lab`) et la trame 5 (`Standard query response 0xfa69 No such name A www.woodytoys.lab SOA a.root-servers.net`).*

Cette trace Wireshark nous montre :
* **Trame 4 :** Le client `192.168.0.11` envoie bien la requête DNS `A www.woodytoys.lab` au résolveur `192.168.0.2`.
* **Trame 5 :** Le résolveur `192.168.0.2` répond immédiatement `No such name` en citant l'autorité de la racine Internet (`a.root-servers.net`).
* **Absence de trafic vers `192.168.0.3` :** Aucune requête n'est transmise au serveur autoritaire interne `soa`.

En inspectant les logs de démarrage `named -g` du `resolver`, on observe qu'il ne charge que les zones vides par défaut (`automatic empty zone`) et `managed-keys-zone`, sans aucune mention de `woodytoys.lab` :

> **[SCREENSHOT 5 : Logs de démarrage `named -g` sur `resolver`]**
> *Glisser-déposer ici ta capture des logs `named -g` du `resolver` montrant les lignes `automatic empty zone` et `all zones loaded`.*

**Conclusion : le résolveur ne sait pas qu'il doit transférer les requêtes `woodytoys.lab` vers le serveur `soa` (`192.168.0.3`) et interroge les serveurs racines publics.**

## 3. Identification et description du problème

Faisons une synthèse des étapes de l'analyse et leurs conclusions :

* La connectivité réseau (couche 3), la configuration IP/DNS fournie par DHCP au client et l'écoute sur le port 53 (couche 4) sont correctes : le problème est à la couche applicative.
* Le serveur autoritaire `soa` (`192.168.0.3`) fonctionne correctement et héberge bien la zone `woodytoys.lab` ainsi que sa zone inverse.
* L'output de `dig` et l'analyse Wireshark montrent que le `resolver` (`192.168.0.2`) résout les noms publics (`google.com`) mais interroge les serveurs racines (`.`) pour `woodytoys.lab` au lieu de transférer la requête à `192.168.0.3`.
* En consultant les logs `named -g` sur le `resolver`, on confirme qu'aucune zone interne n'est chargée.

En consultant les fichiers de configuration `/etc/bind/named.conf.local`, `/etc/bind/named.conf` et `/etc/bind/named.conf.options` sur le `resolver`, on trouve trois éléments :

1. Le fichier `/etc/bind/named.conf.local` est vide (toutes les lignes sont commentées) : aucune zone de transfert (`forward`) n'est définie vers `192.168.0.3`.
2. Le fichier principal `/etc/bind/named.conf` ne contient pas la directive `include "/etc/bind/named.conf.local";` (ce qui est une erreur classique : modifier `named.conf.local` seul reste sans effet tant qu'il n'est pas inclus dans `named.conf`).
3. Dans `/etc/bind/named.conf.options`, `dnssec-validation auto;` est activé alors que la zone interne `woodytoys.lab` n'est pas signée.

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
                dnssec-validation no;
        };

        zone "." IN {
                type hint;
                file "/usr/share/dns/root.hints";
        };
        // MANQUE : include "/etc/bind/named.conf.local";

L'origine du bug est donc identifiée.

## 4. Proposition de solution

Le problème se solutionne en configurant le transfert conditionnel (`forward`) pour les zones directe et inverse vers `192.168.0.3` sur le serveur `resolver` :

1. Ajouter dans `/etc/bind/named.conf.local` :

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

2. Ajouter l'inclusion `include "/etc/bind/named.conf.local";` à la fin de `/etc/bind/named.conf` et s'assurer que `dnssec-validation no;` est défini dans les options.
3. Vérifier la syntaxe avec `named-checkconf` et redémarrer le service via `named -g`.

Pour vérifier que le bug est bien corrigé, il suffit de reproduire les requêtes de résolution directe, inverse et externe depuis le poste client `direction` :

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

On peut cette fois constater que les noms internes (`www.woodytoys.lab` et son enregistrement inverse `PTR`) ainsi que les noms externes (`google.com`) sont correctement résolus en IP (`status: NOERROR`). Les utilisateurs peuvent à nouveau accéder aux services de l'entreprise et naviguer sur Internet.
