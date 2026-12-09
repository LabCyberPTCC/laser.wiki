Description du projet

Les pochoirs (stencil) pour PCB permettent déposer de la pâte à braser sur les pads des composants de surface, mais aussi de réaliser une sérigraphie. Ils peuvent être commandés avec la fabrication du PCB, en ajoutant 9€ environ chez Aisler par exemple. Chez les pro c’est fait en acier (inox je pense) découpé au laser et épais de 0,2mm. Qu’on fasse nos propres PCB ou qu’on les commande, il est toujours intéressant de pouvoir les réaliser nous-mêmes. La laser fibre de 30W devrait nous permettre de faire ça.

Étape 1 : Essais de découpe

L’acier se découpe assez facilement car il absorbe bien le laser à 1064nm. L’aluminium et le cuivre carrément moins [(ref)](https://endurancelasers.com/absorption-wavelength-spectrum-for-different-materials/). Le problème c’est que l’acier fin se gondole sous l’effet de la chaleur. Probablement parce que le laser n’est pas assez focalisé ou pas assez puissant ou les deux. Il faudrait faire plus de tests car ça passe presque (voir photo du stencil tout cramé vs. stencil professionnel).

L’aluminium peint des cartes de visite se découpe assez bien aussi, mais se gondole également. Comme pour la gravure sur cuivre, le passage sur la lentille 50×50 permet d’avoir plus de puissance et une découpe nette sans gondolement de la carte. En appliquant beaucoup de passes pour que ça ne chauffe pas trop localement.

Avec un laser au CO² on peut facilement réaliser un stencil sur du film de [polyimide](https://fr.wikipedia.org/wiki/Polyimide) (Capton).

 
Étape 2 : Procédure

Depuis Kicad, générer des fichiers gerber pour la couche F.Mask et/ou B.Mask et Edge Cuts

Dans FlatCam, importer le gerber, inverser s’il s’agit de B.Mask (Flip back), sélectionner tout et enregistrer en SVG

Ouvrir le SVG dans MeerK40T, souvent le design hors champ donc il faut le recentrer.

supprimer les opérations de raster ajoutées automatiquement, on ne garde qu’une opération Engrave

Ajuster les puissance et vitesse en fonction du matériau et de la lentille (tests à faire).

Derniers test avec la lentille 50×50 et carte de visite alu peint (à vérifier): 400mm/s @ 100% en 10 passes

Focus à 8,8 cm (à vérifier aussi, c’est écrit 6,3 cm sur la doc).