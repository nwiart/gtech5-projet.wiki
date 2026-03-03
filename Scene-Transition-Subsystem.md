# Guide : Scene Transition Subsystem

## Sommaire

1. [Présentation](#présentation)
2. [Accéder au subsystem dans un Blueprint](#accéder-au-subsystem-dans-un-blueprint)
3. [Chargement asynchrone de niveau](#chargement-asynchrone-de-niveau)
4. [Requêtes d'état](#requêtes-détat)
5. [Événements (Delegates)](#événements-delegates)
6. [Cycle de vie interne d'un chargement](#cycle-de-vie-interne-dun-chargement)
7. [Exemples de scénarios courants](#exemples-de-scénarios-courants)
8. [Référence rapide des nodes](#référence-rapide-des-nodes)

---

## Présentation

Le **Scene Transition Subsystem** gère le chargement asynchrone des niveaux (level streaming) avec un écran de chargement optionnel. Il offre une interface simple pour déclencher une transition, afficher une progression, et réagir à la fin du chargement.

- **Type** : Game Instance Subsystem — il persiste pendant toute la durée de vie du jeu, y compris entre les changements de niveau.
- **Cycle de vie** : créé au démarrage du jeu, détruit uniquement à la fermeture.
- **Fonctionnalités principales** :
  - Chargement non-bloquant d'un niveau via level streaming
  - Affichage automatique d'un widget de chargement (écran de transition)
  - Suivi de la progression du chargement en temps réel
  - Déchargement automatique des anciens niveaux streamés
  - Trois événements Blueprint pour piloter les animations UI (début, progression, fin)
- **Dépendances** : un **Widget Blueprint** (WBP) pour l'écran de chargement, et des **Soft Object References** vers les niveaux à charger.

> Le widget de chargement n'est pas détruit par le subsystem. Il doit gérer lui-même son animation de sortie (fade out) et sa destruction, par exemple en répondant à l'événement **OnLoadingFinished**.

---

## Accéder au subsystem dans un Blueprint

1. Dans l'Event Graph du Blueprint, ajoutez un node **Get Game Instance**.
2. Tirez depuis la sortie et cherchez **Get Scene Transition Subsystem** (catégorie *Subsystems*).
3. Le pin de sortie donne la référence unique au subsystem.

```
Event BeginPlay
    → Get Game Instance
    → Get Scene Transition Subsystem
    → (stocker dans une variable pour réutilisation)
```

> Il n'existe qu'une seule instance du subsystem par Game Instance. Tous les Blueprints accèdent au même objet.

---

## Chargement asynchrone de niveau

### Load Level Async

Lance le processus complet de transition vers un nouveau niveau.

| Paramètre | Type | Description |
|---|---|---|
| **Level To Load** | Soft Object Reference (World) | Référence "souple" vers le niveau à charger. Doit être défini (non vide). |
| **Widget Class** | Class Reference (User Widget) | Classe du Widget Blueprint à afficher comme écran de chargement. Peut être vide si aucun écran n'est souhaité. |

**Comportement détaillé :**

1. Si **Level To Load** est vide, le node ne fait rien (un avertissement apparaît dans le log).
2. Si **Widget Class** est fourni et qu'aucun widget de chargement n'est déjà affiché, le widget est créé et ajouté au viewport avec un Z-Order très élevé (9999) pour rester au-dessus de tout.
3. L'événement **OnLoadingStarted** est déclenché immédiatement — c'est le moment de lancer l'animation d'entrée (fade in) du widget.
4. Après un délai de **1 seconde** (pour laisser l'animation d'intro jouer), le chargement effectif commence en arrière-plan.
5. La progression est mise à jour toutes les **0,1 seconde** via **OnLoadingProgressUpdated**.
6. Une fois le chargement terminé, le nouveau niveau devient visible et tous les autres niveaux streamés sont déchargés automatiquement.
7. Lorsque le niveau est affiché à l'écran, **OnLoadingFinished** est déclenché.

**Cas limites :**

- Si **Widget Class** est vide (`None`), le chargement se fait normalement mais sans écran de transition.
- Si un widget de chargement est déjà actif (appel consécutif rapide), un deuxième widget n'est **pas** créé.
- Si le niveau est déjà en cache, la progression peut sauter directement à 100 %.
- Le subsystem ne détruit **pas** le widget. Après **OnLoadingFinished**, la référence interne est simplement effacée. Le widget doit gérer sa propre suppression (par exemple via un **Remove from Parent** après son animation de sortie).

**Utilisation typique :**

```
Event (ex: bouton "Jouer")
    → Get Scene Transition Subsystem
    → Load Level Async
        Level To Load: (Soft Reference vers le niveau cible)
        Widget Class: WBP_LoadingScreen
```

---

## Requêtes d'état

| Node | Retour | Description |
|---|---|---|
| **Current Level** (variable, lecture seule) | Soft Object Reference (World) | Référence vers le dernier niveau chargé avec succès. Vaut `None` tant qu'aucun chargement n'a été effectué. Mis à jour au moment où le chargement se termine (avant que le niveau ne soit rendu visible). |

> Utilisez **Current Level** pour savoir quel niveau est actuellement actif, par exemple pour vérifier si le joueur revient d'un minigame vers le niveau du chapitre en cours.

---

## Événements (Delegates)

### Se binder à un événement

1. Obtenez la référence au subsystem (voir section précédente).
2. Tirez depuis la référence et cherchez le nom de l'événement (ex : **Assign On Loading Finished**).
3. Connectez un **Custom Event** au pin rouge de l'Event Dispatcher.

Ou bien, dans le **Event Graph**, glissez la variable du subsystem, cliquez droit et sélectionnez **Bind Event to OnLoadingFinished** (par exemple).

### Tableau des événements

| Événement | Quand il se déclenche | Paramètre(s) |
|---|---|---|
| **On Loading Started** | Immédiatement après l'appel à **Load Level Async**, avant le début du chargement effectif. | Aucun |
| **On Loading Progress Updated** | Toutes les 0,1 seconde pendant le chargement, puis une dernière fois à 100 % garanti à la fin. | `Percent` (Float) — progression de 0.0 à 1.0 |
| **On Loading Finished** | Lorsque le nouveau niveau est chargé **et** visible à l'écran. | Aucun |

**Chronologie des événements :**

```mermaid
sequenceDiagram
    participant BP as Blueprint appelant
    participant S as SceneTransitionSubsystem
    participant W as Widget de chargement

    BP->>S: Load Level Async
    S->>W: Crée et affiche le widget
    S-->>BP: OnLoadingStarted
    Note over S: Délai 1 seconde (animation intro)
    S->>S: Début du streaming
    loop Toutes les 0.1s
        S-->>BP: OnLoadingProgressUpdated(Percent)
    end
    S->>S: Streaming terminé
    S-->>BP: OnLoadingProgressUpdated(1.0)
    Note over S: Ancien(s) niveau(x) déchargé(s)
    S->>S: Nouveau niveau visible
    S-->>BP: OnLoadingFinished
    Note over W: Le widget gère sa propre sortie
```

> **Important** : Le dernier **OnLoadingProgressUpdated** avec `Percent = 1.0` est toujours envoyé, même si le polling normal n'a pas eu le temps d'atteindre 100 %. Cela garantit que votre barre de progression affiche bien 100 % avant la fin.

---

## Cycle de vie interne d'un chargement

Ce diagramme montre le flux interne complet, du lancement au nettoyage :

```mermaid
flowchart LR
    A["Load Level Async\n(Blueprint)"] --> B{Level valide ?}
    B -- Non --> Z[⚠️ Log Warning\nRetour immédiat]
    B -- Oui --> C[Créer Widget\nsi WidgetClass fourni]
    C --> D[Broadcast\nOnLoadingStarted]
    D --> E["Délai 1s\n(animation intro)"]
    E --> F[LoadStreamLevel\nnon-bloquant]
    F --> G["Polling 0.1s\nOnLoadingProgressUpdated"]
    G --> H{Chargement\nterminé ?}
    H -- Non --> G
    H -- Oui --> I[CurrentLevel mis à jour\nBroadcast 100%]
    I --> J[Afficher nouveau niveau\nDécharger anciens niveaux]
    J --> K[Niveau visible]
    K --> L[Broadcast\nOnLoadingFinished]
    L --> M[Référence widget\neffacée]
```

---

## Exemples de scénarios courants

### 1. Transition vers un chapitre depuis le menu principal

Le joueur clique sur "Nouvelle Partie" ou "Continuer" et le jeu charge le niveau du premier chapitre.

```mermaid
flowchart LR
    A[Bouton Nouvelle Partie\nOnClicked] --> B[Get Scene\nTransition Subsystem]
    B --> C["Load Level Async\nLevel: Map_Chapter1\nWidget: WBP_LoadingScreen"]
```

### 2. Barre de progression dans le widget de chargement

Le Widget Blueprint de chargement se bind à l'événement de progression pour mettre à jour une Progress Bar.

```mermaid
sequenceDiagram
    participant W as WBP_LoadingScreen
    participant S as SceneTransitionSubsystem

    W->>S: Bind Event to OnLoadingProgressUpdated
    W->>S: Bind Event to OnLoadingFinished
    Note over W: Event Construct
    S-->>W: OnLoadingProgressUpdated(0.3)
    W->>W: Set Progress Bar Percent = 0.3
    S-->>W: OnLoadingProgressUpdated(0.7)
    W->>W: Set Progress Bar Percent = 0.7
    S-->>W: OnLoadingProgressUpdated(1.0)
    W->>W: Set Progress Bar Percent = 1.0
    S-->>W: OnLoadingFinished
    W->>W: Play Animation (Fade Out)
    W->>W: Remove From Parent
```

> Dans le widget, bindez les événements dans **Event Construct** plutôt que dans BeginPlay, car le widget est déjà en viewport quand **OnLoadingStarted** est diffusé.

### 3. Lancement d'un minigame depuis un chapitre

Le **VN Chapter Subsystem** déclenche un minigame qui se joue dans son propre niveau. À la fin du minigame, le joueur revient au niveau du chapitre.

```mermaid
sequenceDiagram
    participant C as VNChapterSubsystem
    participant S as SceneTransitionSubsystem

    Note over C: Début du minigame
    C->>S: Load Level Async(Map_FrameBreaker, WBP_Loading)
    S-->>C: OnLoadingFinished
    Note over C: Le joueur joue le minigame...
    Note over C: Fin du minigame → retour au chapitre
    C->>S: Load Level Async(Map_Chapter1, WBP_Loading)
    S-->>C: OnLoadingFinished
    C->>C: Vérifie CurrentLevel == niveau du chapitre
    Note over C: Reprend la progression du chapitre
```

> Le **VNChapterSubsystem** se bind automatiquement à **OnLoadingFinished** dès son initialisation pour détecter le retour au niveau du chapitre après un minigame.

### 4. Transition sans écran de chargement

Pour un chargement rapide (petit niveau, déjà en cache), il est possible de ne pas fournir de widget.

```mermaid
flowchart LR
    A[Événement déclencheur] --> B[Get Scene\nTransition Subsystem]
    B --> C["Load Level Async\nLevel: Map_SmallScene\nWidget: None"]
    C --> D[OnLoadingStarted]
    D --> E["Chargement rapide\n(pas de widget visible)"]
    E --> F[OnLoadingFinished]
```

> Sans widget, la transition peut provoquer un bref gel visuel si le niveau n'est pas trivial. Préférez toujours un écran de chargement pour les niveaux conséquents.

### 5. Réaction à la fin du chargement dans un Level Blueprint

Un Level Blueprint peut réagir à l'arrivée dans le niveau pour déclencher une cinématique ou un dialogue.

```mermaid
flowchart LR
    A[Event BeginPlay\nLevel Blueprint] --> B[Get Scene\nTransition Subsystem]
    B --> C[Bind to\nOnLoadingFinished]
    C --> D{OnLoadingFinished\ndéclenché}
    D --> E["Lancer cinématique\nou dialogue d'intro"]
```

---

## Référence rapide des nodes

| Catégorie | Node | Type |
|---|---|---|
| Scene Management | **Load Level Async** | Callable |
| Loading Events | **On Loading Started** | Event (Delegate) |
| Loading Events | **On Loading Finished** | Event (Delegate) |
| Loading Events | **On Loading Progress Updated** | Event (Delegate) |
| — | **Current Level** | Variable (Read Only) |