![Caractéristiques](https://i.imgur.com/GPKdYkC.png)

Les caractéristiques des vaisseaux utilisent les mêmes abréviations que les personnages, mais représentent des notions différentes. Pour chacune, la fiche comporte un bouton pour faire un jet, et des attributs stockant la valeur, les modificateurs de base et de test (base assortie de bonus/malus)

* La FORce pour la puissance énergétique du vaisseau (%{jet_forv}, @{FORCE}, @{FOR}, @{FOR_TEST})
* La DEXtérité pour la manoeuvrabilité du vaisseau (%{jet_dexv}, @{DEXTERITE}, @{DEX}, @{DEX_TEST})
* La CONstitution pour la coque du vaisseau (%{jet_conv}, @{CONSTITUTION}, @{CON}, @{CON_TEST})
* L'INTelligence pour les ordinateurs de visée (%{jet_intv}, @{INTELLIGENCE}, @{INT}, @{INT_TEST})
* La PERception pour les senseurs du vaisseau (%{jet_perv}, @{PERCEPTION}, @{PER}, @{PER_TEST})
* Le CHArisme pour les systèmes de bord (%{jet_chav}, @{CHARISME}, @{CHA}, @{CHA_TEST})

La colonne PE correspond aux Points d'Energie qui peuvent être prélevés de la réserve et répartis sur les différents systèmes du vaisseau pour les booster en phase de combat spatial. Chaque point coché se rajoute au mod de base pour donner le mod de test, et se cumule au total des points d'énergie utilisés (@{PEV})

Il n'est pas possible de dépasser le nombre de PE maximum (@{PEV_max}) qui est calculé en ajoutant le niveau du vaisseau, son mod de FOR de base, et d'éventuels bonus divers (à entrer sur l'onglet [[Configuration|Configuration]]).

La case PE comporte un bouton permettant de lancer un jet de répartition d'énergie (%{jet_pe}) à la première phase d'un tour de combat spatial.

![Répartition d'énergie](https://i.imgur.com/yWSNLkJ.png)

Il s'agit d'un jet de CHA (communications systèmes) éventuellement assorti du mod d'INT du personnage occupant le poste de la salle des ordinateurs (ORD) et de son niveau dans la Voie de l'Electronique. Les deux seuils de difficultés indiqués dans le chat correspondent aux deux cas de figures possibles (1 - tous les points répartis viennent de la réserve, 2 - un des points était déjà alloué à un autre système et doit être redirigé).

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

**IMPORTANT** : Si le poste de pilotage n'est pas occupé (case non cochée et/ou nom du pilote non indiqué), les scores d'Initiative et de DEFense (Rapidité) sont mis à 0.