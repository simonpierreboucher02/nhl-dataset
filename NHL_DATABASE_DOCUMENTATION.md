# NHL Advanced Analytics Database - Documentation Complète

> **Format** : DuckDB (`nhl_database.duckdb`)
> **Taille** : 1.13 GB
> **Couverture** : Saisons 2007-2008 à 2024-2025 (18 saisons)
> **Volume total** : ~7.9 millions de lignes, ~1.1 milliard de cellules

---

## Table des matières

1. [Vue d'ensemble](#1-vue-densemble)
2. [Comment utiliser la base de données](#2-comment-utiliser-la-base-de-données)
3. [Schéma des tables](#3-schéma-des-tables)
4. [Glossaire des métriques analytiques](#4-glossaire-des-métriques-analytiques)
5. [Statistiques descriptives](#5-statistiques-descriptives)
6. [Exemples de requêtes](#6-exemples-de-requêtes)
7. [Notes et limitations](#7-notes-et-limitations)

---

## 1. Vue d'ensemble

### Résumé des tables

| Table | Lignes | Colonnes | Description |
|-------|-------:|----------:|-------------|
| `players` | 3,400 | 11 | Registre biographique de tous les joueurs |
| `skaters_gamelogs` | 3,886,835 | 157 | Stats avancées par joueur par match |
| `skaters_seasons` | 81,355 | 154 | Stats avancées par joueur par saison |
| `goalies_gamelogs` | 231,540 | 39 | Stats avancées des gardiens par match |
| `goalies_seasons` | 8,510 | 36 | Stats avancées des gardiens par saison |
| `teams_gamelogs` | 232,060 | 111 | Stats d'équipe par match |
| `teams_seasons` | 2,770 | 108 | Stats d'équipe par saison |
| `lines_gamelogs` | 1,323,417 | 111 | Stats de lignes/pairings par match |
| `lines_seasons` | 158,361 | 108 | Stats de lignes/pairings par saison |
| `shots` | 2,078,100 | 137 | Données individuelles de chaque tir |

### Couverture temporelle

- **Skaters, Goalies, Teams, Lines** : saisons 2008 à 2025
- **Shots** : saisons 2007 à 2025 (19 saisons)
- La colonne `season` représente l'année de début (ex : `2024` = saison 2024-2025)

### Dimensions clés

- **3,400 joueurs** répartis en 5 positions (C, D, L, R, G)
- **38 codes d'équipe** (inclut les anciennes abréviations : ATL, PHX/ARI/UTA, etc.)
- **30 nationalités** distinctes
- **5 situations de jeu** : `all`, `5on5`, `5on4`, `4on5`, `other`
- **7 types de tirs** : WRIST, SLAP, SNAP, BACK, TIP, DEFL, WRAP

---

## 2. Comment utiliser la base de données

### 2.1 Prérequis

```bash
# Installation de DuckDB
pip install duckdb

# OU via Homebrew
brew install duckdb
```

### 2.2 Connexion en Python

```python
import duckdb

# Lecture seule (recommandé pour l'analyse)
con = duckdb.connect('nhl_database.duckdb', read_only=True)

# Exécuter une requête
df = con.execute("SELECT * FROM players LIMIT 10").fetchdf()
print(df)
```

### 2.3 Connexion en CLI DuckDB

```bash
duckdb nhl_database.duckdb

# Voir les tables
SHOW TABLES;

# Décrire une table
DESCRIBE skaters_seasons;

# Requête
SELECT name, season, I_F_goals, I_F_points 
FROM skaters_seasons 
WHERE situation='all' AND games_played >= 60 
ORDER BY I_F_points DESC LIMIT 20;
```

### 2.4 Connexion en R

```r
library(DBI)
library(duckdb)

con <- dbConnect(duckdb(), "nhl_database.duckdb", read_only = TRUE)
df <- dbGetQuery(con, "SELECT * FROM players LIMIT 10")
dbDisconnect(con)
```

### 2.5 Intégration avec Pandas / Polars

```python
import duckdb

con = duckdb.connect('nhl_database.duckdb', read_only=True)

# Vers Pandas
df_pandas = con.execute("SELECT * FROM skaters_seasons WHERE situation='all'").fetchdf()

# Vers Polars
import polars as pl
df_polars = con.execute("SELECT * FROM skaters_seasons WHERE situation='all'").pl()

# Vers Arrow
arrow_table = con.execute("SELECT * FROM shots LIMIT 100000").fetch_arrow_table()
```

### 2.6 Comprendre la colonne `situation`

Chaque table de stats (sauf `players` et `shots`) contient une colonne `situation` qui segmente les données :

| Valeur | Signification |
|--------|---------------|
| `all` | Toutes les situations confondues (temps total sur glace) |
| `5on5` | Jeu à forces égales (5 contre 5) |
| `5on4` | Avantage numérique (power play) |
| `4on5` | Désavantage numérique (penalty kill) |
| `other` | Autres situations (4on4, 3on3, etc.) |

**Pour la plupart des analyses, filtrez avec `WHERE situation='all'`** sauf si vous analysez spécifiquement les unités spéciales.

### 2.7 Comprendre les préfixes de colonnes (skaters)

| Préfixe | Signification |
|---------|---------------|
| `I_F_` | **Individual For** — statistiques individuelles du joueur |
| `OnIce_F_` | **On-Ice For** — stats de l'équipe quand le joueur est sur la glace |
| `OnIce_A_` | **On-Ice Against** — stats de l'adversaire quand le joueur est sur la glace |
| `OffIce_F_` | **Off-Ice For** — stats de l'équipe quand le joueur est sur le banc |
| `OffIce_A_` | **Off-Ice Against** — stats adverses quand le joueur est sur le banc |
| `onIce_` | Pourcentages on-ice (corsi%, xGoals%, fenwick%) |
| `offIce_` | Pourcentages off-ice |

### 2.8 Comprendre les suffixes For/Against (teams, lines)

| Suffixe | Signification |
|---------|---------------|
| `...For` | Statistique en faveur de l'équipe/ligne |
| `...Against` | Statistique contre l'équipe/ligne |

---

## 3. Schéma des tables

### 3.1 `players` (3,400 lignes, 11 colonnes)

Table de référence biographique des joueurs.

| Colonne | Type | Description |
|---------|------|-------------|
| `playerId` | BIGINT | Identifiant unique NHL du joueur |
| `name` | VARCHAR | Nom complet |
| `position` | VARCHAR | Position (C, D, L, R, G) |
| `team` | VARCHAR | Dernière équipe connue (code 3 lettres) |
| `birthDate` | DATE | Date de naissance |
| `weight` | DOUBLE | Poids (lbs) |
| `height` | VARCHAR | Taille (format ex: `6' 1"`) |
| `nationality` | VARCHAR | Code pays (CAN, USA, SWE, etc.) |
| `shootsCatches` | VARCHAR | Tir/attrape (L = gaucher, R = droitier) |
| `primaryNumber` | BIGINT | Numéro de chandail |
| `primaryPosition` | VARCHAR | Position principale détaillée |

### 3.2 `skaters_gamelogs` (3,886,835 lignes, 157 colonnes)

Stats avancées complètes par patineurs par match. Chaque joueur a une ligne par match **par situation**.

**Colonnes identifiantes :**

| Colonne | Type | Description |
|---------|------|-------------|
| `playerId` | BIGINT | FK vers `players.playerId` |
| `name` | VARCHAR | Nom du joueur |
| `gameId` | BIGINT | Identifiant unique du match |
| `season` | BIGINT | Année de début de saison |
| `playerTeam` | VARCHAR | Équipe du joueur |
| `opposingTeam` | VARCHAR | Équipe adverse |
| `home_or_away` | VARCHAR | `HOME` ou `AWAY` |
| `gameDate` | BIGINT | Date (format YYYYMMDD) |
| `position` | VARCHAR | Position jouée |
| `situation` | VARCHAR | Situation de jeu |

**Colonnes de performance individuelle (préfixe `I_F_`) :**

| Colonne | Description |
|---------|-------------|
| `I_F_goals` | Buts marqués |
| `I_F_primaryAssists` | Passes décisives primaires |
| `I_F_secondaryAssists` | Passes décisives secondaires |
| `I_F_points` | Points totaux |
| `I_F_shotsOnGoal` | Tirs au but (cadrés) |
| `I_F_missedShots` | Tirs manqués |
| `I_F_blockedShotAttempts` | Tentatives bloquées |
| `I_F_shotAttempts` | Tentatives totales (Corsi individuel) |
| `I_F_xGoals` | Buts attendus (xG) individuels |
| `I_F_xOnGoal` | Tirs attendus cadrés |
| `I_F_flurryAdjustedxGoals` | xG ajustés pour les rafales de tirs |
| `I_F_scoreVenueAdjustedxGoals` | xG ajustés score et lieu |
| `I_F_flurryScoreVenueAdjustedxGoals` | xG triple ajustement |
| `I_F_rebounds` | Rebonds générés |
| `I_F_reboundGoals` | Buts sur rebond |
| `I_F_xRebounds` | Rebonds attendus |
| `I_F_hits` | Mises en échec |
| `I_F_takeaways` | Récupérations |
| `I_F_giveaways` | Revirements |
| `I_F_dZoneGiveaways` | Revirements en zone défensive |
| `I_F_faceOffsWon` | Mises au jeu gagnées |
| `I_F_penalityMinutes` | Minutes de pénalité |
| `I_F_lowDangerShots` | Tirs à faible danger |
| `I_F_mediumDangerShots` | Tirs à danger moyen |
| `I_F_highDangerShots` | Tirs à haut danger |
| `I_F_lowDangerxGoals` | xG faible danger |
| `I_F_mediumDangerxGoals` | xG danger moyen |
| `I_F_highDangerxGoals` | xG haut danger |
| `I_F_lowDangerGoals` | Buts faible danger |
| `I_F_mediumDangerGoals` | Buts danger moyen |
| `I_F_highDangerGoals` | Buts haut danger |
| `I_F_xGoals_with_earned_rebounds` | xG incluant les rebonds mérités |
| `I_F_shifts` | Nombre de présences |
| `I_F_oZoneShiftStarts` | Présences débutant en zone offensive |
| `I_F_dZoneShiftStarts` | Présences débutant en zone défensive |
| `I_F_neutralZoneShiftStarts` | Présences débutant en zone neutre |
| `I_F_flyShiftStarts` | Présences en vol (changement rapide) |

**Colonnes on-ice (préfixe `OnIce_F_` et `OnIce_A_`) :**

Mêmes métriques que les individuelles mais mesurées au niveau de l'équipe quand le joueur est sur la glace (For) ou ce que l'adversaire produit (Against).

**Colonnes contextuelles :**

| Colonne | Description |
|---------|-------------|
| `icetime` | Temps de glace (secondes) |
| `shifts` | Nombre de présences |
| `gameScore` | Score de jeu composite (métrique de performance globale) |
| `onIce_xGoalsPercentage` | % de xGoals pour quand sur glace |
| `onIce_corsiPercentage` | Corsi% quand sur glace |
| `onIce_fenwickPercentage` | Fenwick% quand sur glace |
| `offIce_xGoalsPercentage` | % de xGoals pour quand hors glace |
| `iceTimeRank` | Rang de temps de glace dans l'équipe |
| `faceoffsWon` / `faceoffsLost` | Mises au jeu gagnées/perdues |
| `penalityMinutes` / `penalityMinutesDrawn` | PIM données/obtenues |
| `shotsBlockedByPlayer` | Tirs bloqués par le joueur |
| `timeOnBench` | Temps sur le banc (secondes) |

### 3.3 `skaters_seasons` (81,355 lignes, 154 colonnes)

Agrégation saisonnière des `skaters_gamelogs`. Même structure de colonnes avec `games_played` en plus et sans `gameId`/`gameDate`/`home_or_away`/`opposingTeam`.

### 3.4 `goalies_gamelogs` (231,540 lignes, 39 colonnes)

| Colonne | Type | Description |
|---------|------|-------------|
| `playerId` | BIGINT | Identifiant du gardien |
| `name` | VARCHAR | Nom |
| `gameId` | BIGINT | Identifiant du match |
| `season` | BIGINT | Saison |
| `playerTeam` / `opposingTeam` | VARCHAR | Équipes |
| `home_or_away` | VARCHAR | Domicile/extérieur |
| `gameDate` | BIGINT | Date YYYYMMDD |
| `position` | VARCHAR | Toujours `G` |
| `situation` | VARCHAR | Situation de jeu |
| `icetime` | DOUBLE | Temps de glace (secondes) |
| `goals` | DOUBLE | Buts accordés |
| `xGoals` | DOUBLE | Buts attendus accordés (xGA) |
| `ongoal` | DOUBLE | Tirs reçus (cadrés) |
| `unblocked_shot_attempts` | DOUBLE | Tentatives non bloquées reçues |
| `rebounds` | DOUBLE | Rebonds accordés |
| `xRebounds` | DOUBLE | Rebonds attendus |
| `freeze` | DOUBLE | Immobilisations du palet |
| `xFreeze` | DOUBLE | Immobilisations attendues |
| `playStopped` | DOUBLE | Jeu arrêté |
| `playContinuedInZone` | DOUBLE | Jeu continué en zone |
| `playContinuedOutsideZone` | DOUBLE | Jeu continué hors zone |
| `flurryAdjustedxGoals` | DOUBLE | xGA ajusté rafales |
| `lowDangerShots` | DOUBLE | Tirs faible danger reçus |
| `mediumDangerShots` | DOUBLE | Tirs danger moyen reçus |
| `highDangerShots` | DOUBLE | Tirs haut danger reçus |
| `lowDangerxGoals` | DOUBLE | xG faible danger |
| `mediumDangerxGoals` | DOUBLE | xG danger moyen |
| `highDangerxGoals` | DOUBLE | xG haut danger |
| `lowDangerGoals` | DOUBLE | Buts faible danger |
| `mediumDangerGoals` | DOUBLE | Buts danger moyen |
| `highDangerGoals` | DOUBLE | Buts haut danger |
| `blocked_shot_attempts` | DOUBLE | Tirs bloqués devant le gardien |
| `penalityMinutes` | DOUBLE | Minutes de pénalité |
| `penalties` | DOUBLE | Nombre de pénalités |

### 3.5 `goalies_seasons` (8,510 lignes, 36 colonnes)

Agrégation saisonnière avec `games_played` ajouté. Mêmes colonnes que `goalies_gamelogs` sans les identifiants de match.

### 3.6 `teams_gamelogs` (232,060 lignes, 111 colonnes)

Stats d'équipe par match. Structure For/Against symétrique.

**Colonnes identifiantes :**

| Colonne | Description |
|---------|-------------|
| `team` | Code d'équipe |
| `season` | Saison |
| `name` | Nom complet de l'équipe |
| `gameId` | Identifiant du match |
| `playerTeam` / `opposingTeam` | Codes d'équipes |
| `home_or_away` | HOME/AWAY |
| `gameDate` | Date YYYYMMDD |
| `position` | Toujours vide pour les équipes |
| `situation` | Situation de jeu |
| `playoffGame` | 0 = saison régulière, 1 = séries |

**Colonnes de jeu (suffixe `For` et `Against`) :**

| Métrique | Description |
|----------|-------------|
| `xGoalsPercentage` | Part des xGoals en faveur |
| `corsiPercentage` | Corsi% |
| `fenwickPercentage` | Fenwick% |
| `iceTime` | Temps de glace total |
| `shotsOnGoal` | Tirs cadrés |
| `missedShots` | Tirs manqués |
| `blockedShotAttempts` | Tirs bloqués |
| `shotAttempts` | Tentatives totales (Corsi) |
| `goals` | Buts |
| `xGoals` | Buts attendus |
| `xOnGoal` | Tirs cadrés attendus |
| `rebounds` / `reboundGoals` | Rebonds et buts sur rebond |
| `freeze` / `playStopped` | Immobilisations et arrêts de jeu |
| `penalties` / `penalityMinutes` | Pénalités |
| `faceOffsWon` | Mises au jeu gagnées |
| `hits` | Mises en échec |
| `takeaways` / `giveaways` | Récupérations/revirements |
| `dZoneGiveaways` | Revirements en zone défensive |
| `lowDangerShots/xGoals/Goals` | Métriques faible danger |
| `mediumDangerShots/xGoals/Goals` | Métriques danger moyen |
| `highDangerShots/xGoals/Goals` | Métriques haut danger |
| `flurryAdjustedxGoals` | xG ajusté rafales |
| `scoreVenueAdjustedxGoals` | xG ajusté score et lieu |
| `totalShotCredit` | Crédit total de tir |
| `scoreAdjustedShotsAttempts` | Tentatives ajustées au score |
| `reboundxGoals` | xG sur rebonds |

### 3.7 `teams_seasons` (2,770 lignes, 108 colonnes)

Agrégation saisonnière des `teams_gamelogs`. Mêmes colonnes avec `games_played`.

### 3.8 `lines_gamelogs` (1,323,417 lignes, 111 colonnes)

Stats par combinaison de joueurs (lignes offensives ou pairings défensifs) par match.

| Colonne | Description |
|---------|-------------|
| `lineId` | Identifiant unique de la combinaison |
| `name` | Noms des joueurs séparés (ex: "Crosby - Guentzel - Rust") |
| `position` | `line` (trio offensif) ou `pairing` (paire défensive) |
| `iceTimeRank` | Rang de temps de glace de cette combinaison |

Mêmes colonnes For/Against que `teams_gamelogs`.

### 3.9 `lines_seasons` (158,361 lignes, 108 colonnes)

Agrégation saisonnière des `lines_gamelogs`.

### 3.10 `shots` (2,078,100 lignes, 137 colonnes)

Table la plus granulaire : chaque événement de tir individuel.

**Colonnes de contexte de match :**

| Colonne | Type | Description |
|---------|------|-------------|
| `shotID` | BIGINT | ID unique du tir |
| `game_id` | BIGINT | ID du match |
| `season` | BIGINT | Saison |
| `isPlayoffGame` | BIGINT | 0/1 — match de séries |
| `homeTeamCode` / `awayTeamCode` | VARCHAR | Codes d'équipes |
| `homeTeamWon` | BIGINT | 1 si l'équipe locale a gagné |
| `period` | BIGINT | Période (1-3, 4=prolongation, 5=tirs de barrage) |
| `time` | BIGINT | Temps dans la période (secondes) |
| `team` | VARCHAR | Équipe du tireur |
| `event` | VARCHAR | `SHOT` (cadré), `MISS` (manqué), `GOAL` (but) |
| `goal` | BIGINT | 0/1 — le tir est un but |
| `homeTeamGoals` / `awayTeamGoals` | BIGINT | Score au moment du tir |
| `homeEmptyNet` / `awayEmptyNet` | BIGINT | Filet désert |

**Colonnes spatiales :**

| Colonne | Description |
|---------|-------------|
| `xCord` / `yCord` | Coordonnées brutes du tir |
| `xCordAdjusted` / `yCordAdjusted` | Coordonnées normalisées (même direction) |
| `shotAngle` | Angle du tir par rapport au but |
| `shotAngleAdjusted` | Angle ajusté |
| `shotDistance` | Distance du tir au but (pieds) |
| `arenaAdjustedXCord/YCord` | Coordonnées ajustées pour les biais d'aréna |
| `arenaAdjustedShotDistance` | Distance ajustée pour l'aréna |

**Colonnes du tir :**

| Colonne | Description |
|---------|-------------|
| `shotType` | Type de tir (WRIST, SLAP, SNAP, BACK, TIP, DEFL, WRAP) |
| `shotRebound` | 1 si le tir est un rebond |
| `shotRush` | 1 si le tir est en transition rapide |
| `shotOnEmptyNet` | 1 si tir sur filet désert |
| `shotWasOnGoal` | 1 si le tir était cadré |
| `offWing` | 1 si le tireur est du côté inverse de son tir naturel |

**Colonnes du dernier événement :**

| Colonne | Description |
|---------|-------------|
| `lastEventCategory` | Type du dernier événement |
| `lastEventTeam` | Équipe du dernier événement |
| `lastEventxCord` / `lastEventyCord` | Coordonnées du dernier événement |
| `distanceFromLastEvent` | Distance depuis le dernier événement |
| `speedFromLastEvent` | Vitesse depuis le dernier événement |
| `timeSinceLastEvent` | Temps depuis le dernier événement (sec) |
| `timeUntilNextEvent` | Temps jusqu'au prochain événement |
| `timeSinceFaceoff` | Temps depuis la dernière mise au jeu |

**Colonnes du tireur :**

| Colonne | Description |
|---------|-------------|
| `shooterPlayerId` | ID du tireur |
| `shooterName` | Nom du tireur |
| `shooterLeftRight` | Latéralité (L/R) |
| `shooterTimeOnIce` | Temps de glace du tireur dans la présence |
| `shooterTimeOnIceSinceFaceoff` | TOI depuis dernière mise au jeu |

**Colonnes de contexte d'effectif (shooting team & defending team) :**

Pour chaque équipe (shooting/defending), les colonnes suivantes existent :
- `ForwardsOnIce` / `DefencemenOnIce` — nombre de joueurs par position
- `AverageTimeOnIce` / `MaxTimeOnIce` / `MinTimeOnIce` — stats de TOI (total et par position)
- Mêmes colonnes avec `SinceFaceoff` — depuis la dernière mise au jeu

**Colonnes de modèle prédictif (xG) :**

| Colonne | Description |
|---------|-------------|
| `xGoal` | Probabilité que le tir soit un but (0 à 1) |
| `xFroze` | Probabilité que le gardien immobilise |
| `xRebound` | Probabilité de rebond |
| `xPlayContinuedInZone` | Probabilité que le jeu continue en zone |
| `xPlayContinuedOutsideZone` | Probabilité que le jeu continue hors zone |
| `xPlayStopped` | Probabilité d'arrêt de jeu |
| `xShotWasOnGoal` | Probabilité que le tir soit cadré |

**Colonnes de résultat du tir :**

| Colonne | Description |
|---------|-------------|
| `shotGoalieFroze` | Le gardien a immobilisé |
| `shotPlayStopped` | Arrêt de jeu après le tir |
| `shotPlayContinuedInZone` | Jeu continué en zone |
| `shotPlayContinuedOutsideZone` | Jeu continué hors zone |
| `shotGeneratedRebound` | Rebond généré |

**Colonnes de contexte avancé :**

| Colonne | Description |
|---------|-------------|
| `homeSkatersOnIce` / `awaySkatersOnIce` | Nombre de patineurs sur glace |
| `awayPenalty1TimeLeft` / `homePenalty1TimeLeft` | Temps restant sur la pénalité |
| `isHomeTeam` | 1 si l'équipe du tireur est à domicile |
| `timeDifferenceSinceChange` | Temps depuis le dernier changement de joueurs |
| `averageRestDifference` | Différence de repos moyen entre les équipes |
| `goalieIdForShot` / `goalieNameForShot` | Gardien adverse |

---

## 4. Glossaire des métriques analytiques

### 4.1 Métriques de possession

| Métrique | Formule | Interprétation |
|----------|---------|----------------|
| **Corsi (CF%)** | `shotAttemptsFor / (shotAttemptsFor + shotAttemptsAgainst)` | Part des tentatives de tir totales. >50% = bonne possession |
| **Fenwick (FF%)** | `unblockedShotAttemptsFor / (unblockedFor + unblockedAgainst)` | Corsi sans les tirs bloqués |
| **xGoals% (xGF%)** | `xGoalsFor / (xGoalsFor + xGoalsAgainst)` | Part des buts attendus. Meilleure métrique de domination |

### 4.2 Métriques de tir

| Métrique | Description |
|----------|-------------|
| **xGoals (xG)** | Probabilité qu'un tir soit un but, basée sur la localisation, le type, l'angle, la distance, le contexte |
| **flurryAdjustedxGoals** | xG ajusté pour les rafales de tirs (diminue la valeur des tirs rapprochés dans le temps) |
| **scoreVenueAdjustedxGoals** | xG ajusté pour l'effet du score et du domicile/extérieur |
| **Shots on Goal (SOG)** | Tirs cadrés uniquement (atteignant le gardien ou marquant) |
| **Shot Attempts** | Toutes les tentatives (cadrées + manquées + bloquées) |
| **Unblocked Shot Attempts** | Tentatives non bloquées (cadrées + manquées) |

### 4.3 Métriques de danger

| Niveau | Description |
|--------|-------------|
| **Low Danger** | Tirs de loin ou d'angles difficiles (xG faible) |
| **Medium Danger** | Tirs de distance/angle intermédiaire |
| **High Danger** | Tirs de l'enclave, de près, avec angle favorable |

### 4.4 Métriques de gardien

| Métrique | Description |
|----------|-------------|
| **Goals Against (GA)** | Buts accordés |
| **xGoals Against (xGA)** | Buts attendus accordés — mesure la qualité des tirs affrontés |
| **Goals Saved Above Expected (GSAx)** | `xGA - GA` — nombre de buts épargnés au-delà de ce qui est attendu |
| **Save%** | `1 - (GA / SOG)` — pourcentage d'arrêts classique |
| **Rebounds** | Rebonds accordés après un tir |
| **Freeze** | Immobilisations du palet par le gardien |

### 4.5 Métriques composites (skaters)

| Métrique | Description |
|----------|-------------|
| **gameScore** | Score de jeu composite intégrant buts, passes, tirs, possession. Résume la performance en un chiffre |
| **totalShotCredit** | Crédit total de tir — combinaison de quantité et qualité de tirs |
| **xGoals_with_earned_rebounds** | xG incluant la valeur des rebonds offensifs que le joueur a mérités par la qualité du tir initial |

---

## 5. Statistiques descriptives

### 5.1 Patineurs — Moyennes par saison (`situation='all'`, n=16,271)

| Statistique | Moyenne | Écart-type | Min | Q1 | Médiane | Q3 | Max |
|-------------|--------:|-----------:|----:|---:|--------:|---:|----:|
| Matchs joués | 47.8 | 28.4 | 1 | 20 | 54 | 75 | 85 |
| Temps de glace total (sec) | 47,321 | — | — | — | — | — | — |
| Buts | 7.6 | — | — | — | — | — | — |
| Points | 20.6 | — | — | — | — | — | — |
| Tirs au but | 80.3 | — | — | — | — | — | — |
| Mises en échec | 59.4 | — | — | — | — | — | — |
| xGoals | 7.6 | — | — | — | — | — | — |
| gameScore | 21.7 | — | — | — | — | — | — |
| Corsi% moyen | 0.49 | — | — | — | — | — | — |
| xGoals% moyen | 0.49 | — | — | — | — | — | — |

### 5.2 Patineurs — Moyennes par match (`situation='all'`)

| Statistique | Moyenne par match |
|-------------|------------------:|
| Temps de glace | 990 sec (~16.5 min) |
| Buts | 0.160 |
| Points | 0.430 |
| Tirs au but | 1.68 |
| Mises en échec | 1.24 |
| Récupérations | 0.37 |
| Revirements | 0.50 |
| xGoals | 0.159 |
| Présences (shifts) | 21.3 |
| Mises au jeu gagnées | 1.61 |
| Tirs bloqués | 0.79 |

### 5.3 Gardiens — Moyennes par saison (`situation='all'`, n=1,702)

| Statistique | Moyenne |
|-------------|--------:|
| Matchs joués | 27.2 |
| Temps de glace total (sec) | 91,708 (~25.5 h) |
| Buts accordés | 69.5 |
| xGA (buts attendus) | 69.2 |
| Tirs reçus cadrés | 763.8 |
| Buts haut danger | 20.2 |
| xG haut danger | 21.4 |

### 5.4 Gardiens — Moyennes par match (`situation='all'`)

| Statistique | Moyenne par match |
|-------------|------------------:|
| Temps de glace | 3,370 sec (~56 min) |
| Buts accordés | 2.55 |
| xGA | 2.54 |
| Tirs reçus | 28.1 |
| Tirs haut danger | 2.39 |
| Buts haut danger | 0.74 |
| Tirs faible danger | 29.5 |
| Tirs danger moyen | 7.44 |

### 5.5 Équipes — Moyennes par saison (`situation='all'`, n=554)

| Statistique | Moyenne |
|-------------|--------:|
| Matchs joués | 78.0 |
| Buts pour | 224.3 |
| Buts contre | 224.3 |
| xGoals pour | 223.3 |
| xGoals contre | 223.3 |
| Corsi% | 0.50 |
| Fenwick% | 0.50 |
| xGoals% | 0.50 |
| Tirs au but pour | 2,358.3 |
| Tirs au but contre | 2,358.3 |
| Mises en échec pour | 1,746.6 |
| Récupérations | 520.6 |

### 5.6 Tirs — Statistiques globales (n=2,078,100)

| Statistique | Valeur |
|-------------|-------:|
| Taux de but global | 6.74% |
| xGoal moyen | 6.73% |
| Distance moyenne | 34.4 pieds |
| Écart-type distance | 18.8 pieds |
| Taux de rebond | 5.71% |
| Taux de tir en transition | 0.18% |
| Taux de filet désert | 0.53% |
| Vitesse moyenne depuis dernier événement | 8.0 |

### 5.7 Tirs — Par type

| Type | Nombre | % total | Taux de but | xGoal moyen | Distance moy. |
|------|-------:|--------:|------------:|------------:|---------------:|
| WRIST | 1,021,627 | 49.2% | 6.64% | 6.63% | 34.6 pi |
| SLAP | 381,856 | 18.4% | 4.16% | 3.86% | 49.4 pi |
| SNAP | 312,232 | 15.0% | 7.56% | 6.86% | 35.5 pi |
| BACK | 155,304 | 7.5% | 8.50% | 9.00% | 19.0 pi |
| TIP | 140,631 | 6.8% | 9.77% | 10.95% | 16.6 pi |
| DEFL | 42,124 | 2.0% | 9.65% | 10.61% | 17.6 pi |
| WRAP | 19,828 | 1.0% | 5.21% | 6.98% | 8.3 pi |

### 5.8 Tirs — Par période

| Période | Tirs | Taux de but | xGoal moyen |
|---------|-----:|------------:|------------:|
| 1re | 668,698 | 6.06% | 6.25% |
| 2e | 709,957 | 6.76% | 6.57% |
| 3e | 662,342 | 7.28% | 7.35% |
| Prolongation | 35,747 | 9.14% | 7.75% |

### 5.9 Tirs — Domicile vs Extérieur

| Lieu | Tirs | Taux de but |
|------|-----:|------------:|
| Domicile | 1,069,529 | 6.85% |
| Extérieur | 1,008,571 | 6.63% |

### 5.10 Événements de tir

| Événement | Nombre | % total |
|-----------|-------:|--------:|
| SHOT (cadré, non-but) | 1,340,910 | 64.5% |
| MISS (manqué) | 597,125 | 28.7% |
| GOAL (but) | 140,065 | 6.7% |

### 5.11 Distribution des joueurs

**Par position (3,400 joueurs) :**

| Position | Nombre | % |
|----------|-------:|--:|
| Défenseur (D) | 1,042 | 30.6% |
| Centre (C) | 881 | 25.9% |
| Ailier gauche (L) | 594 | 17.5% |
| Ailier droit (R) | 542 | 15.9% |
| Gardien (G) | 341 | 10.0% |

**Top 10 nationalités :**

| Nationalité | Nombre | % |
|-------------|-------:|--:|
| Canada (CAN) | 1,472 | 43.3% |
| États-Unis (USA) | 850 | 25.0% |
| Suède (SWE) | 283 | 8.3% |
| Russie (RUS) | 181 | 5.3% |
| Finlande (FIN) | 166 | 4.9% |
| Tchéquie (CZE) | 135 | 4.0% |
| Slovaquie (SVK) | 43 | 1.3% |
| Suisse (CHE) | 33 | 1.0% |
| Allemagne (DEU) | 28 | 0.8% |
| Danemark (DNK) | 17 | 0.5% |

### 5.12 Lignes et pairings

| Saison | Trios distincts | Pairings distincts |
|--------|----------------:|-------------------:|
| 2008 | 3,505 | 1,307 |
| 2012 | 3,019 | 1,137 |
| 2019 | 1,089 | 823 |
| 2025 | 1,252 | 964 |

### 5.13 Records — Top 10 pointeurs (saison unique, 40+ matchs)

| Joueur | Saison | Équipe | MJ | Buts | A1 | A2 | PTS | xG | gameScore |
|--------|--------|--------|---:|-----:|---:|---:|----:|---:|----------:|
| Connor McDavid | 2022-23 | EDM | 82 | 64 | 60 | 29 | 153 | 45.3 | 151.7 |
| Nikita Kucherov | 2023-24 | TBL | 81 | 44 | 62 | 38 | 144 | 34.0 | 134.7 |
| Nathan MacKinnon | 2023-24 | COL | 82 | 51 | 50 | 39 | 140 | 37.3 | 154.7 |
| Connor McDavid | 2024-25 | EDM | 82 | 48 | 57 | 33 | 138 | 43.6 | 135.8 |
| Connor McDavid | 2023-24 | EDM | 76 | 32 | 62 | 38 | 132 | 30.6 | 143.5 |
| Nikita Kucherov | 2024-25 | TBL | 76 | 44 | 51 | 35 | 130 | 36.0 | 127.6 |
| Leon Draisaitl | 2022-23 | EDM | 80 | 52 | 60 | 16 | 128 | 35.7 | 119.1 |
| Nikita Kucherov | 2018-19 | T.B | 82 | 41 | 52 | 34 | 127 | 27.6 | 117.4 |
| Nathan MacKinnon | 2024-25 | COL | 80 | 53 | 50 | 24 | 127 | 40.6 | 148.5 |
| Connor McDavid | 2021-22 | EDM | 80 | 44 | 49 | 30 | 123 | 42.5 | 136.3 |

### 5.14 Records — Top 10 xGoals (saison unique, 40+ matchs)

| Joueur | Saison | Équipe | MJ | Buts | xG | Buts vs xG |
|--------|--------|--------|---:|-----:|---:|-----------:|
| Alex Ovechkin | 2008-09 | WSH | 79 | 56 | 54.7 | -1.4 |
| Zach Hyman | 2023-24 | EDM | 80 | 54 | 52.5 | -1.5 |
| Zach Hyman | 2022-23 | EDM | 79 | 36 | 51.2 | +15.2 |
| Auston Matthews | 2023-24 | TOR | 81 | 69 | 50.8 | -18.2 |
| Brady Tkachuk | 2022-23 | OTT | 82 | 35 | 46.9 | +11.9 |
| Alex Ovechkin | 2014-15 | WSH | 81 | 53 | 45.7 | -7.3 |
| Matthew Tkachuk | 2022-23 | FLA | 79 | 40 | 45.5 | +5.5 |
| David Pastrnak | 2022-23 | BOS | 82 | 61 | 45.4 | -15.6 |
| Connor McDavid | 2022-23 | EDM | 82 | 64 | 45.3 | -18.7 |
| John Tavares | 2022-23 | TOR | 80 | 36 | 45.1 | +9.1 |

---

## 6. Exemples de requêtes

### 6.1 Trouver les meilleurs buteurs d'une saison

```sql
SELECT name, team, games_played, I_F_goals, I_F_points, 
       ROUND(I_F_xGoals, 1) as xGoals
FROM skaters_seasons
WHERE situation = 'all' AND season = 2024 AND games_played >= 20
ORDER BY I_F_goals DESC
LIMIT 20;
```

### 6.2 Calculer le Goals Saved Above Expected (GSAx) des gardiens

```sql
SELECT name, team, games_played, 
       ROUND(goals, 0) as goals_against,
       ROUND(xGoals, 1) as expected_goals_against,
       ROUND(xGoals - goals, 1) as GSAx,
       ROUND(1 - goals / NULLIF(ongoal, 0), 4) as save_pct
FROM goalies_seasons
WHERE situation = 'all' AND season = 2024 AND games_played >= 30
ORDER BY GSAx DESC;
```

### 6.3 Meilleure équipe en possession (Corsi%)

```sql
SELECT name, team, games_played, 
       ROUND(corsiPercentage, 3) as corsi_pct,
       ROUND(xGoalsPercentage, 3) as xGoals_pct,
       ROUND(goalsFor, 0) as GF, 
       ROUND(goalsAgainst, 0) as GA
FROM teams_seasons
WHERE situation = '5on5' AND season = 2024
ORDER BY corsi_pct DESC;
```

### 6.4 Analyse des tirs à haut danger d'un joueur

```sql
SELECT s.shooterName, s.season,
       COUNT(*) as total_shots,
       SUM(CASE WHEN s.shotDistance < 20 THEN 1 ELSE 0 END) as close_shots,
       ROUND(AVG(s.xGoal), 4) as avg_xG,
       SUM(s.goal) as goals,
       ROUND(SUM(s.xGoal), 1) as total_xG
FROM shots s
WHERE s.shooterName = 'Connor McDavid' AND s.season = 2024
GROUP BY s.shooterName, s.season;
```

### 6.5 Trouver les meilleures lignes offensives

```sql
SELECT name, team, games_played, 
       ROUND(icetime / 3600, 1) as hours_together,
       ROUND(goalsFor, 0) as GF, 
       ROUND(goalsAgainst, 0) as GA,
       ROUND(xGoalsPercentage, 3) as xGF_pct,
       ROUND(corsiPercentage, 3) as CF_pct
FROM lines_seasons
WHERE situation = '5on5' AND season = 2024 AND position = 'line' 
      AND games_played >= 20
ORDER BY xGoalsPercentage DESC
LIMIT 15;
```

### 6.6 Performance domicile vs extérieur d'un joueur

```sql
SELECT home_or_away,
       COUNT(*) as games,
       ROUND(AVG(I_F_goals), 3) as avg_goals,
       ROUND(AVG(I_F_points), 3) as avg_points,
       ROUND(AVG(I_F_xGoals), 3) as avg_xG,
       ROUND(AVG(gameScore), 2) as avg_gameScore
FROM skaters_gamelogs
WHERE name = 'Auston Matthews' AND situation = 'all' AND season = 2024
GROUP BY home_or_away;
```

### 6.7 Heatmap des tirs (données pour visualisation)

```sql
SELECT xCordAdjusted, yCordAdjusted, 
       goal, xGoal, shotType, shotDistance
FROM shots
WHERE season = 2024 AND team = 'TOR' AND event IN ('SHOT', 'GOAL')
ORDER BY game_id, time;
```

### 6.8 Comparer un joueur à la moyenne de sa position

```sql
WITH league_avg AS (
    SELECT position,
           AVG(I_F_goals / NULLIF(games_played, 0)) as avg_gpg,
           AVG(I_F_xGoals / NULLIF(games_played, 0)) as avg_xgpg,
           AVG(onIce_corsiPercentage) as avg_cf
    FROM skaters_seasons
    WHERE situation = 'all' AND season = 2024 AND games_played >= 40
    GROUP BY position
)
SELECT s.name, s.team, s.position, s.games_played,
       ROUND(s.I_F_goals / s.games_played, 3) as gpg,
       ROUND(la.avg_gpg, 3) as league_avg_gpg,
       ROUND(s.onIce_corsiPercentage, 3) as cf_pct,
       ROUND(la.avg_cf, 3) as league_avg_cf
FROM skaters_seasons s
JOIN league_avg la ON s.position = la.position
WHERE s.situation = 'all' AND s.season = 2024 AND s.games_played >= 40
ORDER BY s.I_F_goals DESC
LIMIT 20;
```

### 6.9 Efficacité en avantage numérique par équipe

```sql
SELECT name, team, games_played,
       ROUND(goalsFor, 0) as PP_goals,
       ROUND(xGoalsFor, 1) as PP_xGoals,
       ROUND(shotsOnGoalFor, 0) as PP_SOG,
       ROUND(goalsFor / NULLIF(shotsOnGoalFor, 0) * 100, 1) as PP_shooting_pct,
       ROUND(iceTime / 3600, 1) as PP_hours
FROM teams_seasons
WHERE situation = '5on4' AND season = 2024
ORDER BY PP_goals DESC;
```

### 6.10 Jointure joueurs + stats pour profil complet

```sql
SELECT p.name, p.position, p.nationality, p.height, p.weight, p.birthDate,
       s.team, s.games_played, s.I_F_goals, s.I_F_points, 
       ROUND(s.I_F_xGoals, 1) as xGoals,
       ROUND(s.gameScore, 1) as gameScore,
       ROUND(s.onIce_corsiPercentage, 3) as CF_pct
FROM players p
JOIN skaters_seasons s ON p.playerId = s.playerId
WHERE s.situation = 'all' AND s.season = 2024 AND s.games_played >= 40
ORDER BY s.I_F_points DESC
LIMIT 20;
```

---

## 7. Notes et limitations

### 7.1 Source des données

Les données proviennent de MoneyPuck / NHL play-by-play et incluent des modèles de expected goals (xG) pré-calculés.

### 7.2 Format de date

- `gameDate` est stocké en format BIGINT `YYYYMMDD` (ex: `20241015`). Pour le convertir :
  ```sql
  SELECT CAST(CAST(gameDate AS VARCHAR) AS DATE) as date_proper FROM skaters_gamelogs;
  ```

### 7.3 Codes d'équipes

Certaines équipes ont changé de code au fil des saisons :

| Équipe | Ancien code | Nouveau code | Notes |
|--------|-------------|-------------|-------|
| Tampa Bay | T.B | TBL | |
| San Jose | S.J | SJS | |
| New Jersey | N.J | NJD | |
| Los Angeles | L.A | LAK | |
| Arizona/Phoenix | PHX → ARI | UTA | Déménagé à Utah en 2024-25 |
| Atlanta | ATL | WPG | Devenu Winnipeg en 2011 |
| Seattle | — | SEA | Expansion 2021-22 |
| Vegas | — | VGK | Expansion 2017-18 |

### 7.4 Saisons raccourcies

- **2012-13** : Lockout — saison de 48 matchs (au lieu de 82)
- **2019-20** : COVID — saison écourtée puis bulle de playoffs
- **2020-21** : COVID — saison de 56 matchs, divisions réalignées

### 7.5 Valeurs nulles

Toutes les colonnes acceptent les valeurs NULL. Les NaN sont possibles dans les colonnes numériques pour les cas où une métrique n'est pas applicable.

### 7.6 Multiplicité des lignes par situation

Chaque combinaison (joueur, match) génère **jusqu'à 5 lignes** (une par `situation`). Filtrer par `situation='all'` pour obtenir les totaux du match.

### 7.7 Performance

DuckDB est optimisé pour les requêtes analytiques colonnes. Les requêtes sur `shots` (2M+ lignes) et `skaters_gamelogs` (3.9M+ lignes) s'exécutent en quelques secondes sans index.

### 7.8 Clés de jointure

| Jointure | Clé |
|----------|-----|
| `players` ↔ `skaters_*` | `playerId` |
| `players` ↔ `goalies_*` | `playerId` |
| `skaters_gamelogs` ↔ `teams_gamelogs` | `gameId` + `playerTeam` = `team` |
| `shots` ↔ `skaters_gamelogs` | `shooterPlayerId` = `playerId` + `game_id` = `gameId` |
| `shots` ↔ `goalies_gamelogs` | `goalieIdForShot` = `playerId` + `game_id` = `gameId` |

---

> *Documentation générée le 2026-05-19 à partir de l'analyse complète de `nhl_database.duckdb`*
