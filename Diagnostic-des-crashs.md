# Diagnostic des crashs

---

## Où sont les dumps

Sur une installation Linux moderne, `core_pattern` pointe sur `systemd-coredump` : **ne cherchez pas de
fichier `core` à côté du binaire**.

```bash
coredumpctl list              # historique — le core n'est gardé qu'environ un jour
coredumpctl info <PID>        # piles de TOUS les threads
coredumpctl gdb  <PID>        # pour aller plus loin
```

Dans `coredumpctl info`, la pile du **thread fautif est la première**, avant les threads epoll,
readline et MySQL.

---

## ⚠️ Le piège n°1 : les faux crashs d'arrêt

**Beaucoup de SIGSEGV listés ne sont pas des crashs.**

Toute pile qui se termine par :

```
World::~World → WorldSession::~WorldSession → DatabaseWorkerPool::Execute → __run_exit_handlers
```

est le **chemin d'arrêt** : le core segfaute à **chaque extinction propre** (`server shutdown`).
Ne les confondez pas avec un vrai crash en jeu. Sur un serveur qui redémarre tous les jours, cela fait
un faux positif quotidien.

---

## Mode diagnostic mémoire (redzone jemalloc)

Pour les corruptions de tas — celles qui plantent **loin** du vrai coupable, typiquement dans un
`malloc` sans rapport.

```bash
MALLOC_CONF=junk:true,redzone:true,quarantine:8388608,abort:true ./worldserver -c ...
```

Le jemalloc embarqué est la **version 3.6.0** compilée `--enable-fill` (symboles `opt_redzone`,
`arena_redzones_validate` présents dans le binaire) : `redzone` et `quarantine` **existent encore**,
contrairement à jemalloc 5.x.

Les redzones sont validées **à chaque `free`** → l'abort tombe **au point du débordement** au lieu d'un
plantage différé.

**Coût mesuré** : RSS ~3,4 Go au lieu de ~3 Go, serveur nettement plus lent. À réserver à une session
de traque.

**Vérifier que la configuration est acceptée** :

```bash
tr '\0' '\n' < /proc/<pid>/environ | grep MALLOC_CONF
```

Un message `<jemalloc>: Invalid conf pair:` dans le log signalerait une option refusée ; son absence
vaut acceptation.

---

## Lire un verdict jemalloc : cas d'école

**Corruption de tas du 16/08/2026 — résolue (commit `0dbbb73a`).**

*Symptôme* : SIGSEGV dans `malloc`, depuis `Object::_InitValues` ← `Map::EnsureGridLoaded`.
Aucun rapport apparent avec le code fautif.

*Ce que le piège redzone a livré* : **une double libération, pas un débordement.**

> **Clé de lecture** : `0x5a` est l'octet de remplissage **de libération**, et seul
> `arena_dalloc_junk_small` l'écrit par-dessus les zones témoins. Le trouver à `0x5a` **des deux côtés**
> signifie que le bloc est passé **deux fois** par le chemin de libération. (La mise en quarantaine,
> elle, ne fait que vérifier et réparer.)

> ⚠️ **La pile de l'abort désigne le drain de quarantaine, pas le coupable.** Inutile de la suivre —
> il faut un audit ciblé du code suspect.

*Coupable* : le [[Module Mercenaires|Module-Mercenaires]] réentrait dans `Group::Disband()`.
`Group::Disband()` appelle `sScriptMgr->OnGroupDisband(this)` en première instruction puis finit par
`delete this`, et `Group::RemoveMember` appelle `Disband()` dès que le groupe repasse sous deux membres.
Congédier un mercenaire depuis ces hooks provoquait la double libération.

*Fausse piste écartée au passage* : le [[titre Mercenaire|Autres-customs]] était hors de cause —
`PLAYER__FIELD_KNOWN_TITLES` fait 12 slots (`UpdateFields.h:226`) et le MaskID 380 écrit dans le
slot 11.

---

## Crashs connus, encore ouverts

| Pile | Piste |
| --- | --- |
| `Unit::GetAPMultiplier` ← `Player::CalculateMinMaxDamage` (×3) | Chemin de re-level / changement de spé des bots — voir `ActivateSpecialization` dans `PlayerBotSetting.cpp` |
| `Unit::Kill` | Non élucidé |

## Crashs résolus, à connaître comme motifs

| Crash | Cause | Commit |
| --- | --- | --- |
| Corruption de tas dans `malloc` | Double libération de `Group` depuis un hook de groupe | `0dbbb73a` |
| Plantage `PlayerStorage` (moine) | **Pointeur membre déclaré mais jamais alloué** — `m_playerStorage` | `bfb9fe86` |
| `irand(0,-1)` au remplissage BG | Compte n'ayant qu'un seul personnage | `f697d76a` |
| Crash sur apostrophe chuchotée à un bot | **Texte joueur injecté brut dans une requête SQL** | — |
| Portails de mercenaires disparus | Bug du core sur `spawnDifficulties` | `3bdd7fd4` |

### 🔴 Toute erreur SQL tue le worldserver

C'est la leçon du crash « apostrophe » : un joueur chuchotant un texte contenant `'` à un bot faisait
tomber le serveur entier.

> **Ne jamais injecter du texte joueur brut dans une requête.** Le cas connu est corrigé, mais **la
> classe de bug reste à auditer** — d'autres chemins de la même forme existent probablement.

### 🔴 Pointeurs membres jamais alloués

`m_playerStorage` était **déclaré mais alloué nulle part**. Même classe de bug à chercher ailleurs :
un membre pointeur dont aucun `new` n'apparaît dans le constructeur.

```bash
# repérage grossier : membres pointeurs sans allocation dans le .cpp correspondant
grep -n "m_[a-zA-Z]*\s*\*\s*m_" src/server/game/**/*.h
```

---

## Méthode de sondage

La méthode qui a résolu les bugs les plus opaques du projet (téléport de bot, machine à états des
mercenaires) :

1. Sondes `TC_LOG_ERROR("misc", "PREFIXE ...")` temporaires **à chaque étage** de la chaîne —
   réception de l'ordre → nature de l'IA → conditions → machine à états.
2. Observations du joueur **en jeu**, en parallèle.
3. **Vérité serveur** par `saveall` + requête SQL sur la position / l'état réels.
4. C'est la **comparaison position serveur / rendu client** qui isole les bugs d'affichage.
5. Retirer les sondes avant le commit.

> Utilisez un préfixe unique et grepable (`MERCDBG`, `BGF-DBG`, `HPDBG`) : ça permet de tout retrouver
> et de tout retirer d'un coup.
