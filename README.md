# Petit dictionnaire mina – français

Site : https://akossakossiwa9-lang.github.io/dictionnaire-mina/

## Fichiers
- `docs/index.html` : la page (recherche mina / français, tri alphabétique).
- `docs/mots.json` : les entrées. Une entrée = `mot`, `cat`, `sens`, `exemple`, `ref`, `statut`.

## Règles
- Source : l'alignement mot à mot de la Bible Gɛ̃gbe avec la Bible en français courant (dépôt privé `Projetmina`).
- On ne met que les sens sûrs (jamais ceux marqués « (?) »).
- `statut` : `confirmé` = vérifié dans au moins deux passages ; `attesté` = sens sûr, vu dans un seul contexte.
- Exemples : courts extraits (moins de 10 mots) de la Bible Gɛ̃gbe (© Bible Society of Togo, 2014), avec leur référence. Jamais de verset complet.
- Graphie de la Bible Gɛ̃gbe : *j* = « dj », *c* = « ts ». Seuls les tons bas sont notés ; les syllabes sans accent sont lues provisoirement comme hautes, à valider par des locuteurs.
- Après chaque nouveau chapitre aligné : ajouter les nouveaux mots sûrs, passer en `confirmé` ceux qui le deviennent.
- `cat` : nom, verbe, adjectif, adverbe, pronom, numéral, conjonction, postposition, particule, interjection, idéophone ou expression (tournure de plusieurs mots). Suivre l'emploi vu dans l'exemple ; ajouter « ? » en cas de doute (ex. `verbe ?`).
- `ref` : un seul verset (ex. `Marc 4:41`), pas une plage ; pour un titre de section, `Genèse 32:23-33 (titre)`.
- L'exemple doit contenir tous les éléments d'une tournure en plusieurs morceaux (ex. pour *dà ɖo … ji*, l'exemple va jusqu'au *ji*).
- Ordre alphabétique mina : a b c d ɖ e ɛ f ƒ g ɣ h i j k l m n ŋ o ɔ p r s t u v ʋ w x y z (accents et « … » initiaux ignorés).
