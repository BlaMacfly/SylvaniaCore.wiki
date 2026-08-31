# Commandes en jeu

---

## Ordres aux playerbots

> ⚠️ **N'écrivez pas un nouveau système d'ordres.** `BotGroupAI::ProcessBotCommand`
> (`src/server/game/AI/PlayerAI/BotGroupAI/BotGroupAI.cpp:640`) en implémente déjà un complet. Il a été
> découvert *après* avoir commencé à en réécrire un.

### Deux canaux

| Canal | Qui peut parler | Où |
| --- | --- | --- |
| **Groupe** | le **chef de groupe** uniquement | `ChatHandler.cpp:369` ne relaie que `CHAT_MSG_PARTY_LEADER` vers `Group::ProcessGroupBotCommand` |
| **Chuchotement** | l'employeur, à un bot précis | `ChatHandler.cpp:301` |

### ⚠️ Tous les ordres prennent le préfixe `!`

Depuis l'ajout du [[dialogue LLM|Module-Mercenaires]] (18/08/2026), un ordre s'écrit `!follow`, pas
`follow`. Sans le préfixe, un mot comme « stop » au milieu d'une phrase figeait le mercenaire.
**Toute documentation antérieure est périmée.**

### Les ordres

| Ordre | Effet |
| --- | --- |
| `!summon` | Téléporte le bot auprès de son maître |
| `!follow` | Reprend le suivi |
| `!stop` | Reste sur place |
| `!flee` | Fuit le combat |
| `!attack` | Attaque la cible sélectionnée du maître |
| `!rite` | Lance le sort de rituel |
| `!<spellId>` | Force un sort connu |
| `!c` | Liste le contenu de ses sacs |
| `!e` *+ lien d'objet* | Équipe |
| `!ue` *+ lien d'objet* | Retire |
| `!s` *+ lien d'objet* | Donne |
| `!u` *+ lien d'objet* | Utilise |
| `!destroy` *+ lien d'objet* | Détruit |
| `!talent 1-3` | Change de branche de talents |
| `!setting` | Remise à niveau + rééquipement complet |

### Ciblage par préfixe (canal de groupe)

Par **rôle** : `@tank` · `@heal` · `@dps` · `@melee` · `@ranged`

Par **classe**, en pinyin (héritage de l'amont chinois) :

| Préfixe | Classe | | Préfixe | Classe |
| --- | --- | --- | --- | --- |
| `@zs` | Guerrier | | `@dk` | Chevalier de la mort |
| `@qs` | Paladin | | `@sm` | Chaman |
| `@lr` | Chasseur | | `@fs` | Mage |
| `@dz` | Voleur | | `@ss` | Démoniste |
| `@ms` | Prêtre | | `@xd` | Druide |

Sans préfixe, l'ordre vaut pour **toute la compagnie**. Exemple : `!@heal stop`.

### ⚠️ Accusés de réception illisibles

Les confirmations envoyées par le core sont chuchotées en **chinois GBK mal converti**
(`consoleToUtf8` appliqué à des littéraux déjà cassés). Elles sont illisibles en jeu.
C'est un chantier ouvert — voir [[Chantiers en cours|Chantiers-en-cours]].

### Trois pièges corrigés (commit `5aeeb91c`)

Aucun n'était visible depuis le code seul :

1. **`stop` n'arrêtait rien.** Le suivi est un générateur `MoveFollow` du `MotionMaster`, que
   `ClearMovement()` ne retire pas — il faut **vider la pile de mouvement**.
2. **Le téléport aboutissait côté serveur mais pas côté client.** Les positions étaient identiques en
   base, et pourtant les clients voisins ne voyaient pas le bot bouger : l'étape finale de
   `BotAITeleport::Update` diffusait un paquet portant un opcode **CLIENT** (`CMSG_MOVE_FALL_LAND`).
   Corrigé par `DestroyForNearbyPlayers()` + `UpdateObjectVisibility(true)`.
3. **Jamais de `TeleportTo` direct sur un bot depuis un module.** Passez par l'ordre `summon` de l'IA :
   seul `BotAITeleport` simule l'accusé de réception qu'un bot sans client ne peut pas envoyer.

### Montures (commit `70e47be8`)

La monture d'un bot de groupe calque celle du maître (à pied / terrestre / vol). Deux pièges du core
découverts au passage :

- `TryUpMount()` ne savait que **monter**, jamais descendre — d'où les bots éternellement en selle. Le
  démontage doit passer par `RemoveAurasByType(SPELL_AURA_MOUNTED)` : la monture portée peut venir de
  l'IA de terrain et ne pas être `m_UseMountID`.
- `BotAIFly::UpdateFly` était **désactivée par un `return;` sec en tête de corps**. Réflexe à avoir dans
  ce core : *avant de déboguer une fonction qui « ne fait rien », lisez sa première ligne.*

---

## Configurer le dialogue des mercenaires

```
!api <fournisseur> <modèle> <clé> [adresse]
!api off
```

Détails, fournisseurs et pièges : [[Module Mercenaires|Module-Mercenaires]].

---

## Commandes GM du Siège des Capitales

`.siege status` · `.siege start` · `.siege stop` · `.siege recruit` · `.siege history`
(permission `RBAC_PERM_COMMAND_EVENT`).

---

## Commandes de diagnostic utiles

Ces commandes servent au **débogage**, pas à contourner un bug. Rappel de la doctrine du royaume : un
bug se corrige à la source, jamais avec `.quest complete`.

| Commande | Usage en débogage |
| --- | --- |
| `.gps` | **Purement informative** : donne l'`areaId` réel du joueur. Indispensable, car `area_table` de `dc_hotfixes` est vide — les noms d'aires vivent dans les DB2 sur disque. |
| `.npc add <entry>` | Poser un PNJ custom (les portails de mercenaires sont posés ainsi) |
| `.npc info` | Entrée, GUID, faction, flags, ScriptName du PNJ ciblé |

### Console du worldserver

| Commande | Effet |
| --- | --- |
| `saveall` | **Écrit l'état des joueurs en base** — le seul moyen d'obtenir la vérité serveur |
| `announce <texte>` | Annonce à tous |
| `server shutdown <secondes>` | Arrêt propre |
| `reload <table>` | Recharge une table (attention aux limites — voir [[Bases de donnees\|Bases-de-donnees]]) |

> **`saveall` est l'outil de diagnostic le plus important du serveur.** Le client 7.3.5 met à jour la
> barre de vie depuis les paquets de *combat log* en plus des mises à jour de champs : un affichage qui
> bouge **ne prouve pas** que le serveur applique les dégâts. La vérité est en base, après `saveall`.
