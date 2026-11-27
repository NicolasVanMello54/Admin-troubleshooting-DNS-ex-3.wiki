# Troubleshooting DNS - Situation 3

- Auteur(s) : Nicolas Van Mello
- Date : 26 novembre 2026
- Exercice : Situation 3
- Usage des IAG : Utilisation d'un assistant IA (Gemini) pour m'aider à structurer ma démarche et vérifier la syntaxe BIND9 (détails en annexe).

---

## 1. Bug Report

Le labo tourne dans une simulation réseau sous GNS3 (VM Ubuntu 64 bits) composée de conteneurs Docker Linux sous BusyBox v1.30.1 et de serveurs DNS BIND 9.18.28. Le directeur et les employés de l'entreprise signalent qu'ils n'arrivent plus à accéder aux services internes du domaine woodytoys.lab et rencontrent des soucis pour naviguer sur Internet.

Pour reproduire le problème, il suffit de démarrer l'ensemble des équipements du labo (router, dhcp, resolver, soa, www, mail, direction et atelier), puis de lancer manuellement le service DHCP sur dhcp avec la commande `dhcpd -d` depuis `/etc/dhcp/` et le service DNS sur resolver et soa avec `named -g` depuis `/etc/bind/`.

![Schéma de la topologie GNS3](https://github.com/user-attachments/assets/fb03e79d-cbbb-4b90-8d8d-e0420380b3d4)

Une fois l'environnement démarré, un test depuis le poste direction montre que l'accès au site interne www.woodytoys.lab échoue immédiatement, alors que l'on devrait joindre l'adresse 192.168.0.4.

    root@direction:/# ping www.woodytoys.lab
    ping: www.woodytoys.lab: Name or service not known

---

## 2. Collecte des symptômes

Afin d'identifier l'origine de la panne sans ouvrir directement les fichiers de configuration, j'ai procédé étape par étape en remontant les couches réseau.

### Couche réseau

J'ai commencé par vérifier la configuration IP attribuée par DHCP ainsi que la connectivité de base sur le poste direction à l'aide des commandes `ip a`, `ip route` et `ping 8.8.8.8`. On s'attend à recevoir une adresse dans le sous-réseau 192.168.0.0/24, une passerelle par défaut vers 192.168.0.254 et des réponses aux pings.

Après le démarrage du service DHCP, le client obtient bien l'adresse 192.168.0.11/24 avec la route par défaut attendue, et les pings vers le réseau local comme vers Internet passent sans perte de paquets.

    root@direction:/# ip a
    10: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
        link/ether 7e:54:79:67:e4:32 brd ff:ff:ff:ff:ff:ff
        inet 192.168.0.11/24 scope global eth0
           valid_lft forever preferred_lft forever
    root@direction:/# ip route
    default via 192.168.0.254 dev eth0 metric 210
    192.168.0.0/24 dev eth0 proto kernel scope link src 192.168.0.11

Le DHCP et le routage IP fonctionnent donc correctement.

### Couche Transport

J'ai ensuite vérifié sur le serveur resolver (192.168.0.2) que le démon DNS était bien en écoute sur le port 53 en TCP et en UDP à l'aide de la commande `netstat -tuln`.

    / # netstat -tuln
    Active Internet connections (only servers)
    Proto Recv-Q Send-Q Local Address           Foreign Address         State
    tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN
    tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN
    udp        0      0 192.168.0.2:53          0.0.0.0:*
    udp        0      0 127.0.0.1:53            0.0.0.0:*

![Sortie de netstat -tuln sur resolver](https://github.com/user-attachments/assets/cf26895d-482d-46f9-a0fe-606e579d90ac)

Le service `named` écoute bien sur les interfaces et les ports attendus, ce qui écarte un souci au niveau de la couche transport.

### Couche applicative

Le dysfonctionnement se situe donc au niveau du service DNS lui-même. J'ai d'abord contrôlé le fichier `/etc/resolv.conf` sur le client direction pour m'assurer qu'il interrogeait le bon serveur.

    root@direction:/# cat /etc/resolv.conf
    search woodytoys.lab
    nameserver 192.168.0.2

Le poste client pointe bien vers 192.168.0.2.

Ma première piste s'est portée sur le serveur autoritaire soa (192.168.0.3), chargé d'héberger les zones de woodytoys.lab. En observant sa console de démarrage via `named -g`, on constate pourtant que les zones directe et inverse se chargent sans erreur (numéro de série 2024111501) et que le service passe bien à l'état running. Les quelques alertes network unreachable visibles dans les logs concernent uniquement des tentatives IPv6 vers les serveurs racines, ce qui est normal dans ce labo configuré uniquement en IPv4.

> **[GLISSE ICI TA CAPTURE `Screenshot 2026-11-26 181809.jpg` (logs soa) ET CONVERTIS LA BALISE EN `![Logs soa](URL)`]**

Le serveur soa étant hors de cause, j'ai testé la résolution directement sur resolver avec les commandes `dig google.com` et `dig www.woodytoys.lab`. Alors que la requête externe renvoie bien un statut NOERROR, la requête interne échoue avec un statut NXDOMAIN et cite a.root-servers.net. dans la section d'autorité.

    / # dig www.woodytoys.lab
    ;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 12855
    ;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1
    ;; AUTHORITY SECTION:
    .                       10800   IN      SOA     a.root-servers.net. nstld.verisign-grs.com. 2026112600 1800 900 604800 86400

Une capture Wireshark réalisée sur le lien entre le switch et resolver confirme ce comportement :

> **[GLISSE ICI TA CAPTURE WIRESHARK (trames 4 et 5) ET CONVERTIS LA BALISE EN `![Capture Wireshark](URL)`]**

Sur la trame 4, le client 192.168.0.11 envoie sa requête pour www.woodytoys.lab à 192.168.0.2. Sur la trame 5, le résolveur lui répond immédiatement No such name en citant les serveurs racines publics, sans envoyer le moindre paquet vers le serveur autoritaire 192.168.0.3. Enfin, les logs `named -g` du résolveur montrent qu'il ne charge que les zones vides par défaut (automatic empty zone).

> **[GLISSE ICI TA CAPTURE `Screenshot 2026-11-26 182558.jpg` (logs resolver) ET CONVERTIS LA BALISE EN `![Logs resolver](URL)`]**

On en déduit que le résolveur ignore l'existence du serveur autoritaire local et tente de résoudre le domaine interne sur Internet.

---

## 3. Identification et description du problème

En recoupant les indices récoltés sur les trois couches, on sait que le réseau et le transport sont sains et que le serveur autoritaire soa est opérationnel. Les tests `dig` et la capture Wireshark montrent que resolver traite woodytoys.lab comme un domaine public au lieu de relayer les requêtes vers 192.168.0.3. L'hypothèse la plus probable est donc l'absence de règles de transfert conditionnel sur le résolveur.

L'inspection des fichiers de configuration dans `/etc/bind/` sur resolver confirme cette hypothèse et révèle trois oublis :
- Le fichier `/etc/bind/named.conf.local` est entièrement commenté et ne définit aucune zone de transfert vers 192.168.0.3.
- Le fichier principal `/etc/bind/named.conf` ne contient pas la directive `include "/etc/bind/named.conf.local";`, ce qui empêche la prise en compte des zones locales.
- L'option `dnssec-validation auto;` est activée dans `/etc/bind/named.conf.options`, ce qui pose problème pour une zone interne non signée.

        / # cat /etc/bind/named.conf
        options {
                directory "/var/cache/bind";
                allow-recursion { 192.168.0.0/24; 127.0.0.1/32; };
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
        // Il manque : include "/etc/bind/named.conf.local";

---

## 4. Proposition de solution

Pour corriger le problème sur resolver, j'ai d'abord déclaré les zones de transfert directe et inverse vers 192.168.0.3 dans `/etc/bind/named.conf.local` :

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

J'ai ensuite désactivé la validation DNSSEC en passant `dnssec-validation` à `no` dans `/etc/bind/named.conf.options`, puis j'ai ajouté `include "/etc/bind/named.conf.local";` à la fin de `/etc/bind/named.conf`. Après avoir validé la syntaxe avec `named-checkconf` et redémarré le démon avec `named -g`, j'ai relancé les tests depuis le poste direction.

Les résolutions directe (`dig www.woodytoys.lab` vers 192.168.0.4), inverse (`dig -x 192.168.0.4` vers www.woodytoys.lab.) et externe (`dig google.com`) renvoient toutes désormais un statut NOERROR :

> **[GLISSE ICI TES 2 CAPTURES FINALES `dig` SUR direction ET CONVERTIS LES BALISES EN `![Validation dig](URL)`]**

Le dysfonctionnement est résolu : les employés peuvent à nouveau joindre les services internes de woodytoys.lab ainsi qu'Internet.

---

## Annexe : Compte-rendu d'usage des IAG

- **Prompt 1 :** Demande d'aide pour appliquer la démarche de troubleshooting couche par couche sur le labo GNS3 DNS (Situation 3) sans consulter les fichiers de configuration avant d'avoir posé une hypothèse.
  - *Réponse / Usage :* Rappel de la méthodologie (réseau, transport, applicatif) et utilisation de l'Auxiliary Console dans GNS3 pour contourner le blocage des logs de `named -g`.
- **Prompt 2 :** Analyse des résultats `dig www.woodytoys.lab` (NXDOMAIN avec autorité a.root-servers.net) et de la capture Wireshark montrant l'absence de trafic vers 192.168.0.3.
  - *Réponse / Usage :* Confirmation de l'absence de forwarders conditionnels vers 192.168.0.3 et vérification de la syntaxe des blocs `zone` et de la directive `include "/etc/bind/named.conf.local";`.
- **Prompt 3 :** Relecture et reformulation du rapport dans un style plus fluide et naturel conforme au template Wiki de l'EPHEC.
  - *Réponse / Usage :* Mise en forme finale en 4 sections et rédaction de ce compte-rendu.