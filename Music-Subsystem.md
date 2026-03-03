# Guide : Music Subsystem

## Sommaire

1. [Présentation](#présentation)
2. [Accéder au subsystem dans un Blueprint](#accéder-au-subsystem-dans-un-blueprint)
3. [Structures de données](#structures-de-données)
   - [FMusicTrackData](#fmusictrackdata)
   - [FMusicSaveState](#fmusicsavestate)
4. [Lecture de musique](#lecture-de-musique)
5. [Contrôle du volume](#contrôle-du-volume)
6. [Paramètres MetaSound](#paramètres-metasound)
7. [Requêtes d'état](#requêtes-détat)
8. [Sauvegarde et chargement](#sauvegarde-et-chargement)
9. [Événements (Delegates)](#événements-delegates)
10. [Exemples de scénarios courants](#exemples-de-scénarios-courants)
11. [Référence rapide des nodes](#référence-rapide-des-nodes)

---

## Présentation

Le **Music Subsystem** est le service central de gestion de la musique de fond du jeu. Il gère la lecture, les transitions et la persistance de l'état musical à travers l'ensemble du projet.

- **Type** : Game Instance Subsystem — il persiste entre les niveaux et n'est détruit qu'à la fermeture du jeu.
- **Cycle de vie** : Créé automatiquement au démarrage de la Game Instance. À l'initialisation, il charge le volume et les paramètres sauvegardés. À la destruction, il sauvegarde l'état courant.

**Fonctionnalités principales :**

- Lecture de musique avec fade in/out
- Crossfade entre deux pistes
- Contrôle du volume maître avec application en temps réel
- Contrôle de paramètres MetaSound (float et triggers)
- Pause et reprise de lecture
- Sauvegarde/restauration de l'état musical (volume, paramètres, piste en cours)

**Assets et dépendances :**

- Les pistes musicales sont des assets **Sound Wave**, **Sound Cue** ou **MetaSound Source** référencés via la structure `FMusicTrackData`.
- Les sauvegardes utilisent un slot dédié `"MusicSettings"`, séparé de la sauvegarde principale du jeu.

---

## Accéder au subsystem dans un Blueprint

1. Dans l'Event Graph, faites un clic droit et cherchez le node **Get Game Instance**.
2. Tirez un fil depuis la sortie et cherchez **Get Music Subsystem** (ou **Get Subsystem → Music Subsystem**).
3. Stockez la référence dans une variable locale ou utilisez-la directement.

```
Event BeginPlay
    → Get Game Instance
    → Get Music Subsystem
        Retour: Music Subsystem (référence)
```

> L'instance est **unique et globale** : tous les Blueprints accèdent au même subsystem, quel que soit le niveau chargé.

---

## Structures de données

### FMusicTrackData

Configuration d'une piste musicale. Utilisée comme entrée pour les nodes de lecture.

| Champ | Type | Description | Valeur par défaut |
|---|---|---|---|
| **Sound** | Sound Base (référence) | L'asset audio à jouer (Sound Wave, Sound Cue ou MetaSound Source) | `None` |
| **Track Name** | Name | Identifiant unique de la piste (utilisé pour la sauvegarde et le debug) | `None` |
| **Base Volume** | Float (0.0 – 1.0) | Volume de base de la piste, avant application du volume maître | `1.0` |
| **bLoop** | Boolean | Si la piste doit boucler | `true` |

**Créer une FMusicTrackData dans un Blueprint :**

- **En inline** : Sur un node comme **Play Music**, dépliez le pin `Track Data` pour accéder aux champs individuels.
- **En variable** : Créez une variable de type `Music Track Data`, configurez-la dans le panneau Details, et branchez-la.
- **En Data Table** : Créez un Data Table avec le type de ligne `MusicTrackData` dans le Content Browser.

> Le champ **Sound** est obligatoire. Si aucun asset n'est assigné, la structure est considérée invalide et les nodes de lecture l'ignoreront silencieusement (avec un warning dans le log).

> Pour les assets **MetaSound Source**, le champ **bLoop** est transmis via un paramètre booléen `"Looping"` au MetaSound. Assurez-vous que votre graphe MetaSound expose ce paramètre d'entrée.

---

### FMusicSaveState

État sauvegardé du système musical. Retournée par **Get Current Save State** et utilisée par les nodes de restauration.

| Champ | Type | Description | Valeur par défaut |
|---|---|---|---|
| **Current Track Name** | Name | Nom de la piste qui jouait au moment de la sauvegarde | `None` |
| **Master Volume** | Float (0.0 – 1.0) | Niveau du volume maître | `1.0` |
| **Playback Time** | Float | Position de lecture en secondes (réservé pour usage futur, actuellement `0.0`) | `0.0` |
| **bWas Playing** | Boolean | Si la musique était en cours de lecture au moment de la sauvegarde | `false` |
| **Parameters** | Map (Name → Float) | État des paramètres MetaSound (nom → valeur) | Vide |

> Le champ **Playback Time** est stocké mais vaut toujours `0.0` dans la version actuelle. La reprise de lecture redémarre donc depuis le début de la piste.

---

## Lecture de musique

### Play Music

Lance la lecture d'une piste musicale, avec un fade in optionnel. Si une musique joue déjà, elle est **arrêtée immédiatement** avant le lancement de la nouvelle piste.

| Paramètre | Type | Description |
|---|---|---|
| **Track Data** | FMusicTrackData | Configuration de la piste à jouer |
| **Fade In Duration** | Float | Durée du fondu d'entrée en secondes (`0.0` = lecture immédiate) |

```
Event BeginPlay
    → Get Music Subsystem
    → Play Music
        Track Data: (Sound: MS_MusiqueMenu, Track Name: "MenuTheme", Base Volume: 0.8, bLoop: true)
        Fade In Duration: 2.0
```

**Comportement et cas limites :**

- Si `Track Data` est invalide (pas de Sound), le node n'a aucun effet et un warning est émis dans le log.
- Si une piste joue déjà, elle est arrêtée sans fade (coupe nette), puis la nouvelle piste démarre avec le fade in demandé.
- Le fade in part de 0% à 100% du volume final sur la durée spécifiée.

> Pour une transition douce entre deux pistes, utilisez **Crossfade To** plutôt que **Play Music**.

---

### Stop Music

Arrête la musique en cours avec un fade out optionnel.

| Paramètre | Type | Description |
|---|---|---|
| **Fade Out Duration** | Float | Durée du fondu de sortie en secondes (`0.0` = arrêt immédiat) |

```
→ Get Music Subsystem
→ Stop Music
    Fade Out Duration: 1.5
```

**Comportement et cas limites :**

- Si aucune musique ne joue, le node n'a aucun effet.
- Avec un fade out, la musique s'arrête automatiquement une fois le fondu terminé. L'événement **On Music Fade Complete** est émis à la fin.
- Avec une durée de `0.0`, l'arrêt est instantané et l'événement **On Music Play State Changed** est émis immédiatement avec `false`.

---

### Crossfade To

Effectue une transition progressive (crossfade) entre la piste en cours et une nouvelle piste : l'ancienne piste diminue en volume pendant que la nouvelle monte.

| Paramètre | Type | Description |
|---|---|---|
| **New Track Data** | FMusicTrackData | Configuration de la nouvelle piste |
| **Crossfade Duration** | Float | Durée du crossfade en secondes (défaut : `1.0`) |

```
→ Get Music Subsystem
→ Crossfade To
    New Track Data: (Sound: MS_MusiqueExploration, Track Name: "Exploration", Base Volume: 0.7, bLoop: true)
    Crossfade Duration: 2.0
```

**Comportement et cas limites :**

- Si **aucune musique ne joue**, le crossfade se comporte exactement comme **Play Music** avec la durée de crossfade comme durée de fade in.
- Si `New Track Data` est invalide, le node n'a aucun effet.
- Pendant le crossfade, deux Audio Components jouent simultanément. À la fin du crossfade, l'ancien composant est arrêté et le nouveau devient le composant principal.
- Les événements **On Music Track Changed** et **On Music Fade Complete** sont émis à la fin du crossfade.

---

### Pause Music

Met en pause la musique en cours.

*Aucun paramètre.*

```
→ Get Music Subsystem
→ Pause Music
```

**Comportement :** Si aucune musique ne joue, le node n'a aucun effet. Émet **On Music Play State Changed** avec `false`.

---

### Resume Music

Reprend la lecture de la musique après une pause.

*Aucun paramètre.*

```
→ Get Music Subsystem
→ Resume Music
```

**Comportement :** N'a d'effet que si la musique est en pause. Émet **On Music Play State Changed** avec `true`.

---

## Contrôle du volume

### Set Music Volume

Définit le volume maître de la musique. S'applique immédiatement à la piste en cours.

| Paramètre | Type | Description |
|---|---|---|
| **Volume** | Float (0.0 – 1.0) | Nouveau niveau de volume maître |

```
→ Get Music Subsystem
→ Set Music Volume
    Volume: 0.5
```

La valeur est automatiquement clampée entre `0.0` et `1.0`. Émet l'événement **On Music Volume Changed**.

**Formule du volume final appliqué à l'Audio Component :**

$$V_{final} = V_{base} \times V_{master} \times F_{fade}$$

Où :
- $V_{base}$ = `Base Volume` de la `FMusicTrackData` en cours
- $V_{master}$ = volume maître défini par **Set Music Volume**
- $F_{fade}$ = multiplicateur de fade (0.0 à 1.0), géré automatiquement par le système

---

### Get Music Volume

Retourne le volume maître actuel.

| Retour | Type | Description |
|---|---|---|
| **Return Value** | Float | Volume maître (0.0 – 1.0) |

Node **Pure** — utilisable directement dans une expression sans fil d'exécution.

---

## Paramètres MetaSound

Ces nodes permettent de contrôler les paramètres exposés par un graphe MetaSound (intensité, transition intro/boucle, effets, etc.).

### Set Music Parameter

Définit un paramètre float sur le MetaSound en cours de lecture. La valeur est aussi stockée en mémoire pour la sauvegarde et la restauration.

| Paramètre | Type | Description |
|---|---|---|
| **Parameter Name** | Name | Nom du paramètre MetaSound (doit correspondre exactement au nom dans le graphe) |
| **Value** | Float | Valeur à assigner |

```
→ Get Music Subsystem
→ Set Music Parameter
    Parameter Name: "Intensity"
    Value: 0.8
```

> La valeur est stockée même si aucune musique ne joue. Elle sera appliquée lors de la prochaine lecture ou restauration d'état.

---

### Trigger Music Parameter

Déclenche un paramètre de type Trigger sur le MetaSound en cours. Utile pour les transitions ponctuelles (ex : passer de l'intro à la boucle).

| Paramètre | Type | Description |
|---|---|---|
| **Parameter Name** | Name | Nom du paramètre Trigger dans le graphe MetaSound |

```
→ Get Music Subsystem
→ Trigger Music Parameter
    Parameter Name: "StartLoop"
```

**Comportement :** Si aucune musique ne joue, le node n'a aucun effet (le trigger est perdu, contrairement à **Set Music Parameter** qui stocke la valeur).

---

### Get Music Parameter

Récupère la valeur stockée d'un paramètre MetaSound.

| Paramètre | Type | Description |
|---|---|---|
| **Parameter Name** | Name | Nom du paramètre à lire |
| **Out Value** | Float (sortie) | Valeur du paramètre |
| **Return Value** | Boolean | `true` si le paramètre existe, `false` sinon |

```
→ Get Music Subsystem
→ Get Music Parameter
    Parameter Name: "Intensity"
    → Branch (Return Value)
        True: utiliser Out Value
        False: paramètre inconnu
```

> Ce node retourne la valeur **stockée localement** par le subsystem, pas la valeur lue depuis le MetaSound. Seuls les paramètres définis via **Set Music Parameter** sont disponibles.

---

## Requêtes d'état

Tous ces nodes sont **Pure** (pas de fil d'exécution nécessaire).

| Node | Retour | Description |
|---|---|---|
| **Is Music Playing** | Boolean | `true` si la musique joue et n'est pas en pause |
| **Is Music Paused** | Boolean | `true` si la musique est en pause |
| **Is Fading** | Boolean | `true` si un fade (in, out ou crossfade) est en cours |
| **Get Current Track** | FMusicTrackData | Retourne les données de la piste en cours (structure vide si rien ne joue) |
| **Get Music Volume** | Float | Volume maître actuel (0.0 – 1.0) |

> **Is Music Playing** retourne `false` quand la musique est en pause, même si l'Audio Component est techniquement actif. Utilisez **Is Music Paused** pour distinguer "pas de musique" de "musique en pause".

---

## Sauvegarde et chargement

Le système sauvegarde son état dans un slot dédié `"MusicSettings"`, séparé de la sauvegarde principale du jeu. Cela permet de conserver les préférences audio indépendamment de la progression.

**Ce qui est sauvegardé automatiquement :**
- Volume maître
- Paramètres MetaSound (map nom → valeur)
- Nom de la piste en cours
- Si la musique jouait

**Ce qui n'est PAS sauvegardé :**
- L'asset Sound lui-même (seul le nom de la piste est stocké)
- La position de lecture exacte (toujours `0.0`)

**Comportement automatique :**
- À l'**initialisation** du subsystem : le volume et les paramètres sont chargés (sans relancer la lecture).
- À la **destruction** (fermeture du jeu) : l'état est sauvegardé automatiquement.

---

### Save Music State

Force une sauvegarde immédiate de l'état musical sur disque.

*Aucun paramètre.*

```
→ Get Music Subsystem
→ Save Music State
```

---

### Load Music State

Charge l'état musical depuis le disque et restaure le volume et les paramètres.

| Paramètre | Type | Description |
|---|---|---|
| **bAuto Play** | Boolean | Réservé — dans la version actuelle, la lecture n'est jamais relancée par ce node car l'asset Sound n'est pas stocké. Utilisez **Restore From Save State With Track** pour reprendre la lecture. (Défaut : `true`) |

```
→ Get Music Subsystem
→ Load Music State
    bAuto Play: false
```

---

### Get Current Save State

Retourne une copie de l'état actuel sous forme de `FMusicSaveState`, sans écrire sur disque.

| Retour | Type | Description |
|---|---|---|
| **Return Value** | FMusicSaveState | Snapshot de l'état courant |

Node **Pure**. Utile pour stocker temporairement l'état musical avant un changement de contexte (ex : lancer un minigame).

---

### Restore From Save State

Restaure le volume et les paramètres depuis un `FMusicSaveState`. **Ne relance pas la lecture** — utiliser la variante avec Track pour cela.

| Paramètre | Type | Description |
|---|---|---|
| **State** | FMusicSaveState | L'état à restaurer |
| **bAuto Play** | Boolean | Ignoré dans cette variante (pas d'asset Sound disponible). Défaut : `true` |

```
→ Get Music Subsystem
→ Restore From Save State
    State: (variable FMusicSaveState)
    bAuto Play: false
```

---

### Restore From Save State With Track

Restaure l'état complet **et** reprend la lecture si la musique jouait au moment de la sauvegarde.

| Paramètre | Type | Description |
|---|---|---|
| **State** | FMusicSaveState | L'état à restaurer |
| **Track Data** | FMusicTrackData | L'asset audio et la configuration de la piste à relancer |
| **bAuto Play** | Boolean | Si `true` et que la musique jouait quand l'état a été sauvegardé, la lecture reprend automatiquement. Défaut : `true` |

```
→ Get Music Subsystem
→ Restore From Save State With Track
    State: (variable FMusicSaveState sauvée précédemment)
    Track Data: (Sound: MS_MusiqueMenu, Track Name: "MenuTheme", Base Volume: 0.8, bLoop: true)
    bAuto Play: true
```

**Comportement :** Après la restauration, tous les paramètres MetaSound stockés sont ré-appliqués à l'Audio Component.

> C'est le node à utiliser pour reprendre la musique après un changement de niveau ou un retour de minigame. Combinez-le avec **Get Current Save State** pour capturer/restaurer l'état.

---

## Événements (Delegates)

Pour se connecter à un événement, tirez un fil depuis la référence du Music Subsystem et cherchez **Bind Event to [Nom de l'événement]**. Vous pouvez aussi utiliser **Assign** dans l'Event Graph.

| Événement | Quand il se déclenche | Paramètre(s) |
|---|---|---|
| **On Music Track Changed** | Quand la piste en cours change (après Play Music, fin d'un crossfade) | `New Track` : FMusicTrackData — la nouvelle piste |
| **On Music Volume Changed** | Quand le volume maître est modifié via Set Music Volume ou une restauration d'état | `New Volume` : Float — le nouveau volume (0.0 – 1.0) |
| **On Music Fade Complete** | Quand un fade (in, out ou crossfade) se termine | *Aucun* |
| **On Music Play State Changed** | Quand la musique démarre, s'arrête, est mise en pause ou reprend | `bIs Playing` : Boolean — `true` si la musique joue, `false` sinon |

**Exemple de bind :**

```
Event BeginPlay
    → Get Music Subsystem
    → Bind Event to On Music Track Changed
        → Custom Event "OnTrackChanged"
            New Track → (utiliser les données de la piste)
```

> L'événement **On Music Play State Changed** est émis avec `false` autant pour un arrêt que pour une pause. Pour distinguer les deux cas, utilisez **Is Music Paused** dans le handler.

> **On Music Fade Complete** est émis à la fin de **tout** type de fade : fade in (Play Music), fade out (Stop Music) et crossfade (Crossfade To).

---

## Exemples de scénarios courants

### 1. Lancer la musique du menu principal avec fade in

```mermaid
flowchart LR
    A[Event BeginPlay] --> B[Get Music Subsystem]
    B --> C["Play Music\nTrack Data: MS_MenuTheme\nFade In Duration: 2.0"]
```

---

### 2. Transition de musique entre l'exploration et un dialogue

Le joueur entre dans une zone de dialogue : crossfade vers un thème plus calme, puis retour au thème d'exploration à la fin du dialogue.

```mermaid
sequenceDiagram
    participant W as Widget Dialogue
    participant S as Music Subsystem
    
    Note over W: Début du dialogue
    W->>S: Get Current Save State
    S-->>W: FMusicSaveState (stockée en variable)
    W->>S: Crossfade To (MS_DialogueTheme, 1.5s)
    
    Note over W: ... dialogue en cours ...
    
    Note over W: Fin du dialogue
    W->>S: Restore From Save State With Track (State, MS_ExplorationTheme, true)
    Note over S: Reprend la musique d'exploration
```

---

### 3. Musique de minigame avec sauvegarde/restauration

Avant de lancer un minigame, sauvegarder l'état musical. Le minigame joue sa propre musique. Au retour, restaurer l'état précédent.

```mermaid
sequenceDiagram
    participant C as Chapter Manager
    participant S as Music Subsystem
    participant M as Minigame Manager
    
    C->>S: Get Current Save State
    S-->>C: FMusicSaveState (variable locale)
    C->>S: Stop Music (0.5s)
    
    Note over M: Minigame démarre
    M->>S: Play Music (MS_MinigameTheme, 0.0)
    
    Note over M: Minigame terminé
    M->>S: Stop Music (0.0)
    
    Note over C: Retour au chapitre
    C->>S: Restore From Save State With Track (SavedState, MS_ChapterTheme, true)
```

---

### 4. Slider de volume dans un menu Options

Un widget slider met à jour le volume en temps réel et réagit aux changements externes.

```mermaid
flowchart LR
    A[Widget Construct] --> B[Get Music Subsystem]
    B --> C[Get Music Volume]
    C --> D["Set Slider Value\n(valeur initiale)"]
    B --> E["Bind Event to\nOn Music Volume Changed"]
    E --> F["On Volume Changed\n→ Set Slider Value"]
    
    G["On Slider Changed\n(interaction utilisateur)"] --> H[Get Music Subsystem]
    H --> I["Set Music Volume\nVolume: Slider Value"]
```

---

### 5. Contrôler l'intensité musicale via MetaSound pendant un chapitre

Le score de Connexion du chapitre influence un paramètre `Intensity` du MetaSound, faisant évoluer l'arrangement musical en temps réel.

```mermaid
sequenceDiagram
    participant V as VN Chapter Subsystem
    participant S as Music Subsystem
    
    Note over V: Score de Connexion change
    V->>V: Normaliser le score (-100..+100 → 0.0..1.0)
    V->>S: Set Music Parameter ("Intensity", 0.75)
    Note over S: MetaSound ajuste l'arrangement
    
    Note over V: Moment clé du scénario
    V->>S: Trigger Music Parameter ("Climax")
    Note over S: MetaSound déclenche la transition
```

---

## Référence rapide des nodes

| Catégorie | Node | Type |
|---|---|---|
| **Lecture** | Play Music | Callable |
| **Lecture** | Stop Music | Callable |
| **Lecture** | Crossfade To | Callable |
| **Lecture** | Pause Music | Callable |
| **Lecture** | Resume Music | Callable |
| **Volume** | Set Music Volume | Callable |
| **Volume** | Get Music Volume | Pure |
| **Paramètres** | Set Music Parameter | Callable |
| **Paramètres** | Trigger Music Parameter | Callable |
| **Paramètres** | Get Music Parameter | Callable |
| **État** | Is Music Playing | Pure |
| **État** | Is Music Paused | Pure |
| **État** | Is Fading | Pure |
| **État** | Get Current Track | Pure |
| **Sauvegarde** | Save Music State | Callable |
| **Sauvegarde** | Load Music State | Callable |
| **Sauvegarde** | Get Current Save State | Pure |
| **Sauvegarde** | Restore From Save State | Callable |
| **Sauvegarde** | Restore From Save State With Track | Callable |
| **Événements** | On Music Track Changed | Event (Delegate) |
| **Événements** | On Music Volume Changed | Event (Delegate) |
| **Événements** | On Music Fade Complete | Event (Delegate) |
| **Événements** | On Music Play State Changed | Event (Delegate) |