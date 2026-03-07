# Guide : Sound Subsystem

## Sommaire

1. [Présentation](#présentation)
2. [Accéder au subsystem dans un Blueprint](#accéder-au-subsystem-dans-un-blueprint)
3. [Structures de données](#structures-de-données)
   - [FSFXData](#fsfxdata)
   - [FSFXTableRow](#fsfxtablerow)
   - [FSFXSaveState](#fsfxsavestate)
4. [Lecture de SFX (Playback)](#lecture-de-sfx-playback)
   - [Play SFX 2D](#play-sfx-2d)
   - [Play SFX At Location](#play-sfx-at-location)
   - [Play SFX By Handle](#play-sfx-by-handle)
   - [Play SFX By Handle At Location](#play-sfx-by-handle-at-location)
5. [Contrôle du volume](#contrôle-du-volume)
   - [Set SFX Volume](#set-sfx-volume)
   - [Get SFX Volume](#get-sfx-volume)
6. [Gestion du DataTable](#gestion-du-datatable)
   - [Set SFX Data Table](#set-sfx-data-table)
   - [Get SFX Data From Handle](#get-sfx-data-from-handle)
7. [Requêtes d'état](#requêtes-détat)
8. [Sauvegarde et chargement](#sauvegarde-et-chargement)
   - [Save SFX State](#save-sfx-state)
   - [Load SFX State](#load-sfx-state)
9. [Événements (Delegates)](#événements-delegates)
10. [Formules de calcul](#formules-de-calcul)
11. [Exemples de scénarios courants](#exemples-de-scénarios-courants)
12. [Référence rapide des nodes](#référence-rapide-des-nodes)

---

## Présentation

Le **Sound Subsystem** est le système centralisé de gestion des effets sonores (SFX) du projet. Il permet de jouer des sons en 2D (non spatialisés, audibles partout) ou en 3D (spatialisés à une position dans le monde), avec un contrôle fin du volume, du pitch et du cooldown.

- **Type** : Game Instance Subsystem — il persiste entre les changements de niveau et vit aussi longtemps que la Game Instance.
- **Cycle de vie** : créé automatiquement au démarrage de la Game Instance, détruit à la fermeture du jeu. Le volume SFX est **chargé automatiquement** à l'initialisation et **sauvegardé automatiquement** à la destruction.

**Fonctionnalités principales :**

- Lecture de SFX en 2D (UI, dialogues, ambiance globale) ou en 3D (spatialisé avec atténuation)
- Lecture de SFX via des **Data Table Row Handles** typés pour centraliser la configuration
- Contrôle du volume master SFX avec persistance entre les sessions
- Système de **cooldown** pour éviter le spam sonore
- **Randomisation** du pitch et du volume pour des variations naturelles
- **Pool d'AudioComponent** (max 16) pour une lecture 3D performante

**Assets et dépendances à connaître :**

- **Sound Wave** / **Sound Cue** / **MetaSound Source** : les assets audio assignés dans la structure FSFXData
- **Data Table** de type `FSFXTableRow` : table optionnelle pour centraliser les configurations SFX

---

## Accéder au subsystem dans un Blueprint

1. Dans l'Event Graph, faites un clic droit et cherchez le node **Get Sound Subsystem**.
2. Sélectionnez **Get Sound Subsystem** (catégorie *Game Instance Subsystems*).
3. Le pin de sortie fournit la référence au subsystem, utilisable pour appeler tous ses nodes.

```
Event BeginPlay
    → Get Sound Subsystem
    → (utiliser la référence pour appeler les nodes)
```

> **Note** : Comme il s'agit d'un Game Instance Subsystem, il n'y a qu'**une seule instance** partagée par tous les niveaux. La référence reste valide pendant toute la durée de vie du jeu.

---

## Structures de données

### FSFXData

Structure de configuration d'un effet sonore. Définit tous les paramètres de lecture d'un SFX.

| Champ | Type | Description | Valeur par défaut |
|---|---|---|---|
| **Sound** | Sound Base (référence) | L'asset audio à jouer (Sound Wave, Sound Cue ou MetaSound Source) | `None` |
| **Base Volume** | Float (0.0 – 1.0) | Volume de base du SFX avant application du volume master | `1.0` |
| **Pitch Min** | Float (0.1 – 3.0) | Pitch minimum pour la randomisation (1.0 = pitch normal) | `1.0` |
| **Pitch Max** | Float (0.1 – 3.0) | Pitch maximum pour la randomisation (1.0 = pitch normal) | `1.0` |
| **Volume Variation** | Float (0.0 – 0.5) | Variation aléatoire appliquée au volume à chaque lecture (± cette valeur) | `0.0` |
| **Cooldown** | Float (≥ 0.0) | Intervalle minimum en secondes entre deux lectures de ce SFX (0 = pas de cooldown) | `0.0` |
| **bIs2D** | Boolean | Si coché, le SFX est joué en 2D (non spatialisé) par défaut | `true` |
| **Attenuation Radius** | Float (≥ 0.0) | Rayon d'atténuation pour les sons 3D spatialisés (en unités Unreal). Grisé si bIs2D est coché | `1000.0` |

**Création dans un Blueprint :**

- **Variable locale** : créez une variable de type `FSFXData`, puis remplissez ses champs dans le panneau Details.
- **Make FSFXData** : utilisez le node **Make FSFXData** pour construire la structure inline dans le graph.
- **Data Table** : créez un Data Table de type `SFX Table Row` dans le Content Browser et remplissez les lignes.

> **Important** : Un FSFXData est considéré **invalide** si le champ **Sound** est `None`. Les nodes de lecture ignoreront silencieusement les données invalides.

### FSFXTableRow

Structure de ligne de Data Table pour la configuration SFX. Chaque ligne contient une configuration FSFXData identifiée par son **Row Name**.

| Champ | Type | Description | Valeur par défaut |
|---|---|---|---|
| **SFX Data** | FSFXData | La configuration complète du SFX (voir tableau ci-dessus) | (valeurs par défaut de FSFXData) |

Pour créer un Data Table SFX :

1. Clic droit dans le Content Browser → **Miscellaneous** → **Data Table**.
2. Choisissez **SFX Table Row** comme Row Structure.
3. Ajoutez des lignes en leur donnant des noms descriptifs (ex : `SFX_Click`, `SFX_Footstep`, `SFX_DoorOpen`).

> Le **Row Name** sert d'identifiant logique pour le système de cooldown. Deux lectures du même Row Name partagent le même timer de cooldown.

### FSFXSaveState

Structure de sauvegarde de l'état SFX. Utilisée en interne par le système de persistance.

| Champ | Type | Description | Valeur par défaut |
|---|---|---|---|
| **Master SFX Volume** | Float (0.0 – 1.0) | Volume master SFX sauvegardé | `1.0` |

> Cette structure est gérée automatiquement. Il n'est pas nécessaire de la manipuler directement dans un Blueprint.

---

## Lecture de SFX (Playback)

### Play SFX 2D

Joue un effet sonore en 2D (non spatialisé, audible partout). Idéal pour les sons d'interface, les clics de boutons et les effets de dialogue.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Data** | FSFXData | La configuration du SFX à jouer |

```
Event (bouton cliqué)
    → Get Sound Subsystem
    → Play SFX 2D
        SFX Data: (variable FSFXData configurée)
```

**Comportement et cas limites :**

- Si **Sound** est `None` dans le FSFXData, le node ne fait rien (log warning).
- Le cooldown n'est **pas appliqué** en lecture directe via ce node (pas d'identifiant logique). Pour bénéficier du cooldown, utilisez **Play SFX By Handle**.
- Le volume final est calculé selon la formule décrite dans [Formules de calcul](#formules-de-calcul).

### Play SFX At Location

Joue un effet sonore en 3D à une position spécifique dans le monde, avec spatialisation HRTF et atténuation.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Data** | FSFXData | La configuration du SFX à jouer |
| **Location** | Vector | Position dans le monde où jouer le son |

```
Event (objet ramassé)
    → Get Sound Subsystem
    → Play SFX At Location
        SFX Data: (variable FSFXData)
        Location: Get Actor Location
```

**Comportement et cas limites :**

- Utilise un **AudioComponent du pool** (max 16 composants). Si le pool est plein et tous les composants sont occupés, le son ne sera pas joué (log warning).
- L'atténuation utilise un modèle **logarithmique** avec un rayon intérieur de 200 unités et un rayon extérieur défini par **Attenuation Radius**.
- La spatialisation utilise l'algorithme **HRTF** pour un rendu audio positionnel de qualité.
- Comme pour Play SFX 2D, le cooldown n'est pas appliqué en lecture directe.

### Play SFX By Handle

Joue un SFX depuis un **Data Table Row Handle** typé. Le flag **bIs2D** de l'entrée détermine automatiquement si le son est joué en 2D ou en 3D.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Handle** | Data Table Row Handle | Référence typée vers une ligne FSFXTableRow |
| **Location** | Vector | Position dans le monde pour les sons 3D (ignoré pour les sons 2D). Par défaut : (0, 0, 0) |

```
Event (interaction)
    → Get Sound Subsystem
    → Play SFX By Handle
        SFX Handle: (row handle vers SFX_Click)
        Location: (0, 0, 0)
```

**Comportement et cas limites :**

- Si le handle ne spécifie pas de Data Table, le subsystem utilise le **Data Table assigné** via Set SFX Data Table.
- Si aucun Data Table n'est disponible (ni dans le handle, ni dans le subsystem), le son n'est pas joué (log warning).
- Le **cooldown est actif** : le Row Name est utilisé comme identifiant logique pour le suivi des temps de lecture.
- Si **bIs2D** est coché dans l'entrée de la DataTable, le paramètre Location est ignoré.

### Play SFX By Handle At Location

Joue un SFX depuis un Data Table Row Handle **toujours en 3D**, quelle que soit la valeur de bIs2D dans la configuration.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Handle** | Data Table Row Handle | Référence typée vers une ligne FSFXTableRow |
| **Location** | Vector | Position dans le monde où jouer le son |

```
Event (explosion)
    → Get Sound Subsystem
    → Play SFX By Handle At Location
        SFX Handle: (row handle vers SFX_Explosion)
        Location: Get Actor Location
```

**Comportement et cas limites :**

- Force la lecture en 3D même si **bIs2D** est coché dans la configuration.
- Mêmes règles de résolution de Data Table et de cooldown que Play SFX By Handle.

---

## Contrôle du volume

### Set SFX Volume

Définit le volume master SFX. Tous les SFX joués après cet appel utiliseront ce nouveau volume.

| Paramètre | Type | Description |
|---|---|---|
| **Volume** | Float | Nouveau niveau de volume (0.0 à 1.0). Les valeurs hors limites sont automatiquement clampées |

```
Event (slider modifié)
    → Get Sound Subsystem
    → Set SFX Volume
        Volume: (valeur du slider)
```

**Comportement :**

- La valeur est **clampée** entre 0.0 et 1.0.
- Déclenche l'événement **On SFX Volume Changed** immédiatement après la modification.
- Le nouveau volume n'est **pas sauvegardé automatiquement** à cet instant. Appelez **Save SFX State** pour persister la valeur, ou elle sera sauvegardée automatiquement à la fermeture du jeu.

### Get SFX Volume

Retourne le volume master SFX actuel.

| Retour | Type | Description |
|---|---|---|
| **Return Value** | Float | Volume master SFX actuel (0.0 à 1.0) |

> C'est un node **Pure** : il peut être connecté directement à un pin d'entrée sans fil d'exécution.

---

## Gestion du DataTable

### Set SFX Data Table

Assigne un Data Table contenant des lignes FSFXTableRow au subsystem. Ce Data Table sera utilisé comme source par défaut quand un Data Table Row Handle ne spécifie pas de Data Table.

| Paramètre | Type | Description |
|---|---|---|
| **Data Table** | Data Table (référence) | L'asset Data Table avec les configurations SFX. Passez `None` pour retirer l'assignation |

```
Event BeginPlay
    → Get Sound Subsystem
    → Set SFX Data Table
        Data Table: DT_SFX (référence depuis le Content Browser)
```

> **Conseil** : Assignez le Data Table le plus tôt possible (BeginPlay du Game Mode ou d'un Actor persistant). Tous les appels à Play SFX By Handle bénéficieront ensuite de la résolution automatique.

### Get SFX Data From Handle

Résout un Data Table Row Handle et retourne la configuration FSFXData correspondante, sans jouer le son.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Handle** | Data Table Row Handle | Référence typée vers une ligne FSFXTableRow |
| **Out Data** | FSFXData (sortie) | La configuration SFX récupérée |
| **Return Value** | Boolean | `true` si la ligne a été trouvée, `false` sinon |

```
Get Sound Subsystem
    → Get SFX Data From Handle
        SFX Handle: (row handle)
    → Branch (Return Value)
        True: utiliser Out Data
        False: gérer l'erreur
```

> Utile pour inspecter les données SFX avant de les modifier ou les afficher dans l'UI (ex : afficher le nom du son dans un menu debug).

---

## Requêtes d'état

| Node | Retour | Description |
|---|---|---|
| **Get SFX Volume** | Float (0.0 – 1.0) | Volume master SFX actuel |
| **Get SFX Data From Handle** | Boolean + FSFXData | Résout un handle et retourne les données SFX (voir [section dédiée](#get-sfx-data-from-handle)) |

---

## Sauvegarde et chargement

Le Sound Subsystem gère la persistance du volume SFX dans un **slot de sauvegarde dédié** nommé `SFXSettings`, séparé de la sauvegarde principale du jeu.

**Comportement automatique :**

- À l'**initialisation** du subsystem (démarrage du jeu) : le volume est **chargé automatiquement** depuis le disque.
- À la **destruction** du subsystem (fermeture du jeu) : le volume est **sauvegardé automatiquement** sur le disque.

**Ce qui est sauvegardé :** uniquement le **Master SFX Volume** (float).

### Save SFX State

Sauvegarde manuellement le volume SFX actuel sur le disque.

Pas de paramètre.

```
Event (bouton "Appliquer" du menu options)
    → Get Sound Subsystem
    → Save SFX State
```

> **Conseil** : Appelez ce node dans le menu d'options après un changement de volume, pour que le joueur ne perde pas son réglage en cas de crash.

### Load SFX State

Charge manuellement le volume SFX depuis le disque.

Pas de paramètre.

```
Event (bouton "Réinitialiser" du menu options)
    → Get Sound Subsystem
    → Load SFX State
```

**Comportement :** Si aucune sauvegarde n'existe sur le disque, le volume reste à sa valeur par défaut (1.0).

---

## Événements (Delegates)

Le subsystem expose un événement auquel vous pouvez vous bind dans un Blueprint.

### Se binder à un événement

1. Récupérez la référence au Sound Subsystem.
2. Glissez depuis le pin de sortie et cherchez **Assign On SFX Volume Changed** (ou **Bind Event to On SFX Volume Changed**).
3. Connectez le node Event créé à votre logique.

| Événement | Quand il se déclenche | Paramètre(s) |
|---|---|---|
| **On SFX Volume Changed** | Immédiatement après un appel à **Set SFX Volume** | **New Volume** (Float) : le nouveau volume master SFX (0.0 – 1.0) |

```mermaid
sequenceDiagram
    participant W as Widget Options
    participant S as Sound Subsystem
    participant UI as Slider Volume

    W->>S: Set SFX Volume(0.5)
    S-->>W: On SFX Volume Changed(0.5)
    W->>UI: Set Slider Value(0.5)
```

> **Cas d'usage typique** : Mettre à jour un slider de volume dans le menu d'options quand le volume change depuis un autre endroit (ex : raccourci clavier).

---

## Formules de calcul

### Volume final

Le volume final d'un SFX est calculé ainsi :

$$V_{final} = \text{clamp}\Big(V_{base} \times V_{master} + \text{rand}(-V_{variation},\; +V_{variation}),\; 0,\; 1\Big)$$

Où :
- $V_{base}$ = **Base Volume** du FSFXData
- $V_{master}$ = **Master SFX Volume** du subsystem
- $V_{variation}$ = **Volume Variation** du FSFXData (valeur aléatoire uniforme entre $-V_{variation}$ et $+V_{variation}$)

**Exemple** : Base Volume = 0.8, Master SFX Volume = 0.75, Volume Variation = 0.05

$$V_{final} = \text{clamp}(0.8 \times 0.75 + \text{rand}(-0.05, +0.05),\; 0,\; 1) = \text{clamp}(0.6 \pm 0.05,\; 0,\; 1)$$

Le volume résultant sera compris entre **0.55** et **0.65**.

### Pitch aléatoire

$$P_{final} = \text{rand}(P_{min},\; P_{max})$$

Si $P_{min} = P_{max}$, le pitch est fixe (pas de randomisation).

### Cooldown

Un SFX identifié par son Row Name peut être rejoué si :

$$T_{actuel} - T_{dernier} \geq C$$

Où :
- $T_{actuel}$ = temps du monde actuel (en secondes)
- $T_{dernier}$ = dernier temps de lecture enregistré pour cet identifiant
- $C$ = valeur **Cooldown** du FSFXData

> Le cooldown ne s'applique qu'aux SFX joués via **Play SFX By Handle** et **Play SFX By Handle At Location**, car seuls ces nodes disposent d'un identifiant logique (le Row Name).

---

## Exemples de scénarios courants

### 1. Son de clic de bouton dans un menu de Visual Novel

Jouer un son d'interface à chaque clic sur un choix de dialogue.

```mermaid
flowchart LR
    A[Event On Clicked] --> B[Get Sound Subsystem]
    B --> C["Play SFX 2D\nSFX Data: SFX_UIClick"]
```

Le FSFXData `SFX_UIClick` est une variable du Widget avec : Sound = `SW_Click`, Base Volume = 0.6, bIs2D = true, Cooldown = 0.

### 2. Réglage du volume dans le menu d'options

Un slider contrôle le volume SFX et la valeur est sauvegardée.

```mermaid
sequenceDiagram
    participant S as Slider Widget
    participant SS as Sound Subsystem

    S->>SS: Set SFX Volume(Slider Value)
    SS-->>S: On SFX Volume Changed(New Volume)
    S->>SS: Save SFX State
```

### 3. Lecture centralisée via Data Table pour un minigame

Configurer tous les SFX d'un minigame dans un Data Table et les jouer par handle.

```mermaid
flowchart LR
    A[Event BeginPlay] --> B[Get Sound Subsystem]
    B --> C["Set SFX Data Table\nData Table: DT_MinigameSFX"]

    D[Event Score Point] --> E[Get Sound Subsystem]
    E --> F["Play SFX By Handle\nSFX Handle: SFX_ScorePoint"]

    G[Event Game Over] --> H[Get Sound Subsystem]
    H --> I["Play SFX By Handle\nSFX Handle: SFX_GameOver"]
```

### 4. Son 3D spatialisé lors d'une transition de scène

Jouer un effet sonore positionnel quand un personnage entre dans une zone de transition.

```mermaid
flowchart LR
    A[Event Actor Begin Overlap] --> B[Get Sound Subsystem]
    B --> C["Play SFX At Location\nSFX Data: SFX_DoorOpen\nLocation: Door Location"]
```

Le FSFXData `SFX_DoorOpen` utilise : bIs2D = false, Attenuation Radius = 1500, Cooldown = 0.5 (pour éviter le spam si le joueur entre/sort rapidement de la zone).

### 5. Son de notification de nouveau chapitre avec cooldown

Éviter le spam sonore quand plusieurs notifications arrivent rapidement lors d'un changement de chapitre.

```mermaid
sequenceDiagram
    participant GM as Game Mode
    participant SS as Sound Subsystem
    participant DT as DT_VNSFX

    GM->>SS: Set SFX Data Table(DT_VNSFX)
    Note over GM: Chapitre chargé
    GM->>SS: Play SFX By Handle(SFX_ChapterStart)
    SS->>DT: Résolution du handle
    DT-->>SS: FSFXData (Cooldown: 2.0s)
    SS-->>GM: Son joué ✓
    Note over GM: 0.5s plus tard, autre notification
    GM->>SS: Play SFX By Handle(SFX_ChapterStart)
    SS--xGM: Cooldown actif, son ignoré
```

---

## Référence rapide des nodes

| Catégorie | Node | Type |
|---|---|---|
| **Sound \| SFX** | Play SFX 2D | Callable |
| **Sound \| SFX** | Play SFX At Location | Callable |
| **Sound \| SFX** | Play SFX By Handle | Callable |
| **Sound \| SFX** | Play SFX By Handle At Location | Callable |
| **Sound \| Volume** | Set SFX Volume | Callable |
| **Sound \| Volume** | Get SFX Volume | Pure |
| **Sound \| DataTable** | Set SFX Data Table | Callable |
| **Sound \| DataTable** | Get SFX Data From Handle | Callable |
| **Sound \| Save** | Save SFX State | Callable |
| **Sound \| Save** | Load SFX State | Callable |
| **Sound \| Events** | On SFX Volume Changed | Event (Delegate) |
