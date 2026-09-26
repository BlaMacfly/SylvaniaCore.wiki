# Bases de données

## Les cinq bases

| Base | Rôle | Fournie par le dépôt ? |
| --- | --- | --- |
| `auth` | Comptes, royaumes, RBAC | ✅ `sql/base/auth_database.sql` |
| `characters` | Personnages, groupes, guildes, instances | ✅ `sql/base/characters_database.sql` |
| `world` | Contenu du jeu : créatures, quêtes, butin, scripts | ❌ trop volumineuse |
| `hotfixes` | Miroirs des tables DB2 servis au client | ❌ trop volumineuse |
| `shop` | Boutique | ✅ `sql/base/shop_database.sql` |

Sur le serveur du royaume, elles sont préfixées : `dc_auth`, `dc_characters`, `dc_world`, `dc_hotfixes`,
`dc_shop`.

---

## Installer

### 1. Récupérer `world` et `hotfixes`

Deux sources possibles, selon ce que vous voulez :

**Option recommandée — les bases du royaume, avec tous ses correctifs** : publiées en **assets de
Release** sur SylvaniaCore, disponibles depuis le **26/09/2026** :

👉 **https://github.com/BlaMacfly/SylvaniaCore/releases/tag/DB-SYLVANIA-20260926**

| Fichier | Base | Taille (gzip) |
| --- | --- | --- |
| `sylvania_world_20260926.sql.gz` | `world` | ~79 Mo |
| `sylvania_hotfixes_20260926.sql.gz` | `hotfixes` | ~35 Mo |

Vérifiez l'intégrité après téléchargement avec `SHA256SUMS-20260926.txt` (fourni dans la même release) :
`sha256sum -c SHA256SUMS-20260926.txt`. C'est la base **exacte** que fait tourner le royaume, correctifs
`sql/sylvania/` déjà appliqués — voir « Distribuer les bases » plus bas pour le détail du mécanisme.

**Option vanilla — contenu générique, sans les correctifs du royaume** : les [releases de
DestinyCore](https://github.com/slash-design/DestinyCore/releases) — à ce jour `DB735.02.rar` (~84 Mo) :

| Fichier | Base | Taille décompressée |
| --- | --- | --- |
| `DB_world_735.02.sql` | `world` | ~375 Mo |
| `DB_hotfixes_735.02.sql` | `hotfixes` | ~127 Mo |

Ces deux dumps font eux-mêmes leur `CREATE DATABASE` puis leur `USE` sur les noms `world` et `hotfixes`.
Pour utiliser d'autres noms, éditez ces deux lignes en tête de fichier.

### 2. Créer et importer

```bash
mysql -u root -p < sql/create/create_mysql.sql
mysql -u root -p -e "CREATE DATABASE shop DEFAULT CHARACTER SET utf8;"

mysql -u trinity -p auth       < sql/base/auth_database.sql
mysql -u trinity -p characters < sql/base/characters_database.sql
mysql -u trinity -p shop       < sql/base/shop_database.sql

mysql -u trinity -p < DB_world_735.02.sql
mysql -u trinity -p < DB_hotfixes_735.02.sql
```

> ⚠️ **`sql/base/dev/` est un piège.** Ce sont les mêmes tables, **vides**. Les importer produit un
> serveur qui démarre normalement et un client qui reste bloqué sur l'écran de chargement.

### 3. Laisser le core faire les mises à jour

N'importez **rien** à la main depuis `sql/updates/`. Dans `worldserver.conf` :

```ini
Updates.EnableDatabases = 31   # auth + characters + world + hotfixes + shop
Updates.AutoSetup       = 1
```

Au premier démarrage, le worldserver rejoue lui-même les ~330 fichiers de `sql/updates/world`, plus ceux
de `characters` et `hotfixes`. La table `updates` des dumps amont est livrée **vide** : c'est normal,
tout l'historique est rejoué.

---

## `sql/sylvania/` — les correctifs du royaume

119 fichiers : la trace versionnée des correctifs de données appliqués à la main à la base de production
(artefacts, campagnes, donjons, traductions, modules Mercenaires et Siège des Capitales…).

**Trois règles à connaître :**

1. **Le dossier n'a pas une base cible unique.** La plupart des fichiers visent `world`, mais
   `capital_siege.sql` crée deux tables dans `characters`. **Chaque fichier annonce sa base dans son
   en-tête — lisez-le avant de rejouer quoi que ce soit.**
2. **Ces fichiers ne passent pas par le mécanisme de mise à jour automatique.** Ils s'importent à la
   main, dans l'ordre chronologique, une fois les étapes 1 à 3 terminées.
3. Un patch qui doit valoir pour **toute installation neuve** a sa place dans `sql/updates/`, pas ici.

Les fichiers `*_ROLLBACK.sql` annulent le patch de même nom. Le motif est systématique sur les lots de
dresseurs et de quêtes de 2026-06 : `quete_39800_greymane_gambit_v3_20260619.sql` a son
`..._ROLLBACK.sql`.

### Convention de nommage

Deux styles cohabitent, aucun n'est obligatoire mais restez lisible :

- **thématique** : `rivage_phase_1460.sql`, `vault_scriptnames.sql`, `butin_boss_pandarie.sql`
- **daté** : `<sujet>_<AAAAMMJJ>.sql` + `<sujet>_<AAAAMMJJ>_ROLLBACK.sql`

---

## Tables custom ajoutées par le royaume

| Table | Base | Module |
| --- | --- | --- |
| `capital_siege_*` (2 tables) | `characters` | [[Module Siege des Capitales\|Module-Siege-des-Capitales]] |
| `char_titles` (ligne 600 « Mercenaire ») | `hotfixes` | [[Module Mercenaires\|Module-Mercenaires]] |
| `hotfix_data` (ligne correspondante) | `hotfixes` | [[Hotfixes DB2\|Hotfixes-DB2]] |

---

## Distribuer les bases

`dc_world` (79 Mo gzippés) et `dc_hotfixes` (35 Mo gzippés) **ne peuvent pas vivre dans l'historique git**
— GitHub refuse tout fichier de plus de 100 Mo, et même sous la limite, un dump binaire dans l'historique
le fait exploser. Le canal retenu est l'**asset de Release**, publié pour la première fois le 26/09/2026
(tag `DB-SYLVANIA-20260926`, lien plus haut). Pour publier une nouvelle version quand le contenu aura
assez évolué :

```bash
sylvania/scripts/db-release-github.sh --dry-run   # produit les archives sans rien envoyer
sylvania/scripts/db-release-github.sh
```

Ce que le script fait au passage, et pourquoi c'est nécessaire :

- **réécrit les collations MariaDB 11.4** (`utf8mb4_uca1400_*`) que MySQL 8 ne sait pas lire — sans ça,
  le dump est inimportable pour la moitié des utilisateurs ;
- **exclut les tables de travail** `bak_*` / `tmp_*` ;
- dépose une release **brouillon** : la publication reste une décision humaine.

Il attend un **PAT GitHub fine-grained** (portée *Contents: write* sur le seul dépôt SylvaniaCore) dans
`~/.config/sylvania-github-token`, en mode `600`.

---

## Sauvegardes

Un dump complet **avant toute modification de base**, sans exception. C'est la règle qui a permis de
revenir en arrière plusieurs fois sur ce projet.

```bash
mysqldump --single-transaction dc_world creature > backup-creature-$(date +%Y%m%d_%H%M%S).sql
```

Le royaume automatise `auth` + `characters` deux fois par jour et `world` une fois par semaine vers un
dépôt privé — voir [[Exploitation du serveur|Exploitation-du-serveur]].

---

## Recharger sans redémarrer

Beaucoup de tables se rechargent depuis la console du worldserver :

```
reload creature_template
reload smart_scripts
reload conditions
reload locales_quest
reload locales_creature_text
reload locales_gossip_menu_option
```

**Trois limites qui font perdre du temps si on les ignore :**

- `reload creature_template` **refuse d'ajouter une entrée nouvelle** (« you can not add new creatures
  without restarting ») et **ne relie pas** un `ScriptName` nouvellement posé : la liaison des noms de
  scripts est figée au démarrage.
- `reload smart_scripts` ne recharge que le magasin : les créatures **déjà vivantes** gardent leur ancien
  script jusqu'à leur respawn.
- Les **chaînes localisées des DB2** (dialogues gossip, titres…) sont chargées au boot et mises en cache
  **côté client** : redémarrage serveur **et** vidage du dossier `Cache/` du client. Voir
  [[Localisation francaise|Localisation-francaise]].
