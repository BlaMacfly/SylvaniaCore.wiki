# Contribuer

Les contributions sont les bienvenues : correction de bug, documentation, nouvelle fonctionnalité.

**Discord des contributeurs** : https://discord.gg/qmQBXbuXkx — c'est l'endroit pour discuter d'un
correctif avant de se lancer, poser une question d'architecture ou faire relire une PR.
*(Ce n'est pas le Discord des joueurs du royaume.)*

---

## Circuit

1. Forkez le dépôt.
2. Créez une **branche dédiée par correctif** — cela permet d'en préparer plusieurs sans attendre la
   fusion du premier.
3. Ouvrez une **pull request** contre `sylvaniacore`.

> ⚠️ La branche de travail est **`sylvaniacore`**, pas `master` ni `destinycore`.

---

## Ce qui fait une bonne contribution ici

Le projet suit une doctrine simple, et c'est elle qui décide de l'acceptation d'un correctif :

1. **Corriger à la source**, côté données ou côté core — jamais un contournement.
   Un correctif qui masque le symptôme sera refusé.
2. **Rester blizzlike.** Les valeurs authentiques de Blizzard sont préservées. Un changement de
   *réglage* (taux, dégâts, densité) est une décision de royaume, pas un correctif de bug — annoncez-le
   comme tel.
3. **Vérifier en jeu.** Le client ment (phases résiduelles, cache, barre de vie alimentée par le combat
   log). La vérité est en base, après `saveall`. Dites dans la PR **comment vous avez vérifié**.

Voir [[Corriger le contenu|Corriger-le-contenu]] pour les classes de bugs les plus rentables — c'est le
meilleur point d'entrée pour une première contribution.

---

## Rapporter un bug

[Suivi d'issues](https://github.com/BlaMacfly/SylvaniaCore/issues). Vérifiez d'abord qu'un rapport
identique n'existe pas. Des modèles sont fournis : bug, PNJ, quête, demande de fonctionnalité.

Indiquez systématiquement :

- la **branche** et le **hash du commit** ;
- les **entrées** concernées (créature / objet / quête) avec un lien Wowhead ;
- un titre et une description clairs.

Pour un **crash**, compilez en **debug** : un dump de build release ne contient pas assez d'information.
Voir [[Diagnostic des crashs|Diagnostic-des-crashs]].

---

## Conventions de code

Le code suit les standards TrinityCore (voir `doc/` et `CONTRIBUTING.md` à la racine).

Le style des fichiers propres au royaume, tel qu'il existe dans `CapitalSiege/`, `Mercenary/` et
`PlayerBot/` :

- en-tête GPL v2 conservé, suivi d'un bloc de commentaire **en français** expliquant *le rôle du
  module* et *ce qui le distingue* du composant amont équivalent ;
- code et identifiants en anglais, commentaires explicatifs en français ;
- **pas de modification du core quand un hook existe** — le module Mercenaires ne touche aucun fichier
  du core, tout passe par `GroupScript` / `PlayerScript`.

### Sondes de débogage

Utilisez un préfixe unique et grepable :

```cpp
TC_LOG_ERROR("misc", "MERCDBG etape=%u guid=%s", step, guid.ToString().c_str());
```

**Retirez-les avant le commit.** Plusieurs commits du projet ne servent qu'à ça.

---

## Conventions SQL

| Type de correctif | Emplacement |
| --- | --- |
| Correctif valable pour **toute installation neuve** | `sql/updates/<base>/` — nommage `YYYY_MM_DD_i_<base>.sql` |
| Correctif de contenu **du royaume**, appliqué à la main | `sql/sylvania/` |

Dans `sql/sylvania/` :

- **annoncez la base cible dans l'en-tête du fichier** — le dossier n'en a pas une seule (la plupart
  visent `world`, mais `capital_siege.sql` crée des tables dans `characters`) ;
- fournissez un `<nom>_ROLLBACK.sql` quand le patch est risqué ;
- nommez soit par thème (`rivage_phase_1460.sql`), soit avec une date (`<sujet>_<AAAAMMJJ>.sql`).

Quand vous modifiez `auth` ou `characters`, pensez à mettre à jour les fichiers de base
(`sql/base/*`).

---

## Messages de commit

Le dépôt utilise des messages **en français**, descriptifs, qui disent **le symptôme réel** plutôt que
la nature technique du changement :

```
Rivage brise 1460 : UNIT_FLAG2_UNK5 rendait les demons inattaquables
Brasserie : les vermifuges s accumulaient sans aucune limite
Plantage : m_playerStorage netait alloue nulle part
Donjons de Pandarie : les boss ne lachaient rien
```

Forme : `<Zone ou sujet> : <ce qui n'allait pas>`. Un lecteur doit comprendre **ce qui était cassé en
jeu** sans ouvrir le diff.

*(Les messages existants sont sans accents — c'est un héritage d'outillage, pas une règle.)*

---

## ⚠️ Travail concurrent sur le dépôt

Plusieurs sessions de développement peuvent travailler **dans le même dépôt** en même temps. Deux
réflexes :

- `git status` **avant tout build** — des modifications non commitées peuvent appartenir à quelqu'un
  d'autre. Un `git add -A` les absorberait dans votre commit.
- Pour retrouver un correctif absorbé par un commit qui n'est pas le sien : `git log -S "<extrait>"`.
- `pgrep -x cc1plus make` **avant de compiler** : deux builds concurrents produisent un binaire vide.

---

## Amont

| Remote | Cible |
| --- | --- |
| `origin` | `BlaMacfly/SylvaniaCore` |
| `upstream` | `slash-design/DestinyCore` |

**ArgusCore n'a pas d'historique commun** avec ce dépôt : aucun cherry-pick n'est possible depuis ce
projet, ses correctifs sont **transcrits** manuellement. Méthode :
[[Chantiers en cours|Chantiers-en-cours]].
