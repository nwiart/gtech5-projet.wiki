# Guide : Music Subsystem

## Sommaire

1. [Presentation](#presentation)
2. [Acceder au subsystem dans un Blueprint](#acceder-au-subsystem-dans-un-blueprint)
3. [Structure FMusicTrackData](#structure-fmusictrackdata)
4. [Lecture de musique](#lecture-de-musique)
5. [Crossfade entre pistes](#crossfade-entre-pistes)
6. [Pause et reprise](#pause-et-reprise)
7. [Volume](#volume)
8. [Parametres MetaSound](#parametres-metasound)
9. [Requetes d'etat](#requetes-detat)
10. [Sauvegarde et chargement](#sauvegarde-et-chargement)
11. [Evenements (Delegates)](#evenements-delegates)
12. [Exemples de scenarios courants](#exemples-de-scenarios-courants)
13. [Reference rapide des nodes](#reference-rapide-des-nodes)

---

## Presentation

Le **Music Subsystem** (`UMusicSubsystem`) est un `GameInstanceSubsystem` qui gere toute la musique de fond du jeu. Il persiste pendant toute la duree de vie de l'application (il n'est pas detruit lors des changements de niveau).

**Fonctionnalites principales :**

- Lecture de musique avec fade-in/fade-out
- Crossfade fluide entre deux pistes
- Controle du volume master
- Support des parametres MetaSound en temps reel
- Pause / reprise
- Sauvegarde et restauration de l'etat musical
- Evenements Blueprint pour reagir aux changements

**Types d'assets audio supportes :** Sound Wave, Sound Cue, MetaSound Source.

---

## Acceder au subsystem dans un Blueprint

Le Music Subsystem est accessible depuis **n'importe quel Blueprint** (Level BP, Widget BP, Actor BP, etc.) :

1. Clic droit dans le graphe d'evenements
2. Chercher **"Get Music Subsystem"**
3. Le node retourne une reference au subsystem

A partir de cette reference, tirer un fil et chercher les fonctions sous la categorie **"Music"**.

> **Note :** Le subsystem est unique et global. Tous les Blueprints accedent a la meme instance. Si le Widget Audio change le volume, le Level BP verra immediatement le changement.

---

## Structure FMusicTrackData

Chaque piste musicale est definie par un `FMusicTrackData`. C'est la structure que vous passerez aux fonctions `Play Music` et `Crossfade To`.

| Champ | Type | Description | Valeur par defaut |
|-------|------|-------------|-------------------|
| **Sound** | `Sound Base` | L'asset audio a jouer (Sound Wave, Sound Cue ou MetaSound Source) | `None` |
| **Track Name** | `Name` | Identifiant textuel de la piste (pour les logs et la sauvegarde) | `None` |
| **Base Volume** | `Float` (0.0 - 1.0) | Volume de base de cette piste. Multiplie par le volume master. | `1.0` |
| **bLoop** | `Bool` | Si `true`, la piste boucle indefiniment | `true` |

### Comment remplir un Track Data dans un Blueprint

**Methode 1 : Directement sur le node**

Quand vous appelez `Play Music`, le pin "Track Data" peut etre expanse (cliquez sur la fleche a gauche du pin). Les 4 champs apparaissent directement sur le node.

**Methode 2 : Variable Blueprint**

1. Dans votre Blueprint, creer une variable de type `Music Track Data`
2. Cocher "Instance Editable" et "Expose on Spawn" si besoin
3. Remplir les valeurs par defaut dans le panneau Details
4. Brancher la variable sur le pin "Track Data"

**Methode 3 : Data Table (recommande pour les projets avec beaucoup de pistes)**

1. Content Browser > Clic droit > Miscellaneous > Data Table
2. Choisir `MusicTrackData` comme Row Structure
3. Ajouter une ligne par piste musicale
4. Dans le Blueprint, utiliser `Get Data Table Row` pour recuperer une piste par son nom de ligne

### Nommage recommande pour Track Name

Utilisez un nom court et descriptif :

- `MainMenuTheme`
- `Chapter1_Exploration`
- `Chapter1_Tension`
- `MinigameBattle`
- `Credits`

---

## Lecture de musique

### Play Music

Joue une piste musicale. Si une piste est deja en cours, elle est **arretee immediatement** avant de lancer la nouvelle.

| Parametre | Type | Description |
|-----------|------|-------------|
| Track Data | `FMusicTrackData` | La piste a jouer |
| Fade In Duration | `Float` | Duree du fade-in en secondes (0 = demarrage immediat) |

**Utilisation typique :**

```
Event BeginPlay
    → Get Music Subsystem
    → Play Music (Track Data: MaMusique, Fade In Duration: 2.0)
```

### Stop Music

Arrete la musique en cours.

| Parametre | Type | Description |
|-----------|------|-------------|
| Fade Out Duration | `Float` | Duree du fade-out en secondes (0 = arret immediat) |

---

## Crossfade entre pistes

### Crossfade To

Effectue une transition fluide : la piste actuelle diminue progressivement pendant qu'une nouvelle monte en volume.

| Parametre | Type | Description |
|-----------|------|-------------|
| New Track Data | `FMusicTrackData` | La nouvelle piste |
| Crossfade Duration | `Float` | Duree de la transition en secondes (defaut : 1.0) |

**Comportement :**

- Si aucune musique ne joue, `Crossfade To` se comporte comme `Play Music` avec un fade-in.
- Pendant le crossfade, les deux pistes jouent simultanement.
- A la fin du crossfade, l'ancienne piste est arretee et la nouvelle devient la piste courante.

**Quand utiliser Crossfade To plutot que Play Music :**

| Situation | Fonction |
|-----------|----------|
| Premiere musique au lancement | `Play Music` |
| Changement de scene/chapitre | `Crossfade To` |
| Retour au menu depuis le jeu | `Crossfade To` |
| Reprise apres un chargement | `Play Music` |
| Arret total de la musique | `Stop Music` |

---

## Pause et reprise

### Pause Music

Met la musique en pause. La position de lecture est conservee.

### Resume Music

Reprend la lecture la ou elle avait ete mise en pause.

> **Cas d'usage :** menu de pause du jeu, fenetre de parametres, etc.

---

## Volume

### Set Music Volume

Definit le volume master de la musique (0.0 = muet, 1.0 = volume maximal).

Le volume final applique est : `BaseVolume × MasterVolume × FadeMultiplier`

Ou :
- `BaseVolume` vient du `FMusicTrackData` de la piste
- `MasterVolume` est le volume global defini par `Set Music Volume`
- `FadeMultiplier` est gere automatiquement par les fades

### Get Music Volume

Retourne le volume master actuel (node Pure, pas besoin de fil d'execution).

> **Conseil :** Branchez `Set Music Volume` sur votre slider de volume dans le menu des parametres audio. La valeur est automatiquement sauvegardee par le systeme.

---

## Parametres MetaSound

Si votre piste musicale est un **MetaSound Source**, vous pouvez piloter ses parametres exposes en temps reel.

### Set Music Parameter

Envoie une valeur `float` a un parametre nomme du MetaSound.

| Parametre | Type | Description |
|-----------|------|-------------|
| Parameter Name | `Name` | Nom du parametre tel que defini dans le MetaSound |
| Value | `Float` | Valeur a envoyer |

La valeur est aussi **stockee en memoire** pour la sauvegarde.

### Trigger Music Parameter

Declenche un parametre de type **Trigger** dans le MetaSound (impulsion ponctuelle).

### Get Music Parameter

Recupere la valeur stockee d'un parametre. Retourne `false` si le parametre n'a jamais ete defini.

> **Exemples d'utilisation :**
> - Controler l'intensite musicale pendant un minigame (`SetMusicParameter("Intensity", 0.8)`)
> - Declencher une transition intro → boucle (`TriggerMusicParameter("StartLoop")`)
> - Activer/desactiver des couches musicales (vertical remixing)

---

## Requetes d'etat

Ces nodes sont **Pure** (pas de fil d'execution) et peuvent etre branches directement dans des conditions.

| Node | Retour | Description |
|------|--------|-------------|
| **Is Music Playing** | `Bool` | `true` si une piste joue et n'est pas en pause |
| **Is Music Paused** | `Bool` | `true` si la musique est en pause |
| **Is Fading** | `Bool` | `true` si un fade (in, out ou crossfade) est en cours |
| **Get Current Track** | `FMusicTrackData` | Les donnees de la piste en cours de lecture |

---

## Sauvegarde et chargement

Le systeme musical sauvegarde son etat **independamment** de la sauvegarde principale du jeu, dans le slot `MusicSettings`.

### Sauvegarde automatique

- Au **demarrage**, le subsystem charge automatiquement le volume et les parametres sauvegardes
- A la **fermeture**, le subsystem sauvegarde automatiquement son etat

### Nodes de sauvegarde manuelle

| Node | Description |
|------|-------------|
| **Save Music State** | Force une sauvegarde immediate sur disque |
| **Load Music State** | Charge l'etat depuis le disque |
| **Get Current Save State** | Retourne un `FMusicSaveState` sans ecrire sur disque |
| **Restore From Save State** | Restaure volume et parametres depuis un `FMusicSaveState` |
| **Restore From Save State With Track** | Restaure tout + reprend la lecture (necessite le `FMusicTrackData`) |

### Structure FMusicSaveState

| Champ | Type | Description |
|-------|------|-------------|
| Current Track Name | `Name` | Nom de la piste qui jouait |
| Master Volume | `Float` | Volume master sauvegarde |
| Playback Time | `Float` | Position de lecture (reserve pour usage futur) |
| bWas Playing | `Bool` | Si la musique jouait au moment de la sauvegarde |
| Parameters | `Map<Name, Float>` | Parametres MetaSound sauvegardes |

---

## Evenements (Delegates)

Vous pouvez vous **Bind** a ces evenements pour reagir aux changements musicaux. Dans un Blueprint :

1. Tirer un fil depuis le Music Subsystem
2. Chercher "Assign" ou "Bind Event to..."
3. Choisir l'evenement souhaite

| Evenement | Quand il se declenche | Parametre |
|-----------|----------------------|-----------|
| **On Music Track Changed** | Quand la piste change (Play, fin de crossfade) | `FMusicTrackData` nouvelle piste |
| **On Music Volume Changed** | Quand `Set Music Volume` est appele | `Float` nouveau volume |
| **On Music Fade Complete** | Quand un fade (in/out/crossfade) se termine | aucun |
| **On Music Play State Changed** | Quand la musique demarre, s'arrete ou est (de)pausee | `Bool` true = en lecture |

> **Exemples :**
> - Synchroniser une animation de fondu visuel avec `On Music Fade Complete`
> - Mettre a jour un texte affichant le nom de la piste avec `On Music Track Changed`
> - Activer un indicateur visuel "musique en cours" avec `On Music Play State Changed`

---

## Exemples de scenarios courants

### Scenario 1 : Musique du menu principal

Dans le Level Blueprint de `Map_MainMenu`, event `BeginPlay` :

```
BeginPlay
    → Get Music Subsystem
    → Play Music
        Sound: SW_MainMenuTheme
        Track Name: "MainMenuTheme"
        Base Volume: 0.8
        bLoop: true
        Fade In Duration: 2.0
```

### Scenario 2 : Transition vers un chapitre

Quand le joueur selectionne un chapitre :

```
On Chapter Selected
    → Get Music Subsystem
    → Crossfade To
        Sound: SW_Chapter1Theme
        Track Name: "Chapter1"
        Base Volume: 1.0
        bLoop: true
        Crossfade Duration: 1.5
```

### Scenario 3 : Slider de volume dans les parametres

Dans le Widget des parametres audio :

```
On Slider Value Changed (Volume Slider)
    → Get Music Subsystem
    → Set Music Volume (Value = Slider Value)
```

Pour initialiser le slider a la bonne valeur :

```
Event Construct
    → Get Music Subsystem
    → Get Music Volume
    → Set Slider Value
```

### Scenario 4 : Pause du jeu

```
On Game Paused
    → Get Music Subsystem
    → Pause Music

On Game Resumed
    → Get Music Subsystem
    → Resume Music
```

### Scenario 5 : Arret de la musique avec fondu

```
On Cutscene Start
    → Get Music Subsystem
    → Stop Music (Fade Out Duration: 1.0)
    → Bind Event to On Music Fade Complete
        → Start Cutscene Audio
```

---

## Reference rapide des nodes

| Categorie | Node | Type |
|-----------|------|------|
| **Music** | Play Music | Callable |
| **Music** | Stop Music | Callable |
| **Music** | Crossfade To | Callable |
| **Music** | Pause Music | Callable |
| **Music** | Resume Music | Callable |
| **Music** | Set Music Volume | Callable |
| **Music** | Get Music Volume | Pure |
| **Music > Parameters** | Set Music Parameter | Callable |
| **Music > Parameters** | Trigger Music Parameter | Callable |
| **Music > Parameters** | Get Music Parameter | Callable |
| **Music** | Is Music Playing | Pure |
| **Music** | Is Music Paused | Pure |
| **Music** | Is Fading | Pure |
| **Music** | Get Current Track | Pure |
| **Music > Save** | Save Music State | Callable |
| **Music > Save** | Load Music State | Callable |
| **Music > Save** | Get Current Save State | Pure |
| **Music > Save** | Restore From Save State | Callable |
| **Music > Save** | Restore From Save State With Track | Callable |
| **Music > Events** | On Music Track Changed | Event |
| **Music > Events** | On Music Volume Changed | Event |
| **Music > Events** | On Music Fade Complete | Event |
| **Music > Events** | On Music Play State Changed | Event |
