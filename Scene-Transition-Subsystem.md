# Guide : Scene Transition Subsystem

## Sommaire

1. [Présentation](#présentation)
2. [Accéder au subsystem dans un Blueprint](#accéder-au-subsystem-dans-un-blueprint)
3. [Chargement de niveau asynchrone](#chargement-de-niveau-asynchrone)
4. [Requêtes d'état](#requêtes-détat)
5. [Événements (Delegates)](#événements-delegates)
6. [Exemples de scénarios courants](#exemples-de-scénarios-courants)
7. [Erreurs courantes et solutions](#erreurs-courantes-et-solutions)
8. [Référence rapide des nodes](#référence-rapide-des-nodes)

---

## Présentation

Le **Scene Transition Subsystem** gère le chargement asynchrone de niveaux (level streaming) avec affichage automatique d'un écran de chargement. Il orchestre l'enchaînement : affichage du widget de transition → chargement du niveau en arrière-plan → notification de progression → masquage du widget → affichage du nouveau niveau.

- **Type** : Game Instance Subsystem — il persiste pendant toute la durée de vie du jeu, y compris entre les changements de niveau.
- **Cycle de vie** : Créé au lancement du jeu, détruit à la fermeture. Jamais recréé entre les niveaux.

**Fonctionnalités principales :**

- Chargement asynchrone d'un niveau via une référence Soft Object
- Affichage d'un widget de chargement personnalisable (Widget Blueprint)
- Notification de progression en temps réel (0 % → 100 %)
- Déchargement automatique des niveaux précédents pour économiser la mémoire
- Rend le nouveau niveau visible automatiquement à la fin du chargement

**Dépendances et assets à connaître :**

- Un **Widget Blueprint** (WBP) pour l'écran de chargement — ce widget doit gérer ses propres animations d'apparition et de disparition
- Des **Soft Object References** vers les niveaux (maps) du projet — configurables dans un Data Table ou en variable Blueprint

---

## Accéder au subsystem dans un Blueprint

1. Dans votre Event Graph, faites un clic droit et cherchez le node **Get Scene Transition Subsystem**.
2. Le node retourne automatiquement l'instance unique du subsystem liée au Game Instance en cours.
3. Stockez la référence dans une variable locale si vous l'utilisez plusieurs fois dans le même graphe.

```
Event BeginPlay
    → Get Scene Transition Subsystem
        Return Value → (variable) TransitionSubsystem
```

> **Note :** Comme c'est un Game Instance Subsystem, la même instance est accessible depuis n'importe quel Blueprint, n'importe quel niveau. Il n'y a pas besoin de la recréer ou de la chercher dans le monde.

---

## Chargement de niveau asynchrone

### Load Level Async

C'est le **node principal** du système. Il déclenche tout le processus de transition : affichage du widget → délai d'une seconde (pour laisser l'animation de fade-in jouer) → chargement asynchrone du niveau → progression → affichage du nouveau niveau → déchargement des anciens niveaux.

| Paramètre | Type | Description |
|---|---|---|
| **Level to Load** | Soft Object Reference (World) | La référence Soft vers le niveau à charger. Doit pointer vers un asset Map valide dans le Content Browser. |
| **Widget Class** | Class Reference (User Widget) | La classe du Widget Blueprint à afficher comme écran de chargement. Peut être `None` si aucun écran de chargement n'est souhaité. |

**Utilisation typique :**

```
Event (bouton "Jouer")
    → Get Scene Transition Subsystem
    → Load Level Async
        Level to Load: /Game/Maps/Chapter1/Map_Chapter1
        Widget Class: WBP_LoadingScreen
```

**Comportement détaillé :**

1. Le node vérifie que **Level to Load** n'est pas vide. Si la référence est nulle, rien ne se passe (un warning apparaît dans le Output Log).
2. Si **Widget Class** est fourni et qu'aucun widget de chargement n'est déjà à l'écran, le widget est créé et ajouté au Viewport avec un Z-Order très élevé (9999) — il apparaît au-dessus de tout.
3. L'événement **On Loading Started** est diffusé immédiatement → utilisez-le pour déclencher l'animation d'apparition de votre widget.
4. Un délai d'**une seconde** est appliqué avant de lancer le chargement réel. Ce délai permet à l'animation de fade-in de jouer sans saccade.
5. Le chargement du niveau se fait en streaming non-bloquant (pas de freeze du jeu).
6. Pendant le chargement, l'événement **On Loading Progress Updated** est diffusé toutes les **0,1 seconde** avec le pourcentage de progression.
7. Une fois le chargement terminé :
   - **On Loading Progress Updated** est diffusé une dernière fois avec la valeur `1.0` (100 %).
   - Le nouveau niveau devient visible.
   - Tous les niveaux précédemment streamés (sauf le nouveau) sont déchargés automatiquement.
   - **On Loading Finished** est diffusé → utilisez-le pour déclencher l'animation de disparition de votre widget.
   - La référence interne au widget est relâchée (le widget doit gérer lui-même son `Remove From Parent` dans son animation de sortie).

**Cas limites :**

- Si **Level to Load** est `None` ou invalide, le node ne fait rien et affiche un warning dans le Output Log.
- Si **Widget Class** est `None`, la transition se fait sans écran de chargement — les événements sont toujours diffusés normalement.
- Si un widget de chargement est déjà affiché (appel consécutif rapide), un nouveau widget n'est **pas** créé. Le widget existant reste à l'écran.
- Si le niveau est déjà en cache (chargé précédemment), la progression peut sauter directement à 100 %. Le subsystem normalise ce cas : la valeur -1 retournée par le moteur est convertie en `1.0` (100 %).
- La variable **Current Level** est mise à jour uniquement après un chargement réussi.

> **Important :** Le widget de chargement doit gérer sa propre suppression du Viewport. Le subsystem relâche sa référence interne après `On Loading Finished`, mais ne détruit pas le widget. Bindez-vous à **On Loading Finished** dans votre widget pour lancer une animation de fade-out, puis appelez **Remove From Parent** à la fin de cette animation.

---

## Requêtes d'état

| Node | Type de retour | Description |
|---|---|---|
| **Current Level** (variable) | Soft Object Reference (World) | Référence vers le dernier niveau chargé avec succès via ce subsystem. Vaut `None` si aucun niveau n'a encore été chargé. Accessible en lecture seule depuis les Blueprints. |

**Utilisation :**

```
Get Scene Transition Subsystem
    → Get Current Level
        Return Value → (nom du niveau en cours)
```

> **Note :** **Current Level** reflète uniquement les niveaux chargés via **Load Level Async**. Si un niveau est chargé par un autre moyen (Open Level, Level Streaming Volume, etc.), cette variable ne sera pas mise à jour.

---

## Événements (Delegates)

Pour se binder à un événement du subsystem :

1. Obtenez la référence au subsystem via **Get Scene Transition Subsystem**.
2. Tirez un fil depuis la pin du subsystem et cherchez l'événement souhaité (ex : **Assign On Loading Started**).
3. Créez un **Custom Event** et connectez-le au pin delegate.

### Tableau des événements

| Événement | Quand il se déclenche | Paramètre(s) |
|---|---|---|
| **On Loading Started** | Immédiatement après l'appel à **Load Level Async**, avant le délai d'une seconde et avant le chargement réel. | Aucun |
| **On Loading Progress Updated** | Toutes les 0,1 seconde pendant le chargement, et une dernière fois à la fin avec la valeur 1.0. | **Percent** (Float) : progression entre 0.0 et 1.0 |
| **On Loading Finished** | Quand le chargement est terminé, le niveau est visible et les anciens niveaux sont en cours de déchargement. | Aucun |

### Exemple de binding dans un Widget Blueprint

```
Event Construct
    → Get Scene Transition Subsystem
    → Assign On Loading Progress Updated
        → Custom Event "UpdateProgressBar"
            Percent → Set Progress Bar Percent (ProgressBar_Loading)

    → Assign On Loading Finished
        → Custom Event "FadeOutAndClose"
            → Play Animation (Anim_FadeOut)
            → (à la fin de l'animation) Remove From Parent
```

> **Conseil :** Bindez vos événements dans le **Event Construct** de votre widget de chargement. Comme le widget est créé par le subsystem juste avant de diffuser **On Loading Started**, vos bindings seront actifs à temps.

> **Attention :** Le subsystem ne détruit pas le widget après la transition. Si votre widget ne s'auto-détruit pas (via `Remove From Parent`), il restera à l'écran indéfiniment.

---

## Exemples de scénarios courants

### 1. Transition depuis un menu principal vers un chapitre

```
Event "Bouton Nouveau Chapitre" Clicked
    → Get Scene Transition Subsystem
    → Load Level Async
        Level to Load: SoftRef_Map_Chapter1 (variable)
        Widget Class: WBP_LoadingScreen
```

### 2. Transition entre deux scènes du Visual Novel

```
Event "Fin du dialogue"
    → Get Scene Transition Subsystem
    → Load Level Async
        Level to Load: NextSceneLevel (variable passée par le système de dialogue)
        Widget Class: WBP_TransitionFade
```

### 3. Widget de chargement avec barre de progression

Dans le Widget Blueprint **WBP_LoadingScreen** :

```
Event Construct
    → Get Scene Transition Subsystem
    → Assign On Loading Progress Updated
        → Custom Event "OnProgress"
            Percent → Set Percent (ProgressBar)
            Percent → Format Text ("{0}%", Percent × 100)
                   → Set Text (Text_Percentage)

    → Assign On Loading Finished
        → Custom Event "OnFinished"
            → Play Animation (FadeOut)
            → Delay (durée de l'animation)
            → Remove From Parent
```

### 4. Transition vers un minigame sans écran de chargement

```
Event "Lancer Minigame"
    → Get Scene Transition Subsystem
    → Load Level Async
        Level to Load: SoftRef_Map_Minigame_Fishing
        Widget Class: None
```

> **Note :** Sans widget, la transition est "brute" — le joueur voit le niveau apparaître dès qu'il est chargé. Utile pour les petits niveaux qui chargent quasi instantanément.

### 5. Vérifier le niveau en cours avant de charger

```
Event "Changer de scène"
    → Get Scene Transition Subsystem
    → Get Current Level
    → Not Equal (Current Level, NiveauCible)
        → Branch
            True → Load Level Async
                Level to Load: NiveauCible
                Widget Class: WBP_LoadingScreen
            False → (ne rien faire, déjà sur ce niveau)
```

---

## Erreurs courantes et solutions

### Le widget de chargement reste à l'écran après la transition

Le subsystem ne supprime pas le widget du Viewport. Bindez-vous à **On Loading Finished** dans votre widget et appelez **Remove From Parent** après votre animation de sortie. Si vous n'avez pas d'animation, appelez `Remove From Parent` directement dans le callback.

### La barre de progression saute directement à 100 %

Si le niveau est petit ou déjà en cache mémoire, le chargement peut être quasi instantané. La valeur de progression passe de -1 (complété) à 1.0 en une seule frame. C'est un comportement normal. Ajoutez une animation minimale (ex : un spinner) en complément de la barre de progression pour que la transition reste visuellement fluide.

### Rien ne se passe quand j'appelle Load Level Async

Vérifiez dans le Output Log s'il y a le warning `"LoadLevelAsync : Empty level reference!"`. Cela signifie que la pin **Level to Load** est vide ou que la Soft Reference ne pointe vers aucun asset. Assurez-vous que votre variable Soft Object Reference est bien assignée dans les détails du Blueprint ou via un Data Table.

### Le niveau précédent n'est pas déchargé

Le déchargement est automatique : à la fin du chargement, tous les niveaux streamés sauf le nouveau sont déchargés. Cependant, si un niveau a été chargé via **Open Level** (et non via ce subsystem), il fait partie du niveau persistant et n'est pas affecté par le déchargement automatique. Utilisez exclusivement **Load Level Async** pour les transitions gérées par ce subsystem.

### Un double appel rapide crée un comportement inattendu

Le subsystem ne gère pas de file d'attente. Si vous appelez **Load Level Async** deux fois de suite, les deux chargements se lancent en parallèle, ce qui peut causer des conflits. Désactivez le bouton ou l'événement déclencheur après le premier appel, et réactivez-le dans le callback de **On Loading Finished**.

---

## Référence rapide des nodes

| Catégorie | Node | Type |
|---|---|---|
| Scene Management | **Load Level Async** | Callable |
| Loading Events | **On Loading Started** | Event (Delegate) |
| Loading Events | **On Loading Finished** | Event (Delegate) |
| Loading Events | **On Loading Progress Updated** | Event (Delegate) |
| État | **Current Level** | Variable (Read Only) |
