# Guide : Music Subsystem

## Sommaire

1. [Présentation](#présentation)
2. [Accéder au subsystem dans un Blueprint](#accéder-au-subsystem-dans-un-blueprint)
3. [Structures de données](#structures-de-données)
   - [FMusicTrackData](#fmusictrackdata)
   - [FMusicSaveState](#fmusicsavestate)
4. [Lecture de musique](#lecture-de-musique)
5. [Crossfade entre pistes](#crossfade-entre-pistes)
6. [Contrôle du volume](#contrôle-du-volume)
7. [Paramètres MetaSound](#paramètres-metasound)
8. [Requêtes d'état](#requêtes-détat)
9. [Sauvegarde et chargement](#sauvegarde-et-chargement)
10. [Événements (Delegates)](#événements-delegates)
11. [Exemples de scénarios courants](#exemples-de-scénarios-courants)
12. [Erreurs courantes et solutions](#erreurs-courantes-et-solutions)
13. [Référence rapide des nodes](#référence-rapide-des-nodes)

---

## Présentation

Le **Music Subsystem** est le système central de gestion de la musique de fond du projet. Il contrôle la lecture, le volume, les transitions entre pistes et la persistance de l'état audio entre les sessions de jeu.

- **Type** : GameInstance Subsystem — il persiste entre les changements de niveaux et n'est détruit qu'à la fermeture du jeu.
- **Cycle de vie** : Créé automatiquement au démarrage de la GameInstance. À l'initialisation, il charge les préférences audio sauvegardées (volume, paramètres). À la destruction, il sauvegarde automatiquement l'état courant.

**Fonctionnalités principales :**

- Lancer et arrêter une musique avec fondu (fade in / fade out)
- Crossfade fluide entre deux pistes
- Pause et reprise de la lecture
- Contrôle du volume maître
- Pilotage de paramètres MetaSound (intensité, transitions intro/boucle, etc.)
- Sauvegarde et restauration de l'état musical (volume, paramètres, piste en cours)
- Événements Blueprint pour réagir aux changements de piste, volume, fade et état de lecture

**Assets et dépendances :**

- **Sound Wave** : fichier audio simple (.wav importé)
- **Sound Cue** : graphe audio avec logique de lecture
- **MetaSound Source** : graphe MetaSound avec paramètres pilotables en temps réel
- Le système accepte n'importe lequel de ces trois types pour le champ Sound d'une piste

---

## Accéder au subsystem dans un Blueprint

1. Dans le Event Graph, ajoutez un node **Get Game Instance**.
2. Tirez un fil depuis la sortie et cherchez **Get Music Subsystem** (ou **Get Subsystem** puis sélectionnez *Music Subsystem*).
3. Le node retourne une référence unique au subsystem. Stockez-la dans une variable si vous l'utilisez souvent.

```
Event BeginPlay
    → Get Game Instance
    → Get Music Subsystem
        Return Value → (variable MusicSub)
```

> Le Music Subsystem est un **singleton** lié à la GameInstance. Tous les Blueprints accèdent à la même instance. Les changements faits depuis un Blueprint sont immédiatement visibles partout.

---

## Structures de données

### FMusicTrackData

Configuration d'une piste musicale. Utilisée comme entrée pour les nodes de lecture et de crossfade.

| Champ | Type | Description | Valeur par défaut |
|-------|------|-------------|-------------------|
| **Sound** | Sound Base (référence) | L'asset audio à jouer. Accepte un Sound Wave, Sound Cue ou MetaSound Source. | `None` |
| **Track Name** | Name | Identifiant unique de la piste. Sert de clé pour la sauvegarde et les logs. | `None` |
| **Base Volume** | Float (0.0 – 1.0) | Volume de base de cette piste, avant application du volume maître. | `1.0` |
| **bLoop** | Boolean | Si activé, la piste boucle indéfiniment. Pour les MetaSound, le paramètre `Looping` est aussi transmis au graphe. | `true` |

**Créer une FMusicTrackData dans un Blueprint :**

- **En ligne (Make)** : Utilisez le node **Make MusicTrackData**. Remplissez chaque pin directement.
- **En variable** : Créez une variable de type *Music Track Data* dans votre Blueprint et configurez-la dans les Details.
- **En Data Table** : Créez un Data Table avec la structure *MusicTrackData* dans le Content Browser pour gérer toutes vos pistes en un seul endroit.

> Le champ **Sound** est obligatoire. Si il est vide (`None`), le subsystem refuse la lecture et affiche un warning dans les logs.

---

### FMusicSaveState

État sauvegardable du système musical. Généré automatiquement par le subsystem et utilisable pour la restauration manuelle.

| Champ | Type | Description | Valeur par défaut |
|-------|------|-------------|-------------------|
| **Current Track Name** | Name | Nom de la piste qui jouait au moment de la sauvegarde. | `None` |
| **Master Volume** | Float (0.0 – 1.0) | Niveau du volume maître sauvegardé. | `1.0` |
| **Playback Time** | Float | Position de lecture en secondes (actuellement toujours `0.0` — reprise depuis le début). | `0.0` |
| **bWas Playing** | Boolean | Indique si la musique jouait au moment de la sauvegarde. | `false` |
| **Parameters** | Map (Name → Float) | Tous les paramètres MetaSound stockés (nom → valeur). | Vide |

> Le champ **Playback Time** est prévu pour une future fonctionnalité de reprise à la position exacte. Pour l'instant, la musique restaurée reprend toujours du début.

---

## Lecture de musique

### Play Music

Lance la lecture d'une piste musicale avec fondu d'entrée optionnel.

| Paramètre | Type | Description |
|-----------|------|-------------|
| **Track Data** | Music Track Data (struct) | Configuration complète de la piste à jouer. |
| **Fade In Duration** | Float | Durée du fondu d'entrée en secondes. `0` pour un démarrage immédiat. |

```
Event BeginPlay
    → Get Music Subsystem
    → Play Music
        Track Data: (Make MusicTrackData)
            Sound: SW_MainTheme
            Track Name: "MainTheme"
            Base Volume: 0.8
            bLoop: true
        Fade In Duration: 2.0
```

**Comportement :**

- Si une musique est déjà en lecture, elle est **stoppée immédiatement** (sans fondu) avant de lancer la nouvelle.
- Si un fondu est demandé, le volume démarre à 0 et monte progressivement.
- L'asset Sound est configuré automatiquement en non-spatialisé (son 2D global).
- Pour les Sound Wave, la propriété de boucle est appliquée sur l'asset. Pour les MetaSound, le paramètre booléen `Looping` est envoyé au graphe.

**Formule du volume appliqué :**

```
Volume final = BaseVolume × MasterVolume × FadeMultiplier
```

Où `FadeMultiplier` varie de `0.0` à `1.0` pendant le fondu.

> Si la piste n'a pas de **Sound** assigné, le node ne fait rien et un warning apparaît dans les logs.

---

### Stop Music

Arrête la musique en cours avec fondu de sortie optionnel.

| Paramètre | Type | Description |
|-----------|------|-------------|
| **Fade Out Duration** | Float | Durée du fondu de sortie en secondes. `0` pour un arrêt immédiat. |

```
→ Get Music Subsystem
→ Stop Music
    Fade Out Duration: 1.5
```

**Comportement :**

- Si aucune musique ne joue, le node ne fait rien.
- Avec un fondu, le volume descend progressivement puis la lecture s'arrête automatiquement.
- Sans fondu (`0`), l'arrêt est immédiat et l'événement **On Music Play State Changed** est déclenché.

---

### Pause Music

Met la musique en pause. La position de lecture est conservée.

*Aucun paramètre.*

```
→ Get Music Subsystem
→ Pause Music
```

**Comportement :**

- Ne fait rien si aucune musique ne joue.
- Déclenche **On Music Play State Changed** avec `bIsPlaying = false`.

---

### Resume Music

Reprend la musique après une pause.

*Aucun paramètre.*

```
→ Get Music Subsystem
→ Resume Music
```

**Comportement :**

- Ne fait rien si la musique n'est pas en pause.
- Déclenche **On Music Play State Changed** avec `bIsPlaying = true`.

---

## Crossfade entre pistes

### Crossfade To

Effectue une transition fluide entre la piste en cours et une nouvelle piste. Les deux pistes jouent simultanément pendant la transition : l'ancienne baisse en volume, la nouvelle monte.

| Paramètre | Type | Description |
|-----------|------|-------------|
| **New Track Data** | Music Track Data (struct) | Configuration de la nouvelle piste. |
| **Crossfade Duration** | Float | Durée de la transition en secondes. | 

```
→ Get Music Subsystem
→ Crossfade To
    New Track Data: (Make MusicTrackData)
        Sound: SW_BattleTheme
        Track Name: "BattleTheme"
        Base Volume: 1.0
        bLoop: true
    Crossfade Duration: 2.0
```

**Comportement :**

- Si **aucune musique ne joue**, Crossfade To se comporte exactement comme **Play Music** avec un fondu d'entrée de la durée spécifiée.
- Pendant le crossfade, le volume de l'ancienne piste suit : `BaseVolume × MasterVolume × FadeMultiplier` (FadeMultiplier descend de 1 vers 0).
- Le volume de la nouvelle piste suit : `(1 - FadeMultiplier) × BaseVolume × MasterVolume`.
- À la fin du crossfade, l'ancienne piste est stoppée et la nouvelle devient la piste principale.
- Les événements **On Music Track Changed** et **On Music Fade Complete** sont déclenchés à la fin de la transition.

> Si la création du composant audio de crossfade échoue (cas rare), le système effectue un **Play Music** classique en fallback.

---

## Contrôle du volume

### Set Music Volume

Définit le volume maître de la musique. Affecte immédiatement la piste en cours.

| Paramètre | Type | Description |
|-----------|------|-------------|
| **Volume** | Float (0.0 – 1.0) | Nouveau niveau de volume maître. Les valeurs hors limites sont clampées. |

```
→ Get Music Subsystem
→ Set Music Volume
    Volume: 0.5
```

**Comportement :**

- La valeur est clampée entre `0.0` et `1.0`.
- Le volume est appliqué immédiatement au composant audio.
- Déclenche **On Music Volume Changed** avec la nouvelle valeur.

**Formule du volume final :**

```
Volume final = BaseVolume (de la piste) × MasterVolume × FadeMultiplier
```

> Pour un slider de volume dans les options, bindez la valeur du slider directement à **Set Music Volume**. Le volume est automatiquement sauvegardé à la fermeture du jeu.

---

### Get Music Volume

Retourne le volume maître actuel.

| Retour | Type | Description |
|--------|------|-------------|
| **Return Value** | Float | Volume maître actuel (0.0 – 1.0). |

```
→ Get Music Subsystem
→ Get Music Volume
    Return Value → (Float)
```

---

## Paramètres MetaSound

Ces nodes permettent de piloter des paramètres exposés dans un graphe MetaSound Source. Utile pour contrôler des transitions intro/boucle, des couches d'intensité, ou tout autre paramètre personnalisé.

### Set Music Parameter

Définit la valeur d'un paramètre float sur le MetaSound en cours de lecture. La valeur est aussi stockée en mémoire pour la sauvegarde.

| Paramètre | Type | Description |
|-----------|------|-------------|
| **Parameter Name** | Name | Nom exact du paramètre dans le graphe MetaSound. |
| **Value** | Float | Valeur à assigner au paramètre. |

```
→ Get Music Subsystem
→ Set Music Parameter
    Parameter Name: "Intensity"
    Value: 0.75
```

**Comportement :**

- Le paramètre est envoyé immédiatement au composant audio s'il existe.
- La valeur est stockée dans une map interne. Elle sera restaurée lors d'un chargement d'état sauvegardé.
- Si aucune musique ne joue, la valeur est quand même stockée et sera appliquée à la prochaine lecture.

---

### Trigger Music Parameter

Déclenche un paramètre de type Trigger dans le MetaSound. Contrairement à Set Music Parameter, un trigger est un événement ponctuel (pas une valeur continue).

| Paramètre | Type | Description |
|-----------|------|-------------|
| **Parameter Name** | Name | Nom exact du paramètre Trigger dans le graphe MetaSound. |

```
→ Get Music Subsystem
→ Trigger Music Parameter
    Parameter Name: "StartLoop"
```

**Comportement :**

- Envoie un signal ponctuel au graphe MetaSound.
- Ne fait rien si aucune musique ne joue.
- La valeur n'est **pas stockée** (un trigger n'a pas de valeur persistante).

---

### Get Music Parameter

Récupère la valeur stockée d'un paramètre MetaSound.

| Paramètre | Type | Description |
|-----------|------|-------------|
| **Parameter Name** | Name | Nom du paramètre à chercher. |
| **Out Value** | Float (sortie) | Valeur du paramètre si trouvé. |

| Retour | Type | Description |
|--------|------|-------------|
| **Return Value** | Boolean | `true` si le paramètre existe, `false` sinon. |

```
→ Get Music Subsystem
→ Get Music Parameter
    Parameter Name: "Intensity"
    Out Value → (Float)
    Return Value → (Boolean)
```

> Le node retourne les valeurs **stockées en mémoire**, pas celles lues directement depuis le composant audio. Si vous n'avez jamais appelé Set Music Parameter pour ce nom, le retour sera `false`.

---

## Requêtes d'état

Ces nodes Pure permettent de vérifier l'état du système musical sans effet de bord.

| Node | Retour | Description |
|------|--------|-------------|
| **Is Music Playing** | Boolean | `true` si une musique joue actuellement (pas en pause, pas stoppée). |
| **Is Music Paused** | Boolean | `true` si la musique est en pause. |
| **Is Fading** | Boolean | `true` si un fondu (fade in, fade out ou crossfade) est en cours. |
| **Get Current Track** | Music Track Data | Retourne la configuration complète de la piste en cours. Si rien ne joue, retourne une structure avec Sound = `None`. |
| **Get Music Volume** | Float | Volume maître actuel (0.0 – 1.0). |

```
→ Get Music Subsystem
→ Is Music Playing
    Return Value → Branch
        True → (musique en cours)
        False → (silence)
```

> **Get Current Track** retourne une structure vide (Sound = `None`, Track Name = `None`) quand aucune musique ne joue. Vérifiez **Is Music Playing** en amont ou testez le champ Sound du résultat.

---

## Sauvegarde et chargement

Le Music Subsystem sauvegarde automatiquement l'état audio à la fermeture et le restaure au démarrage. Les préférences de volume sont donc persistantes entre les sessions. Vous pouvez aussi piloter la sauvegarde manuellement.

**Ce qui est sauvegardé automatiquement :**

- Volume maître
- Paramètres MetaSound stockés
- Nom de la piste en cours
- État de lecture (jouait ou non)

**Ce qui n'est PAS restauré automatiquement :**

- L'asset Sound lui-même (il faut le fournir via **Restore From Save State With Track**)
- La position de lecture (la piste reprend depuis le début)

---

### Save Music State

Sauvegarde l'état courant sur le disque dans le slot `MusicSettings`.

*Aucun paramètre.*

```
→ Get Music Subsystem
→ Save Music State
```

> La sauvegarde est aussi effectuée **automatiquement** à la destruction du subsystem (fermeture du jeu, changement de GameInstance). Un appel manuel n'est nécessaire que si vous voulez garantir la persistance à un moment précis.

---

### Load Music State

Charge l'état sauvegardé depuis le disque et restaure le volume et les paramètres.

| Paramètre | Type | Description |
|-----------|------|-------------|
| **bAuto Play** | Boolean | Non utilisé dans cette surcharge (la lecture n'est pas reprise automatiquement car l'asset Sound n'est pas dans la sauvegarde). | 

```
→ Get Music Subsystem
→ Load Music State
    bAuto Play: false
```

**Comportement :**

- Restaure **MasterVolume** et les **paramètres MetaSound** stockés.
- Ne relance **pas** la lecture (pas d'asset Sound dans la sauvegarde).
- Si aucune sauvegarde n'existe, ne fait rien.

> Pour reprendre la lecture après chargement, utilisez **Restore From Save State With Track** en fournissant l'asset Sound.

---

### Get Current Save State

Retourne l'état actuel sous forme de structure **FMusicSaveState** sans écrire sur le disque. Utile pour intégrer l'état musical dans un système de sauvegarde global.

*Aucun paramètre.*

| Retour | Type | Description |
|--------|------|-------------|
| **Return Value** | Music Save State | Snapshot de l'état courant. |

```
→ Get Music Subsystem
→ Get Current Save State
    Return Value → (variable SaveState)
```

---

### Restore From Save State

Restaure le volume et les paramètres depuis un état sauvegardé. Ne reprend **pas** la lecture.

| Paramètre | Type | Description |
|-----------|------|-------------|
| **State** | Music Save State | L'état à restaurer. |
| **bAuto Play** | Boolean | Ignoré dans cette version (pas d'asset Sound). |

```
→ Get Music Subsystem
→ Restore From Save State
    State: (variable SaveState)
    bAuto Play: true
```

**Comportement :**

- Restaure **MasterVolume** et les **paramètres**.
- Applique immédiatement le volume au composant audio.
- Déclenche **On Music Volume Changed**.
- Ne lance **pas** la lecture (même si `bAutoPlay = true`), car l'asset Sound n'est pas contenu dans le save state.

> Pour relancer la lecture, utilisez **Restore From Save State With Track**.

---

### Restore From Save State With Track

Restaure l'état complet et reprend éventuellement la lecture en fournissant l'asset Sound.

| Paramètre | Type | Description |
|-----------|------|-------------|
| **State** | Music Save State | L'état à restaurer. |
| **Track Data** | Music Track Data | Configuration de la piste avec l'asset Sound. |
| **bAuto Play** | Boolean | Si `true` **et** que la musique jouait au moment de la sauvegarde, relance la lecture. |

```
→ Get Music Subsystem
→ Restore From Save State With Track
    State: (variable SaveState)
    Track Data: (Make MusicTrackData)
        Sound: SW_MainTheme
        Track Name: "MainTheme"
        Base Volume: 0.8
        bLoop: true
    bAuto Play: true
```

**Comportement :**

- Restaure volume et paramètres.
- Si `bAutoPlay = true` **et** `State.bWasPlaying = true` **et** le Track Data est valide : lance **Play Music** sans fondu, puis réapplique tous les paramètres MetaSound stockés sur le composant audio.
- Si une de ces conditions n'est pas remplie, seuls le volume et les paramètres sont restaurés, sans lecture.

---

## Événements (Delegates)

Pour se binder à un événement, tirez un fil depuis le pin du delegate sur le Music Subsystem et choisissez **Bind Event** ou utilisez le node **Assign** dans le Event Graph.

```
Event BeginPlay
    → Get Music Subsystem
    → Bind Event to On Music Track Changed
        → (Custom Event: OnTrackChanged)
            New Track → (utiliser la nouvelle piste)
```

| Événement | Quand il se déclenche | Paramètre(s) |
|-----------|----------------------|---------------|
| **On Music Track Changed** | Quand la piste en cours change (appel de Play Music, fin d'un crossfade). | `New Track` (Music Track Data) — la nouvelle piste. |
| **On Music Volume Changed** | Quand le volume maître est modifié via Set Music Volume ou une restauration d'état. | `New Volume` (Float) — nouveau volume (0.0 – 1.0). |
| **On Music Fade Complete** | Quand un fondu (fade in, fade out ou crossfade) se termine. | *Aucun.* |
| **On Music Play State Changed** | Quand la musique démarre, s'arrête, est mise en pause ou reprend. | `bIs Playing` (Boolean) — `true` si la musique joue, `false` sinon. |

**Exemples d'utilisation :**

- **On Music Track Changed** : Mettre à jour un widget affichant le nom de la piste en cours.
- **On Music Volume Changed** : Synchroniser un slider de volume dans un menu d'options.
- **On Music Fade Complete** : Enchaîner une action après la fin d'un fondu (lancer un dialogue, changer de niveau).
- **On Music Play State Changed** : Afficher/masquer une icône de musique dans l'interface.

---

## Exemples de scénarios courants

### 1. Musique du menu principal avec fondu d'entrée

```
Event BeginPlay (Widget Menu Principal)
    → Get Music Subsystem
    → Play Music
        Track Data: (Make MusicTrackData)
            Sound: SW_MenuTheme
            Track Name: "MenuTheme"
            Base Volume: 0.7
            bLoop: true
        Fade In Duration: 3.0
```

---

### 2. Transition vers la musique de combat

```
Event OnBattleStarted
    → Get Music Subsystem
    → Crossfade To
        New Track Data: (Make MusicTrackData)
            Sound: MS_BattleMusic
            Track Name: "BattleTheme"
            Base Volume: 1.0
            bLoop: true
        Crossfade Duration: 1.5
```

---

### 3. Stopper la musique avant une cinématique

```
Event OnCinematicStart
    → Get Music Subsystem
    → Stop Music
        Fade Out Duration: 2.0
    → Bind Event to On Music Fade Complete
        → (Custom Event: OnFadeOutDone)
            → Start Cinematic Sequence
```

---

### 4. Slider de volume dans les options

```
Event On Slider Value Changed (VolumeSlider)
    → Get Music Subsystem
    → Set Music Volume
        Volume: (Slider Value)

Event Construct (Widget Options)
    → Get Music Subsystem
    → Get Music Volume
        Return Value → Set Slider Value (VolumeSlider)
```

---

### 5. Restaurer la musique après chargement d'une partie

```
Event On Save Game Loaded
    → Get Music Subsystem
    → Restore From Save State With Track
        State: (SaveData.MusicState)
        Track Data: (chercher la piste par nom dans une Data Table)
            Sound: (résultat de la recherche)
            Track Name: (SaveData.MusicState.CurrentTrackName)
            Base Volume: 0.8
            bLoop: true
        bAuto Play: true
```

> Pour retrouver l'asset Sound à partir du nom sauvegardé, utilisez une Data Table de type *MusicTrackData* comme source de vérité. Cherchez la ligne correspondant au **Current Track Name** du save state.

---

## Erreurs courantes et solutions

### La musique ne joue pas après Play Music

**Cause probable** : Le champ **Sound** de la structure Music Track Data est vide (`None`).
**Solution** : Vérifiez que l'asset Sound Wave, Sound Cue ou MetaSound Source est bien assigné dans le node Make MusicTrackData ou dans votre variable/Data Table.

---

### Le crossfade coupe brusquement au lieu de transitionner

**Cause probable** : La **Crossfade Duration** est à `0` ou très faible.
**Solution** : Utilisez une valeur d'au moins `0.5` secondes. Une durée de `1.0` à `2.0` secondes donne un résultat fluide.

---

### Le volume ne se sauvegarde pas entre les sessions

**Cause probable** : Le jeu est fermé de façon anormale (crash, kill du processus) avant que `Deinitialize` ne soit appelé.
**Solution** : Appelez **Save Music State** manuellement après un changement de volume important (par exemple à la fermeture du menu d'options).

---

### Restore From Save State ne relance pas la musique

**Cause probable** : Utilisation de **Restore From Save State** au lieu de **Restore From Save State With Track**.
**Solution** : Le save state ne contient pas l'asset Sound. Utilisez **Restore From Save State With Track** en fournissant un Music Track Data complet avec l'asset Sound correspondant au nom sauvegardé.

---

### Les paramètres MetaSound ne sont pas appliqués après restauration

**Cause probable** : Les paramètres sont restaurés avant que la musique ne joue.
**Solution** : Utilisez **Restore From Save State With Track** avec `bAutoPlay = true`. Ce node relance la lecture **puis** réapplique tous les paramètres stockés sur le composant audio.

---

## Référence rapide des nodes

| Catégorie | Node | Type |
|-----------|------|------|
| Music | **Play Music** | Callable |
| Music | **Stop Music** | Callable |
| Music | **Crossfade To** | Callable |
| Music | **Pause Music** | Callable |
| Music | **Resume Music** | Callable |
| Music | **Set Music Volume** | Callable |
| Music | **Get Music Volume** | Pure |
| Music \| Parameters | **Set Music Parameter** | Callable |
| Music \| Parameters | **Trigger Music Parameter** | Callable |
| Music \| Parameters | **Get Music Parameter** | Callable |
| Music | **Is Music Playing** | Pure |
| Music | **Is Music Paused** | Pure |
| Music | **Is Fading** | Pure |
| Music | **Get Current Track** | Pure |
| Music \| Save | **Save Music State** | Callable |
| Music \| Save | **Load Music State** | Callable |
| Music \| Save | **Get Current Save State** | Pure |
| Music \| Save | **Restore From Save State** | Callable |
| Music \| Save | **Restore From Save State With Track** | Callable |
| Music \| Events | **On Music Track Changed** | Event (Delegate) |
| Music \| Events | **On Music Volume Changed** | Event (Delegate) |
| Music \| Events | **On Music Fade Complete** | Event (Delegate) |
| Music \| Events | **On Music Play State Changed** | Event (Delegate) |
