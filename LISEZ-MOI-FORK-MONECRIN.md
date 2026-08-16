# GRDB + SQLCipher — dépendance de l'app iPhone Mon Écrin

Ce dépôt contient [GRDB.swift](https://github.com/groue/GRDB.swift) au tag **v7.11.1**, plus la
seule modification que demande l'activation de SQLCipher sous Swift Package Manager.

## Pourquoi ce dépôt existe

GRDB accepte SQLCipher sous SPM depuis sa version 7.10, mais **exige un dépôt à soi** : SPM ne
permet pas d'imposer à un paquet tiers les réglages de compilation que SQLCipher réclame. La
procédure est écrite par l'auteur de GRDB lui-même, en commentaires préfixés `GRDB+SQLCipher` dans
`Package.swift`.

La voie qui aurait supprimé ce détour — les *package traits* de Swift 6.1 — a été fermée le
01/02/2026 : Xcode ne les gère pas. Si Apple les gère un jour, ce dépôt devient inutile.

## Pourquoi sans historique

Un fork classique de GRDB porte dix ans de commits et deux cents tags. À la résolution de paquet,
SPM en fait un clone **complet** : sur notre machine de build, l'opération n'a jamais abouti, alors
qu'un clone de ce dépôt-ci prend quelques secondes. La traçabilité ne repose donc pas sur
l'historique git mais sur le tag amont, cité ici et dans le message du commit.

## Ce qui est modifié

**Un seul fichier : `Package.swift`.** Aucune ligne du code de GRDB n'est touchée, et aucun code
cryptographique n'est écrit ici : le chiffrement vient du paquet officiel de Zetetic,
[sqlcipher/SQLCipher.swift](https://github.com/sqlcipher/SQLCipher.swift), éditeur de SQLCipher.

Modifications appliquées, telles que la procédure amont les décrit :

1. dépendance vers `SQLCipher.swift` ajoutée ;
2. définitions `SQLITE_HAS_CODEC` (C et Swift) et `SQLCipher` (Swift) posées ;
3. bibliothèque et cible `GRDBSQLite` supprimées ;
4. cible `GRDBSQLCipher` activée ;
5. dépendances de la cible `GRDB` basculées de `GRDBSQLite` vers SQLCipher.

## Monter de version

1. Cloner l'amont au nouveau tag, en superficiel :
   `git clone --depth 1 --branch vX.Y.Z https://github.com/groue/GRDB.swift.git`
2. Recopier son contenu ici, en conservant ce fichier.
3. Rejouer la modification de `Package.swift` — c'est la même à chaque fois, l'amont maintenant la
   procédure en commentaires.
4. Vérifier que la version de `SQLCipher.swift` référencée est toujours la bonne.
5. Commiter, puis épingler l'app sur le nouveau commit, compiler et passer la suite de tests avant
   de basculer.

**L'app épingle un commit précis, jamais une branche** : ce qui compile aujourd'hui doit compiler à
l'identique dans six mois, y compris si ce dépôt bouge.
