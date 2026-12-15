---
title: "Détecter les intrusions avec Suricata"
description: "Découvre le rôle des IDS et IPS, leurs méthodes de détection (signatures, heuristique, anomalies) et utilise l'outil open source Suricata pour analyser un fichier pcap."
show_toc: true
---

## 🗣️ Introduction

Cette ressource aborde la sécurité des réseaux informatiques en se concentrant sur les systèmes de détection et de prévention d'intrusions (`IDS / IPS`) et l'utilisation de l'outil open source `Suricata`.

## 📚 Pré-requis

Avant de commencer cette ressource, il est préférable de savoir déjà :

- Utiliser un terminal
- Avoir des connaissances de base en réseaux
- Comprendre les concepts de sécurité réseau

## 🤓 Objectifs

- ✅ Comprendre l'importance de la sécurité réseau
- ✅ Découvrir les systèmes de détection et de prévention d'intrusions `IDS / IPS`
- ✅ Apprendre à utiliser `Suricata` pour monitorer et sécuriser un réseau

## 📖 L'importance de la sécurité réseau

La sécurité réseau est cruciale pour protéger les données sensibles et les ressources informatiques contre les menaces potentielles.

Les cyberattaques peuvent entraîner des pertes de données, des interruptions de service, et des dommages financiers importants.

Les stratégies de sécurité réseau incluent des pare-feu, des VPN, des systèmes de détection d'intrusions (`IDS`), et des systèmes de prévention d'intrusions (`IPS`).

Ces outils travaillent ensemble pour surveiller et protéger les réseaux contre les menaces.

## 📖 Les IDS / IPS

Les systèmes de détection d'intrusion et les systèmes de prévention d'intrusions sont des technologies clés pour la sécurité réseau :

- **IDS** : Surveille le trafic réseau à la recherche d'activités suspectes ou malveillantes et alerte les administrateurs sans prendre d'action directe.

- **IPS** : En plus de détecter les intrusions, prend des mesures pour bloquer ou prévenir ces menaces en temps réel, comme la fermeture de connexions ou le blocage de paquets.

Les IDS et IPS fonctionnent en utilisant des **signatures de menaces connues**, des **analyses heuristiques**, ou des **comportements anormaux** pour identifier les activités suspectes.

## 📖 Détection par signature

La détection par signature est une méthode utilisée pour identifier des menaces connues sur un réseau.

Cette méthode repose sur des bases de données de signatures, qui sont des modèles ou des motifs d'activités malveillantes préalablement identifiés.

Les signatures peuvent inclure des chaînes spécifiques dans les paquets réseau, des schémas de trafic inhabituels, ou des comportements caractéristiques de logiciels malveillants.

Lorsqu'une signature correspond à un trafic observé, une alerte est déclenchée :

- **Correspondance exacte** : Les paquets entrants sont comparés avec des signatures prédéfinies. Par exemple, une signature peut correspondre à un exploit connu pour une vulnérabilité spécifique.

- **Mises à jour des signatures** : Les signatures sont régulièrement mises à jour pour inclure les dernières menaces, nécessitant un entretien régulier pour garantir l'efficacité contre les nouvelles attaques.

- **Avantages** : Cette méthode est rapide et efficace pour les menaces connues.

- **Inconvénients** : Elle ne peut pas détecter les attaques inconnues ou les menaces sans signature définie, ce qui la rend moins efficace contre les nouvelles variantes de malwares ou les attaques "zero-day".

## 📖 Analyse heuristique

L'analyse heuristique est une méthode utilisée pour détecter des menaces en se basant sur des techniques d'analyse comportementale et de prédiction.

Contrairement à la détection par signature, qui repose sur des modèles connus, l'analyse heuristique tente d'identifier des comportements suspects en analysant le contexte et les actions des paquets réseau.

- **Détection proactive** : Cette méthode permet de repérer des attaques inconnues ou des variantes de menaces existantes en analysant les caractéristiques des paquets, telles que des commandes inhabituelles ou des séquences de connexions anormales.

- **Avantages** : Elle peut détecter des menaces nouvelles ou modifiées qui n'ont pas encore de signature spécifique, ce qui en fait un outil puissant contre les attaques "zero-day".

- **Inconvénients** : L'analyse heuristique peut générer un nombre plus élevé de faux positifs, car elle repose sur des modèles comportementaux qui ne sont pas toujours précis.

## 📖 Détection de comportements anormaux

La détection de comportements anormaux, ou détection basée sur les anomalies, identifie les menaces en repérant des déviations par rapport à un comportement réseau normal préétabli.

Cette méthode repose sur l'apprentissage des modèles de trafic réseau habituel pour chaque système ou utilisateur, et génère des alertes lorsque des activités sortant de ces modèles sont détectées.

- **Surveillance continue** : En observant continuellement le trafic réseau, cette méthode crée une ligne de base de ce qui est considéré comme normal. Les déviations significatives de cette ligne de base sont marquées comme potentiellement malveillantes.

- **Utilisation de l'apprentissage machine** : Les systèmes plus avancés peuvent utiliser des algorithmes d'apprentissage machine pour affiner constamment leur compréhension des comportements normaux et réduire les faux positifs.

- **Avantages** : Très efficace pour détecter des attaques ciblées ou des comportements malveillants qui ne suivent pas les schémas connus des attaques traditionnelles.

- **Inconvénients** : Peut nécessiter un temps d'apprentissage initial important pour établir des profils de comportement normaux et peut également être sensible aux faux positifs.

## 📖 Suricata : IDS/IPS Open Source

Suricata est une solution open source qui offre des fonctionnalités avancées d'IDS, IPS, et de capture de paquets. Elle est capable de détecter les menaces en temps réel grâce à l'analyse de flux et d'autres méthodes.

### Principales fonctionnalités de Suricata

- **Détection et prévention** : Suricata peut agir en tant qu'IDS ou IPS selon la configuration.
- **Analyse des protocoles** : Suricata comprend une large gamme de protocoles et peut décoder des flux complexes, offrant ainsi une vue détaillée du trafic réseau.
- **Capture de paquets** : Suricata peut enregistrer les paquets pour une analyse ultérieure, ce qui est utile pour l'investigation post-incident.
- **Performances** : Grâce à son architecture multi-thread, Suricata est capable de gérer de grandes quantités de trafic en temps réel.

## 📖 Modes de fonctionnement de Suricata

Suricata peut fonctionner dans plusieurs modes qui permettent de l'adapter aux besoins spécifiques de la sécurité réseau :

1. **Mode IDS** : Dans ce mode, Suricata surveille le trafic réseau et génère des alertes en cas d'anomalies. Il n'interfère pas directement avec le trafic mais enregistre les incidents pour une revue ultérieure.

    Exemple de commande pour lancer Suricata en mode IDS :
    ```shell
    $ sudo suricata -c /etc/suricata/suricata.yaml -i eth0
    ```

    Cette commande utilise l'interface `eth0` pour surveiller le trafic en se basant sur le fichier de configuration spécifié.

2. **Mode IPS** : En mode IPS, Suricata non seulement détecte mais empêche les intrusions en bloquant les paquets malveillants. Ce mode nécessite une configuration en ligne où le trafic passe à travers Suricata.

    Sous Linux, le mode IPS le plus courant s'appuie sur NFQUEUE : le pare-feu envoie les paquets à Suricata, qui décide de les laisser passer ou de les bloquer. Exemple pour le trafic qui traverse la machine :
    ```shell
    $ sudo iptables -I FORWARD -j NFQUEUE
    $ sudo suricata -c /etc/suricata/suricata.yaml -q 0
    ```

    L'option `-q 0` indique à Suricata de traiter la file NFQUEUE numéro 0. Ce mode suppose que Suricata ait été compilé avec le support NFQ : vérifie que `NFQ` apparaît dans la sortie de `suricata --build-info`. Seules les règles dont l'action est `drop` ou `reject` bloquent des paquets ; les règles `alert` se contentent de générer une alerte. Une autre méthode existe avec AF_PACKET : Suricata fait le pont entre deux interfaces réseau (`copy-mode: ips` dans `suricata.yaml`).

3. **Analyse hors ligne d'un fichier pcap** : au lieu d'écouter une interface, Suricata lit un fichier de capture déjà enregistré et lui applique ses règles. Ce mode est utile pour des investigations forensiques après une attaque.

    Exemple de commande pour analyser un fichier de capture :
    ```shell
    $ suricata -c /etc/suricata/suricata.yaml -r traffic.pcap
    ```

    Cette commande lit le fichier `traffic.pcap` et génère les alertes comme si le trafic passait en direct.  
    Pour qu'en fonctionnement normal Suricata **enregistre** lui-même les paquets au format pcap, il faut activer la sortie `pcap-log` dans `suricata.yaml`.

4. **Extraction de fichiers** : Suricata peut extraire les fichiers transmis sur le réseau (HTTP, HTTP2, SMTP, FTP, NFS et SMB), ce qui est utile pour l'analyse de fichiers suspects ou l'extraction de données dans des investigations.

    Ce n'est pas une option de la ligne de commande : l'extraction s'active dans `suricata.yaml`, avec la sortie `file-store` :
    ```yaml
    outputs:
      - file-store:
          version: 2
          enabled: yes
    ```

    Suricata se lance ensuite normalement (`sudo suricata -c /etc/suricata/suricata.yaml -i eth0`). Les fichiers désignés par les règles contenant le mot-clé `filestore` sont enregistrés dans le dossier `filestore` du répertoire de logs (par défaut `/var/log/suricata/`).

## 📖 Fichier pcap et analyse

Un fichier **pcap** (Packet Capture) est un format de fichier utilisé pour capturer et enregistrer des paquets de données qui circulent sur un réseau.

Ces fichiers sont générés par des outils de capture de paquets comme **Wireshark**, **tcpdump**, ou **Suricata**, et ils sont utilisés pour analyser le trafic réseau dans le but de détecter des anomalies, des erreurs, ou des activités malveillantes.

Les fichiers pcap contiennent toutes les informations des paquets réseau, y compris les en-têtes et les données des paquets, permettant une analyse complète du trafic capturé. Ce type d'analyse est essentiel pour :

- **Déboguer des problèmes réseau** : Identifier les causes de ralentissements, d'erreurs de connexion, ou d'autres problèmes liés au trafic.
- **Analyse de sécurité** : Détecter des intrusions, analyser des comportements suspects, et identifier des attaques potentielles.
- **Forensique réseau** : Enquête sur des incidents de sécurité en examinant les paquets enregistrés pour comprendre comment une attaque a été menée.

### Comment analyser un fichier pcap avec Suricata

Suricata peut être utilisé pour analyser un fichier pcap afin de détecter des menaces ou des comportements anormaux. Voici comment procéder :

1. **Préparation** : Assure-toi que Suricata est installé et configuré correctement avec les règles de détection mises à jour.

2. **Analyse du fichier pcap** : Utilise la commande suivante pour analyser un fichier pcap avec Suricata :
    ```shell
    $ suricata -c /etc/suricata/suricata.yaml -r chemin/vers/fichier.pcap
    ```

    Cette commande demande à Suricata de lire le fichier pcap spécifié et de générer des alertes basées sur les règles configurées.

3. **Interprétation des résultats** : Suricata générera des logs et des alertes qui peuvent être trouvés dans les fichiers de logs généralement dans `/var/log/suricata/`. Les alertes indiqueront les types de menaces détectées, les sources et les destinations des paquets, ainsi que d'autres informations utiles pour l'analyse.

## ☝️ Résumé

La sécurité réseau est essentielle pour protéger les ressources informatiques contre les menaces potentielles. Les IDS et IPS jouent un rôle clé en surveillant et en prévenant les intrusions. Suricata, avec ses capacités de détection, prévention, et capture de paquets, offre une solution robuste et flexible pour sécuriser les réseaux.

Comprendre les différents modes de fonctionnement de Suricata, la détection par signature, et l'analyse de fichiers pcap permet d'optimiser son déploiement en fonction des besoins de sécurité spécifiques d'une infrastructure.

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Quel est le rôle principal d'un IDS ?", "options": ["Bloquer les intrusions", "Surveiller le trafic et générer des alertes", "Modifier les paquets en transit"], "correct": 1}, {"question": "Quel mode de Suricata permet de bloquer les paquets malveillants ?", "options": ["Mode IDS", "Mode IPS", "Extraction de fichiers"], "correct": 1}, {"question": "Quelle commande permet à Suricata d'analyser un fichier pcap déjà enregistré ?", "options": ["suricata -c /etc/suricata/suricata.yaml -i eth0", "suricata -c /etc/suricata/suricata.yaml -q 0", "suricata -c /etc/suricata/suricata.yaml -r traffic.pcap"], "correct": 2}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## 💪 Challenge

Pour ce challenge, tu devras analyser un fichier `pcap` fourni qui contient des exemples de trafic réseau suspect.

Il te faut :

- Configurer Suricata pour analyser le fichier `pcap`.
- Identifier les alertes générées par Suricata.
- Interpréter les résultats pour déterminer les types de menaces détectées.

[Voici le fichier `pcap` à analyser](files/sample.pcap).

### 🧐 Critères d'acceptation

- Suricata doit être configuré correctement pour analyser le fichier `pcap`.
- Les alertes doivent être interprétées avec une explication claire des types de menaces détectées.
- Un rapport doit être produit avec une analyse des résultats et des recommandations pour atténuer les menaces identifiées.
