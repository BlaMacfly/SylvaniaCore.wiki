# Chantiers en cours

État au **31/08/2026**. Cette page dit **ce qui est ouvert, ce qui est clos, et ce qui est une impasse
connue** — pour ne pas refaire des recherches déjà faites.

---

## 🔴 Ouverts — gros gisements

### Le Rivage brisé

**Le chantier le plus lourd du projet.** Comparaison d'échelle : la zone Chasseur de démons comptait
6 bloquants sur 42 quêtes ; ici, **23 objectifs orphelins + 4 PNJ jamais apparus + 3 quêtes sans
donneur**, sur 43 quêtes.

Périmètre : tri **7543** (zone Rivage brisé, carte 1220) hors quêtes mondiales, + tri **-428**
(campagne Legionfall), + la chaîne du scénario d'introduction.

> ⚠️ **Premier filtre indispensable** : sur les 102 quêtes du tri 7543, **86 sont des quêtes mondiales**
> (`QuestInfoID` 109–146, voir `Quest::IsWorldQuest`). Elles n'ont **ni donneur ni récepteur par
> construction**. Sans ce filtre, l'audit remonte 55 faux positifs.

Bloquants principaux :

- **Quatre chefs de faction déclarés donneurs mais sans aucune ligne dans `creature`** — Anduin
  `100973` / `100429`, Sylvanas `101035` / `100866`. Tout le retour en capitale après la défaite du
  Rivage brisé est donc inaccessible.
- **23 objectifs obligatoires sans aucune source** sur 12 quêtes (ni créature apparue, ni `KillCredit`,
  ni `smart_scripts` action 33, ni script C++ rattaché).
- **Trois quêtes de campagne sans donneur ni récepteur** : 45102, 46730, 46734.

**⚠️ Deux cartes, pas une.** `1460` = « La bataille du rivage Brisé » (scénario 786, intro 7.0),
couverte par notre `scenario_broken_shore_intro.cpp`. `1666` = l'assaut 7.2, dont notre
`instance_template` déclare le script **`scenario_7.2_broken_shore_intro` — un nom fantôme qui n'existe
nulle part dans le core**.

Beaucoup de correctifs ont déjà été poussés (phase, factions, modèles, immunités, compteurs de l'étape 1,
593 créatures et 59 objets placés). Voir `git log --oneline | grep "Rivage brise"` et
`chantiers/rivage_brise/`.

### Les hooks de sorts morts au boot

**~38 hooks de classes** + **~170 hooks de scripts de donjons / raids / génériques** subsistent au
démarrage. Chaque ligne est une mécanique qui ne fonctionne pas.

```bash
grep "did not match dbc effect data" Server.log
```

Liste partielle côté classes : démoniste (life_tap, demonic_empowerment, darkglare, demonbolt,
soul_swap, shadow_bulwark), mage (flame_on), druide (omen_of_clarity, thrash_bear,
blessing_of_elune), prêtre (vampiric_touch, leap_of_faith), voleur (nerve_strike, nightstalker),
guerrier (ravager, victorious, focused_rage, rallying_cry), DH (glide, fiery_brand, fury_refiller),
DK (soul_reaper, icy_touch).

Méthode : [[Corriger le contenu|Corriger-le-contenu]].

### Les quêtes sans objectif

**11 191 quêtes sur 29 013.** L'audit n'a pas encore été mené : il faut isoler celles qui ont un
donneur, un rendeur et un texte d'objectif **tout en n'ayant aucun objectif technique ET pas de
`SpecialFlags = 2`**. Voir [[Corriger le contenu|Corriger-le-contenu]].

### Les textes de remise de quête

| Contenu | Total | Traduits |
| --- | --- | --- |
| Textes de **remise** | 11 978 | **138** |
| Textes d'**attente** | 7 213 | **17** |

Très visible partout sur le serveur. Wowhead les possède mais en JavaScript : il faut un navigateur
piloté. Voir [[Localisation francaise|Localisation-francaise]].

### Les quêtes jumelles de spécialisation

**1 488 paires** partagent titre, prérequis et races autorisées. L'outil existe
([[type de condition 53|Autres-customs]]), le passage en masse reste à faire.

---

## 🟠 Ouverts — plus ciblés

| Sujet | État |
| --- | --- |
| **Siège des Capitales** | E10 Orgrimmar (waypoints 2000-2099) + équilibrage final, puis activation |
| **BG BotFill** | Persistance d'objectif par événement (au lieu du verrou 15 s) ; routes via `aiwaypoints.link` (colonne vide) ; captures de drapeaux **jamais validées en jeu** |
| **BG Cataclysm+** | Pas de commandant pour Twin Peaks, Silvershard, Kotmogu, Deepwind, Seething Shore |
| **Accusés de réception des bots** | Chuchotés en **chinois GBK mal converti**, illisibles en jeu |
| **Injections SQL de texte joueur** | Le cas connu (apostrophe chuchotée à un bot) est corrigé, **la classe de bug reste à auditer** |
| **Pointeurs membres jamais alloués** | `m_playerStorage` corrigé ; chercher les autres du même type |
| **Textes en russe dans `playerchoice`** | Choix 234 traduit ; restent **237, 238, 247/262/265/280** — ce dernier groupe est le choix d'arme prodigieuse, **toutes classes** |
| **Butin d'instance** | 76 boss sur 93 ont désormais une table (contre 39). 17 restants, dont plusieurs légitimement vides |
| **Brasserie Brune-d'Orage** | Nombreux correctifs poussés ; **six causes éliminées, cause racine du blocage initial non trouvée** |
| **Crashs `Unit::GetAPMultiplier`** | Chemin de re-level / changement de spé des bots, non résolu |

---

## 🔵 En veille — dépend d'un tiers

### Montgolfière de Shen-zin Su (quête 29791)

**À surveiller en priorité.** Si *FlyingPhoenix* (ArgusCore) publie un correctif sur cette montgolfière
ou sur le mouvement des véhicules avec passager, **le transcrire en priorité**.

*Le bug* : la montgolfière (créature 55649, VehicleId 1820) suit correctement ses 21 points de passage
**côté serveur** — vérifié par sonde, la position du joueur assis colle à 3 m près. Mais **le client
affiche un trajet totalement différent** (part vers l'est au lieu du nord-ouest). Désynchronisation
réelle, confirmée en croisant la sonde serveur et des coordonnées relevées image par image.

*Pistes éliminées par la mesure* — ne pas les refaire : drapeau `VEHICLE_SEAT_FLAG_CAN_CONTROL`
(aucun siège du véhicule 1820 ne le porte) ; conflit de sièges ; course à l'embarquement ; état de vol
(`bytes1 = 0x03000000`, correct) ; repli socket realm ; clics d'embarquement parasites.

*Piste jamais explorée, à reprendre en premier* : **ce que le serveur ENVOIE réellement** — le contenu
du paquet de spline / `MoveSplineInit` — par opposition à sa position interne. C'est l'angle mort de
toute l'investigation.

*Contournement en place* (SQL seul, réversible) : `WP_START` est remplacé par crédit 55939 →
téléportation au point d'atterrissage officiel → despawn. La quête est terminable ; le survol
panoramique est perdu. **Les 21 points de passage authentiques restent intacts en base**, validés au
mètre près : il suffira de réactiver `WP_START` le jour où la désync sera corrigée.

---

## ✅ Clos

| Chantier | Résultat |
| --- | --- |
| **Caveau des Gardiennes** | ✅ Campagne terminable de bout en bout (22/08/2026), validé en jeu. 26 scripts déclarés, **1 seul était rattaché** au départ → 11 rattachés, le reste laissé orphelin **volontairement** (leur cible a un SmartAI actif) |
| **Campagne Chasseur de démons** | ✅ 42 quêtes auditées, 6 blocages restants corrigés ; traduction française intégrale (174 chaînes rédigées) |
| **Transcription ArgusCore** | ✅ 22 correctifs réels retenus sur 156 commits triés — moteur, réseau, Moine, DK, Chaman, Paladin, DH, Prêtre, Chasseur, Guerrier, Druide |
| **Butin des donjons de Pandarie** | ✅ 812 lignes ajoutées, 54 créatures servies (contre 5) ; nettoyage de 1 648 lignes pointant vers des objets inexistants |
| **Corruption de tas / double libération de `Group`** | ✅ Résolue (`0dbbb73a`) |
| **`CHEAT_GOD` auto-activé sur les comptes GM** | ✅ Résolu (`7f2fe998`) |
| **Clés `pbotmerc*` absentes du `.dist`** | ✅ Les 10 clés du module Mercenaires ajoutées à `worldserver.conf.dist`, aux défauts du code (`fa7a543b`, 31/08/2026) |

---

## ⛔ Impasses connues — ne pas y retourner

### Chercher des correctifs Legion dans les cores récents

**Réponse ratissée et définitive : il n'y a rien.**

| Core | Contenu Rivage brisé |
| --- | --- |
| TrinityCore `master` (DF/TWW) | **Aucun** — 24 271 fichiers, zéro correspondance |
| CypherCore (retail) | **Aucun** |
| AshamaneCore (BfA) | Exactement **nos deux fichiers**, importés d'OpenLCore en avril 2020, jamais retouchés |
| ArgusCore (Legion 7.3.5, actif) | **Aucun fichier Rivage brisé** |

Le contenu de progression Legion a été redimensionné puis retiré des extensions suivantes. Personne ne
maintient un scénario Legion dans un core post-Legion. **C'est une impasse par construction.**

👉 **Le gisement est dans la lignée LegionCore (uwow.biz)**, dont descend notre DestinyCore :
`AssaultBrokenShore.cpp` (503 lignes) + `instance_AssaultBrokenShore.cpp` (307 lignes) chez
*The-Legion-Preservation-Project* et *Titans-Project/LegionCore-Reforged* (identiques, les plus
aboutis). **Coût de portage faible** : ~7 points à adapter (`FunctionProcessor`, `ObjectVisitors`,
`QuestData`, `getScenarionStep`), le reste est du TrinityCore standard.

### Le SQL « miracle » du Rivage brisé

`2018_05_30_01_world_broken_shore.sql` (7 534 lignes) semble être la solution. **Ne l'appliquez pas tel
quel** : il commence par `DELETE FROM creature WHERE zoneId = 7543`, ce qui supprimerait **285 de nos
apparitions** (dont 63 Chevaliers de la Lame d'ébène et les mobs Legionfall 7.2) pour n'en rendre que
228, **toutes d'ambiance, aucun donneur de quête**. Il utilise en plus la colonne `spawnMask`, que notre
table n'a pas (`spawnDifficulties`). Et 2 013 de ses 2 241 créatures sont **déjà en base**.

### Traduire le contenu Legion depuis une source

Il n'y en a **aucune**. `BroadcastText.db2` du client n'en contient que 3 869 sur des identifiants allant
jusqu'à 146 482 ; wago.tools sert le même fichier ; Wowhead renvoie 404 sur `broadcast-text` ;
AshamaneCore et ArgusCore ont exactement nos données. Voir
[[Localisation francaise|Localisation-francaise]].

### « Les moines et DH n'apprennent pas leurs sorts »

**Fausse alerte, diagnostic fondé sur une mesure invalide.**
`Player::_SaveSpells` n'écrit **jamais** les sorts « dépendants » en base : ils sont ré-appris à chaque
connexion par `UpdateSkillsForLevel()` → `LearnSkillRewardedSpells()`, qui appelle
`AddSpell(..., dependent = true, ...)`. Les capacités des classes modernes (Moine 829, DH 1848) passent
**toutes** par ce chemin.

> **Règle** : `character_spell` ne contient que la part non dépendante. **Pour savoir ce qu'un joueur
> possède réellement, demandez-lui ce qu'il voit dans son grimoire en jeu.**

### Sagesse de Mari — piste écartée

`Corrupt Living Water` 59873 porte `unit_flags = 64`, mais **0x40 vaut `UNIT_FLAG_UNK_6` dans ce core**
— ce n'est pas un drapeau d'inattaquabilité. Ne repartez pas de cette hypothèse. À creuser plutôt : les
déclencheurs de fontaine `CREATURE_FOUTAIN_TRIGGER` 56586 (le script en cherche 4 dans un rayon de
50 m), et pourquoi les adds n'entrent pas en combat.

---

## Pièges de méthode qui ont produit de faux résultats

À garder en tête sur tout audit :

- 🔴 **« Mentionné dans le C++ » n'est PAS une source.** Compter toute mention d'un crédit dans un
  script comme preuve qu'il est accordé, sans vérifier que **le script est rattaché**, fait manquer de
  vrais bloquants (89297, 99303 dans le cas vécu).
- 🔴 **`comm` ment** si les deux fichiers ne sont pas triés dans la même collation. Comparez par
  différence d'ensembles dans un vrai langage.
- 🔴 **Les `PlayerScript` n'ont pas besoin de rattachement en base** : ils sont globaux. Ne les comptez
  pas comme orphelins.
- 🔴 **Lisez `quest_objectives.Flags` avant de conclure** : `0x04` = optionnel, `0x08` = masqué. Sans ce
  filtre, un audit remontait 18 « orphelins » là où il n'y en avait que 8 d'obligatoires.
- 🔴 **Un récepteur de quête peut être un objet du monde** (`gameobject_questender`), pas seulement une
  créature.
- 🔴 **Les commentaires des fichiers de zone sont parfois faux.** Sur `zone_vault_of_wardens.cpp`, une
  entrée était donnée pour deux scripts différents et fausse dans les deux cas ; un identifiant de sort
  y était présenté comme une créature. **Établissez chaque correspondance par les données.**
