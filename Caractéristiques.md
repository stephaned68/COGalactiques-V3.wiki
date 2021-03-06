## Systèmes de bord
![Caractéristiques](https://i.imgur.com/EPC1wP2.png)

Les caractéristiques des vaisseaux utilisent les mêmes abréviations que les personnages, mais représentent des notions différentes. Pour chacune, la fiche comporte un bouton pour faire un jet, et des attributs stockant la valeur, les modificateurs de base et de test (base assortie de bonus/malus)

* La FORce pour la puissance énergétique du vaisseau (%{jet_forv}, @{FORCE}, @{FOR}, @{FOR_TEST})
* La DEXtérité pour la manoeuvrabilité du vaisseau (%{jet_dexv}, @{DEXTERITE}, @{DEX}, @{DEX_TEST})
* La CONstitution pour la coque du vaisseau (%{jet_conv}, @{CONSTITUTION}, @{CON}, @{CON_TEST})
* L'INTelligence pour les ordinateurs de visée (%{jet_intv}, @{INTELLIGENCE}, @{INT}, @{INT_TEST})
* La PERception pour les senseurs du vaisseau (%{jet_perv}, @{PERCEPTION}, @{PER}, @{PER_TEST})
* Le CHArisme pour les systèmes de bord (%{jet_chav}, @{CHARISME}, @{CHA}, @{CHA_TEST})

La colonne PE correspond aux Points d'Energie qui peuvent être prélevés de la réserve et répartis sur les différents systèmes du vaisseau pour les booster en phase de combat spatial. Chaque point coché se rajoute au mod de base pour donner le mod de test, et se cumule au total des points d'énergie utilisés (@{PEV})

Il n'est pas possible de dépasser le nombre de PE maximum (@{PEV_max}) qui est calculé en ajoutant le niveau du vaisseau, son mod de FOR de base, et d'éventuels bonus divers (à entrer sur l'onglet [[Configuration|Configuration]]), auquel se retranche le nombre de PE perdus lorsque les écrans absorbent des DM ou suite à des incidents de tir.

La case PE comporte un bouton permettant de lancer un jet de répartition d'énergie (%{jet_pe}) à la première phase d'un tour de combat spatial.

![Répartition d'énergie](https://i.imgur.com/yWSNLkJ.png)

Il s'agit d'un jet de CHA (communications systèmes) éventuellement assorti du mod d'INT du personnage occupant le poste de la salle des ordinateurs (ORD) et de son niveau dans la Voie de l'Electronique. Les deux seuils de difficultés indiqués dans le chat correspondent aux deux cas de figures possibles (1 - tous les points répartis viennent de la réserve, 2 - un des points était déjà alloué à un autre système et doit être redirigé).

## Postes et combat

![Tir et postes](https://i.imgur.com/CugT1t9.png)

La section Combat permet de renseigner un certain nombre d'informations concernant les capacités de tir du vaisseau, les postes de combat occupés ainsi que son Initiative.

Le score de combat à distance est déterminé par le niveau du vaisseau et son score d'INT (ordinateurs de visée) éventuellement assorti de bonus (dont des Points d'Energie alloués depuis la réserve).

Les différents postes de combat comportent une case à cocher permettant d'indiquer si le poste est occupé, un champ pour le nom du personnage occupant ce poste et un champ pour son bonus dans la Voie appropriée selon le poste occupé.

* Pour le poste de pilotage (PIL), il s'agit de la Voie du Pilotage du pilote (@{POSTE_PIL_OQP}, @{POSTE_PIL_NOM}, @{POSTE_PIL_BONUS})
* Pour la salle des machines (MOT), il s'agit de la Voie des Moteurs du mécanicien (@{POSTE_MOT_OQP}, @{POSTE_MOT_NOM}, @{POSTE_MOT_BONUS})
* Pour le poste des senseurs (SEN), il s'agit de la Voie de l'Electronique du scantech (@{POSTE_SEN_OQP}, @{POSTE_SEN_NOM}, @{POSTE_SEN_BONUS})
* Pour le poste des ordinateur (ORD), il s'agit de la Voie de l'Electronique de l'infotech (@{POSTE_ORD_OQP}, @{POSTE_ORD_NOM}, @{POSTE_ORD_BONUS})

Pour un fonctionnement optimal de la fiche, les noms des personnages occupant chaque poste doivent être indiqués **exactement** comme ils sont indiqués dans le champ Nom de leurs fiches de personnages.

Le score d'Initiative du vaisseau est déterminé par son score de DEX (manoeuvrabilité) éventuellement assorti de bonus (dont des Points d'Energie alloués depuis la réserve), ainsi que par la valeur de DEX du pilote. Cette valeur doit avoir été renseignée manuellement sur l'onglet [[Configuration|Configuration]].

**IMPORTANT** : Si le poste de pilotage n'est pas occupé (case non cochée et/ou nom du pilote non indiqué), le score d'Initiative est mis à 0.

## Structure

![Structure](https://i.imgur.com/B0uwyP3.png)

En fonction du niveau du vaisseau et du Dé de Structure (@{DV}) sélectionné, les points de structure MAX (@{PV_max}) et courants (@{PV}) sont automatiquement calculés. 

La Réduction de DM des écrans déflecteurs (@{RD}) doit être indiquée, et si un Point d'Energie leur est alloué, la Réduction de DM effective (@{RDE}) est déterminée.

## Défenses

![DEFenses](https://i.imgur.com/Lp0hEQG.png)

Les deux scores de Défense du vaisseau (Rapidité @{DEFRAP}, et Solidité @{DEFSOL}) sont calculées en fonction des caractéristiques du vaisseau et de l'occupation ou pas des postes de combat.

**IMPORTANT** : Si le poste de pilotage n'est pas occupé (case non cochée et/ou nom du pilote non indiqué), le score de Défense (Rapidité) est mis à 0.

## Attaques

![Attaques](https://i.imgur.com/j3rGuUE.png)

Les différents types d'armement du vaisseau doit être insérés dans la liste répétable des attaques (@{repeating_armesv_$N_xxx}). 

Pour chaque attaque, on trouve 
* Un bouton permettant de faire le jet d'attaque (%{repeating_armesv_$N_vatk})
* Le nom de l'arme (@{armenom}), qu'il peut être utile de préfixer par son arc de tir (AV, AR, TO)
* Une case à cocher (@{armeatt}) permettant d'indiquer si un jet d'attaque doit être réalisé
* Un champ de sélection du score d'attaque (@{armeatk}) à utiliser (toujours à distance)
* Un champ pour indiquer un éventuel bonus à l'attaque (@{armeatkdiv})
* Un champ pour indiquer le seuil de succès critique (@{armecrit}) au-delà duquel les dommages sont doublés
* Une case à cocher (@{armedmg}) permettant d'indiquer si un jet de dommages doit être réalisé
* Des champs pour indiquer le nombre de dés de dommages (@{armedmnbde)), leur type (@{armedmde)), l'éventuel bonus de caractéristique pour les armes énergétiques (@{armedmcar}) et un éventuel bonus supplémentaire (@{armedmdiv})
* Un champ permettant d'indiquer des effets spéciaux de l'attaque ou des informations à ne pas oublier (@{armespec})

La seconde ligne d'attaque qui apparait en cliquant sur l'engrenage à l'extrémité droite de la première ligne comporte des champs additionnels
* Un champ permettant d'indiquer le nom d'une attaque spéciale (@{armejetn}). Ex: Fleur de la mort
* Un champ de sélection du type d'attaque spéciale (@{armejetd}) : N pour un jet normal (1d20), R pour un jet risqué (1d12) ou E pour un jet expert (meilleur de deux d20).
* Un champ pour indiquer le seuil sous lequel l'attaque provoque un incident de tir (@{armeinct})
* Des champs pour indiquer si l'arme est maniée par un canonnier (@{aremcan_oqp}), le nom du canonnier (@{armecan_nom}) et son rang dans la Voie des armes lourdes (@{armecan_bonus})