# Guide : Sound Subsystem (SFX)

## Sommaire

1. [Présentation](#présentation)
2. [Accéder au subsystem dans un Blueprint](#accéder-au-subsystem-dans-un-blueprint)
3. [Structures de données](#structures-de-données)
   - [FSFXData](#fsxdata)
   - [FSFXTableRow](#fsxtablerow)
   - [FSFXSaveState](#fsfxsavestate)
4. [Lecture de sons (Playback)](#lecture-de-sons-playback)
5. [Lecture par nom via DataTable](#lecture-par-nom-via-datatable)
6. [Contrôle du volume](#contrôle-du-volume)
7. [Requêtes d'état](#requêtes-détat)
8. [Sauvegarde et chargement](#sauvegarde-et-chargement)
9. [Événements (Delegates)](#événements-delegates)
10. [Exemples de scénarios courants](#exemples-de-scénarios-courants)
11. [Référence rapide des nodes](#référence-rapide-des-nodes)

---

## Présentation

Le **Sound Subsystem** est le service central de gestion des **effets sonores (SFX)** du projet. Il gère la lecture de sons en 2D (non spatialisés) et en 3D (spatialisés dans le monde), avec un système de volume maître, de cooldown anti-spam, et de randomisation du pitch/volume.

- **Type** : Game Instance Subsystem — il persiste entre les changements de niveaux et est détruit uniquement à la fermeture du jeu.
- **Cycle de vie** : Créé automatiquement au démarrage du jeu. Charge le volume sauvegardé à l'initialisation, sauvegarde automatiquement à la fermeture.

### Fonctionnalités principales

- Lecture de SFX en **2D** (UI, ambiance globale) ou en **3D** (spatialisés à une position dans le monde)
- Lecture par **nom** via un Data Table centralisé
- **Volume maître SFX** avec persistance automatique entre les sessions
- **Système de cooldown** par SFX pour éviter le spam sonore
- **Randomisation** du pitch et du volume pour un rendu naturel
- **Pool d'AudioComponents** pour les sons 3D (maximum 16 simultanés)

### Dépendances

- Un asset **Sound Wave**, **Sound Cue** ou **MetaSound Source** pour chaque SFX
- (Optionnel) Un **Data Table** de type `FSFXTableRow` pour utiliser la lecture par nom

---

## Accéder au subsystem dans un Blueprint

1. Ouvrez l'Event Graph du Blueprint souhaité.
2. Faites un clic droit et cherchez le node **Get Sound Subsystem**.
3. Ce node retourne la référence unique au Sound Subsystem. Stockez-la dans une variable si vous l'utilisez souvent.

> Le Sound Subsystem est un **Game Instance Subsystem** : il n'existe qu'en une seule instance et est accessible depuis n'importe quel Blueprint, dans n'importe quel niveau.

---

## Structures de données

### FSFXData

Structure de configuration d'un effet sonore. Chaque SFX est décrit par une instance de cette structure.

| Champ | Type | Description | Valeur par défaut |
|---|---|---|---|
| **Sound** | Sound Base (référence) | L'asset sonore à jouer (Sound Wave, Sound Cue ou MetaSound Source) | `None` |
| **SFX Name** | Name | Identifiant unique du SFX (utilisé pour le cooldown et le Data Table) | `None` |
| **Base Volume** | Float (0.0 – 1.0) | Volume de base du SFX avant application du volume maître | `1.0` |
| **Pitch Min** | Float (0.1 – 3.0) | Pitch minimum pour la randomisation (1.0 = pitch normal) | `1.0` |
| **Pitch Max** | Float (0.1 – 3.0) | Pitch maximum pour la randomisation (1.0 = pitch normal) | `1.0` |
| **Volume Variation** | Float (0.0 – 0.5) | Variation aléatoire du volume appliquée à chaque lecture (± cette valeur) | `0.0` |
| **Cooldown** | Float (≥ 0.0) | Temps minimum en secondes entre deux lectures de ce SFX (0 = pas de cooldown) | `0.0` |
| **bIs2D** | Boolean | Si vrai, le SFX est joué en 2D (non spatialisé) par défaut | `true` |
| **Attenuation Radius** | Float (≥ 0.0) | Rayon d'atténuation pour les sons 3D, en unités Unreal. Modifiable uniquement si `bIs2D` est faux. | `1000.0` |

**Créer un FSFXData dans un Blueprint** :
- **Inline** : Utilisez le pin de type FSFXData directement sur le node de lecture et remplissez chaque champ via les sous-pins.
- **Variable** : Créez une variable de type `SFX Data` dans votre Blueprint et configurez ses valeurs par défaut dans le panneau Details.
- **Data Table** : Créez un Data Table de type `FSFXTableRow` dans le Content Browser (voir section suivante).

> Un **FSFXData** est considéré **invalide** si le champ **Sound** est vide (`None`). Tout appel de lecture avec un SFXData invalide sera ignoré silencieusement.

### FSFXTableRow

Structure de ligne pour un Data Table de SFX. Le **Row Name** du Data Table sert d'identifiant pour les fonctions `PlaySFXByName` et `PlaySFXByNameAtLocation`.

| Champ | Type | Description | Valeur par défaut |
|---|---|---|---|
| **SFX Data** | FSFXData | Configuration complète du SFX (voir tableau ci-dessus) | (valeurs par défaut de FSFXData) |

**Créer un Data Table de SFX** :
1. Dans le Content Browser, clic droit → **Miscellaneous** → **Data Table**.
2. Sélectionnez **SFX Table Row** comme Row Structure.
3. Ajoutez des lignes en nommant chaque Row Name de façon descriptive (ex : `SFX_ButtonClick`, `SFX_DoorOpen`, `SFX_Footstep`).
4. Remplissez les champs de la structure FSFXData pour chaque ligne.

### FSFXSaveState

Structure interne de sauvegarde pour le volume SFX. Rarement manipulée directement dans les Blueprints.

| Champ | Type | Description | Valeur par défaut |
|---|---|---|---|
| **Master SFX Volume** | Float (0.0 – 1.0) | Volume maître SFX sauvegardé | `1.0` |

---

## Lecture de sons (Playback)

### Play SFX 2D

Joue un effet sonore en **2D** (non spatialisé). Le son est entendu partout, sans atténuation par la distance. Idéal pour les sons d'interface, les transitions et les ambiances globales.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Data** | FSFXData | Configuration du SFX à jouer |

**Utilisation typique** :

```
Event (ex: Button Click)
    → Get Sound Subsystem
    → Play SFX 2D
        SFX Data: (variable ou inline)
```

**Comportement et cas limites** :
- Si **Sound** est `None` dans le SFXData, le node est ignoré (un warning apparaît dans le log).
- Si le **cooldown** n'est pas écoulé, le son n'est pas joué (aucune erreur).
- Le volume final est calculé selon la formule ci-dessous.

### Play SFX At Location

Joue un effet sonore en **3D**, spatialisé à une position dans le monde. Utilise un AudioComponent du pool interne.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Data** | FSFXData | Configuration du SFX à jouer |
| **Location** | Vector | Position dans le monde où le son sera émis |

**Utilisation typique** :

```
Event (ex: Hit Impact)
    → Get Sound Subsystem
    → Play SFX At Location
        SFX Data: (variable ou inline)
        Location: Get Actor Location
```

**Comportement et cas limites** :
- Utilise un **AudioComponent du pool** (max 16 simultanés). Si le pool est plein et qu'aucun composant n'est disponible, le son n'est **pas joué** et un warning apparaît dans le log.
- Le AudioComponent est configuré avec spatialisation activée (`bAllowSpatialization = true`).
- Après un changement de niveau, les composants du pool enregistrés dans l'ancien monde sont recyclés automatiquement.

### Formules de calcul

**Volume final** :

$$V_{final} = \text{clamp}\Big(V_{base} \times V_{master} + \text{rand}(-\Delta V,\; +\Delta V),\; 0,\; 1\Big)$$

Où :
- $V_{base}$ = `BaseVolume` du FSFXData
- $V_{master}$ = `MasterSFXVolume` (volume maître global)
- $\Delta V$ = `VolumeVariation` du FSFXData

**Pitch** :

$$P = \text{rand}(P_{min},\; P_{max})$$

Si $P_{min} = P_{max}$, le pitch est fixe (pas de randomisation).

---

## Lecture par nom via DataTable

Ces nodes permettent de jouer un SFX en le référençant par son **nom de ligne** dans un Data Table, sans avoir à passer la structure FSFXData manuellement.

> Avant d'utiliser ces nodes, assignez un Data Table via **Set SFX Data Table** (voir ci-dessous).

### Set SFX Data Table

Assigne un Data Table contenant des lignes `FSFXTableRow`. Active les fonctions de lecture par nom.

| Paramètre | Type | Description |
|---|---|---|
| **Data Table** | Data Table (référence) | Le Data Table d'assets SFX. Passer `None` pour le désassigner. |

**Utilisation typique** :

```
Event BeginPlay
    → Get Sound Subsystem
    → Set SFX Data Table
        Data Table: DT_SFX (référence depuis le Content Browser)
```

> Appelez ce node au **BeginPlay** de votre niveau ou dans le GameMode. Sans Data Table assigné, les nodes `Play SFX By Name` et `Play SFX By Name At Location` ne fonctionneront pas.

### Get SFX Data

Récupère la configuration FSFXData d'un SFX depuis le Data Table assigné, sans le jouer. Utile pour inspecter ou modifier les données avant lecture.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Name** | Name | Nom de la ligne dans le Data Table |
| **Out Data** | FSFXData (sortie) | Structure FSFXData récupérée |
| **Return Value** | Boolean | `true` si le SFX a été trouvé |

**Comportement** :
- Si aucun Data Table n'est assigné, retourne `false` et log un warning.
- Si le champ `SFXName` dans le FSFXData du Data Table est vide (`None`), il est automatiquement rempli avec le nom de la ligne.

### Play SFX By Name

Joue un SFX en le cherchant par nom dans le Data Table.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Name** | Name | Nom de la ligne dans le Data Table |
| **Location** | Vector | Position dans le monde pour les sons 3D (ignoré en 2D) — défaut : `(0, 0, 0)` |
| **bIs2D** | Boolean *(avancé)* | Si `true`, force la lecture en 2D quel que soit le réglage du Data Table — défaut : `true` |

> Le pin **bIs2D** est masqué par défaut (marqué AdvancedDisplay). Cliquez sur la flèche en bas du node pour le révéler.

**Comportement** :
- Si le SFX n'est pas trouvé dans le Data Table, un warning est loggé et rien n'est joué.
- Si `bIs2D` est `true`, appelle **Play SFX 2D** en interne.
- Si `bIs2D` est `false`, appelle **Play SFX At Location** avec la `Location` fournie.

### Play SFX By Name At Location

Joue un SFX par nom, **toujours en 3D** à la position donnée. Raccourci de commodité pour les sons spatialisés.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Name** | Name | Nom de la ligne dans le Data Table |
| **Location** | Vector | Position dans le monde où le son sera émis |

**Comportement** :
- Équivalent à appeler `Play SFX By Name` avec `bIs2D = false`.
- Si le SFX n'est pas trouvé, un warning est loggé.

---

## Contrôle du volume

### Set SFX Volume

Définit le **volume maître SFX**. Tous les sons joués après cet appel utiliseront ce nouveau volume dans le calcul du volume final.

| Paramètre | Type | Description |
|---|---|---|
| **Volume** | Float | Nouveau niveau de volume (automatiquement clampé entre 0.0 et 1.0) |

**Comportement** :
- La valeur est clampée : passer `1.5` donnera `1.0`, passer `-0.3` donnera `0.0`.
- Déclenche l'événement **On SFX Volume Changed** avec la nouvelle valeur clampée.
- **Ne sauvegarde pas automatiquement.** Appelez **Save SFX State** après pour persister le changement.

> Pour un slider de volume dans un menu d'options, bindez la valeur du slider à **Set SFX Volume**, puis appelez **Save SFX State** quand le joueur valide ou quitte le menu.

---

## Requêtes d'état

| Node | Type de retour | Description |
|---|---|---|
| **Get SFX Volume** | Float (0.0 – 1.0) | Retourne le volume maître SFX actuel. Node **Pure** : peut être connecté directement à un pin sans fil d'exécution. |

---

## Sauvegarde et chargement

Le Sound Subsystem sauvegarde et charge l'état du volume SFX dans un **slot de sauvegarde dédié** nommé `SFXSettings`, séparé de la sauvegarde principale du jeu.

### Ce qui est sauvegardé automatiquement

- **À l'initialisation** : le volume est chargé automatiquement depuis le slot `SFXSettings` (s'il existe).
- **À la fermeture** (Deinitialize) : le volume est sauvegardé automatiquement.

### Nodes de sauvegarde/chargement manuels

#### Save SFX State

Sauvegarde le volume maître SFX actuel sur le disque. Appelez ce node quand le joueur modifie le volume dans les options.

*(Pas de paramètres)*

#### Load SFX State

Charge le volume maître SFX depuis le disque. Si aucune sauvegarde n'existe, le volume reste à sa valeur par défaut (1.0).

*(Pas de paramètres)*

> La sauvegarde est automatique à l'initialisation et à la fermeture. Les nodes manuels servent pour les cas où l'on veut forcer une sauvegarde intermédiaire (ex : après modification dans un menu d'options) ou recharger les préférences utilisateur.

---

## Événements (Delegates)

### Comment se binder à un événement

1. Récupérez la référence au Sound Subsystem via **Get Sound Subsystem**.
2. Tirez un fil depuis la référence et cherchez **Assign On SFX Volume Changed** (ou **Bind Event to On SFX Volume Changed**).
3. Connectez un Custom Event au pin du delegate.

### Tableau des événements

| Événement | Quand il se déclenche | Paramètre(s) |
|---|---|---|
| **On SFX Volume Changed** | À chaque appel de **Set SFX Volume** | `New Volume` (Float) : la nouvelle valeur du volume maître SFX (0.0 – 1.0) |

**Exemple d'utilisation** : Mettre à jour un slider ou un pourcentage affiché dans un widget d'options audio.

```mermaid
sequenceDiagram
    participant Slider as Widget Options
    participant SS as Sound Subsystem

    Slider->>SS: Set SFX Volume(0.7)
    SS-->>Slider: On SFX Volume Changed(0.7)
    Note over Slider: Met à jour l'affichage du slider
```

---

## Exemples de scénarios courants

### Scénario 1 : Configurer le Data Table au démarrage du chapitre

Le GameMode du chapitre assigne le Data Table de SFX au BeginPlay, rendant tous les sons accessibles par nom.

```mermaid
flowchart LR
    A[Event BeginPlay<br/>GameMode du chapitre] --> B[Get Sound Subsystem]
    B --> C["Set SFX Data Table<br/>Data Table: DT_ChapterSFX"]
```

### Scénario 2 : Jouer un son d'interface lors d'un clic sur un choix de dialogue

Un widget de dialogue joue un SFX 2D quand le joueur sélectionne une réponse.

```mermaid
flowchart LR
    A["Event On Choice Clicked"] --> B[Get Sound Subsystem]
    B --> C["Play SFX By Name<br/>SFX Name: SFX_DialogueChoice<br/>bIs2D: true"]
```

### Scénario 3 : Jouer un son 3D sur un événement de carte isométrique

Un élément interactif sur la carte joue un son à sa position quand le joueur interagit.

```mermaid
sequenceDiagram
    participant P as Joueur
    participant E as VN Map Event
    participant SS as Sound Subsystem

    P->>E: Interaction
    E->>E: Get Actor Location
    E->>SS: Play SFX By Name At Location("SFX_Interact", Location)
    SS->>SS: Data Table lookup → FSFXData
    SS->>SS: Pool → AudioComponent
    Note over SS: Son 3D spatialisé à la position de l'événement
```

### Scénario 4 : Menu d'options audio avec slider de volume SFX

Un widget de menu permet au joueur de régler le volume SFX avec un slider et sauvegarde la préférence.

```mermaid
sequenceDiagram
    participant W as Widget Options
    participant SS as Sound Subsystem

    Note over W: Le joueur déplace le slider
    W->>SS: Set SFX Volume(SliderValue)
    SS-->>W: On SFX Volume Changed(SliderValue)
    W->>W: Affiche le % de volume

    Note over W: Le joueur clique "Appliquer"
    W->>SS: Save SFX State()
    Note over SS: Volume sauvegardé sur disque
```

### Scénario 5 : Son de victoire dans un minigame

Le manager d'un minigame joue un SFX de victoire (2D) quand le joueur gagne. Le cooldown empêche de rejouer le son si l'événement est déclenché plusieurs fois.

```mermaid
flowchart LR
    A["Event On Minigame Won"] --> B[Get Sound Subsystem]
    B --> C["Play SFX 2D"]
    C --> D["FSFXData :<br/>Sound: SW_Victory<br/>Base Volume: 0.8<br/>Cooldown: 2.0"]
    D --> E{Cooldown écoulé ?}
    E -->|Oui| F[Son joué ✓]
    E -->|Non| G[Son ignoré]
```

---

## Référence rapide des nodes

| Catégorie | Node | Type |
|---|---|---|
| **Sound \| SFX** | Play SFX 2D | Callable |
| **Sound \| SFX** | Play SFX At Location | Callable |
| **Sound \| SFX** | Play SFX By Name | Callable |
| **Sound \| SFX** | Play SFX By Name At Location | Callable |
| **Sound \| Volume** | Set SFX Volume | Callable |
| **Sound \| Volume** | Get SFX Volume | Pure |
| **Sound \| DataTable** | Set SFX Data Table | Callable |
| **Sound \| DataTable** | Get SFX Data | Callable |
| **Sound \| Save** | Save SFX State | Callable |
| **Sound \| Save** | Load SFX State | Callable |
| **Sound \| Events** | On SFX Volume Changed | Event (Delegate) |