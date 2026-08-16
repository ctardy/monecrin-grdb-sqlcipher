# Fork GRDB + SQLCipher — Mon Écrin (app iPhone)

Ce dépôt est un fork de [groue/GRDB.swift](https://github.com/groue/GRDB.swift) dont la **seule**
raison d'être est d'activer SQLCipher sous Swift Package Manager.

## Pourquoi ce fork existe

GRDB accepte SQLCipher sous SPM depuis la version 7.10, mais **exige un fork** : SPM ne permet pas
d'imposer à un paquet tiers les réglages de compilation que SQLCipher réclame. La procédure est
écrite par l'auteur de GRDB lui-même, en commentaires préfixés `GRDB+SQLCipher` dans `Package.swift`.

La voie qui aurait supprimé ce fork — les *package traits* de Swift 6.1 — a été fermée le
01/02/2026 : Xcode ne les gère pas. Si Apple les gère un jour, ce fork devient inutile et doit
être supprimé.

## Ce qui est modifié

**Un seul fichier : `Package.swift`.** Rien d'autre. Aucune ligne du code de GRDB n'est touchée, et
aucun code cryptographique n'est écrit ici : le chiffrement vient du paquet officiel de Zetetic,
[sqlcipher/SQLCipher.swift](https://github.com/sqlcipher/SQLCipher.swift), éditeur de SQLCipher.

Modifications appliquées, telles que la procédure amont les décrit :

1. dépendance vers `SQLCipher.swift` ajoutée ;
2. définitions `SQLITE_HAS_CODEC` (C et Swift) et `SQLCipher` (Swift) posées ;
3. bibliothèque et cible `GRDBSQLite` supprimées ;
4. cible `GRDBSQLCipher` activée ;
5. dépendances de la cible `GRDB` basculées de `GRDBSQLite` vers SQLCipher.

## Branches

- `master` : miroir de l'amont, **jamais modifié**.
- `sqlcipher` : la branche consommée par l'app. Part d'un tag amont et porte le commit ci-dessus.

Base actuelle : **v7.11.1** (amont du 18/06/2026).

## Monter de version

1. Récupérer l'amont et son nouveau tag.
2. Créer une branche depuis ce tag.
3. Rejouer la modification de `Package.swift` — c'est la même à chaque fois, la procédure amont
   étant maintenue par l'auteur.
4. Vérifier que la version de `SQLCipher.swift` référencée est toujours la bonne.
5. Épingler l'app sur le nouveau commit, puis compiler et passer la suite de tests avant de basculer.

**L'app épingle un commit précis, jamais une branche** : ce qui compile aujourd'hui doit compiler à
l'identique dans six mois, y compris si ce dépôt bouge.
