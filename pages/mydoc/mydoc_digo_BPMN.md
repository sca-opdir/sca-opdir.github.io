---
title: "BPMN 2.0 – Modélisation des processus"
tags: [AP, DiGo]
last_updated: December 22, 2026
keywords: AP, DiGo, BPMN, processus, procédures, modélisation, automatisation
summary: "Principes du BPMN 2.0, signification des symboles, règles de modélisation, pièges à éviter et bonnes pratiques."
sidebar: mydoc_sidebar
permalink: digo_BPMN.html
folder: mydoc
---

(résumé rédigé à l'aide de ChatGPT)

## 1. Qu’est-ce que le BPMN ?

Le **BPMN (Business Process Model and Notation)** est une notation graphique normalisée qui permet de représenter les processus métier. La spécification de référence est le BPMN 2.0.2, publiée par l’Object Management Group (OMG).

Son objectif est de fournir un langage commun aux personnes qui exécutent, analysent, améliorent ou automatisent les processus.

Un diagramme BPMN permet notamment de :

- documenter les étapes d’une procédure et les responsabilités ;
- représenter les décisions, les échanges, les délais et les exceptions ;
- identifier les risques de blocage, les activités redondantes et les interfaces entre systèmes ;
- préparer l’amélioration ou l’automatisation d’un processus.

Un modèle descriptif ne constitue pas nécessairement un processus exécutable. L’automatisation exige des paramètres, des règles et des intégrations supplémentaires.

## 2. Principes fondamentaux

<p><img src="{{ '/images/bpmn/01-processus-simple.png' | relative_url }}" alt="Processus de traitement d’une demande avec décision exclusive et deux issues." style="max-width: 100%; height: auto;" loading="lazy"></p>

*Exemple de processus simple : contrôle, décision, deux résultats.*


| Concept | Signification |
|---|---|
| **Processus** | Ensemble d’activités coordonnées en vue d’un résultat métier. |
| **Instance** | Exécution particulière du processus, par exemple pour une demande ou un lot de données. |
| **Jeton (token)** | Représentation conceptuelle de l’avancement d’une instance dans les flux de séquence. |
| **Participant (pool)** | Entité participant à une collaboration. Un pool peut contenir son propre processus ou rester fermé. |
| **Couloir (lane)** | Division interne d’un processus permettant de répartir les responsabilités entre rôles, services ou systèmes. |
| **Événement** | Fait qui démarre, affecte ou termine le déroulement d’un processus. |
| **Activité** | Travail exécuté par une personne ou un système. |
| **Passerelle (gateway)** | Élément qui organise la divergence ou la convergence des flux, sans exécuter le travail métier. |

Le jeton permet de raisonner sur la logique d’exécution : une passerelle parallèle peut en créer plusieurs, tandis qu’une jonction parallèle attend les arrivées nécessaires. La simple apparence d’un diagramme ne garantit donc pas son bon fonctionnement.

## 3. Les principales familles de symboles

### 3.1 Événements (Events)

<p><img src="{{ '/images/bpmn/02-evenements.png' | relative_url }}" alt="Événements de début, intermédiaire et de fin ; réception, émission et deux types de bordure." style="max-width: 100%; height: auto;" loading="lazy"></p>

*Les contours et les marqueurs des événements.*


| Représentation | Signification |
|---|---|
| Cercle simple à contour fin | Événement de début (Start Event). |
| Cercle à double contour fin | Événement intermédiaire (Intermediate Event). |
| Cercle simple à contour épais | Événement de fin (End Event). |

Le marqueur intérieur précise la nature de l’événement :

| Type d’événement | Utilisation |
|---|---|
| Simple (None) | Début, étape intermédiaire ou fin sans déclencheur ni résultat typé. |
| Message | Attendre, recevoir ou envoyer un message adressé à un participant. |
| Timer | Déclencher ou reprendre le processus à une date, après un délai ou selon une programmation. |
| Signal | Diffuser ou capter un signal sans désigner un destinataire unique. |
| Conditionnel | Réagir lorsqu’une condition devient vraie. |
| Erreur (Error) | Propager ou traiter une erreur métier prévue dans le modèle. |
| Escalade | Signaler une situation à un périmètre supérieur. |
| Compensation | Déclencher un traitement qui corrige les effets d’une activité achevée. |
| Lien (Link) | Relier deux portions de flux au même niveau de processus. |
| Multiple / multiple parallèle | Représenter plusieurs déclencheurs : un seul suffit pour un multiple reçu, tous sont requis pour un multiple parallèle. |
| Terminate | Arrêter les activités encore actives dans le périmètre concerné. |
| Cancel | Annuler une transaction BPMN ; usage réservé aux transactions. |

Tous les types d’événements n’existent pas dans toutes les variantes.

#### Réception et émission : Catch / Throw

- **Marqueur creux (unfilled)** : l’événement capte ou attend un déclencheur (*catch*).
- **Marqueur rempli (filled)** : l’événement émet ou déclenche un résultat (*throw*).

Cette distinction s’applique aux types qui possèdent les deux variantes. Un timer ou un événement conditionnel est uniquement de type *catch*. L’erreur intermédiaire reçue se place en bordure d’une activité ; l’erreur émise est un événement de fin.

#### Événements interruptifs et non interruptifs

Un événement intermédiaire placé sur la bordure d’une activité permet de traiter une situation survenant pendant cette activité.

| Contour | Comportement |
|---|---|
| Continu | Interruptif : l’activité concernée est arrêtée et une autre voie est activée. |
| Tireté | Non interruptif : la voie supplémentaire est activée tandis que l’activité principale se poursuit. |

Cette distinction existe également pour les événements de début des sous-processus événementiels.

**Exceptions :** les événements de bordure Error et Cancel sont toujours interruptifs. Une compensation de bordure possède un contour continu mais n’interrompt pas l’activité, puisqu’elle intervient après son achèvement.

### 3.2 Activités (Activities)

<p><img src="{{ '/images/bpmn/03-activites.png' | relative_url }}" alt="Douze types d’activités et sous-processus BPMN." style="max-width: 100%; height: auto;" loading="lazy"></p>

*Principales activités et mise en forme des contours.*


| Type | Fonction |
|---|---|
| Tâche générique (Task) | Représenter une unité de travail. |
| Tâche utilisateur (User Task) | Travail humain géré avec l’assistance d’une application. |
| Tâche manuelle (Manual Task) | Travail humain non piloté par le moteur de processus. |
| Tâche de service (Service Task) | Exécution automatisée par un service ou une application. |
| Tâche de script (Script Task) | Exécution d’un script. |
| Tâche de règle métier (Business Rule Task) | Évaluation de règles métier. |
| Tâche d’envoi / de réception | Envoyer ou attendre un message. |
| Sous-processus (Sub-Process) | Regrouper des activités appartenant au processus parent. |
| Activité d’appel (Call Activity) | Appeler un processus ou une tâche globale réutilisable. |
| Sous-processus événementiel | Exécuter un traitement déclenché par un événement. |
| Transaction | Sous-processus soumis à une sémantique transactionnelle BPMN. |

#### Signification de la mise en forme

| Représentation | Signification |
|---|---|
| Rectangle arrondi à contour fin | Tâche ou sous-processus intégré. |
| Petit carré contenant un  | Sous-processus ou processus appelé replié. |
| Contour épais | Activité d’appel ; ne signifie pas une priorité plus élevée. |
| Double contour fin | Sous-processus transactionnel. |
| Contour pointillé fin | Sous-processus événementiel. |
| Flèche circulaire | Boucle : répétition de l’activité selon une condition. |
| Trois traits horizontaux | Multi-instance séquentiel : une instance à la fois. |
| Trois traits verticaux | Multi-instance parallèle : instances concurrentes. |
| Double triangle creux | Activité de compensation. |
| Enveloppe pleine / creuse | Tâche d’envoi / tâche de réception. |

### 3.3 Passerelles (Gateways)

<p><img src="{{ '/images/bpmn/04-passerelles.png' | relative_url }}" alt="XOR, AND, OR, complexe, événementielle et événementielle instanciante." style="max-width: 100%; height: auto;" loading="lazy"></p>

*Les marqueurs intérieurs distinguent les logiques de routage.*


| Passerelle | Marqueur | Divergence | Convergence |
|---|---|---|---|
| Exclusive (XOR) | X ou losange vide | Une seule branche. | Ne synchronise pas ; transmet chaque arrivée. |
| Parallèle (AND) | + | Toutes les branches. | Synchronise les arrivées des différentes entrées. |
| Inclusive (OR) | O | Une ou plusieurs branches selon les conditions. | Synchronise les branches dont les jetons peuvent encore arriver. |
| Complexe | Astérisque | Règles spécifiques. | Synchronisation selon une condition d’activation. |
| Événementielle | Pentagone dans un double cercle | Le premier événement attendu détermine la branche. | Sans fonction de jonction. |

Il existe également des passerelles événementielles instanciantes, qui peuvent créer une nouvelle instance du processus.

**Ne pas confondre :** une passerelle fondée sur des données exploite un résultat déjà disponible, tandis qu’une passerelle événementielle attend qu’un événement survienne.

### 3.4 Flux et connecteurs

<p><img src="{{ '/images/bpmn/05-connecteurs.png' | relative_url }}" alt="Six exemples de lignes, flèches et marqueurs de flux." style="max-width: 100%; height: auto;" loading="lazy"></p>

*Différencier les connexions par leurs traits et leurs extrémités.*


| Connecteur | Représentation | Signification |
|---|---|---|
| Sequence Flow | Trait continu, flèche pleine | Ordre d’exécution au sein d’un processus. |
| Message Flow | Trait tireté, cercle d’origine et flèche creuse | Échange entre participants distincts. |
| Association | Trait pointillé, éventuellement orienté | Lien avec une annotation ou une information. |
| Data Association | Trait pointillé et pointe ouverte | Lien entre une activité et ses données. |
| Conditional Flow | Petit losange creux au départ d’un flux de séquence issu d’une activité | Flux emprunté si une condition est vraie. |
| Default Flow | Petite barre oblique au départ du flux | Voie empruntée lorsqu’aucune autre condition applicable n’est vraie. |

**Règle essentielle :** un flux de séquence peut traverser les couloirs d’un même pool, mais pas la frontière entre deux pools. Entre deux participants, utiliser les flux de message. Le petit losange d’un flux conditionnel n’est pas utilisé sur les sorties des passerelles.

### 3.5 Données, artefacts et collaboration

<p><img src="{{ '/images/bpmn/06-collaboration.png' | relative_url }}" alt="Deux pools, deux couloirs et échanges de fichiers avec accusé de réception." style="max-width: 100%; height: auto;" loading="lazy"></p>

*Exemple de collaboration avec transfert de travail et messages.*


| Élément | Utilisation |
|---|---|
| Objet de données (Data Object) | Représenter une information ou un document utilisé dans le processus. |
| Donnée d’entrée / de sortie | Représenter une entrée ou un résultat du processus ; flèche creuse / pleine sur le symbole. |
| Magasin de données (Data Store) | Représenter un stockage qui persiste au-delà de l’instance. |
| Groupe | Regroupement visuel d’éléments, sans effet sur le déroulement. |
| Annotation | Ajouter une précision utile à la compréhension. |
| Pool fermé (Black Box) | Représenter un participant sans détailler son fonctionnement interne. |
| Conversation | Représenter un ensemble d’échanges entre participants. |
| Chorégraphie | Décrire les interactions entre participants ; une bande claire désigne l’initiateur, une bande grisée le non-initiateur. |

La couleur de fond utilisée pour différencier les activités ou les catégories ne possède pas, en général, de signification standard BPMN. Il convient de documenter les conventions locales.

## 4. Niveaux de modélisation

| Niveau | Finalité | Contenu |
|---|---|---|
| Descriptif | Comprendre et documenter le processus | Étapes principales, rôles, déclencheur et résultats. |
| Analytique | Améliorer le fonctionnement | Variantes, décisions, échanges, délais et exceptions. |
| Exécutable | Automatiser le processus | Paramètres techniques, expressions, données, intégrations et gestion des incidents. |

Il est utile de distinguer le processus **AS-IS**, qui décrit la situation observée, du processus **TO-BE**, qui représente le fonctionnement souhaité.

## 5. Pièges à éviter

<p><img src="{{ '/images/bpmn/07-pieges-jetons.png' | relative_url }}" alt="Quatre modèles comparant des jonctions XOR et AND correctes et incorrectes." style="max-width: 100%; height: auto;" loading="lazy"></p>

*Blocage et exécutions multiples : deux erreurs de synchronisation.*


| Erreur fréquente | Risque | Correction |
|---|---|---|
| Ouverture XOR, fermeture AND | Blocage (*deadlock*) : la jonction attend une branche qui n’a pas été activée. | Employer une convergence compatible avec les branches réellement lancées. |
| Ouverture AND, fermeture XOR | Exécutions répétées (*multimerge*) des activités situées après la jonction. | Synchroniser avec AND lorsque toutes les branches doivent être achevées avant une seule suite. |
| Conditions incomplètes | Aucune sortie applicable. | Couvrir toutes les possibilités et utiliser un flux par défaut si nécessaire. |
| Plusieurs sorties sans passerelle | Activation involontaire de plusieurs branches. | Expliciter le type de divergence recherché. |
| Mauvais type de connecteur | Responsabilités ou échanges mal représentés. | Séquence dans un pool, message entre pools. |
| Utilisation injustifiée de Terminate | Arrêt d’activités parallèles encore utiles. | Employer une fin ordinaire si seul le chemin courant doit s’achever. |
| Événement interruptif utilisé pour un rappel | Annulation involontaire de l’activité principale. | Choisir la variante non interruptive lorsque le travail doit continuer. |
| Absence de délai ou de traitement des exceptions | Instance bloquée en attente d’une réponse. | Définir les échéances, reprises et issues alternatives. |
| Modèle trop détaillé ou tâches vagues | Diagramme difficile à lire et à maintenir. | Utiliser des libellés précis et décomposer en sous-processus. |

Une passerelle de divergence n’a pas nécessairement besoin d’une passerelle de convergence du même type dans toutes les configurations. Il faut vérifier le comportement attendu des jetons, plutôt que d’appliquer mécaniquement une règle d’appariement.

## 6. Conseils et bonnes pratiques

### Conception

1. Définir le périmètre du processus, l’unité de traitement, les acteurs, le déclencheur et les résultats attendus.
2. Décrire le fonctionnement réel avant de concevoir la procédure cible.
3. Modéliser le scénario nominal (*happy path*) avant les variantes, les refus et les exceptions.
4. Choisir le niveau de détail adapté au public. Une quinzaine de tâches par diagramme constitue un repère pédagogique, et non une limite normative.
5. Décomposer les traitements complexes en sous-processus ; réutiliser les processus communs lorsque cela est pertinent.

### Lisibilité

- Orienter autant que possible le chemin principal de gauche à droite.
- Réduire les croisements de flèches et aligner les symboles.
- Nommer les tâches avec un **verbe à l’infinitif et un objet** : « Vérifier les données », « Transmettre le fichier ».
- Nommer les événements par un fait ou un état : « Données reçues », « Dossier validé ».
- Formuler les décisions fondées sur des données sous forme de questions : « Dossier complet ? ».
- Nommer les sorties conditionnelles et les résultats métier distincts.
- Identifier les rôles ou les systèmes responsables dans les couloirs, plutôt que les personnes physiques.

### Fiabilité et automatisation

- Définir les règles de décision, les données requises et les résultats produits.
- Prévoir les délais d’attente, les erreurs, les réponses tardives et les interventions manuelles.
- Identifier les échanges par une clé de corrélation, notamment lorsqu’un accusé de réception est attendu.
- Éviter les écritures ou transmissions logiques en double lors des reprises (idempotence).
- Tester les scénarios nominaux et alternatifs, puis valider la syntaxe et le comportement du processus.
- Versionner le modèle, consigner les décisions et désigner un responsable.

## 7. Exemple d’application aux échanges de données agricoles

<p><img src="{{ '/images/bpmn/08-echanges-donnees.png' | relative_url }}" alt="Flux de réception, contrôle du format, contrôles parallèles, intégration ou traitement des anomalies." style="max-width: 100%; height: auto;" loading="lazy"></p>

*Illustration pédagogique du processus de contrôle et de transmission d’un lot.*


Un processus générique de réception et d’intégration d’un lot de données pourrait être structuré comme suit :

| Étape | Élément BPMN | Exemple |
|---|---|---|
| 1 | Événement de début message | Lot de données reçu. |
| 2 | Tâche de service | Vérifier le format et les identifiants. |
| 3 | Passerelle exclusive | Le lot est-il structurellement valide ? |
| 4a | Tâche + événement de fin | Produire un rapport d’anomalies ; lot rejeté. |
| 4b | Passerelle parallèle | Lancer les contrôles de cohérence et de référentiel. |
| 5 | Jonction parallèle | Attendre la fin des contrôles requis. |
| 6 | Passerelle exclusive | Tous les contrôles sont-ils satisfaisants ? |
| 7a | Tâche utilisateur + fin | Traiter les anomalies et orienter vers une issue définie. |
| 7b | Tâche de service | Intégrer puis transmettre le résultat. |
| 8 | Événement de fin | Lot intégré et transmis. |

Si un accusé de réception est nécessaire, ajouter une attente de message avec une échéance et une voie de reprise. Tester aussi les doubles réceptions, l’absence d’accusé et les anomalies simultanées.

Cet exemple est illustratif : il ne décrit pas une procédure officielle de l’administration cantonale.

## 8. Check-list de validation

Avant de publier ou d'automatiser un diagramme BPMN, vérifier les points suivants :

- [ ] Le déclencheur, le périmètre et les résultats métier sont explicites.
- [ ] Les responsabilités sont définies dans les pools et les couloirs.
- [ ] Les activités et les décisions sont nommées sans ambiguïté.
- [ ] Les types de flux et de passerelles sont corrects.
- [ ] Toutes les conditions et les issues pertinentes sont traitées.
- [ ] Aucun jeton ne reste involontairement bloqué et aucune activité n'est répétée sans intention.
- [ ] Les délais, erreurs et exceptions sont pris en compte.
- [ ] Les données d’entrée, de sortie et les échanges sont identifiés.
- [ ] Le processus est lisible et adapté à ses destinataires.
- [ ] Les scénarios ont été validés par les personnes concernées.
- [ ] La version du modèle, le responsable et les hypothèses sont documentés.

## 9. Ressources et références

Source : [https://processcamp.io/course/bpmn](https://processcamp.io/course/bpmn)

| Ressource | Description |
|---|---|
| [OMG – BPMN 2.0.2](https://www.omg.org/spec/BPMN/2.0.2/) | Spécification officielle de la notation. |
| [ProcessCamp – Coursebook](https://processcamp.io/coursebook) | Cours de formation et cas pratiques. |
| [ProcessCamp – BPMN Elements](https://processcamp.io/bpmn-elements) | Catalogue des symboles et de leurs variantes. |
| [ProcessCamp – Common BPMN Mistakes](https://processcamp.io/guides/common-bpmn-mistakes) | Principales erreurs de modélisation. |
| [ProcessCamp – BPM Traps](https://processcamp.io/exercises/bpm-traps) | Exercices sur les blocages et les exécutions répétées. |
| [ProcessCamp – Best Practices](https://processcamp.io/exercises/best-practices) | Conventions de modélisation et de lisibilité. |
| [Camunda – Best Practices](https://docs.camunda.io/docs/components/best-practices/best-practices-overview/) | Conseils de modélisation, d'automatisation et de validation. |
| [Seven Process Modeling Guidelines (7PMG)](https://doi.org/10.1016/j.infsof.2009.08.004) | Recommandations de conception issues de la recherche scientifique. |

### Supports de formation et aide-mémoires

Les supports complémentaires réalisés pour approfondir les différents thèmes sont :

- <a href="{{ '/files/bpmn/Formation_BPMN_2.0.pdf' | relative_url }}">Formation BPMN 2.0 – cours général (PDF)</a>
- <a href="{{ '/files/bpmn/Referentiel_BPMN_68_elements.pdf' | relative_url }}">Référentiel illustré des 68 éléments BPMN (PDF)</a>
- <a href="{{ '/files/bpmn/BPMN_Pieges_et_erreurs_a_eviter.pdf' | relative_url }}">Pièges et erreurs à éviter (PDF)</a>
- <a href="{{ '/files/bpmn/BPMN_Conseils_et_bonnes_pratiques.pdf' | relative_url }}">Conseils et bonnes pratiques (PDF)</a>
- <a href="{{ '/files/bpmn/BPMN_Cheat_Sheet_68_symboles.pdf' | relative_url }}">Cheat sheet des 68 symboles (PDF)</a>
- <a href="{{ '/files/bpmn/BPMN_Cheat_Sheet_Grammaire_visuelle.pdf' | relative_url }}">Cheat sheet de la grammaire visuelle BPMN (PDF)</a>

