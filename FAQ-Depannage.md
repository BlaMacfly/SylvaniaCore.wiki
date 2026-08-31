# FAQ — Dépannage

Les symptômes les plus fréquents, avec le réflexe correct **avant** de creuser.

---

## Le client reste bloqué sur l'écran de chargement

**D'abord : ces deux messages ne sont PAS la cause.** Ils apparaissent sur tous les serveurs de cette
lignée, à chaque connexion :

```text
Client tried to call not implemented method ResourceService.GetContentHandle
Received not handled opcode [CMSG_GET_ACCOUNT_CHARACTER_LIST ...]
```

`ResourceService` est un service Battle.net resté à l'état d'ébauche en amont, et
`CMSG_GET_ACCOUNT_CHARACTER_LIST` est délibérément `STATUS_UNHANDLED` dans
`Server/Protocol/Opcodes.cpp`.

**Les vraies causes, dans l'ordre de probabilité :**

1. 🔴 **Base `world` ou `hotfixes` mal importée** — typiquement, les fichiers de `sql/base/dev/` ont été
   importés : ce sont des tables **vides**. Le serveur démarre, le client bloque.
2. **Cache client** — videz le dossier `Cache/` du client.
3. **Données extraites** — `dbc/`, `maps/`, `vmaps/`, `mmaps/`, `cameras/`, `gt/` doivent provenir d'un
   client **7.3.5 build 26972**, et `DataDir` doit pointer sur le dossier qui les contient.
4. **`DBErrors.log` et les lignes de démarrage du worldserver** nomment la table fautive.

Voir [[Bases de donnees|Bases-de-donnees]].

---

## « Les PNJ ont disparu »

### 🔴 FAIRE RELOG AVANT DE CREUSER

L'état de phase d'un joueur peut devenir **résiduel en mémoire**.
`PhasingHandler::OnConditionChange` (appelé par certains scripts à la remise de quête) déplace les
phases entre l'actif et le supprimé, mais **ne recalcule pas** les phases d'aire. **Seule une
reconnexion refait le calcul complet.**

Cas vécu : toute la troupe illidari était spawnée et vivante **à 2 m du joueur**, invisible pour lui.
Le relog a tout rétabli — après plusieurs heures passées sur de fausses pistes.

Si le relog ne suffit pas :

- **auras de phase résiduelles** dans `character_aura` (sorts `SPELL_PHASE_*` : 59073, 59074, 59087…) ;
- **invisibilité de quête** : le PNJ porte « Quest Invisibility N », le joueur doit avoir le
  « See Quest Invis N » correspondant, accordé par `spell_area` selon le statut d'une quête.

Méthode complète : [[Corriger le contenu|Corriger-le-contenu]].

---

## « Plus aucune quête disponible chez ce PNJ »

Trois pistes, dans l'ordre :

1. **Invisibilité de quête** (ci-dessus) — `character_aura`, `creature_addon`, `spell_area`.
2. **Quête jumelle de spécialisation** — les deux variantes s'annulent ou s'affichent en double.
   Voir [[Autres customs|Autres-customs]].
3. **`npcflag = 0`** sur le spawn. ⚠️ Un changement de `npcflag` **exige un redémarrage** : le
   rechargement à chaud met à jour le modèle, pas les créatures déjà apparues.

⚠️ **Le bon donneur d'une quête n'est pas n'importe quel PNJ du même nom.** Sur le Caveau des
Gardiennes, **onze Kayn** existent sur la carte et un seul portait un drapeau de donneur : c'est celui du
**point de ralliement**, pas un figurant du parcours.

---

## « Je reste bloqué au chargement sur mon personnage »

Regardez `characters.map` et `characters.instance_id`. Un personnage déconnecté **à l'intérieur d'un
scénario ou d'une instance** se retrouve orphelin après un redémarrage : l'instance est détruite,
`instance_id` vaut 0 sans lien dans `character_instance`.

```sql
SELECT c.guid, c.name, c.map, c.instance_id, it.script
FROM   characters c
JOIN   world.instance_template it ON it.map = c.map
WHERE  c.online = 0;
```

**Correctif : déplacez-le vers un endroit d'où il peut CONTINUER**, pas simplement vers un endroit sûr.

> ⚠️ **Erreur commise** : renvoyer le joueur à son `character_homebind` (sur Mardum) — or le trajet
> Mardum → Caveau des Gardiennes est **à sens unique et consommé par la quête 38729**. Le joueur s'est
> retrouvé dans une impasse et il a fallu tout recommencer.

Cherchez d'abord le **point d'entrée réel** de la zone dans `spell_target_position` (ici : sort 192141 →
carte 1468, `4325.94 / -620.21 / -281.41`).

Faites l'`UPDATE` **pendant que le joueur est hors ligne** (`online = 0`), sinon sa déconnexion écrasera
la modification. Notez l'ancienne position.

⚠️ **Deux faux positifs dans cette requête** :

- les dizaines de personnages sur les **cartes 529 et 628** sont les [[bots de champ de
  bataille|Module-PlayerBots]], pas des joueurs bloqués ;
- une carte de scénario avec `instance_id = 0` **n'est pas bloquante en soi** — Mardum (1481) se
  recharge très bien ainsi. Seul le Caveau des Gardiennes (1468) posait problème, et la différence n'a
  jamais été élucidée.

---

## « Ce boss est infaisable »

### 🔴 Vérifiez le mode de lancement AVANT les statistiques

Bastillax lançait ses trois sorts avec `triggered = true`, ce qui les rendait **instantanés et non
interruptibles** alors qu'ils ont 2 à 5 s d'incantation. Son bouclier d'esquive à 100 % montait
instantanément toutes les 6 secondes → boss intouchable. **Ses statistiques étaient pourtant
parfaitement authentiques.**

Autres pistes :

- **Le script est-il seulement rattaché ?** Voir [[Corriger le contenu|Corriger-le-contenu]].
- **`SMART_EVENT_DAMAGED` avec `max = 0` ne se déclenche jamais** (le test est `var0 > max`). Seize
  lignes de ce type dormaient sur les démons du Caveau. **Classe de bug à chercher ailleurs.**
- **Solocraft** : `Solocraft.Enable` et `DamagePct` conditionnent la mise à l'échelle en petit effectif.

---

## « J'ai traduit et c'est toujours en anglais »

Deux causes, presque toujours :

1. Les chaînes localisées des **DB2** sont chargées **au boot** → **redémarrez le serveur**.
2. Le client **met en cache** ce qu'il a reçu → **videz son dossier `Cache/`**.

Et vérifiez que vous avez écrit dans la **bonne colonne** : le serveur ne sert que **enUS**, donc le
français va dans la colonne de base, **pas** dans la table `_locale`.

Voir [[Localisation francaise|Localisation-francaise]].

---

## « Ce PNJ ne lâche rien »

Avant de conclure, vérifiez **comment** vous avez lu la table officielle. `curl` reçoit un **403** de
Wowhead et une récupération de page simple renvoie « aucun butin » — c'est un **faux négatif**.

⚠️ Wowhead bloque aussi en **403 vers 150 requêtes rapprochées** : un lot entier revient vide, ce qui
ferait conclure à tort que des boss majeurs n'ont pas de butin. **Vérifiez toujours le code de statut**,
et travaillez par lots de 10 avec ~1,2 s de pause.

Méthode qui fonctionne : [[Corriger le contenu|Corriger-le-contenu]].

---

## « Ce joueur semble invulnérable »

Historiquement, le core amont **auto-activait `CHEAT_GOD` au login de tout compte GM**, même en
`.gm off` — corrigé (commit `7f2fe998`) en supprimant la ligne dans `Player::LoadFromDB`.

Deux leçons durables :

- **La barre de vie du client 7.3.5 est mise à jour par les paquets de combat log** en plus des mises à
  jour de champs. Un affichage qui bouge **ne prouve pas** que le serveur applique les dégâts.
- **Vérifiez la vérité serveur** : `saveall` puis `SELECT health FROM characters WHERE …`.

---

## « Le serveur a crashé »

Commencez par écarter les **faux crashs** : toute pile finissant par
`World::~World → WorldSession::~WorldSession → DatabaseWorkerPool::Execute → __run_exit_handlers`
est le chemin d'arrêt normal.

Voir [[Diagnostic des crashs|Diagnostic-des-crashs]].

---

## « Mon correctif SQL n'a aucun effet »

| Vous avez modifié | Il faut |
| --- | --- |
| `ScriptName` (créature ou objet) | **Redémarrer** — la liaison est figée au démarrage |
| Une **nouvelle** entrée `creature_template` | **Redémarrer** (`reload` la refuse explicitement) |
| `npcflag` d'un spawn | **Redémarrer** — le rechargement met à jour le modèle, pas les créatures vivantes |
| `smart_scripts` | Respawn de la créature, ou redémarrage |
| Chaînes localisées de DB2 | Redémarrage **+ vidage du cache client** |
| `conditions`, `locales_*` | `reload <table>` suffit |
