---
title: "BPMN 2.0 – Modélisation des processus"
tags: [AP, DiGo]
last_updated: December 28, 2026
keywords: AP, DiGo, BPMN, processus, procédures, modélisation, automatisation
summary: "Principes du BPMN 2.0, signification des symboles, règles de modélisation, pièges à éviter et bonnes pratiques."
sidebar: mydoc_sidebar
permalink: digo_BPMN.html
folder: mydoc
---

### Supports de formation et aide-mémoires

Les supports complémentaires réalisés pour approfondir les différents thèmes sont :

- <a href="{{ '/files/bpmn/Formation_BPMN_2.0.pdf' | relative_url }}">Formation BPMN 2.0 – cours général (PDF)</a>
- <a href="{{ '/files/bpmn/BPMN_2.0.2_Symboles_rares_et_modelisation_avancee.pdf' | relative_url }}">Symboles rares et modélisation avancée(PDF)</a>
- <a href="{{ '/files/bpmn/BPMN_Livret_apprentissage_33_exemples.pdf' | relative_url }}">Livret d'apprentissage avec 33 exemples de processus (PDF)</a>
- <a href="{{ '/files/bpmn/Referentiel_BPMN_68_elements.pdf' | relative_url }}">Référentiel illustré des 68 éléments BPMN (PDF)</a>
- <a href="{{ '/files/bpmn/BPMN_Pieges_et_erreurs_a_eviter_V2.pdf' | relative_url }}">Pièges et erreurs à éviter – V2 (PDF, 27 fiches)</a>
- <a href="{{ '/files/bpmn/BPMN_Conseils_et_bonnes_pratiques_V2.pdf' | relative_url }}">Conseils et bonnes pratiques – V2 (PDF, 22 fiches)</a>
- <a href="{{ '/files/bpmn/BPMN_Cheat_Sheet_68_symboles.pdf' | relative_url }}">Cheat sheet des 68 symboles (PDF)</a>
- <a href="{{ '/files/bpmn/BPMN_Cheat_Sheet_Grammaire_visuelle.pdf' | relative_url }}">Cheat sheet de la grammaire visuelle BPMN (PDF)</a>

(résumés rédigés à l’aide de ChatGPT)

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
| **Participant / piscine (pool)** | Le participant est une entité de la collaboration ; la piscine est sa représentation graphique. Elle peut contenir son processus ou rester fermée. |
| **Couloir (lane)** | Division interne d’un processus permettant de répartir les responsabilités entre rôles, services ou systèmes. |
| **Événement** | Fait qui démarre, affecte ou termine le déroulement d’un processus. |
| **Activité** | Travail exécuté par une personne ou un système. |
| **Passerelle (gateway)** | Élément qui organise la divergence ou la convergence des flux, sans exécuter le travail métier. |

Le jeton permet de raisonner sur la logique d’exécution : une passerelle parallèle peut en créer plusieurs, tandis qu’une jonction parallèle attend les arrivées nécessaires. La simple apparence d’un diagramme ne garantit donc pas son bon fonctionnement.

**Définir l’unité d’instance avant de modéliser :** une instance peut correspondre à un dossier, à une demande ou à un lot de données. Dans un processus par lot, le contrôle d’un seul dossier ne signifie pas que l’ensemble du lot a été contrôlé. Si une activité doit être exécutée pour chaque dossier, représenter cette répétition (par exemple par une activité multi-instance).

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
| Erreur (Error) | Propager ou intercepter une erreur modélisée, métier ou technique. |
| Escalade | Signaler une situation à un périmètre supérieur. |
| Compensation | Déclencher un traitement qui corrige les effets d’une activité achevée. |
| Lien (Link) | Relier deux portions du même niveau de processus ; ne remplace ni un appel de sous-processus ni un message. |
| Multiple / multiple parallèle | Représenter plusieurs déclencheurs : un seul suffit pour un multiple reçu, tous sont requis pour un multiple parallèle. |
| Terminate | Arrêter les activités encore actives dans le périmètre concerné. |
| Cancel | Annuler une transaction BPMN ; usage réservé aux transactions. |

Tous les types d’événements n’existent pas dans toutes les variantes. Un événement de début de type Message reçoit un message ; un événement de fin de type Message en émet un. Un événement de début n’a pas de flux de séquence entrant et un événement de fin n’en a pas de sortant.

#### Réception et émission : Catch / Throw

- **Marqueur creux (unfilled)** : l’événement capte ou attend un déclencheur (*catch*).
- **Marqueur rempli (filled)** : l’événement émet ou déclenche un résultat (*throw*).

Cette distinction s’applique aux types qui possèdent les deux variantes. Un timer ou un événement conditionnel est uniquement de type *catch*. L’erreur intermédiaire reçue se place en bordure d’une activité ; l’erreur émise est un événement de fin.

#### Positionnement d’un événement d’attente

- Un **Timer** placé avant « Préparer le fichier » retarde la préparation ; placé entre « Préparer le fichier » et « Envoyer le fichier », il retarde uniquement l’envoi.
- Un événement intermédiaire **conditionnel** attend que la condition soit vraie (par exemple « Référentiel disponible »). Une passerelle XOR évalue des conditions de routage au moment où elle est atteinte, sans attendre leur évolution.
- Préciser la date, la durée, la condition ou le message attendu et, lorsque nécessaire, une issue de secours.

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
| Tâche manuelle (Manual Task) | Travail réalisé sans l’assistance d’un moteur ou d’une application d’exécution du processus. |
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
| Petit carré contenant un signe + | Sous-processus ou processus appelé replié. |
| Contour épais | Activité d’appel ; ne signifie pas une priorité plus élevée. |
| Double contour fin | Sous-processus transactionnel. |
| Contour pointillé fin | Sous-processus événementiel. |
| Flèche circulaire | Boucle : répétition de l’activité selon une condition. |
| Trois traits horizontaux | Multi-instance séquentiel : une instance à la fois. |
| Trois traits verticaux | Multi-instance parallèle : instances concurrentes. |
| Double triangle creux | Activité de compensation. |
| Enveloppe pleine / creuse | Tâche d’envoi / tâche de réception. |

#### Sous-processus intégré, appelé et événementiel

| Variante | Déclenchement et utilisation |
|---|---|
| Sous-processus intégré (Sub-Process) | Fait partie de la définition locale du processus parent. Son exécution commence lorsque le flux du parent atteint l’activité composite. Si un événement de début interne est représenté, il est de type None (vide). |
| Activité d’appel (Call Activity) | Invoque une définition réutilisable, par exemple une vérification d’identité commune à plusieurs processus. Son contour épais distingue l’appel du sous-processus intégré. |
| Sous-processus événementiel (Event Sub-Process) | Démarre à la suite d’un événement pendant l’exécution du périmètre qui le contient. Il possède un événement de début typé et n’est pas relié au flux de séquence normal par des flèches entrantes ou sortantes. |

**Règles de cohérence :** un flux de séquence ne peut pas traverser la frontière d’un sous-processus pour atteindre directement une activité interne. Dans une vue détaillée, les activités internes ont leur propre flux. Les noms, entrées, sorties et résultats du sous-processus doivent rester cohérents avec le niveau parent.

### 3.3 Passerelles (Gateways)

<p><img src="{{ '/images/bpmn/04-passerelles.png' | relative_url }}" alt="XOR, AND, OR, complexe, événementielle et événementielle instanciante." style="max-width: 100%; height: auto;" loading="lazy"></p>

*Les marqueurs intérieurs distinguent les logiques de routage.*


| Passerelle | Marqueur | Divergence | Convergence |
|---|---|---|---|
| Exclusive (XOR) | X ou losange vide | Une seule branche. | Ne synchronise pas ; transmet chaque arrivée. |
| Parallèle (AND) | + | Toutes les branches. | Synchronise les arrivées des différentes entrées. |
| Inclusive (OR) | O | Une ou plusieurs branches selon les conditions. | Synchronise les branches dont les jetons peuvent encore arriver. |
| Complexe | Astérisque | Règles spécifiques. | Synchronisation selon une condition d’activation. |
| Événementielle (exclusive, non instanciante) | Pentagone dans un double cercle | Le premier événement attendu détermine la branche. | Sans fonction de jonction. |

Il existe également des passerelles événementielles instanciantes, exclusives ou parallèles, qui peuvent créer une nouvelle instance du processus selon les événements attendus.

**Ne pas confondre :** une passerelle fondée sur des données exploite des informations déjà disponibles, tandis qu’une passerelle événementielle attend qu’un événement survienne. Une passerelle ne réalise pas elle-même le travail métier : les vérifications ou calculs nécessaires sont représentés par des activités.

#### Divergence et convergence implicites

- Plusieurs flux de séquence **non conditionnels** au départ d’une activité peuvent lancer plusieurs branches. Un XOR explicite est généralement préférable pour rendre les alternatives lisibles ; des flux conditionnels issus d’une activité sont également admis.
- Deux flux entrant sur une même activité ne constituent pas une synchronisation : chaque arrivée peut provoquer une exécution.
- Pour poursuivre une seule fois après plusieurs branches parallèles obligatoires, utiliser une jonction AND.
- Deux branches réellement exclusives peuvent converger directement sur une activité ; une jonction XOR explicite peut améliorer la lisibilité.

Le choix doit être fondé sur le comportement des jetons et non sur l’apparence du diagramme.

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

**Règles essentielles :**

- Un flux de séquence peut traverser les couloirs d’un même processus, mais pas une frontière de piscine ni une frontière de sous-processus pour relier directement des objets de niveaux différents.
- Les flux de message relient des participants distincts, même lorsqu’ils appartiennent à la même organisation. Ils ne relient pas deux couloirs d’un même pool.
- Le petit losange du flux conditionnel n’est pas utilisé sur les sorties de passerelle.
- Un événement Link peut éviter une longue flèche : le Link Throw et son Link Catch doivent correspondre et appartenir au même niveau de processus. Plusieurs sources peuvent correspondre à une même cible.
- Une association de données indique le sens de consommation ou de production des données ; elle ne transporte pas de jeton et ne détermine pas l’ordre d’exécution.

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

La couleur de fond utilisée pour différencier les activités ou les catégories ne possède pas, en général, de signification standard BPMN. Il convient de documenter les conventions locales. Un groupe ou une annotation n’ajoute pas de comportement d’exécution.

#### Piscines et couloirs : quelle subdivision choisir ?

| Situation | Représentation recommandée |
|---|---|
| Deux unités se transmettent le travail au sein d’un même processus | Une piscine (si représentée), plusieurs couloirs et des flux de séquence. |
| Deux participants pilotent leurs propres processus et communiquent | Deux piscines et des flux de message. |
| Le fonctionnement du partenaire n’est pas connu ou n’est pas pertinent | Piscine fermée (black box) ; seuls les échanges utiles sont montrés. |
| Un rôle est subdivisé en équipes ou fonctions | Couloirs imbriqués, si ce détail apporte une information utile. |

**Attention :** les couloirs ne sont pas réservés aux activités. Selon BPMN 2.0.2, ils peuvent contenir des nœuds de flux (activités, événements et passerelles). Ils organisent les éléments du processus mais ne créent pas un processus autonome ni des droits d’accès.

Les activités sont nommées du point de vue du participant qui les exécute : dans le processus de l’administration, représenter « Demander la signature » puis « Document signé reçu », plutôt que « Signer » si la signature est effectuée par l’exploitant dans son propre processus.

#### Données temporaires et persistantes

- **Data Object :** document ou information manipulé dans le processus, par exemple un rapport d’anomalies.
- **Data Store :** données conservées au-delà de l’instance, par exemple un registre des exploitants.
- L’association de données dirigée vers l’activité représente une entrée ; celle qui part de l’activité représente une sortie. Une lecture et une écriture peuvent nécessiter deux associations distinctes.

## 4. Niveaux de modélisation

| Niveau | Finalité | Contenu |
|---|---|---|
| Descriptif | Comprendre et documenter le processus | Étapes principales, rôles, déclencheur et résultats. |
| Analytique | Améliorer le fonctionnement | Variantes, décisions, échanges, délais et exceptions. |
| Exécutable | Automatiser le processus | Paramètres techniques, expressions, données, intégrations et gestion des incidents. |

Ces trois niveaux correspondent à une démarche pédagogique ; BPMN ne définit pas trois notations indépendantes. Utiliser les éléments nécessaires à l’objectif et au public, puis préciser les types de tâches, les exceptions et les données au niveau approprié.

Il est utile de distinguer le processus **AS-IS**, qui décrit la situation observée, du processus **TO-BE**, qui représente le fonctionnement souhaité.

### 4.1 Approche descendante (Top-down)

1. Cadrer le processus de bout en bout : unité d’instance, déclencheur, objectifs, résultats et limites.
2. Cartographier les étapes principales dans un diagramme de haut niveau.
3. Faire valider ce diagramme par les personnes concernées avant de détailler les activités.
4. Sélectionner les sous-processus prioritaires puis préciser leur périmètre et leur contenu.
5. Réviser les vues parent et enfant au fil des retours, en maintenant la cohérence des résultats et des échanges.

À titre de repère, une vue de haut niveau d’environ douze objets de flux peut faciliter la lecture. Ce chiffre et le repère d’une quinzaine de tâches par diagramme sont des recommandations, non des exigences de la norme.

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
| Mélange des unités d’instance | Clôture d’un lot alors que certains dossiers ne sont pas traités. | Définir l’unité de traitement et modéliser les répétitions. |
| Flux traversant un sous-processus | Déclenchement ou périmètre incohérent. | Relier le parent à l’activité composite et modéliser son flux interne. |
| Mauvais déclencheur du sous-processus intégré | Confusion entre le lancement par le parent et l’attente d’un événement. | Utiliser un début None lorsqu’il est représenté ; distinguer le sous-processus événementiel. |
| Tâche utilisée comme jonction parallèle | Exécution multiple sans attendre tous les contrôles. | Synchroniser avec AND si toutes les branches sont nécessaires. |
| Attente placée avant la mauvaise activité | Travail retardé inutilement ou échéance manquée. | Positionner le Timer selon ce qui doit réellement être retardé. |
| XOR utilisé pour attendre une condition | Poursuite immédiate ou absence de sortie applicable. | Utiliser un événement conditionnel Catch pour attendre. |
| Catch et Throw inversés | Réception ou émission de message mal représentée. | Vérifier le marqueur intérieur et le sens du flux de message. |
| Objet de données et magasin de données confondus | Mauvaise représentation de la persistance. | Distinguer document de travail et stockage durable. |
| Groupe ou couleur utilisés pour représenter une règle | Comportement ambigu, absent de la notation. | Employer les activités, événements ou passerelles appropriés. |
| Link entre niveaux ou participants | Rupture de la continuité du flux. | Apparier les Link dans un même niveau de processus. |

Une passerelle de divergence n’a pas nécessairement besoin d’une passerelle de convergence du même type dans toutes les configurations. Il faut vérifier le comportement attendu des jetons, plutôt que d’appliquer mécaniquement une règle d’appariement.

## 6. Conseils et bonnes pratiques

### Conception

1. Définir le périmètre du processus, l’unité de traitement, les acteurs, le déclencheur et les résultats attendus.
2. Décrire le fonctionnement réel avant de concevoir la procédure cible.
3. Modéliser le scénario nominal (*happy path*) avant les variantes, les refus et les exceptions.
4. Choisir le niveau de détail et les symboles adaptés aux destinataires ; ne pas confondre vue descriptive et modèle exécutable.
5. Décomposer les traitements complexes en sous-processus ; réutiliser les processus communs lorsque cela est pertinent.
6. Pour passer d’un récit à un diagramme, identifier les actions, les déclencheurs, l’ordre des opérations, les rôles et les résultats ; faire confirmer les hypothèses.
7. Valider le processus de haut niveau avec le métier avant de détailler les sous-processus.

### Lisibilité

- Orienter autant que possible le chemin principal de gauche à droite.
- Réduire les croisements de flèches et aligner les symboles.
- Nommer les tâches avec un **verbe à l’infinitif et un objet** : « Vérifier les données », « Transmettre le fichier ».
- Nommer les événements par un fait ou un état : « Données reçues », « Dossier validé ».
- Formuler les décisions fondées sur des données sous forme de questions : « Dossier complet ? ». Une formulation positive ou négative est possible ; les libellés de sortie doivent y correspondre.
- Nommer les sorties conditionnelles et les résultats métier distincts.
- Identifier les rôles ou les systèmes responsables dans les couloirs, plutôt que les personnes physiques.
- Utiliser les annotations pour les précisions utiles, non pour remplacer les règles de routage.
- Garder les mêmes conventions de nommage et la même unité d’instance entre les niveaux du modèle.

### Fiabilité et automatisation

- Définir les règles de décision, les données requises et les résultats produits.
- Prévoir les délais d’attente, les erreurs, les réponses tardives et les interventions manuelles.
- Identifier les échanges par une clé de corrélation, notamment lorsqu’un accusé de réception est attendu.
- Éviter les écritures ou transmissions logiques en double lors des reprises (idempotence).
- Tester les scénarios nominaux et alternatifs, puis valider la syntaxe et le comportement du processus.
- Versionner le modèle, consigner les décisions et désigner un responsable.
- Pour chaque activité appelée, identifier le processus réutilisé, ses entrées, ses résultats et ses dépendances.
- Vérifier que l’outil prend en charge les éléments utilisés. Conserver si possible le modèle au format BPMN XML, en plus des images ou PDF ; tester la réimportation dans un outil compatible.

### Qualité de la modélisation : les trois C

| Critère | Question à se poser |
|---|---|
| **Complet** | Le modèle couvre-t-il le déclencheur, les parcours et tous les résultats métier significatifs du périmètre ? |
| **Cohérent** | Les unités d’instance, les noms, les règles, les flux et les différents niveaux sont-ils compatibles ? |
| **Compréhensible** | Un lecteur concerné peut-il expliquer le déroulement, les rôles, les décisions et les exceptions sans l’aide du modélisateur ? |

Cette grille permet de compléter la validation syntaxique par une revue métier. Les limites du modèle et les exceptions exclues doivent être explicites.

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

**Unité d’instance :** dans cet exemple, une instance correspond à un lot. Si le lot comporte plusieurs dossiers, modéliser explicitement les contrôles réalisés pour chaque dossier et la règle d’achèvement du lot.

Si un accusé de réception est nécessaire, ajouter une attente de message avec une échéance et une voie de reprise. Tester aussi les doubles réceptions, l’absence d’accusé et les anomalies simultanées. Ne pas confondre « lot transmis » et « réception confirmée ».

Cet exemple est illustratif : il ne décrit pas une procédure officielle de l’administration cantonale.

## 8. Check-list de validation

Avant de publier ou d'automatiser un diagramme BPMN, vérifier les points suivants :

- [ ] Le déclencheur, le périmètre, l’unité d’instance et les résultats métier sont explicites.
- [ ] Les participants et les responsabilités internes sont identifiés ; le type de connexion est correct.
- [ ] Les activités et les décisions sont nommées sans ambiguïté.
- [ ] Les types de flux et de passerelles sont corrects.
- [ ] Toutes les conditions et les issues pertinentes sont traitées.
- [ ] Aucun jeton ne reste involontairement bloqué et aucune activité n'est répétée sans intention.
- [ ] Le sens Catch / Throw, le positionnement des délais, les erreurs et les interruptions sont corrects.
- [ ] Les données d’entrée, de sortie, les stockages persistants et les échanges sont identifiés.
- [ ] Le parent et les sous-processus sont cohérents ; aucun flux de séquence ne relie directement deux niveaux.
- [ ] Les répétitions et les jonctions respectent l’unité d’instance.
- [ ] Les Link, groupes et annotations sont utilisés conformément à leur rôle.
- [ ] Le processus est complet, cohérent, compréhensible et adapté à ses destinataires.
- [ ] Les scénarios ont été validés par les personnes concernées.
- [ ] La version du modèle, le responsable et les hypothèses sont documentés.

## Ressources et références

Source : [ProcessCamp – cours BPMN](https://processcamp.io/course/bpmn)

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

Les leçons **BPMN 2.0 Foundation** (BusinessLearn®, 2025) transmises pour la préparation des supports V2 ont également servi à approfondir les aspects de notation (leçons 3 à 6), la méthode de modélisation et de revue (leçon 7) et l’application pratique (leçon 8). Les références précises aux pages figurent dans les deux PDF V2. Les recommandations pédagogiques ne doivent pas être confondues avec les exigences de la spécification OMG.

Les PDF du cours BPMN 2.0 Foundation *ilearn* sont disponibles dans [ce dossier](file://infra.vs.ch/dfs/SCA-DLW/PDIRECTS/1_Marie/6_autres%20infos/formations%20continues/moocs/ilearn_BPMN) sur le lecteur G:.

