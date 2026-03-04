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
   - [Play SFX By Name](#play-sfx-by-name)
   - [Play SFX By Name At Location](#play-sfx-by-name-at-location)
5. [Lecture par nom via DataTable](#lecture-par-nom-via-datatable)
   - [Set SFX Data Table](#set-sfx-data-table)
   - [Get SFX Data](#get-sfx-data)
6. [Contrôle du volume](#contrôle-du-volume)
   - [Set SFX Volume](#set-sfx-volume)
   - [Get SFX Volume](#get-sfx-volume)
7. [Sauvegarde et chargement](#sauvegarde-et-chargement)
   - [Save SFX State](#save-sfx-state)
   - [Load SFX State](#load-sfx-state)
8. [Requêtes d'état](#requêtes-détat)
9. [Événements (Delegates)](#événements-delegates)
10. [Formules de calcul](#formules-de-calcul)
11. [Exemples de scénarios courants](#exemples-de-scénarios-courants)
12. [Référence rapide des nodes](#référence-rapide-des-nodes)

---

## Présentation

Le **Sound Subsystem** gère la lecture des effets sonores (SFX) du jeu. Il s'agit d'un **GameInstance Subsystem** : il est créé automatiquement au démarrage du jeu et **persiste entre les changements de niveaux** jusqu'à la fermeture de l'application.

Fonctionnalités principales :

- **Lecture 2D** (non spatialisée, entendue partout) et **lecture 3D** (spatialisée à une position dans le monde)
- **Lecture par nom** via un DataTable centralisé
- **Volume master SFX** avec persistance automatique (sauvegarde/chargement)
- **Système de cooldown** pour empêcher le spam de sons identiques
- **Randomisation** du pitch et du volume pour un rendu naturel
- **Pool d'AudioComponent** pour la lecture 3D (maximum 16 composants simultanés)

Assets et dépendances à connaître :

- **Sound Wave** / **Sound Cue** / **MetaSound Source** : les assets sonores compatibles
- **Sound Attenuation** : asset optionnel pour contrôler finement la spatialisation 3D
- **Data Table** (basé sur la structure **FSFXTableRow**) : pour la gestion centralisée des SFX

> **Note** : Le subsystem charge automatiquement le volume SFX sauvegardé à l'initialisation et le sauvegarde à la destruction. Aucune action manuelle n'est nécessaire pour la persistance de base.

---

## Accéder au subsystem dans un Blueprint

1. Dans l'Event Graph, faites un clic droit et cherchez le node **Get Game Instance**.
2. Tirez un fil depuis la sortie et cherchez **Get Sound Subsystem** (ou tapez "Sound Subsystem").
3. Le résultat est une référence unique vers le Sound Subsystem, utilisable partout.

```
Event BeginPlay
    → Get Game Instance
    → Get Sound Subsystem
    → (stocker en variable ou chaîner directement)
```

> **Conseil** : Stockez la référence dans une variable locale si vous l'utilisez plusieurs fois dans le même graph. Le subsystem étant un singleton lié au Game Instance, la référence reste valide tant que le jeu tourne.

---

## Structures de données

### FSFXData

Structure principale décrivant la configuration d'un effet sonore. Utilisée comme paramètre d'entrée pour les nodes de lecture.

| Champ | Type | Description | Valeur par défaut |
|---|---|---|---|
| **Sound** | Sound Base (référence) | L'asset sonore à jouer (Sound Wave, Sound Cue ou MetaSound Source) | `None` |
| **SFX Name** | Name | Identifiant unique du SFX (utilisé pour le cooldown et le DataTable) | `None` |
| **Base Volume** | Float (0.0 – 1.0) | Volume de base du SFX avant application du master volume | `1.0` |
| **Pitch Min** | Float (0.1 – 3.0) | Pitch minimum pour la randomisation (1.0 = pitch normal) | `1.0` |
| **Pitch Max** | Float (0.1 – 3.0) | Pitch maximum pour la randomisation (1.0 = pitch normal) | `1.0` |
| **Volume Variation** | Float (0.0 – 0.5) | Variation aléatoire du volume appliquée à chaque lecture (± cette valeur) | `0.0` |
| **Cooldown** | Float (≥ 0.0) | Temps minimum en secondes entre deux lectures de ce SFX (0 = pas de cooldown) | `0.0` |
| **bIs2D** | Boolean | Si coché, le SFX est lu en 2D par défaut (non spatialisé) | `true` |
| **Attenuation Radius** | Float (≥ 0.0) | Rayon d'atténuation de secours pour les sons 3D, en Unreal Units (utilisé uniquement si aucun asset Attenuation n'est assigné) | `1000.0` |
| **Attenuation Settings** | Sound Attenuation (référence) | Asset Sound Attenuation optionnel pour un contrôle fin de la spatialisation 3D (distance, absorption, occlusion, etc.). Quand défini, remplace l'Attenuation Radius | `None` |

> **Important** : Un FSFXData est considéré comme **valide** uniquement si le champ **Sound** est renseigné. Tous les nodes de lecture refusent silencieusement une donnée invalide.

> **Astuce** : Pour un son sans variation de pitch, laissez **Pitch Min** et **Pitch Max** à la même valeur (par défaut 1.0). Pour un son de pas naturel, essayez Pitch Min = 0.9, Pitch Max = 1.1.

Pour créer un FSFXData dans un Blueprint :

- **Inline** : Développez le pin struct directement sur le node de lecture
- **Variable** : Créez une variable de type FSFXData dans votre Blueprint et remplissez-la dans les Details
- **Data Table** : Préférez un DataTable pour une gestion centralisée (voir section [Lecture par nom via DataTable](#lecture-par-nom-via-datatable))

### FSFXTableRow

Structure de ligne de DataTable pour la configuration SFX. Permet de définir tous les SFX du jeu dans un seul DataTable.

| Champ | Type | Description | Valeur par défaut |
|---|---|---|---|
| **SFX Data** | FSFXData | Configuration complète du SFX (voir tableau ci-dessus) | (valeurs par défaut de FSFXData) |

Le **Row Name** du DataTable sert d'identifiant pour les appels à **Play SFX By Name** et **Play SFX By Name At Location**.

> **Convention de nommage recommandée** : Utilisez des noms courts et descriptifs en snake_case pour les Row Names : `sfx_click`, `sfx_footstep`, `sfx_door_open`, `sfx_coin_pickup`.

### FSFXSaveState

Structure interne utilisée pour la persistance du volume SFX entre les sessions.

| Champ | Type | Description | Valeur par défaut |
|---|---|---|---|
| **Master SFX Volume** | Float (0.0 – 1.0) | Niveau du volume master SFX sauvegardé | `1.0` |

> Cette structure est gérée automatiquement par le subsystem. Il n'est pas nécessaire de la manipuler directement en Blueprint.

---

## Lecture de SFX (Playback)

### Play SFX 2D

Joue un effet sonore en **2D** (non spatialisé, entendu partout au même volume).

| Paramètre | Type | Description |
|---|---|---|
| **SFX Data** | FSFXData | Configuration du SFX à jouer |

```
Event (ex: On Clicked)
    → Get Sound Subsystem
    → Play SFX 2D
        SFX Data: (struct FSFXData remplie)
```

**Comportement :**

- Vérifie que le FSFXData est valide (Sound non nul)
- Vérifie le cooldown : si le même SFX a été joué trop récemment, la lecture est ignorée silencieusement
- Applique la randomisation de volume et de pitch
- Joue le son via `PlaySound2D` (fire-and-forget, aucun AudioComponent n'est utilisé)

> **Cas limite** : Si le SFXData n'a pas de SFXName défini, le cooldown est désactivé (le son peut être joué sans restriction de fréquence).

### Play SFX At Location

Joue un effet sonore en **3D** à une position précise dans le monde (spatialisé).

| Paramètre | Type | Description |
|---|---|---|
| **SFX Data** | FSFXData | Configuration du SFX à jouer |
| **Location** | Vector | Position dans le monde où le son est émis |

```
Event (ex: On Hit)
    → Get Sound Subsystem
    → Play SFX At Location
        SFX Data: (struct FSFXData remplie)
        Location: (position de l'impact)
```

**Comportement :**

- Mêmes vérifications que Play SFX 2D (validité, cooldown)
- Acquiert un AudioComponent depuis le **pool** (maximum 16 simultanés)
- Configure la spatialisation :
  - Si un **Attenuation Settings** est défini dans le FSFXData → utilise cet asset (contrôle complet)
  - Sinon → génère une atténuation basique à partir de **Attenuation Radius**
- Joue le son à la position indiquée

> **Cas limite** : Si le pool de 16 AudioComponents est plein et qu'aucun n'est disponible, le son est **ignoré** et un warning apparaît dans le log (catégorie `LogSound`).

### Play SFX By Name

Joue un SFX en recherchant sa configuration dans le DataTable assigné. Utilise le flag **bIs2D** de l'entrée DataTable pour déterminer le mode de lecture (2D ou 3D).

| Paramètre | Type | Description |
|---|---|---|
| **SFX Name** | Name | Nom de la ligne dans le DataTable |
| **Location** | Vector | Position pour les sons 3D (ignorée si le SFX est 2D). Défaut : (0, 0, 0) |

```
Event (ex: On Interact)
    → Get Sound Subsystem
    → Play SFX By Name
        SFX Name: "sfx_door_open"
        Location: (laisser par défaut si 2D)
```

**Comportement :**

- Recherche le Row Name dans le DataTable assigné
- Si le SFX est marqué **bIs2D = true** → appelle Play SFX 2D en interne
- Si le SFX est marqué **bIs2D = false** → appelle Play SFX At Location avec le paramètre Location
- Si le nom n'est pas trouvé → warning dans le log, aucun son joué

> **Attention** : Un DataTable doit être assigné au préalable via **Set SFX Data Table**, sinon tous les appels par nom échoueront.

### Play SFX By Name At Location

Variante de Play SFX By Name qui force la lecture en **3D** à une position donnée, peu importe le flag bIs2D du DataTable.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Name** | Name | Nom de la ligne dans le DataTable |
| **Location** | Vector | Position dans le monde où le son est émis |

```
Event (ex: Projectile Impact)
    → Get Sound Subsystem
    → Play SFX By Name At Location
        SFX Name: "sfx_explosion"
        Location: (position de l'impact)
```

**Comportement :**

- Recherche le SFX dans le DataTable
- Appelle **toujours** Play SFX At Location, même si bIs2D est coché dans le DataTable
- Utile pour les cas où un son normalement 2D doit exceptionnellement être spatialisé

---

## Lecture par nom via DataTable

Le Sound Subsystem supporte un **DataTable centralisé** pour gérer tous les SFX du jeu. Cela évite de configurer des FSFXData manuellement dans chaque Blueprint.

### Set SFX Data Table

Assigne un DataTable au subsystem pour activer la lecture par nom.

| Paramètre | Type | Description |
|---|---|---|
| **Data Table** | Data Table (référence) | DataTable contenant des lignes FSFXTableRow |

```
Event BeginPlay (dans le GameMode ou un Actor persistant)
    → Get Sound Subsystem
    → Set SFX Data Table
        Data Table: DT_SFX (référence vers votre DataTable)
```

**Comportement :**

- Remplace le DataTable précédemment assigné
- Passer `None` efface le DataTable (les appels par nom échoueront)
- Log le nombre de lignes chargées

> **Conseil** : Assignez le DataTable le plus tôt possible, idéalement dans le BeginPlay du GameMode ou du Level Blueprint persistant. Un seul DataTable est actif à la fois.

**Créer le DataTable :**

1. Dans le Content Browser, clic droit → **Miscellaneous** → **Data Table**
2. Choisissez **FSFXTableRow** comme Row Structure
3. Ajoutez des lignes avec des noms significatifs (ex : `sfx_click`, `sfx_footstep`)
4. Remplissez le champ SFX Data de chaque ligne

### Get SFX Data

Récupère les données SFX depuis le DataTable sans jouer le son. Utile pour inspecter ou modifier la configuration avant la lecture.

| Paramètre | Type | Description |
|---|---|---|
| **SFX Name** | Name | Nom de la ligne dans le DataTable |
| **Out Data** | FSFXData (sortie) | Données SFX récupérées |
| **Return Value** | Boolean | `true` si le SFX a été trouvé |

```
Get Sound Subsystem
    → Get SFX Data
        SFX Name: "sfx_footstep"
    → Branch (Return Value)
        True → modifier Out Data → Play SFX 2D
        False → (SFX non trouvé, gérer l'erreur)
```

**Comportement :**

- Si le DataTable n'est pas assigné → retourne `false` avec un warning
- Si le Row Name n'existe pas → retourne `false`
- Si le SFXName dans le FSFXData est vide, il est automatiquement rempli avec le Row Name

---

## Contrôle du volume

### Set SFX Volume

Définit le volume master des SFX. Affecte tous les sons joués après l'appel.

| Paramètre | Type | Description |
|---|---|---|
| **Volume** | Float | Nouveau niveau de volume (0.0 à 1.0) |

```
Event On Slider Changed (menu Options)
    → Get Sound Subsystem
    → Set SFX Volume
        Volume: (valeur du slider)
```

**Comportement :**

- La valeur est automatiquement clampée entre 0.0 et 1.0
- Déclenche l'événement **On SFX Volume Changed** avec la nouvelle valeur
- N'affecte **pas** les sons déjà en cours de lecture
- Le volume est automatiquement sauvegardé à la fermeture du jeu (voir [Sauvegarde et chargement](#sauvegarde-et-chargement))

### Get SFX Volume

Retourne le volume master SFX actuel. Node **Pure** (pas de pin d'exécution).

| Retour | Type | Description |
|---|---|---|
| **Return Value** | Float | Volume actuel (0.0 à 1.0) |

```
Get Sound Subsystem → Get SFX Volume → (utiliser pour initialiser un slider, afficher un pourcentage, etc.)
```

---

## Sauvegarde et chargement

Le Sound Subsystem gère la persistance du volume SFX dans un slot de sauvegarde dédié (`SFXSettings`), **séparé** de la sauvegarde principale du jeu.

**Comportement automatique :**

- **À l'initialisation** du subsystem → `Load SFX State` est appelé automatiquement (restaure le volume sauvegardé)
- **À la destruction** du subsystem (fermeture du jeu) → `Save SFX State` est appelé automatiquement

Dans la majorité des cas, aucune intervention manuelle n'est nécessaire.

### Save SFX State

Force la sauvegarde immédiate de l'état SFX (volume master) sur le disque.

| Paramètre | Type | Description |
|---|---|---|
| *(aucun)* | — | — |

```
Event On Options Confirmed
    → Get Sound Subsystem
    → Save SFX State
```

> **Quand l'utiliser** : Appelez ce node manuellement après un changement de volume dans un menu d'options pour garantir la sauvegarde immédiate, même si le joueur force la fermeture du jeu ensuite.

### Load SFX State

Force le chargement de l'état SFX depuis le disque. Écrase la valeur actuelle du volume master.

| Paramètre | Type | Description |
|---|---|---|
| *(aucun)* | — | — |

```
Event On Options Reset
    → Get Sound Subsystem
    → Load SFX State
```

**Comportement :**

- Si aucune sauvegarde n'existe → conserve les valeurs par défaut (volume = 1.0)
- Si la sauvegarde est corrompue → warning dans le log, conserve les valeurs actuelles

---

## Requêtes d'état

| Node | Retour | Description |
|---|---|---|
| **Get SFX Volume** | Float (0.0 – 1.0) | Volume master SFX actuel |
| **Get SFX Data** | Boolean + FSFXData | Récupère un SFX depuis le DataTable par nom |

> Les deux nodes sont utilisables comme Pure nodes (pas de pin d'exécution pour Get SFX Volume, pin d'exécution requis pour Get SFX Data car il a un paramètre de sortie par référence).

---

## Événements (Delegates)

Le Sound Subsystem expose un événement bindable dans les Blueprints.

**Pour se bind à un événement :**

1. Obtenez la référence au Sound Subsystem
2. Tirez un fil et cherchez **Assign On SFX Volume Changed** (ou **Bind Event to On SFX Volume Changed**)
3. Créez un Custom Event connecté au pin Event

| Événement | Quand il se déclenche | Paramètre(s) |
|---|---|---|
| **On SFX Volume Changed** | À chaque appel de **Set SFX Volume** | **New Volume** (Float) : nouvelle valeur du volume master SFX (0.0 – 1.0) |

```mermaid
sequenceDiagram
    participant W as Widget Options
    participant S as Sound Subsystem
    participant H as HUD / Autre Widget

    W->>S: Set SFX Volume(0.5)
    S-->>W: On SFX Volume Changed(0.5)
    S-->>H: On SFX Volume Changed(0.5)

    Note over H: Met à jour l'affichage<br/>du pourcentage de volume
```

> **Cas d'usage typique** : Un widget de menu Options modifie le volume via un slider, et d'autres widgets (HUD, indicateur de volume) réagissent au changement via cet événement.

---

## Formules de calcul

### Volume final

Le volume final d'un SFX est calculé comme suit :

$$V_{final} = \text{clamp}\left( V_{base} \times V_{master} + \text{rand}(-\Delta V,\; +\Delta V),\; 0,\; 1 \right)$$

Où :

- $V_{base}$ = **Base Volume** du FSFXData
- $V_{master}$ = **Master SFX Volume** du subsystem
- $\Delta V$ = **Volume Variation** du FSFXData

**Exemple** : Avec Base Volume = 0.8, Master SFX Volume = 0.75, Volume Variation = 0.05 :

$$V_{final} = \text{clamp}(0.8 \times 0.75 + \text{rand}(-0.05, +0.05),\; 0,\; 1) = \text{clamp}(0.6 \pm 0.05,\; 0,\; 1)$$

Le volume final sera compris entre **0.55** et **0.65**.

### Pitch randomisé

$$P_{final} = \text{rand}(P_{min},\; P_{max})$$

Si $P_{min} = P_{max}$, aucune randomisation n'est appliquée et le pitch est constant.

### Cooldown

Un SFX peut être rejoué si :

$$T_{actuel} - T_{dernier} \geq C$$

Où :

- $T_{actuel}$ = temps actuel du monde (en secondes)
- $T_{dernier}$ = timestamp de la dernière lecture de ce SFX
- $C$ = **Cooldown** du FSFXData

Si $C = 0$ ou si le SFXName n'est pas défini, le cooldown est désactivé.

---

## Exemples de scénarios courants

### 1. Menu principal : clic sur un bouton

Son 2D simple sans spatialisation, déclenché au clic.

```mermaid
flowchart LR
    A[Event On Clicked] --> B[Get Sound Subsystem]
    B --> C["Play SFX By Name\nSFX Name: sfx_click"]
```

> Pré-requis : le DataTable est assigné au lancement du jeu. Le SFX `sfx_click` est configuré comme 2D dans le DataTable.

### 2. Chapitre : pas du personnage avec variation

Son 3D spatialisé à la position du personnage avec randomisation de pitch pour un rendu naturel.

```mermaid
flowchart LR
    A[Event On Footstep\nAnimation Notify] --> B[Get Sound Subsystem]
    B --> C["Play SFX By Name At Location\nSFX Name: sfx_footstep\nLocation: Actor Location"]
```

Configuration DataTable recommandée pour `sfx_footstep` :

| Champ | Valeur |
|---|---|
| Sound | SW_Footstep |
| Base Volume | 0.7 |
| Pitch Min | 0.9 |
| Pitch Max | 1.1 |
| Cooldown | 0.15 |
| bIs2D | false |
| Attenuation Radius | 800.0 |

### 3. Menu Options : slider de volume SFX avec prévisualisation

Contrôle du volume via un slider avec prévisualisation sonore et sauvegarde.

```mermaid
sequenceDiagram
    participant Slider as Slider Widget
    participant S as Sound Subsystem

    Slider->>S: Set SFX Volume(slider value)
    S-->>Slider: On SFX Volume Changed(new value)
    Slider->>S: Play SFX By Name("sfx_click")
    Note over Slider: Le joueur entend le son<br/>au nouveau volume
    Slider->>S: Save SFX State()
    Note over S: Volume persisté sur disque
```

### 4. Minigame : impact avec cooldown anti-spam

Dans un minigame comme FrameBreaker, un son d'impact est joué à chaque collision mais limité par un cooldown.

```mermaid
flowchart LR
    A[Event On Hit\nBall ↔ Brick] --> B[Get Sound Subsystem]
    B --> C["Play SFX At Location\nSFX Data: Impact Config\nLocation: Hit Location"]
    C --> D{Cooldown écoulé ?}
    D -- Oui --> E[Son joué]
    D -- Non --> F[Son ignoré]
```

> Le système de cooldown est **automatique** : il suffit de définir un Cooldown > 0 dans le FSFXData. Pas besoin de gérer manuellement un timer.

Configuration FSFXData recommandée pour l'impact :

| Champ | Valeur |
|---|---|
| Sound | SW_Impact |
| Base Volume | 0.6 |
| Pitch Min | 0.8 |
| Pitch Max | 1.2 |
| Volume Variation | 0.1 |
| Cooldown | 0.05 |
| bIs2D | false |
| Attenuation Radius | 500.0 |

### 5. Initialisation globale : assignation du DataTable au démarrage

Mise en place du système dès le lancement du jeu, dans le GameMode persistant.

```mermaid
flowchart LR
    A[Event BeginPlay\nBP_GamemodeGlobal] --> B[Get Sound Subsystem]
    B --> C["Set SFX Data Table\nData Table: DT_SFX"]
    C --> D[Système SFX prêt]
```

> **Conseil** : Placez cette initialisation dans le GameMode associé à `Map_Persistent` pour garantir que le DataTable est disponible dès le premier niveau.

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
