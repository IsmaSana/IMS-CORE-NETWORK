# Déploiement d'un cœur de réseau IMS avec Kamailio et PyHSS

**Projet de mise en place d'une infrastructure IMS sous Ubuntu 24.04, sans Docker.**

Ce dépôt présente le travail de déploiement, de configuration et de test d'un cœur de réseau **IP Multimedia Subsystem (IMS)** reposant sur des technologies open source.

L'objectif est de mettre en place les principales fonctions d'un réseau IMS, de comprendre leurs interactions et de vérifier l'établissement d'une communication entre deux abonnés IMS.

Le déploiement a été réalisé directement sur une machine virtuelle Ubuntu, avec installation et configuration des différents services.

---

## 1. Présentation du projet

L'IMS est une architecture de réseau permettant la fourniture de services multimédias fondés notamment sur le protocole SIP (Session Initiation Protocol).

Ce projet consiste à déployer un environnement IMS comprenant les principales entités fonctionnelles :

- **P-CSCF** : point de contact entre les terminaux IMS et le cœur de réseau.
- **I-CSCF** : interroge le HSS et participe à la sélection du S-CSCF.
- **S-CSCF** : assure le contrôle des sessions et la gestion de l'enregistrement des abonnés.
- **HSS** : conserve les informations des abonnés et participe aux procédures d'authentification.
- **RTPengine** : assure les fonctions de relais et de gestion des flux multimédias.
- **DNS** : permet la résolution des noms des différentes entités IMS.
- **MariaDB** : assure le stockage des données utilisées par les composants concernés.

## 2. Environnement technique

| Élément | Configuration |
|---|---|
| Système d'exploitation | Ubuntu 24.04 LTS |
| Environnement | Machine virtuelle |
| Déploiement | Installation native, sans Docker |
| Serveur SIP | Kamailio 6.1.5 |
| Serveur HSS | PyHSS |
| Relais média | RTPengine |
| Serveur DNS | Bind9 |
| Système de base de données | MariaDB |
| Protocole de signalisation | SIP |
| Protocole d'interconnexion HSS-CSCF | Diameter |

### Domaine IMS

```text
ims.mnc001.mcc001.3gppnetwork.org
```

### Architecture du réseau IMS

L'architecture mise en place est illustrée ci-dessous.

![Architecture du cœur de réseau IMS](documentation/images/ims_core_network.jpeg)

## 3. Architecture et rôle des composants

### 3.1. Kamailio : les fonctions CSCF

Trois instances distinctes de Kamailio sont utilisées pour assurer les fonctions principales du cœur IMS.

| Entité | Port SIP | Port Diameter | Fonction |
|---|---:|---:|---|
| P-CSCF | 5060 | 3871 | Point d'entrée SIP des abonnés |
| I-CSCF | 4060 | 3869 | Interrogation du HSS et sélection du S-CSCF |
| S-CSCF | 6060 | 3870 | Enregistrement, authentification et contrôle des sessions |

Les trois instances communiquent avec les autres composants selon les procédures IMS configurées.

Les fichiers de configuration correspondants se trouvent dans :

```text
kamailio/kamailio/pcscf/
kamailio/kamailio/icscf/
kamailio/kamailio/scscf/
```

### 3.2. PyHSS : Home Subscriber Server

PyHSS joue le rôle de HSS dans l'architecture.

Il conserve les informations nécessaires à la gestion des abonnés et participe aux procédures d'authentification et d'enregistrement IMS.

| Service | Port |
|---|---:|
| Diameter | 3868 |
| API | 8080 |

Les fichiers et ressources de PyHSS sont organisés dans le dossier :

```text
pyhss/
```

### 3.3. MariaDB : gestion des bases de données

MariaDB assure le stockage des données utilisées par les composants IMS.

Les bases de données Kamailio présentes dans le déploiement sont :

- `pcscf`
- `icscf`
- `SCSCF`

Les fichiers SQL du projet sont regroupés dans :

```text
database/
```

### 3.4. Bind9 : résolution DNS

Bind9 assure la résolution DNS des noms associés au domaine IMS et aux différentes entités du réseau.

Les fichiers de configuration DNS sont disponibles dans :

```text
dns/
```

### 3.5. RTPengine : gestion des flux multimédias

RTPengine est intégré à Kamailio pour assurer les fonctions de traitement et de relais des flux RTP.

| Paramètre | Valeur |
|---|---|
| Interface de contrôle | UDP |
| Adresse de contrôle | 127.0.0.1 |
| Port de contrôle | 2223 |
| Plage de ports RTP | 30000–40000 |

Le fichier de configuration fourni dans le dépôt est :

```text
rtpengine/rtpengine.conf
```

**État de validation :** RTPengine est démarré et détecté par Kamailio. Cependant, la transmission audio de bout en bout entre les deux abonnés n'est pas encore validée.

## 4. Déploiement et configuration

Le déploiement a été réalisé progressivement sur Ubuntu 24.04.

Les principales opérations effectuées sont les suivantes :

1. Préparation de l'environnement Ubuntu.
2. Installation et compilation de Kamailio.
3. Mise en place des trois instances P-CSCF, I-CSCF et S-CSCF.
4. Préparation des bases de données MariaDB.
5. Installation et configuration de PyHSS.
6. Configuration des échanges Diameter entre les CSCF et le HSS.
7. Configuration du domaine IMS avec Bind9.
8. Installation et configuration de RTPengine.
9. Intégration des composants et vérification de leur fonctionnement.
10. Réalisation des tests d'enregistrement et de communication SIP.

Les fichiers de configuration présents dans ce dépôt correspondent aux différents composants du laboratoire. Ils constituent les références de configuration du projet.

### Attention avant reproduction

Les configurations sont adaptées à l'environnement de réalisation. Une reproduction sur une autre machine nécessite notamment de vérifier et d'adapter :

- les adresses IP ;
- les interfaces réseau ;
- les noms d'hôtes et paramètres DNS ;
- les paramètres de connexion aux bases de données ;
- les identifiants et paramètres locaux des services.

Les valeurs de démonstration ne doivent pas être considérées comme universelles.

## 5. Vérification des services

Les captures suivantes présentent des éléments de vérification de l'environnement déployé.

### 5.1. Services IMS

![État des services IMS](documentation/images/ims_services_status.jpeg)

### 5.2. Ports en écoute

![Ports en écoute des composants IMS](documentation/images/ims_listening_ports.jpeg)

Ces vérifications permettent notamment d'observer les services et les ports associés aux composants de l'architecture.

## 6. Tests fonctionnels

Les tests ont été réalisés avec deux abonnés IMS :

- **Alice** : abonné à l'origine de l'appel.
- **Bob** : abonné destinataire de l'appel.

L'objectif était de vérifier l'enregistrement des abonnés et le déroulement de la signalisation SIP lors d'un appel.

### 6.1. Enregistrement des abonnés

Les procédures d'enregistrement IMS-AKA d'Alice et de Bob ont abouti à des réponses `200 OK`.

Le S-CSCF intervient dans la procédure d'enregistrement et fournit notamment les informations de routage de service.

### 6.2. Préparation de Bob

La capture suivante présente l'état du terminal de Bob avant la communication.

![Bob prêt à recevoir l'appel](documentation/images/bob_is_getting_ready_for_the_call.jpeg)

### 6.3. Établissement de l'appel SIP

Un appel a été effectué entre Alice et Bob.

Les principales réponses SIP observées sont :

| Réponse SIP | Signification |
|---|---|
| `100 Trying` | La requête est reçue et en cours de traitement. |
| `180 Ringing` | Le terminal destinataire est alerté. |
| `200 OK` | L'appel est accepté. |

La réception de ces réponses, suivie de l'envoi de l'ACK, confirme le déroulement réussi de la signalisation de l'appel.

La capture ci-dessous présente le test de communication entre Alice et Bob.

![Test d'appel SIP entre Alice et Bob](documentation/images/the_call.jpeg)

### 6.4. Bilan des tests

| Fonctionnalité | Résultat |
|---|---|
| Déploiement des trois fonctions CSCF | Réalisé |
| Enregistrement IMS-AKA d'Alice | Réussi |
| Enregistrement IMS-AKA de Bob | Réussi |
| Communication Diameter avec le HSS | Établie |
| Fonctionnement de PyHSS | Vérifié |
| Intégration de RTPengine | Vérifiée |
| Signalisation SIP entre Alice et Bob | Réussie |
| Transmission audio RTP de bout en bout | Non encore validée |

**Important :** la réussite de la signalisation SIP ne signifie pas nécessairement que le transport audio fonctionne. Dans ce projet, l'établissement du dialogue SIP entre Alice et Bob est réussi, mais la transmission audio de bout en bout reste à finaliser.

## 7. Organisation du dépôt

Le dépôt est organisé par composant afin de faciliter la consultation des fichiers et la compréhension de l'architecture.

```text
IMS-CORE-NETWORK/
│
├── README.md
│
├── database/
│   ├── ims-databases-schema.sql
│   ├── ims-databases.sql
│   └── README.md
│
├── dns/
│   ├── ims.mnc001.mcc001.3gppnetwork.org
│   ├── named.conf.local
│   ├── named.conf.options
│   └── README.md
│
├── kamailio/
│   ├── README.md
│   └── kamailio/
│       ├── pcscf/
│       ├── icscf/
│       └── scscf/
│
├── pyhss/
│   ├── README.md
│   ├── config.yaml.example
│   ├── requirements.txt
│   ├── pyproject.toml
│   ├── lib/
│   ├── services/
│   ├── docs/
│   └── tests/
│
├── rtpengine/
│   ├── README.md
│   ├── rtpengine.conf
│   └── rtpengine-daemon
│
├── tests/
│   └── README.md
│
└── documentation/
    └── images/
        ├── ims_core_network.jpeg
        ├── ims_listening_ports.jpeg
        ├── ims_services_status.jpeg
        ├── bob_is_getting_ready_for_the_call.jpeg
        └── the_call.jpeg
```

### Contenu des principaux dossiers

| Dossier | Contenu |
|---|---|
| `database/` | Scripts SQL et documentation des bases de données |
| `dns/` | Fichiers de configuration Bind9 et zone DNS IMS |
| `kamailio/` | Configurations des instances P-CSCF, I-CSCF et S-CSCF |
| `pyhss/` | Fichiers du serveur HSS PyHSS |
| `rtpengine/` | Configuration et fichiers associés à RTPengine |
| `tests/` | Documentation des tests et résultats de validation |
| `documentation/images/` | Captures d'écran et illustrations du projet |

## 8. Reproduction du projet

Ce dépôt fournit les fichiers de configuration, les scripts SQL, les ressources des composants et les éléments de validation du laboratoire.

Pour reproduire l'environnement, il est nécessaire de :

1. Disposer d'une installation Ubuntu 24.04.
2. Récupérer le dépôt GitHub.
3. Installer les dépendances nécessaires aux différents composants.
4. Configurer MariaDB et préparer les bases de données à partir des fichiers SQL.
5. Configurer Bind9 à partir des fichiers du dossier `dns/`.
6. Installer et configurer les trois instances Kamailio.
7. Installer et configurer PyHSS.
8. Configurer les échanges Diameter entre les CSCF et PyHSS.
9. Installer et configurer RTPengine.
10. Adapter les paramètres propres à la machine utilisée.
11. Démarrer les services et vérifier leur fonctionnement.
12. Effectuer les tests d'enregistrement et de communication SIP.

Les fichiers `README.md` présents dans les différents sous-dossiers apportent des informations complémentaires sur les composants concernés.

Le déploiement n'utilise pas Docker : les services sont installés et exécutés directement sur Ubuntu.

## 9. Limites et perspectives d'amélioration

Le projet a permis de mettre en place les principales fonctions d'un cœur IMS et de vérifier plusieurs procédures essentielles, notamment l'enregistrement IMS-AKA et l'établissement de la signalisation SIP entre deux abonnés.

La principale fonctionnalité restant à finaliser concerne la transmission audio RTP de bout en bout.

Les perspectives d'amélioration sont donc :

- finaliser le transport audio entre Alice et Bob ;
- approfondir l'analyse des échanges RTP ;
- compléter les procédures de vérification ;
- améliorer la documentation de reproduction ;
- étendre les tests à d'autres scénarios IMS.

Ce laboratoire constitue un environnement pédagogique et expérimental. Il ne doit pas être considéré comme une infrastructure IMS prête pour une utilisation en production.

## 10. Conclusion

Ce projet a permis de déployer et d'intégrer plusieurs composants open source nécessaires à la mise en place d'un cœur de réseau IMS.

L'utilisation de Kamailio, PyHSS, MariaDB, Bind9 et RTPengine a permis d'étudier concrètement les interactions entre les fonctions CSCF, le HSS, les bases de données et les mécanismes de signalisation.

Les tests réalisés ont confirmé l'enregistrement des abonnés et le bon déroulement de la signalisation SIP entre Alice et Bob.

La validation complète du transport audio reste une étape à poursuivre.

Ce dépôt rassemble les fichiers de configuration, les ressources techniques et les éléments de validation associés au travail réalisé.

---

**Projet :** IMS Core Network  
**Plateforme :** Ubuntu 24.04 LTS  
**Technologies :** Kamailio 6.1.5, PyHSS, RTPengine, Bind9 et MariaDB  
**Déploiement :** Machine virtuelle, installation native sans Docker  
**Domaine IMS :** `ims.mnc001.mcc001.3gppnetwork.org`
