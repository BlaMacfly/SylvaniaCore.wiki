# Corriger le contenu

**C'est la page la plus utile du wiki.** Elle recense les **classes de bugs récurrentes** de ce core —
celles qui reviennent zone après zone — et la méthode pour les trouver. Chacune vaut des dizaines de
correctifs.

---

## 1. Les scripts C++ non rattachés

> **La classe de bug la plus rentable de ce core** : du code C++ parfaitement écrit qui ne s'exécute
> jamais. Trois occurrences trouvées en une soirée sur la seule campagne Chasseur de démons.

### Trois variantes, par ordre de fréquence

**a) `creature_template.ScriptName` vide** alors qu'une IA C++ existe.
Sur `zone_mardum.cpp` : **29 scripts déclarés, 12 seulement rattachés.**
*Symptôme typique* : une quête ne se valide pas, parce que le crédit accordé par le `JustDied()` du
script n'est jamais donné.

**b) `ScriptName` mal orthographié**, pointant sur un nom inexistant — par exemple
`npc_mardum_doom_commander_beliash` au lieu de `npc_doom_commander_beliash`.

> 🔴 **Ce core ne journalise AUCUN avertissement pour un ScriptName inconnu.** Rien au démarrage, rien
> dans les logs. Il faut aller le chercher.

Variante vicieuse rencontrée sur Khadgar (`86563`, commit `af6b59eb`) : **un ScriptName fantôme en
cachait un vrai** — le champ était rempli, donc l'audit « champ vide » ne le voyait pas.

**c) Hook mort dans `ScriptMgr`** : déclaré, défini… et **appelé de nulle part**.
Cas avéré : `ScriptMgr::OnCompleteQuestChoice`. Le seul hook réellement invoqué pour les PlayerChoice
est **`OnPlayerChoiceResponse`**, depuis `QuestHandler.cpp`.
*Vérifiez systématiquement qu'un hook est appelé avant de croire qu'un script tourne.*

### Méthode de détection

À refaire sur chaque zone testée :

```bash
grep -oE 'RegisterCreatureAI\([a-zA-Z_0-9]+\)|CreatureScript\("[a-zA-Z_0-9]+"\)|GameObjectScript\("[a-zA-Z_0-9]+"\)' \
     src/server/scripts/<...>/zone_<zone>.cpp
```

puis comparer à `creature_template.ScriptName` et `gameobject_template.ScriptName`. Les entrées sont
documentées en commentaire `// <entry> - <nom>` au-dessus de chaque `struct` / `class`.

**Ne devinez jamais une entrée.** Déduisez-la des données : position relative aux PNJ liés, GUID
consécutifs, ou l'objectif de quête qui cible explicitement l'objet.

### ⚠️ Avant de rattacher : comparer au SmartAI existant

Deux cas rencontrés où il fallait **ne rien faire** : `npc_mardum_allari` (94410) et
`npc_mardum_sevis_brightflame_shivarra` (99915) sont des ébauches de ~12 lignes marquées `// TEMP FIX`,
alors que leur SmartAI (6 et 12 lignes) implémente **tout** le mécanisme. Les rattacher aurait cassé ce
qui marchait.

> **Règle** : rattacher seulement si le C++ est un **sur-ensemble strict** du SmartAI, ou si le PNJ est
> totalement inerte.

`FactorySelector::selectAI` teste le **ScriptName AVANT l'AIName** : laisser `AIName = 'SmartAI'` en
place sert donc de filet de sécurité.

### Rappel

La liaison des noms de scripts est **figée au démarrage**. `reload creature_template` refuse d'ajouter
une entrée nouvelle (« you can not add new creatures without restarting ») et ne relie pas un
`ScriptName` fraîchement posé. **Redémarrage obligatoire.**

---

## 2. Les hooks de sorts morts au boot

Au démarrage, le core journalise chaque script de sort dont le hook ne correspond à aucun effet DBC :

```bash
grep "did not match dbc effect data" /chemin/vers/Server.log
```

**212 messages uniques** toutes classes confondues au relevé d'août 2026 — c'est une **liste de travail
directement exploitable** : chaque ligne est une mécanique de classe qui ne fonctionne pas.

**Extraire depuis la bonne ligne.** Ces erreurs sont émises **avant** `World initialized` : partez de
`Using configuration file`, pas de `World initialized`, sinon vous n'en voyez aucune.

**Faux positifs à connaître** : un script partagé entre deux sorts fait logger à chaque sort le hook de
l'autre (exemple : *Pèlerinage zen*).

État du chantier : [[Chantiers en cours|Chantiers-en-cours]].

---

## 3. Les fonctions débranchées par un `return;`

`BotAIFly::UpdateFly` commençait par un `return;` sec en tête de corps.

> **Réflexe à avoir dans ce core** : avant de déboguer une fonction qui « ne fait rien », **lisez sa
> première ligne**.

---

## 4. Les quêtes sans objectif

**11 191 quêtes sur 29 013** n'ont aucune ligne dans `quest_objectives` (2 672 sous l'ID 12000,
1 282 entre 12000 et 25999, 7 237 au-delà de 26000).

### ⚠️ Le piège à connaître avant d'auditer

Une quête sans objectif n'est **pas forcément cassée**. Celles qui portent
`quest_template_addon.SpecialFlags = 2` (`QUEST_SPECIAL_FLAGS_EXPLORATION_OR_EVENT`) n'ont
**volontairement** aucun objectif : elles ne se terminent que si un script appelle explicitement
l'événement de quête. **Y ajouter une ligne dans `quest_objectives` serait une erreur.**

### Symptôme caractéristique quand le script manque

**Le client affiche la quête comme terminée** (aucun objectif à remplir) **mais le rendeur la refuse** :
le serveur attend un signal qui n'arrive jamais. C'était le cas de la quête 9977 (Mogor, Anneau du sang
de Nagrand — commit `cde796b2`).

### Le motif SmartAI correct

```
event_type  = 6    -- à la mort
action_type = 15   -- CALL_AREAEXPLOREDOREVENTHAPPENS, param1 = ID de quête
target_type = 16   -- SMART_TARGET_INVOKER_PARTY (crédite tout le groupe du tueur)
event_flags = 513
```

Voir aussi `action_type = 26` (`CALL_GROUPEVENTHAPPENS`).

### Audit restant

Isoler les quêtes réellement cassées : celles qui ont **un donneur, un rendeur et un texte d'objectif**
tout en n'ayant **aucun objectif technique ET pas de `SpecialFlags = 2`**.

> `reload smart_scripts` ne recharge que le magasin : les créatures **déjà vivantes** gardent l'ancien
> script jusqu'à leur respawn.

---

## 5. Le butin

### Lire les tables officielles

Les tables de butin de Wowhead sont **rendues en JavaScript**. Conséquences :

- `curl` reçoit un **403** ;
- une simple récupération de page renvoie « aucun butin » — un **faux négatif** qui a déjà fait conclure
  à tort qu'un PNJ ne lâchait rien.

**Le seul moyen qui fonctionne** : un navigateur piloté, puis une récupération depuis la page elle-même
(même origine, donc pas de blocage) :

```js
const html = await (await fetch('/npc=' + n)).text();
const m = html.match(/new Listview\(\{template:\s*'item',\s*id:\s*'drops'[\s\S]*?data:\s*(\[[\s\S]*?\])\}\);/);
JSON.parse(m[1]).map(d => d.id + '@' + (100 * d.count / d.outof).toFixed(2));
```

`count / outof` donne le taux réel. **L'absence de bloc `drops` signifie vraiment « ne lâche rien ».**

### À écarter systématiquement

- Les identifiants d'objets **> ~150 000** : extensions postérieures à Legion, inexistants en 7.3.5.
- Les taux à `0.00` : échantillon trop faible, ce n'est pas une donnée.
- **Les pourcentages en général** — ce sont des moyennes de relevés joueurs sur toute l'extension.
  Réaligner nos taux dessus est un **choix de réglage**, pas une correction de bug.
  👉 **Corrigez les objets manquants, pas les taux.**

### Vérifier qu'un objet existe côté serveur

Il n'y a **pas de table `item_template`** : les objets vivent dans les DB2. Le test empirique, sans
risque : ajoutez la ligne, redémarrez, puis cherchez dans le log du monde —

```
Table 'creature_loot_template' Entry X Item Y: item entry not listed in 'item_template' - skipped
```

La ligne est ignorée sans casse. *(`DBErrors.log` est vide depuis juin ; tout part dans le log du
monde.)*

---

## 6. Le phasage et l'invisibilité de quête

### 🔴 Réflexe n°1 sur « les PNJ ont disparu » : FAIRE RELOG AVANT DE CREUSER

L'état de phase d'un joueur peut devenir **résiduel en mémoire**.
`PhasingHandler::OnConditionChange` (appelé par certains scripts à la remise de quête) ne fait que
déplacer les phases entre l'actif et le supprimé selon les conditions — il **ne recalcule pas** les
phases d'aire. **Seule une reconnexion refait le calcul complet.**

Cas vécu (fin de Mardum, quête 38728) : toute la troupe illidari était spawnée et vivante à 2 m du
joueur, **invisible pour lui**. Le relog a tout rétabli — après avoir éliminé à tort plusieurs pistes
coûteuses (conditions de phase, invisibilité de quête, despawn réel).

Vérifiez aussi les **auras de phase résiduelles** dans `character_aura` (sorts `SPELL_PHASE_*` du type
59073 / 59074 / 59087…) posées par les scripts et jamais retirées.

Correctif de fond appliqué (commit `68c10fa6`) : `UpdateAreaDependentAuras()` n'était appelée qu'au
changement d'aire ; elle l'est désormais aussi en fin de `RewardQuest` et `AddQuest`.

### « Plus aucune quête disponible » → invisibilité de quête

L'Île Vagabonde et d'autres zones utilisent ce mécanisme : le PNJ porte une aura
« Quest Invisibility N » (ex. 82343 = groupe 4) et le joueur doit avoir le « See Quest Invis N »
correspondant (ex. 104566), accordé par la table `spell_area` selon le statut d'une quête.

Réflexes, dans l'ordre :

1. `character_aura` du joueur ;
2. `creature_addon` / `creature_template_addon` du PNJ ;
3. `spell_area` — colonnes `quest_start` / `quest_end` et masques de statut (`1 << QuestStatus`) ;
4. demander au joueur un `.gps` pour connaître son **areaId** réel.

---

## 7. Les quêtes jumelles de spécialisation

**1 488 paires de quêtes** partagent titre, prérequis et races autorisées. Beaucoup s'affichent en
double parce qu'elles sont des variantes de spécialisation.

La solution est le type de condition **53** ajouté au core — méthode et règle de formulation dans
[[Autres customs|Autres-customs]].

---

## Doctrine générale

1. **Corriger à la source**, côté données ou côté core. Jamais de contournement MJ.
2. **Sauvegarder avant de modifier la base.** `mysqldump` systématique.
3. **Vérifier en jeu.** Le client ment : phases résiduelles, cache, barre de vie mise à jour par le
   combat log. La vérité est en base, après `saveall`.
4. **Tracer avec des sondes.** La méthode qui a payé sur tous les chantiers difficiles :
   `TC_LOG_ERROR("misc", "PREFIXE ...")` temporaires **à chaque étage** (réception → nature de l'IA →
   conditions → machine à états), croisées avec les observations du joueur, puis retirées avant le
   commit.
5. **Versionner le SQL** dans `sql/sylvania/`, avec son `_ROLLBACK.sql` quand le patch est risqué.
