# Interconnexion d'un référentiel de typologies documentaires avec les outils métier

À ma connaissance, c'est le SAEM qui est à l'origine de cette notion de référentiel de typologies documentaires [http://www.saem.e-bordeaux.org/](http://www.saem.e-bordeaux.org/)

## Rôle d'un référentiel

Le référentiel stocke toutes les informations relatives aux typologies documentaires (celles du futur SEDA 2.1).
Le référentiel peut être un référentiel commun ou spécifique à l’entité qui met en œuvre un système d'archivage électronique. 
Ces informations sont mises à jour en fonction de l’évolution de la législation ou d’autres règles.

Ce schéma illustre de façon succincte les interconnexions (seules les applications liées aux profils d'archivage sont illustrées).

![Représentation du référentiel de typologies documentaires](https://github.com/PatPercot/Seda-Generator/blob/master/Documentation/Presentation/referentiel-2016-12-16%2009.38.29-1.jpg)


## Interconnexion avec les outils métier

Il sera nécessaire de définir un protocole de communication (web services) avec le référentiel pour que les applications concernées puissent l'interroger.

## Étapes dans l'utilisation du référentiel par les applications métier

### Édition de profils d'archivage

Lors de la constitution du profil d’archivage, au moment de la sélection par l'archiviste d'une typologie documentaire, l’éditeur de profils active les informations liées à la typologie dans les unités documentaires.
Ces informations sont laissées vides, mais requises dans le profil.

### Génération des bordereaux de transfert

Lors de la lecture du profil d’archivage, le générateur ProBANT récupère les informations liées à la typologie documentaire et les insère dans le bordereau de transfert.

### Vie des documents avant l'archivage

Le logiciel de GED (par exemple, mais d'autres applications métier pourraient évoluer dans ce sens) applique dynamiquement les règles définies par le référentiel aux documents qui sont créés.

### Vie des archives 

Durant la période de conservation des archives, le SAE repère les typologies documentaires qui ont été modifiées dans le référentiel et met à jour les données de gestion des archives en s’appuyant sur le bordereau de transfert.

# Métadonnées gérées

Dans le schéma, seules quelques informations ont été représentées. 
Les données complètes seront à récupérer dans le SEDA 2.1 ou ses versions ultérieures.


# Complexité des règles de gestion du cycle de vie

Il reste bien évidemment de nombreuses questions à se poser :

* Que faire en cas d’ajout de règles initialement inexistantes dans le référentiel ? 

Quand cela concerne le profil, celui-ci devrait sans doute être modifié pour qu’elles soient prises en compte ;

Quand cela concerne le bordereau, elles pourraient être ajoutées automatiquement par le SAE.

* Il faut aussi gérer le cycle de vie des typologies documentaires elles-mêmes. 

Elles peuvent ne plus être utilisées en amont du bordereau, mais toutefois être encore utiles dans les bordereaux conservés définitivement.

Les modifications peuvent ne plus être appliquées dans les archives au-delà d’un certain délai.

* …
