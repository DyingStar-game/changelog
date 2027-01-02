# Changelog

Toutes les modifications notables du projet sont documentées ici.

Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/),
versionnage [Semantic Versioning](https://semver.org/lang/fr/).

## [Non publié]

## [0.2.0-dev.202701021402] - 2027-01-02

### Added

- **PlanetTech** : Un vaisseau qui fonce dans une forêt casse les arbres qu'il a la force de casser, et les plus gros l'arrêtent. Les arbres cassés restent couchés, pour tous les joueurs.
- **PlanetTech** : Une option graphique « Ray tracing » (Désactivé, Bas, Élevé), coupée par défaut : pour les cartes graphiques avec ray tracing, ce que le soleil, les lampes et les écrans éclairent éclaire à son tour ce qui est autour, dedans, dans les rues et sous les arbres.

### Changed

- **PlanetTech** : Tarsis IV prend jusqu'à 1 Go de mémoire vidéo en moins : le sol est rangé sous une forme plus légère, et une forêt que vous avez quittée ne reste plus en mémoire.

## [0.2.0-dev.202701020113] - 2027-01-02

### Fixed

- **Véhicules** : Quand vous prenez le téléporteur en véhicule vers un endroit géré par un autre serveur, vous et vos passagers arrivez assis à bord, au lieu de voir le véhicule partir sans vous.
- **Bâtiments** : Le téléporteur peut vous emmener dans une station spatiale gérée par un autre serveur.
- **Bâtiments** : Le téléporteur vous dépose toujours devant celui du village, et non plus dans le dépôt quand personne n'est à proximité du village.
- **Bâtiments** : Le jeu ne plante plus quand on quitte un village et qu'un autre apparaît, après une téléportation par exemple.

## [0.2.0-dev.202701011321] - 2027-01-01

### Added

- **Interface** : La page Crédits cite Quaternius, à qui l'on doit une partie des animations des personnages.

### Changed

- **Performances** : Le premier lancement, et celui qui suit une mise à jour, prépare beaucoup plus d'effets : il dure quelques minutes de plus, et le compteur de l'écran de chargement est maintenant exact.

### Fixed

- **Performances** : Le jeu ne se fige plus plusieurs secondes la première fois que vous croisez une rivière, une jungle ou d'autres décors.
- **PlanetTech** : La forêt ne reste plus noire une fois l'orage passé, ni le matin quand une lune est encore levée.
- **PlanetTech** : Les rochers prennent jusqu'à cinq fois moins de mémoire vidéo, et le jeu ne garde plus les rochers et les plantes de la planète que vous quittez : un coup de pouce pour les cartes de 6 Go.

## [0.2.0-dev.202612311735] - 2026-12-31

### Added

- **Interface** : Le téléporteur propose 18 beaux endroits de Tarsis 3 : montagnes colorées, champs de cristaux, canyons et dunes.
- **PlanetTech** : Du corindon éboulé s'entasse au pied des parois des canaux du plateau de Tarsis 3 : un talus que l'on peut gravir, avec ses blocs et ses pierres.
- **Joueur** : Quand tu es immobile avec une caisse à tes pieds, ton personnage se baisse pour la prendre, et la repose au sol de la même façon. Bouger arrête aussitôt le geste.
- **Joueur** : Nouvelle émote, « Now we are free » : ton personnage marche tout seul et tu le diriges à la souris.
- **Joueur** : Les personnages immobiles regardent d'un côté ou de l'autre, passent une main derrière la tête ou croisent les bras, avec des mouvements filmés par l'équipe.
- **Social** : Les villages peuvent avoir des lois : mal se garer, casser ou voler peut vous coûter des crédits ou de la réputation.
- **Interface** : La tablette a une page Lois : celles du village où vous êtes, et vos propres infractions.
- **Interface** : Un avertissement vous dit ce qui ne va pas, le temps qu'il vous reste pour y remédier et ce que cela coûtera.
- **Objets** : On peut voler la caisse de quelqu'un, après un avertissement. Remise à temps, elle ne vous coûte rien.
- **Objets** : Une marchandise volée est signalée avant que vous la ramassiez.
- **Économie** : Rapporter une caisse volée ou abandonnée peut vous valoir une récompense.
- **Audio** : Deux radios dans le DataPad : maintenez une touche pour parler à votre escouade ou au commandement de votre corporation, où qu'ils soient.
- **Audio** : Réglez chaque radio sur le canal de votre choix, y compris ceux que votre corporation crée pour ses grades.
- **Audio** : Chuchoter, parler ou crier : une touche change la portée de votre voix, et des ondes à côté du micro la montrent.
- **Audio** : Coupez la voix d'un joueur pour vous seul en le regardant ; les joueurs que vous avez bloqués sont muets aussi.
- **Audio** : Appelez un contact depuis le DataPad, quelle que soit la distance.
- **Interface** : Si vous appartenez à plusieurs corporations, choisissez dans le DataPad celle du chat.
- **Bâtiments** : Les villages sont habités : les gens travaillent, flânent, rentrent la nuit et courent s'abriter d'une tempête.
- **Bâtiments** : Convois de réfugiés : des habitants quittent un village à pied, d'autres arrivent et font la queue pour s'inscrire.
- **Bâtiments** : Les gardes d'ARES patrouillent dans les villages et contrôlent les papiers.
- **Social** : Parlez à toute personne que vous regardez : elle répond, se souvient de vous et parle de ses proches.
- **Social** : Les habitants racontent les vraies nouvelles de leur village.
- **Interface** : Les paroles s'affichent en sous-titres, avec des réponses toutes prêtes à choisir à la souris ou aux flèches.
- **Audio** : Les gens marmonnent en parlant, et les foules s'entendent.
- **Véhicules** : Des camions circulent dans les villages.

### Changed

- **PlanetTech** : Les biomes de Tarsis 3 se fondent les uns dans les autres sur des centaines de mètres, par taches, sans ligne ni marche dans le sol.
- **PlanetTech** : Le sol des canaux du plateau prend la couleur du corindon qui l'entoure.
- **Joueur** : Les personnages marchent avec une foulée filmée par l'équipe, qui s'allonge quand ils vont plus vite.
- **Joueur** : Les personnages portent les caisses avec les doigts sous le bord inférieur.
- **Objets** : Une caisse se pose dans le sens où tu la tiens, ou alignée sur la caisse voisine.
- **Interface** : « Oui » et « Non » sont maintenant en bas de la roue des émotes.
- **Économie** : Là où la loi le punit, un dépôt achète une caisse volée, aux risques du vendeur.
- **Bâtiments** : Là où la loi le punit, on peut utiliser les meubles d'un autre chez lui, après un avertissement.
- **Audio** : Les voix sonnent comme l'endroit où vous êtes : murs, grottes, mines, cabines de véhicule et air raréfié les modifient.
- **Audio** : Les pas, portes, outils, caisses, moteurs et machines sont étouffés par les murs et résonnent dans le lieu où ils se trouvent.
- **Audio** : Un joueur sanctionné perd sa voix en jeu jusqu'à la fin de la sanction.
- **Commandes** : La clé de réparation suit la touche que vous avez choisie au lieu de toujours utiliser le clic gauche.
- **Social** : Les gens restent des inconnus tant qu'ils n'ont pas dit leur nom, et plus aucun nom ne flotte au-dessus des têtes.
- **Social** : Une phrase s'entend tout près de vous ; le chat de gauche est un cri qui porte plus loin.

### Fixed

- **PlanetTech** : Le mur qui ferme un canal du plateau de corindon est fait de la roche du canal.
- **PlanetTech** : La vue du jeu de Nova s'ouvre de nouveau.
- **Joueur** : Les personnages ne se voûtent plus quand ils tournent sur place, et un demi-tour rapide ne leur tord plus une jambe.
- **Joueur** : Les pieds d'un personnage qui s'arrête de marcher ne sautent plus.
- **Minage** : Le minerai mis dans un concasseur ou une raffinerie n'est plus perdu quand le serveur redémarre.
- **Audio** : Deux joueurs qui se connectent au même moment ne risquent plus de ne jamais s'entendre.
- **Audio** : Les voix arrivent bien plus vite, et ne sont plus perdues pour de bon quand des joueurs se séparent puis se retrouvent.

## [0.2.0-dev.202612310147] - 2026-12-31

### Added

- **Véhicules** : Les gros chocs écrasent la carrosserie d'un véhicule autour de ce qu'il a percuté, et ses roues, ses portes et ses collisions suivent.
- **Véhicules** : Les portes arrachées dans un accident tombent au sol, et les vitres cassées volent en éclats.
- **PlanetTech** : Tarsis 4 est une planète vivante : océans, fleuves, jungle, savane, forêts, montagnes et une vraie météo.
- **Interface** : Le téléporteur propose les beaux endroits de Tarsis 4 : cascades, marais, lacs, forêts, côte et montagnes.
- **PlanetTech** : Une jungle dense, une forêt tempérée aux couleurs d'automne avec ses clairières, et des savanes et des prairies en vrais brins d'herbe qui plient sous le vent.
- **PlanetTech** : Des plages de sable avec du bois flotté, de l'herbe de dune et des cocotiers.
- **PlanetTech** : Huit sortes de montagnes comme sur Terre, avec des vallées creusées, des éboulis et des pentes boisées.
- **PlanetTech** : Des kopjes de granite dans la savane, et des pitons de calcaire couverts de plantes dans la jungle.
- **PlanetTech** : Des fleuves qui descendent à la mer dans leur propre lit, avec des rapides, des cascades, de la brume et des arcs-en-ciel, et une grotte à trouver derrière l'eau.
- **PlanetTech** : Des marais et des lacs turquoise, avec des racines, des îles et des feuilles qui flottent.
- **PlanetTech** : Des océans avec de vraies vagues levées par le vent, de l'écume, des embruns, et des rouleaux qui déferlent sur des plages calculées.
- **Joueur** : On peut marcher dans l'eau, nager sur les vagues et plonger, avec la lumière de la surface au-dessus de soi.
- **Objets** : Les caisses, les véhicules et les vaisseaux flottent, dérivent, se remplissent d'eau et coulent.
- **Météo** : Les planètes qui ont de l'eau ont une vraie météo : des nuages en volume que l'on traverse, de la pluie, des orages avec leurs éclairs, et des rayons de soleil entre les nuages.
- **Météo** : Un cyclone géant et rare, visible depuis l'orbite, avec un œil calme. Son vent pousse les marcheurs, les véhicules et les vaisseaux.
- **PlanetTech** : Désert de sable de Tarsis 3 : un nouveau sable crème ridé par le vent, avec des cristaux dans les creux, qui devient pourpre le soir et luit faiblement la nuit.
- **PlanetTech** : Canyons de Tarsis 3 : des parois en vraie roche brisée, avec des couches usées, des creux et des surplombs, solides pour les joueurs et les véhicules.
- **PlanetTech** : Champs de cristaux de Tarsis 3 : un sol d'éclats laiteux et bleu-vert, des cristaux de quelques centimètres à 20 m, avec leur collision, qui virent au rouge et au violet quand l'étoile se couche.
- **PlanetTech** : Nova : couleurs du soir pour la pierre d'un sol, qui suivent l'atmosphère de la planète, et bords plus doux pour ses plages.
- **PlanetTech** : Plateaux de corindon de Tarsis 3 : roche en cristal brisé aux couleurs du sol, parois de canaux en relief et grands blocs, avec leur collision serveur.
- **PlanetTech** : Montagnes de cristaux géants sur les plateaux de corindon, chacune de la couleur du plateau qui la porte, avec un passage travaillé depuis le plateau et vers la roche grise.
- **PlanetTech** : La mer de poussière de Tarsis 3 coule autour des falaises et s'arrête à la côte ; les canaux de l'intérieur sont secs.
- **PlanetTech** : Tarsis 3 vue d'orbite : des courants dans la mer de poussière, un bord bleu, des zones de couleur qui se fondent les unes dans les autres.
- **Graphismes** : De près, les cheveux et les barbes sont dessinés poil par poil : dans le créateur de personnage, dans les miroirs et sur les personnes à côté de toi. Une option graphique permet de le désactiver.
- **Joueur** : Chacun a son propre teint : des rougeurs, des cernes et des nuances qui changent avec l'âge, la couleur de peau et l'origine.
- **Joueur** : Nouveau maquillage des yeux dans le créateur de personnage : fard, trait au-dessus et au-dessous des yeux, mascara, et aussi un fond de teint et un blush.
- **Joueur** : Nouveaux réglages dans le créateur de personnage : un teint plus ou moins rosé, des boutons, des petits vaisseaux, des cicatrices et des pores dilatés, des yeux marron foncé, noisette et ambre, la densité, l'épaisseur et la queue des sourcils, et un gris propre à la barbe et aux sourcils.
- **Joueur** : Avant de créer un personnage d'après une photo, le jeu affiche le sexe et l'âge qu'il y lit, et tu peux les corriger.
- **Joueur** : Les lèvres suivent ce qui est dit, à la voix ou dans les répliques des personnages, et les visages ne sont jamais tout à fait immobiles.
- **Joueur** : Les personnages ont les deux pieds au sol dans les pentes, les escaliers et les véhicules en marche.
- **Joueur** : Les personnages non joueurs et les passagers de la navette regardent qui parle ou s'approche d'eux.
- **Joueur** : La main d'un personnage va à la porte, au bouton ou à la console qu'il utilise.
- **Véhicules** : Un personnage arrêté près de la rampe d'un monte-véhicule y pose la main.

### Changed

- **Graphismes** : L'étoile du système est dessinée d'après sa vraie taille et sa vraie température, la même depuis le sol, depuis l'orbite et de tout près.
- **Performances** : Moins d'à-coups pendant que le sol devant vous est récupéré, et quand vous montez ou descendez vite.
- **PlanetTech** : Les dunes du désert de sable ont des crêtes fines et sinueuses et de vraies faces d'avalanche, les mêmes pour les joueurs et pour le serveur.
- **Minage** : Casser la paroi d'une mine projette maintenant de vrais éclats de roche, de la poussière et des étincelles, et des gravats s'accumulent à son pied.
- **PlanetTech** : La roche d'un canyon est celle du sol qu'il coupe, au lieu des mêmes couches sur toute la planète.
- **PlanetTech** : Les rochers et les plantes se posent jusqu'à vingt fois plus vite sur toutes les planètes : ils sont prêts plus tôt autour d'un joueur qui se déplace.
- **PlanetTech** : Le serveur reste plus fluide quand des joueurs arrivent dans une zone que personne n'a encore visitée.
- **PlanetTech** : Nova : les petits objets semés qu'on ne voit que de près sont dessinés par blocs plus petits.
- **PlanetTech** : Le sol de Tarsis 3 est préparé plusieurs fois plus vite par le serveur, et il est identique au bit près sous Linux et Windows.
- **PlanetTech** : Le sol des planètes se dessine plus vite quand l'occlusion ambiante ou les reflets d'écran sont allumés.
- **Joueur** : Un personnage créé d'après une photo ou la webcam vient maintenant de la photo seule : rien du personnage ouvert dans le créateur n'est gardé.
- **Joueur** : Les personnages créés d'après une photo lui ressemblent davantage : visage, teint, rides, coupe, barbe, sourcils et maquillage, même si la tête est tournée, la lumière faible, ou si la personne sourit ou porte des lunettes. La création prend une quinzaine de secondes.
- **Joueur** : Les visages au hasard ressemblent à de vraies personnes : leurs traits vont ensemble, et leurs sourcils, leurs cheveux, leurs yeux et leur peau vont avec leur âge, leur sexe et leur origine.
- **Joueur** : Dans le créateur de personnage, changer le sexe, l'âge ou les origines garde la même personne au lieu de déformer son visage.
- **Joueur** : Les personnages rencontrés dans le jeu, et les joueurs qui n'ont jamais réglé le leur, changent de visage une fois. Les personnages enregistrés gardent leurs réglages, et sont mieux dessinés.
- **Graphismes** : Les coiffures épousent mieux la tête, avec des raies, des implantations, des franges, des queues de cheval, des cheveux crépus, des tempes rasées et des calvities plus naturels.
- **Graphismes** : Les sourcils, les cils, les barbes et les barbes de trois jours ont été redessinés d'après de vrais portraits.
- **Graphismes** : De près, la peau montre ses pores et ses ridules, et les rides diffèrent d'une personne à l'autre et se creusent quand le visage sourit ou fronce les sourcils.
- **Joueur** : Les expressions, les yeux, les paupières, les dents et les cous sont plus naturels.
- **Joueur** : La fossette du menton en a l'air, et se voit dès les premiers crans de son curseur.
- **Joueur** : Les personnages tiennent dans leurs mains les caisses, les perforateurs et les clés.

### Fixed

- **Interface** : Un trajet en téléporteur vers une montagne arrive maintenant sur sa roche, et non dessous.
- **Graphismes** : Le sol des planètes s'affiche de nouveau aussi vite qu'avant : il avait ralenti avec les derniers changements du terrain.
- **Graphismes** : Les sols de prairie, de forêt et de lune ne sont plus presque noirs en plein soleil.
- **PlanetTech** : Les hauteurs sont maintenant justes là où les grandes faces de la carte d'une planète se rejoignent.
- **PlanetTech** : Un morceau de carte abîmé est récupéré de nouveau, au lieu de laisser un sol nu à chaque partie.
- **Minage** : La foreuse ne s'enfonce plus dans la paroi qu'elle perce.
- **PlanetTech** : Au coucher du soleil, la lueur de l'étoile ne se voit plus devant la roche qui la cache.
- **PlanetTech** : Grands massifs : le sol fin et sa collision sont maintenant là où se trouve le joueur, on ne traverse plus la montagne loin de son centre.
- **PlanetTech** : Retour au sol plus fluide après un vol rapide, et plus de trous blancs le long des canaux.
- **PlanetTech** : Les plateaux de corindon n'ont plus les pierres moyennes qui arrêtaient les véhicules : de petites pierres, et des gros blocs plus rares.
- **Graphismes** : Les rides, les pores et les plis de la peau sont éclairés dans le bon sens : ils semblaient en relief au lieu d'être creux.
- **Graphismes** : Le côté à l'ombre d'un visage n'est plus orange, les peaux foncées, les lèvres et le blanc des yeux ne sont plus trop rouges, et les peaux brunes ne tirent plus sur le gris.
- **Graphismes** : Les cheveux blancs et clairs ne scintillent plus quand la caméra bouge, et les cheveux très courts vus à quelques mètres ne sont plus quelques points noirs sur un crâne nu.
- **Graphismes** : Il n'y a plus de ligne blanche le long des oreilles et des joues quand une lumière se trouve derrière un personnage.
- **Graphismes** : Les cols, les manches et les shorts ne laissent plus de trous dans la peau, et la peau ne traverse plus le tissu.
- **Joueur** : Les pieds des personnages ne glissent plus quand ils marchent de côté, accroupis, à plat ventre ou avec une caisse.
- **Joueur** : Les mains des personnages assis reposent sur leurs cuisses au lieu de s'y enfoncer.
- **Joueur** : Tes cheveux bougent dans le miroir comme sur ta tête, et les cils descendent avec les paupières.
- **Joueur** : Les portraits venus d'un téléphone arrivent à l'endroit : le jeu les prenait couchés sur le côté, et n'y trouvait pas de visage.
- **Joueur** : Dans le créateur de personnage, Échap ne ferme plus que la fenêtre de la photo, et non tout le créateur avec elle.
- **Joueur** : Dans le créateur de personnage, un tirage au hasard à l'âge verrouillé donne des cheveux et une peau de cet âge.

## [0.1.0] - 2026-12-30

## [0.1.0-rc.1] - 2026-12-29

## [0.1.0-dev.202612290826] - 2026-12-29

### Changed

- **Minage** : La roche des mines de village a un aspect brut et mat au lieu de poli, et les blocs tombés d'une paroi ont des arêtes vives et gardent sa couleur.
- **Minage** : Dans les mines, un rocher coupé montre autant d'or qu'il en contient : plus il est riche, plus ses faces coupées sont dorées.
- **Performances** : Descendre dans une mine déjà creusée ne fait plus saccader le jeu pendant plusieurs secondes.
- **Performances** : Marcher dans un village est plus fluide : les bornes de mission, les camions cabossés, les étagères, les élévateurs et les intérieurs des logements causent moins d'à-coups.
- **Performances** : Descendre dans une mine pleine de rochers coupés fait moins chuter le nombre d'images par seconde : les morceaux sont taillés en arrière-plan.
- **Performances** : Les rochers, caisses et autres objets posés au sol ne se remettent plus tous à bouger à ton approche : ils restent au repos tant que rien ne les touche.

### Fixed

- **PlanetTech** : Les rochers ne flottent plus au bord des routes et des voies ferrées creusées dans une pente : ils sont posés sur les parois de la tranchée.
- **PlanetTech** : Les gros rochers ne débordent plus sur les routes.
- **Interface** : Le DataPad du poignet ne sonne plus en boucle pour une simple information, comme une arrivée lente dans le monde.
- **Économie** : La paie de la corporation indique combien de membres ont été payés et pour quel montant, ou que personne n'a pu l'être.
- **Interface** : Le créateur d'une mission est prévenu quand un joueur l'accepte, et les joueurs sont affichés par leur nom plutôt que par un code.
- **Météo** : Les cheveux, les fumées et lueurs des volcans et les tourbillons s'effacent dans les mers de poussière et les tempêtes comme le reste.
- **Interface** : L'écran du DataPad du poignet ne tremble plus et ne glisse plus pendant la lecture.
- **Carte stellaire** : L'échelle, les marqueurs, la météo et le pointeur de la carte ne clignotent plus, et la carte ne ralentit plus le jeu.
- **Carte stellaire** : La carte n'affiche plus de carré noir sous le joueur.
- **Carte stellaire** : Le véhicule à réparer est orange sur la carte, avant et après l'acceptation de la mission, et « Localiser » centre la vue dessus.
- **Carte stellaire** : Les vaisseaux ont leur icône sur la carte.
- **Joueur** : La lampe frontale ne balance plus à chaque pas et à chaque virage : elle suit seulement le regard, avec une lente respiration.
- **PlanetTech** : Les voies ferrées, les routes en pente, les ponts et le sol qui les borde sont maintenant les mêmes pour le serveur et tous les joueurs, quel que soit l'ordre de téléchargement de la carte.
- **PlanetTech** : Plus de ponts posés sur un sol intact après un démarrage sans rien de téléchargé, et les ponts arrivés en retard apparaissent maintenant aussi chez les joueurs.
- **Performances** : Marcher dans un village ne fige plus ton personnage un court instant toutes les deux secondes.
- **Minage** : Ce qui reposait sur un rocher ramassé ou coupé tombe désormais au lieu de rester en l'air.
- **Social** : Le chat texte et les notifications se reconnectent tout seuls après une coupure, au lieu de rester muets jusqu'au redémarrage du jeu.

## [0.1.0-alpha.2] - 2026-12-22

## [0.1.0-dev.202612221207] - 2026-12-22

### Added

- **Graphismes** : Nouvelle option graphique pour la translucidité de la peau. Désactivée, le jeu demande environ 2,6 Go de mémoire (RAM) en moins, pour des visages un peu moins doux de près. Elle est coupée dans les préréglages Bas et Moyen : si tu utilises déjà l'un d'eux, sélectionne-le à nouveau, puis relance le jeu.
- **Véhicules** : Nouvelle option graphique pour la cadence des rétroviseurs et de la caméra de recul du camion, de 1 à 30 images par seconde : plus bas, le jeu est plus fluide dans les camions et à proximité.

### Changed

- **Performances** : Les distributeurs au repos et le repère de pose des caisses portées demandent moins de temps processeur.
- **Performances** : Se déplacer en terrain ouvert demande moins de temps processeur : le terrain lointain n'est plus examiné à la recherche de rochers à afficher.
- **Performances** : La lumière du ciel et du soleil demande moins de temps processeur, pour une image identique.
- **Performances** : Le réveil chez soi n'attend plus les meubles des immeubles voisins : l'écran de chargement est plus court.
- **Performances** : Les personnages vus de loin coûtent moins cher à dessiner : plus d'images par seconde dans une foule.
- **Performances** : Le voile d'air posé sur la fumée, les murs de poussière et les cheveux coûte moins de temps processeur à chaque image.
- **Performances** : Un miroir ne reflète plus à travers les murs : seul celui du logement où l'on se trouve le fait, ce qui évite un second dessin de la scène près des autres logements.
- **Performances** : Le sol de la planète coûte moins à afficher quand on est à pied, sans changement d'aspect.
- **Performances** : Les ponts et clôtures de village éloignés ne pèsent plus sur les tests de collision autour de vous.
- **Performances** : Les massifs montagneux coûtent moins à afficher quand on les survole ou qu'on s'en approche, et moins de travail à construire à l'arrivée, avec des crêtes un peu moins dentelées de loin.
- **Performances** : Le jeu tourne plus vite en intérieur et dans la première minute après l'arrivée : le ciel, les visages et l'abri des bâtiments contre la météo travaillent moins à chaque image.
- **Performances** : L'arrivée dans un village provoque un gel plus court pendant que le jeu calcule où les bâtiments abritent de la météo.
- **Performances** : Le jeu passe moins de temps en tests de collision autour des autres joueurs, des véhicules garés et des outils rangés.
- **Performances** : Un véhicule qui apparaît près de vous ne provoque plus de petit gel pendant la préparation de ses portières.
- **Interface** : La version preprod et la version publique du jeu gardent désormais leurs réglages, leurs journaux et leurs données téléchargées chacune de leur côté : l'une ne réutilise plus celles de l'autre. Après cette mise à jour, vos réglages repartent une fois de leurs valeurs par défaut.

### Fixed

- **Performances** : Appuyer sur F10 par erreur ne fige plus le jeu pendant une demi-minute.
- **Performances** : Le jeu ne se fige plus à l'entrée dans le monde sur les ordinateurs dont le processeur a peu de cœurs.
- **PlanetTech** : La roche des massifs Dying Mountain ne glisse plus et ne s'étire plus sous les pieds quand on marche, et elle est plus nette de près.
- **Performances** : Traverser un pont ne fige plus le camion quelques secondes quand un gisement minier apparaît à proximité.
- **Performances** : Le petit gel au milieu d'un pont, une fois par session, a disparu.
- **Graphismes** : Une lampe qui apparaît pendant que le personnage entre dans un bâtiment ou un véhicule projette son ombre comme les autres, dans la limite du budget d'ombres.
- **PlanetTech** : Un camion sorti de la route remonte dessus : le bord de la route est une rampe douce au lieu d'une petite marche qui lui cassait les roues.
- **PlanetTech** : Les routes et les tunnels n'ont plus de fente en travers là où deux morceaux de terrain se rejoignent.
- **Joueur** : La vue à la première personne est au niveau des yeux du personnage, qu'il soit petit ou grand : elle était trop basse à pied et beaucoup trop basse assis.
- **Joueur** : En sortant du lit, la vue se lève avec le personnage au lieu de rester au sol.
- **Joueur** : En regardant vers le bas, contre un mur ou sur le côté une fois assis, on ne voit plus l'intérieur de son propre col.
- **Graphismes** : Le jeu n'écrit plus d'erreurs de rendu dans son journal quand une mine sort de portée ou quand on quitte.
- **Minage** : Le trou d'une mine reste ouvert quand la mine sort de portée.
- **Graphismes** : Le jeu ne remplit plus son journal d'erreurs de rendu quand une lune est en vue.
- **Véhicules** : Les autres joueurs assis dans un véhicule apparaissent sur leur siège, et non plus assis à côté de la portière.

## [0.1.0-alpha.1] - 2026-12-18

## [0.1.0-dev.202612181005] - 2026-12-18

### Added

- **PlanetTech** : Falaises de rive : le terrain, le maillage fin, la paroi et sa collision serveur pour des falaises le long des rives des plateaux de corindon de Tarsis 3, avec des dalles de roche jusqu'à la lèvre. Leurs lignes viennent de la carte (couche QGIS `shore_cliff`, exportée avec les canyons et falaises).
- **Interface** : Au premier lancement et après une mise à jour, le jeu compile ses shaders avant le menu, en affichant combien sont prêts. Cela prend quelques minutes et peut être passé.
- **PlanetTech** : Falaises sur les massifs Dying Mountain : dix morceaux de roche (bandes, éperons et surplombs) posés contre leurs parois les plus raides.
- **PlanetTech** : Nova : une couche de semis peut avoir une pente minimale, pour poser des morceaux de falaise sur les parois d'un massif.

### Changed

- **Performances** : Des gels bien plus courts entre le menu principal et l'intro d'arrivée : la planète se prépare en arrière-plan pendant que le menu s'affiche.
- **Performances** : Le trajet de l'intro d'arrivée est plus fluide : les volcans trop loin pour être vus ou entendus ne ralentissent plus le jeu.
- **Graphismes** : De nouveaux visages à bord de la navette de l'intro d'arrivée : la plupart des passagers ont été remplacés.
- **Performances** : L'intro d'arrivée démarre plus vite quand on entre dans l'univers, surtout à partir du deuxième lancement. Le cache de terrain est reconstruit une fois après cette mise à jour.
- **Performances** : L'intro d'arrivée démarre plus vite la première fois qu'on entre dans l'univers, avec moins de gels sur les processeurs à quatre threads.
- **Performances** : L'intro d'arrivée se fige moins sur les processeurs qui ont peu de cœurs, surtout la première fois qu'elle est jouée.
- **PlanetTech** : La roche des massifs Dying Mountain est plus variée et plus réaliste : faces et blocs cassés, replats, fissures avec une vraie profondeur et des ombres, et une palette par massif.
- **PlanetTech** : L'option « Qualité du sol » sur Moyen allège aussi la roche des massifs.

### Fixed

- **PlanetTech** : Les objets semés ne flottent plus devant la paroi d'une falaise de rive.
- **Météo** : La sirène des villages ne sonne plus pendant des jours : elle n'avertit plus que de l'arrivée d'un mur de poussière.
- **Performances** : Sur les ordinateurs avec peu de cœurs de processeur, le jeu pouvait se figer définitivement à la fin de l'intro d'arrivée.
- **PlanetTech** : À la première visite, certains massifs montagneux pouvaient rester incomplets quand leurs données arrivaient tard.
- **Performances** : Une partie du terrain de la planète vu depuis l'orbite était recalculée à chaque lancement au lieu d'être gardée en cache.
- **Performances** : Sur les processeurs qui ont peu de cœurs, le jeu pouvait se figer définitivement pendant l'intro d'arrivée.
- **Performances** : Sur les processeurs à quatre threads, le jeu pouvait se figer définitivement pendant le chargement ou l'intro d'arrivée.

### Security

- **Social** : Le chat texte passe par une connexion chiffrée.

## [0.1.0-dev.202612152012] - 2026-12-15

### Changed

- **Performances** : La couleur de la mer de poussière de Sandbox est maintenant téléchargée avec la planète : le jeu ne passe plus des minutes de processeur à la calculer.

### Fixed

- **Météo** : Certaines parties de la mer de poussière de Sandbox pouvaient prendre une mauvaise teinte.
- **Graphismes** : Les canaux du plateau de corindon s'affichent maintenant sur tout le sol de Tarsis 3, même au loin, sans trous de ciel à leurs extrémités.
- **PlanetTech** : Les roches du plateau de corindon ne sont plus posées sur les massifs montagneux de Tarsis 3.
- **Joueur** : Le jeu pouvait rester figé sur « Chargement de l'Univers » en entrant dans l'univers depuis le menu principal animé.
- **Joueur** : Les nouveaux joueurs pouvaient être renvoyés au menu avec l'erreur 1337 au lieu d'apparaître dans leur appartement.

## [0.1.0-dev.202612150904] - 2026-12-15

### Added

- **PlanetTech** : Volcans Dying Mountain : un volcan peut désormais être un édifice entièrement procédural avec cratère, rempart ébréché, cicatrice d'effondrement et ravines, réglable volcan par volcan dans QGIS.
- **PlanetTech** : Chaînes Dying Mountain : une ligne de crête peut désormais devenir une chaîne de montagnes avec crêtes, éperons, vallées, piémont et éboulis, en cinq familles de roche choisies par région.
- **PlanetTech** : Maillage fin du relief pour les volcans et les chaînes Dying Mountain, détaillé à quelques mètres près du joueur, avec une collision serveur sur les mêmes triangles.
- **PlanetTech** : Dunes de sable calculées dans le relief (crêtes, faces d'avalanche, couloirs) pour les biomes qui activent `dune_fields` ; activées sur le désert de sable de corindon.
- **PlanetTech** : Canyons et falaises : les lignes de canyon tracées dans QGIS sont désormais creusées dans le sol avec des parois en gradins, des replats, des canyons latéraux et un fond plat, leurs strates colorées selon l'altitude ; les lignes de falaise accentuent les escarpements.
- **PlanetTech** : Biomes de Tarsis 3 : le désert de pierre, le désert de sable de corindon, la plaine poussiéreuse, la montagne brute et le basalte volcanique ont leur propre sol et 79 nouveaux modèles de roches, de dunes et d'éboulis ; les fonds de canyon reçoivent blocs tombés, galets et boue séchée.
- **PlanetTech** : Nova : teinte du sol, grain fin et éclats au soleil ; les couches de semis peuvent s'orienter au vent dominant, s'espacer régulièrement ou rester dans les fonds de canyon.
- **PlanetTech** : Massifs Dying Mountain : un massif tracé dans QGIS peut désormais devenir un vrai bloc montagneux avec crêtes ramifiées, sommets, vallées, contreforts et plaines intérieures, sa roche teintée par le biome autour ; un volcan peut se dresser au sein d'un massif.
- **PlanetTech** : Nova : les couches de semis peuvent être posées au pied des parois d'un massif, sur ses pentes ou sur ses arêtes.
- **PlanetTech** : QGIS : champ `relief` sur les crêtes et les volcans, réglages de forme des volcans Dying Mountain, et un export « Canyons et falaises ».
- **Joueur** : Créateur de personnage : trois nouveaux curseurs de visage, pour la hauteur des sourcils, l'ouverture des paupières et la largeur du nez.
- **Joueur** : Créateur de personnage : les lèvres peuvent porter une couleur, des teintes naturelles au rouge à lèvres, et les sourcils une teinte à eux, plus claire ou plus foncée que les cheveux.
- **Véhicules** : La première entrée dans l'univers se fait à bord d'une navette de transfert d'ARES, de l'orbite jusqu'au village minier M0001.
- **Véhicules** : Les moteurs des vaisseaux laissent des traînées lumineuses qui s'allongent avec la poussée.
- **Interface** : L'introduction peut être revue à la prochaine entrée dans l'univers depuis les réglages généraux.
- **Joueur** : Douze coupes de cheveux de plus dans le créateur de personnage : coupe garçonne, dessus long et côtés rasés, banane, iroquoise, crépus courts, aux épaules, longs avec frange, longs en arrière, longs ondulés, longs bouclés, chignon haut et chignon flou.

### Changed

- **Performances** : L'arrivée sur Tarsis 3 ne se fige plus plusieurs secondes d'affilée sur une installation neuve : le terrain lointain, les volcans, les murs de poussière, les dunes et la météo sont préparés en arrière-plan.
- **PlanetTech** : Le terrain lointain apparaît 2 à 4 fois plus vite, et le sol du village d'arrivée est prêt à l'atterrissage.
- **PlanetTech** : Les fissures du sol restent désormais à 600 m des volcans Dying Mountain.
- **Joueur** : Créateur de personnage : un visage fait à partir d'une photo ou de la webcam ressemble davantage à la personne : teint, couleur des yeux, coupe et couleur des cheveux, sourcils, rides de l'âge choisi et largeur de la mâchoire.
- **Graphismes** : Les yeux accrochent la lumière : un reflet visible sur la cornée, un blanc plus clair et une couleur d'iris plus naturelle.
- **Graphismes** : Les sourcils sont aussi fournis que des vrais au lieu d'un fin trait de crayon.
- **Graphismes** : Les visages vieillissent davantage comme des vrais : les femmes âgées gardent un visage de femme, les lèvres et la bouche s'amincissent moins et les rides du front sont plus douces.
- **Graphismes** : La peau est plus vivante : l'ombre de barbe des hommes bruns rasés, des lèvres avec leur propre brillance, des ombres plus chaudes et des taches d'âge.
- **Graphismes** : Les cheveux ont de petits cheveux courts le long de la racine et une teinte qui varie d'un cheveu à l'autre.
- **Graphismes** : Les visages aléatoires se ressemblent moins : chacun a une bouche et des yeux bien à lui.
- **Graphismes** : Les visages âgés montrent leurs rides sous toutes les lumières, là où elles n'apparaissaient qu'en fins traits brillants.
- **Graphismes** : Les cheveux, barbes et sourcils qui grisonnent sont poivre et sel, des poils blancs parmi les colorés, au lieu d'un gris uniforme.
- **Graphismes** : Tout le monde ne grisonne plus au même âge : certains sont blancs à cinquante ans, d'autres encore bruns à soixante.
- **Graphismes** : Moins de personnages aléatoires portent une frange : environ une femme sur quatre et un homme sur huit, comme dans la réalité, là où presque tous en avaient une courte.
- **Graphismes** : Les visages sont plus proches de la réalité : une peau avec ses pores et une brillance naturelle, des rides redessinées, des lèvres moins maquillées, des yeux ombrés par leurs paupières, une expression plus détendue au repos et des traits qui changent de forme avec l'âge.
- **Graphismes** : Les cheveux bouclés, ondulés et longs sont dessinés en courbes rondes au lieu de segments droits.

### Fixed

- **PlanetTech** : Le jeu pouvait planter sur un écran gris à l'arrivée sur Tarsis 3.
- **Serveur** : Les nouveaux joueurs pouvaient attendre indéfiniment d'entrer en jeu quand un village où ils étaient envoyés avait été demandé pendant le chargement du serveur.
- **Joueur** : Créateur de personnage : un visage fait à partir d'une photo reprenait la corpulence du corps par défaut, et une barbe de trois jours à peine marquée pouvait donner une barbe sans poils.
- **Graphismes** : Les cheveux noirs paraissaient gris foncé, comme toutes les chevelures sombres : ils sont maintenant noirs, avec leurs reflets.
- **Graphismes** : Les lèvres étaient d'un brun-rouge foncé chez tout le monde : elles sont maintenant d'un rose naturel.
- **Joueur** : Créateur de personnage : une coupe rase sur une photo donnait une brosse de 2 cm : elle reste maintenant une coupe rase.
- **Joueur** : Créateur de personnage : la photo d'un homme aux cheveux courts ou dégarni pouvait donner des cheveux longs coiffés en arrière : elle donne maintenant une coupe courte.
- **Graphismes** : La plupart des hommes aléatoires avaient les cheveux longs et un sur cinq portait un chignon : ils ont maintenant le plus souvent les cheveux courts.
- **Graphismes** : Un style de sourcils n'était qu'une moitié de sourcil : il a maintenant la longueur des autres.
- **Graphismes** : Sous les lampes LED des intérieurs, les visages paraissaient creusés, les cheveux perdaient leurs reflets et les sourcils blancs viraient au gris : la peau et les cheveux y sont maintenant éclairés comme sous n'importe quelle autre lampe.
- **Graphismes** : De près, les cheveux frisés étaient dessinés en zigzags brisés : leurs boucles sont maintenant rondes.
- **Graphismes** : Une barbe de trois jours blanche, grise ou blonde ressemblait à un masque gris peint autour de la bouche : elle apparaît maintenant comme de fins poils clairs sur la peau.
- **Graphismes** : Une barbe se détachait du cou quand la tête tournait, avec des plaques de peau nue sous l'oreille et des poils flottant à côté du cou : elle suit maintenant la peau.
- **Graphismes** : Une barbe de trois jours ne pousse plus sur l'oreille, et une moustache commence juste sous le nez.
- **Graphismes** : Une barbe de trois jours foncée ressemblait à une tache sombre peinte sur la lèvre et le menton : elle apparaît maintenant comme des poils courts sur la peau.
- **Graphismes** : Une barbe foncée ou blonde virait au blanc du côté d'où venait la lumière : elle garde maintenant sa couleur.
- **Graphismes** : Les poils d'une moustache passaient en travers des lèvres et dépassaient aux coins de la bouche : elle est maintenant taillée le long de la lèvre, et les poils de barbe sont plus fins.
- **Graphismes** : Une coupe rase ressemblait à une calotte noire peinte sur le crâne : la peau se voit maintenant entre les cheveux courts, d'autant plus que la coupe est courte.
- **Graphismes** : Avec une raie, une frange n'était que quelques mèches en travers d'un front nu : elle couvre maintenant le front.
- **Graphismes** : Les cheveux courts étaient des touffes clairsemées sur un crâne visible : ils forment maintenant une vraie chevelure.
- **Graphismes** : Les mèches folles dessinaient des lignes brisées en travers du front, comme des fissures : ce sont maintenant de petits cheveux courbes à la racine.
- **Graphismes** : Les cheveux ondulés paraissaient tressés, leurs mèches se croisant : ils tombent maintenant en ondulations.
- **Graphismes** : Une frange n'était que quelques mèches raides qui ne bougeaient pas dans le vent : elle est maintenant fournie et bouge avec lui.
- **Graphismes** : Les cheveux mi-longs s'écartaient de la tête comme des ailes, et certains personnages aléatoires portaient une longue crête dressée tout autour : ils tombent maintenant le long de la tête.
- **Graphismes** : Les femmes aléatoires de plus de 60 ans portaient n'importe quelle coupe, afros et crêtes compris : elles portent maintenant les cheveux des femmes de leur âge.
- **Joueur** : Créateur de personnage : les visages y paraissaient sombres, bruns et grisâtres : ils sont maintenant montrés sous la lumière du jeu, avec une couleur de peau naturelle.
- **Joueur** : Créateur de personnage : un visage fait à partir d'une photo porte maintenant la raie de la photo, là où il sortait le plus souvent coiffé en arrière ; les yeux clairs, les cheveux blond foncé et les cheveux afro sont mieux lus sur les photos petites ou très claires.
- **Graphismes** : Les cheveux longs étaient plaqués sur le crâne au-dessus d'un front nu : avec une raie, ils tombent maintenant de la raie sur les coins du front, avec du volume sur le dessus.
- **Joueur** : Créateur de personnage : les visages faits à partir de photos se ressemblaient tous : le visage suit maintenant de plus près les traits de la photo, avec la couleur propre des sourcils et un rouge à lèvres vif.
- **Interface** : Les missions de réparation gardent leur bouton Localiser sur le DataPad après la fin d'une autre mission dans le même village.
- **Graphismes** : Les cheveux ne s'allongent plus dans le vent ni à bord d'un véhicule en mouvement, où ils pouvaient atteindre un mètre de long.

## [0.1.0-dev.202612110206] - 2026-12-11

### Added

- **Interface** : Télémétrie optionnelle (erreurs et performances) dans les réglages de débogage, désactivée par défaut.

### Changed

- **Graphismes** : Le jeu tourne sur le moteur Godot 4.8 (et .NET 10).
- **Véhicules** : Le pare-brise et les vitres des portières du camion sont en verre.

### Fixed

- **Économie** : Une livraison garde assez de caisses à son entrepôt pour toute sa quantité, anciennes caisses comprises.
- **Économie** : Une livraison qui ne trouve plus de caisse à charger indique qu'en livrant ce que vous transportez puis en validant avant la fin, la part faite est payée.
- **Véhicules** : Une roue remise sur son essieu ne reste plus dans vos mains.
- **Véhicules** : Une trappe arrachée dans un accident n'allume plus le voyant de porte ouverte et ne fait plus sonner son alarme.
- **Véhicules** : Le voyant des phares passe au rouge quand un phare est cassé.
- **Véhicules** : Viser une trappe ouverte avec une pièce en main propose de l'installer, et non plus de la lâcher.
- **Véhicules** : Le camion porte 1 300 kg avant d'être en surcharge, la charge sur laquelle les missions sont calculées.
- **Économie** : Les caisses remplies avant le changement de poids des minerais sont refaites en rayon au poids actuel.
- **Objets** : La roue de camion détachée a de nouveau son pneu et sa jante.
- **Minage** : Le minerai de fer affiche de nouveau sa texture.
- **Graphismes** : Les rochers minés ne provoquent plus d'erreur après une coupe et gardent leur bande de sol à leur pied.
- **Économie** : Les caisses réservées à une mission de transport ne sont plus libérées quand les services ne répondent pas, ni quand l'un de deux partenaires quitte la mission.
- **Économie** : Un joueur qui rejoint une mission de transport après coup peut prendre les caisses déjà réservées pour elle.
- **Économie** : Plus de caisses réservées en trop pour une mission de transport pendant que son minerai est raffiné.
- **Serveur** : Un serveur de jeu ne plante plus quand un joueur quitte pendant la mise à jour des caisses d'entrepôt réservées aux missions de transport.
- **Économie** : Le serveur ne risque plus un crash, ni l'arrêt de la vérification des stocks des entrepôts, quand une caisse ou un entrepôt quitte le jeu pendant que les services répondent.
- **Interface** : La liste des lieux ne reste plus vide pour toute la session après un seul chargement raté.
- **Interface** : Partager une mission ne risque plus un crash quand sa carte est fermée avant la réponse.
- **Performances** : La mémoire du serveur ne grossit plus à chaque position qu'il publie quand le monde lui est envoyé par zones entières.
- **Social** : Le temps de jeu n'est plus compté deux fois pour un joueur qui quitte, ou qui passe sur un autre serveur puis revient.
- **Interface** : Le curseur de la souris revient sur le menu principal après avoir quitté une partie quand le décor 3D du menu est désactivé.
- **Économie** : Une caisse portée par un joueur qui quitte le jeu est posée là où il se tenait au lieu de disparaître.
- **Véhicules** : Le siège d'un joueur qui quitte le jeu depuis un véhicule porte fermée est de nouveau libre.
- **Performances** : Quitter une planète ou le jeu attend maintenant les travaux de terrain encore en cours au lieu de les laisser derrière, ce qui pouvait figer ou planter à la sortie et garder de la mémoire.
- **Joueur** : On ne peut plus ramasser un objet, ouvrir une porte ou forer une roche hors de portée.
- **Véhicules** : Un joueur assis ne peut plus prendre un second siège et continuer à conduire le premier véhicule.
- **Véhicules** : Une roue arrachée d'un véhicule tombe de nouveau au sol au lieu de disparaître.

## [0.1.0-dev.202612091658] - 2026-12-09

### Added

- **Économie** : ARES Infra propose des missions pour réparer les caisses, conteneurs, lampadaires et véhicules abandonnés abîmés, et met une amende au joueur qui les a abîmés.
- **Véhicules** : La clé de réparation répare aussi les objets abîmés, et indique combien de parties d'un véhicule restent à réparer.
- **Audio** : Chaque coup de clé de réparation s'entend par les joueurs à proximité.
- **Véhicules** : Les véhicules se cabossent là où ils sont heurtés, perdent leur peinture et voient leurs vitres se fendre, d'autant plus fort que le choc est violent.
- **Véhicules** : Les gros accidents cassent des choses : portes coincées, phares éteints, roues et pièces arrachées, moteur qui fume, épave qui ne démarre plus.
- **Véhicules** : Une clé de réparation remet en état un véhicule abîmé zone par zone, et une roue perdue se revisse sur son moyeu.
- **Objets** : Les caisses, palettes et conteneurs se cabossent et se rayent quand ils sont heurtés.
- **Météo** : Les tempêtes de sable et les murs de poussière usent peu à peu la peinture de ce qu'ils frappent.
- **Audio** : Les chocs sonnent comme le métal qui les reçoit, et tous les joueurs proches les entendent.
- **PlanetTech** : Dix modèles de roches pour le fond des canyons de Tarsis 3 (blocs de grès tombés, galets, accumulations de sable, boue séchée), chacun avec quatre niveaux de détail.
- **Graphismes** : De près, la lave des volcans montre de vraies textures : une croûte craquelée aux fissures incandescentes tant qu'elle est chaude, une croûte noire cordée une fois refroidie, et une peau fondue plissée qui suit l'écoulement.

### Changed

- **Interface** : Le menu principal montre Tarsis 3 à l'heure qu'il y est réellement dans le jeu.
- **Performances** : Le terrain déjà survolé revient du cache en une fraction de seconde, villages, bâtiments et horizon lointain compris, au lieu d'être reconstruit pendant des dizaines de secondes.
- **Performances** : En arrivant sur une planète déjà visitée, le terrain s'affiche environ deux fois plus vite.
- **Performances** : L'arrivée dans un village est plus fluide : les lunes ne bloquent plus le jeu pendant leur chargement, et le sol du village et le téléporteur ne le figent plus un instant.
- **PlanetTech** : La lave refroidie reste désormais noire sur le volcan jusqu'à sa prochaine éruption, et s'efface juste avant.
- **Performances** : Les coulées de lave coûtent beaucoup moins aux ordinateurs des joueurs, et jusqu'à 6 coulées peuvent s'afficher en même temps au lieu de 2.

### Fixed

- **Objets** : Les conteneurs, les palettes et les rations sont de nouveau peints au lieu d'être tout blancs.
- **Graphismes** : Le jeu ne plante plus après être entré dans de nombreuses maisons d'un village.
- **Graphismes** : La lave qui refroidit ne disparaît plus en trous gris carrés : elle se couvre de poussière et se défait en plaques.
- **Graphismes** : La lave n'affiche plus de traînées droites de près.
- **Graphismes** : La lave sur les flancs d'un volcan repose désormais sur le sol : elle ne flotte plus à un mètre au-dessus des creux avec son bord dans le vide.
- **Audio** : Les pierres projetées par le volcan font toujours du bruit en touchant le sol, plus seulement la première.

## [0.1.0-dev.202612032221] - 2026-12-03

### Added

- **Graphismes** : Les options indiquent l'API graphique utilisée par le jeu (Vulkan, Direct3D 12…), à côté des FPS.

### Changed

- **Joueur** : La taille d'un personnage reste désormais entre 1,60 m et 1,90 m dans la création de personnage.
- **Graphismes** : Le champ de vision par défaut passe à 75 (vertical), les bords de l'image ne s'étirent plus ; un champ de vision déjà choisi est conservé.

## [0.1.0-dev.202612022245] - 2026-12-02

### Added

- **Interface** : L'écran de chargement dit ce qu'il charge, chiffres à l'appui, s'affiche dès le lancement du jeu et montre un anneau qui tourne et des astuces sur les fonctionnalités du jeu.

### Changed

- **Performances** : Le serveur peut ne garder en mémoire que les objets proches de ses joueurs et libérer le reste, au lieu de tout ce qu'il a chargé un jour (inactif tant qu'Horizon ne l'active pas).
- **Météo** : Les murs de poussière et les tourbillons sont désormais décidés par le serveur : tous les joueurs voient les mêmes, et l'alarme des villages entend les mêmes murs.

### Fixed

- **Graphismes** : Le logo ARES des containers ne scintille plus d'une tache blanche quand on tourne autour.
- **Performances** : Un joueur qui rejoint un serveur ne recevant que les objets proches de ses joueurs apparaît bien dans son lit et peut jouer.
- **Météo** : Un mur de poussière qui passe derrière la fumée d'un volcan n'est plus dessiné par-dessus.
- **Performances** : Le serveur rend sa mémoire après la déconnexion des joueurs, au lieu de rester à son niveau le plus haut.
- **Performances** : La mémoire du serveur ne grossit plus à chaque vague de joueurs : les collisions de sol relues depuis son cache sont de nouveau libérées.
- **Performances** : Le jeu et le serveur ne gardent plus en mémoire, pour toujours, chaque ressource chargée en arrière-plan (correctif moteur).
- **Interface** : L'écran de chargement reste affiché tant que le sol autour de vous n'est pas dessiné avec ses textures : plus de sol noir en sortant de votre conteneur.
- **Interface** : On ne peut plus se lever et partir tant que l'écran de chargement est affiché.
- **Météo** : Les tourbillons et les murs de poussière prennent la lumière du sol : plus de tourbillon ocre sur un sol blanc, ni de murs clairs à l'aube ou la nuit.
- **Météo** : L'alarme de tempête des villages sonne désormais pour les murs de poussière amenés par la météo, et plus seulement pour ceux qui sont appelés.
- **Météo** : Dans une tempête de poussière, la fumée des volcans, les murs, tourbillons et éclairs de poussière et les cheveux des personnages se fondent dans la brume comme le paysage derrière eux, au lieu de ressortir nets et clairs.
- **Météo** : La fumée des volcans est éclairée par la lumière de la tempête, assombrie et brune, et non plus par celle d'un jour clair.

## [0.1.0-dev.202612011327] - 2026-12-01

### Added

- **Carte stellaire** : La carte du système montre le voyage de SandBox depuis la mise en place de son orbite le 13 juin 2026 : son point de départ, la portion d'orbite parcourue et les kilomètres parcourus, en direct.

### Changed

- **Minage** : Les rochers extraits et les caisses de minerai pèsent cinq fois plus lourd, et un rocher demande toujours autant de coupes avant de pouvoir être porté.

### Fixed

- **Minage** : Les rochers qui tombent d'un front de mine sont des blocs anguleux et massifs, sans fines languettes qui dépassent.
- **Minage** : Un rocher découpé dans la mine garde ses morceaux quand le serveur redémarre, au lieu de revenir entier.

## [0.1.0-dev.202611301938] - 2026-11-30

### Fixed

- **Performances** : Le jeu ne tombe plus à 1-3 FPS dans le village environ une minute après l'arrivée.
- **Objets** : Une batterie ou une caisse portée ne masque plus la vue d'un personnage de petite taille, même tournée debout.
- **Joueur** : Sauter accroupi relève désormais le personnage au lieu de le faire retomber accroupi.
- **Interface** : Le panneau de debug peut s'afficher et se masquer DataPad ou carte stellaire ouverts.
- **Graphismes** : Les pierres du sol paraissent de nouveau en relief sous une lampe, et non en creux.
- **Économie** : Les colonnes du tableau du marché des matériaux de l'hôtel de ville sont alignées d'une ligne à l'autre.
- **Social** : Les onglets et le menu des salons du chat listent les mêmes salons, et un salon pas encore utilisable dit pourquoi.
- **Social** : Une invitation d'escouade nomme le joueur invité, s'affiche en attente sur son bouton et prévient le joueur invité.
- **Carte stellaire** : La zone d'une mission terminée ne reste plus sur les cartes, écran du véhicule compris.

## [0.1.0-dev.202611300519] - 2026-11-30

### Fixed

- **Météo** : Le jeu ne plante plus en rejoignant le serveur.

## [0.1.0-dev.202611300024] - 2026-11-30

### Changed

- **Bâtiments** : Les écrans des machines lointaines affichent les couleurs de leur marque et s'allument quand vous arrivez à moins de 35 m.

### Fixed

- **Performances** : Un village dont les entrepôts contiennent des centaines de caisses, de rochers et d'étagères reste fluide : ce qui est loin est dessiné par lots et reprend vie quand vous approchez.
- **Performances** : Le terrain d'un village se construit environ trois fois plus vite.
- **Performances** : L'arrivée dans un village est plus fluide : bâtiments, écrans, ombres et poussière de vent coûtent moins pendant son apparition.
- **PlanetTech** : En arrivant dans un village, le sol sous votre habitation apparaît bien plus tôt et vous ne passez plus au travers.

## [0.1.0-dev.202611291459] - 2026-11-29

### Changed

- **PlanetTech** : Sandbox n'affiche plus les bornes kilométriques de test laissées le long d'une route.

## [0.1.0-dev.202611282333] - 2026-11-28

### Added

- **Commandes** : Réalité virtuelle : lancez le jeu avec `--xr-mode on` pour jouer avec un casque OpenXR (SteamVR, Monado, Meta...), les manettes servant de manette de jeu.
- **Commandes** : En VR, marchez là où vous regardez ou là où pointe votre main, déplacez-vous dans la pièce, tournez par crans ou en continu, recentrez la vue ou jouez assis : les options de confort sont dans Paramètres > Général.
- **Interface** : En VR, les menus flottent devant vous et l'invite d'interaction se place au-dessus de ce que vous visez ; un doigt appuie sur les écrans.
- **Joueur** : En VR, les bras et les doigts de votre avatar suivent vos mains, et les joueurs proches les voient.
- **Interface** : Le menu principal prévient quand le jeu n'a pas pu démarrer en Vulkan, explique ce que ça change, et donne un lien pour réinstaller le pilote graphique.

### Fixed

- **Graphismes** : Les panaches des fumerolles sont de nouveau visibles sur les planètes.
- **Graphismes** : Quand le jeu tourne en Direct3D 12, le monde ne disparaît plus dans les endroits chargés (par exemple près d'un camion), en ne laissant que le ciel et en ralentissant le jeu.
- **PlanetTech** : Le sol ne reste plus absent après un incident réseau : un morceau de terrain dont le téléchargement a échoué est désormais redemandé, au lieu d'attendre un retour au menu.

## [0.1.0-dev.202611281652] - 2026-11-28

### Added

- **Social** : Le tchat a un onglet par canal, à sa couleur, avec une pastille quand un canal a des messages non lus.
- **Économie** : Une mission peut être rendue avant d'être finie, contre sa part de la paie moins une pénalité.
- **Météo** : Les villages font sonner une sirène quand un mur de poussière ou une tempête arrive, et pendant qu'il est là.
- **Météo** : Les lampadaires s'allument quand une tempête assombrit le jour.
- **Commandes** : Le vaisseau spatial a ses propres touches, dans un onglet Vaisseau des contrôles : en changer une ne change plus celles du camion, de la marche ou de l'EVA.
- **Véhicules** : La rampe arrière du vaisseau s'ouvre et se ferme, à pied en la visant ou depuis le siège du pilote, et un camion tient dans sa soute rampe fermée.

### Changed

- **PlanetTech** : Le jeu télécharge les données des voies ferrées et des ponts de la région autour du joueur au lieu de celles de toute la planète : environ 1 Mo au lieu de 8 Mo avant qu'une planète puisse démarrer.
- **Graphismes** : Une image plus naturelle : nouveau rendu des couleurs choisi par l'équipe, et transitions plus douces entre les zones d'ombre du soleil.
- **Météo** : Un mur de poussière assombrit le jour peu à peu en approchant, reste sombre dans sa traînée, et son grondement monte avant qu'il arrive.
- **Économie** : Les étapes de mission s'affichent en vert une fois faites, et une notification arrive à chaque étape plutôt qu'à chaque caisse.
- **Performances** : Arriver sur Tarsis 3 ne fige plus le jeu plusieurs secondes pendant la mise en place de la planète.
- **Performances** : Votre personnage apparaît dans le monde sans le long gel qu'il provoquait : la tablette des services est construite à sa première ouverture, et les shaders du ciel sont préparés pendant le menu.
- **Performances** : Arriver dans un village ne fige plus le jeu par moments : bâtiments, plateformes de terrain, volcans et rochers arrivent sans l'arrêter.
- **Performances** : Le premier bâtiment d'apparition et le premier volcan rencontrés ne figent plus le jeu.
- **Performances** : En arrivant dans un village, ses rochers et ses pierres sont posés en quelques secondes au lieu de plusieurs minutes.
- **Performances** : Rouler sur un sol rocailleux est plus fluide : les graviers et les cailloux ne projettent plus d'ombre.
- **Performances** : Le jeu utilise environ 500 Mo de mémoire vidéo de moins dans un village.
- **Performances** : Chaque personnage croisé occupe moins de mémoire vidéo pour ses cheveux.
- **Graphismes** : Les reflets du métal des concasseurs et des raffineries ne s'affichent plus qu'à environ 30 m d'eux.

### Fixed

- **Interface** : Le formulaire de rapport de bug s'ouvre de nouveau pendant la saisie dans le tchat.
- **Social** : La page d'escouade ne dit plus que vous êtes déjà dans une escouade quand ce n'est pas le cas.
- **Carte stellaire** : Localiser une mission montre désormais son lieu sur la carte, pour toutes les missions.
- **Économie** : L'étape de chargement des caisses n'est validée qu'une fois toutes les caisses chargées.
- **Véhicules** : Le camion freine dès qu'on appuie sur le frein.
- **Carte stellaire** : Les canyons ne sont plus dessinés sur les montagnes, les montagnes s'affichent de nouveau et la carte s'ouvre sans geler.
- **Météo** : La fumée des volcans ne se voit plus à travers la mer de poussière.
- **Bâtiments** : La bande couleur du sol au pied des murs est plus basse et ne se voit plus dans les habitations.
- **PlanetTech** : Sur une connexion lente, le jeu ne gèle plus plusieurs minutes au démarrage et ne reconstruit plus le sol autour des voies ferrées et des ponts : leurs données précalculées arrivent désormais entières.
- **PlanetTech** : Les rochers n'arrêtent plus un véhicule là où aucun n'est affiché : ils apparaissent à temps, même en roulant.
- **PlanetTech** : Les rochers ont une collision qui suit leur forme au lieu d'une boîte invisible autour d'eux.
- **Graphismes** : À bord d'un vaisseau qui roule ou boucle, le ciel, l'heure du jour et la lumière ne changent plus.
- **Carte stellaire** : Aux commandes d'un vaisseau, le cône de vue de la carte stellaire indique la direction du vaisseau, même incliné.
- **Véhicules** : Le garage sort le vaisseau assez loin de sa borne pour que la rampe puisse s'ouvrir.

## [0.1.0-dev.202611270932] - 2026-11-27

### Fixed

- **Interface** : Le jeu ne reste plus bloqué sur l'écran de chargement au démarrage sur certains PC pendant le chargement du décor du menu principal.

## [0.1.0-dev.202611270727] - 2026-11-27

### Fixed

- **Performances** : Moins de micro-gels pour tout le monde sur un serveur chargé : les objets immobiles et les caisses des entrepôts ne ralentissent plus le serveur.

## [0.1.0-dev.202611261345] - 2026-11-26

### Added

- **Véhicules** : Les garages peuvent fournir un vaisseau spatial : prenez la place du pilote, pilotez-le dans toutes les directions, réglez sa vitesse avec le limiteur, le régulateur et la molette, et lisez-la sur l'écran du cockpit.
- **Véhicules** : On peut monter par la rampe du vaisseau et circuler dans sa cabine, même en vol ; quitter le siège du pilote vous laisse à bord.
- **Audio** : Le moteur, les propulseurs et les jets de manœuvre du vaisseau s'entendent.
- **Météo** : La mer de poussière de Sandbox est dessinée : une mer blanche de nuages bombés vue des plateaux, et dedans un ciel couvert pâle avec environ un kilomètre de visibilité ; sous sa base, à 500 m, les bassins voient à une dizaine de kilomètres dans sa pénombre.
- **Météo** : Vue d'en haut au soleil, la mer de poussière montre une gloire d'anneaux colorés autour de votre ombre, et ses bords fins près du soleil se parent d'irisations.
- **Audio** : Les tourbillons, les murs de poussière et leurs étincelles s'entendent : un grondement lointain qui enfle à l'approche d'un mur, le coup de son front, la tempête tout autour à l'intérieur.
- **Météo** : Avec l'option de débogage de la météo, la carte des planètes montre la météo : isobares, flèches de vent, dépressions et anticyclones, et la météo sous le curseur.
- **PlanetTech** : Les gros rochers éparpillés sur une planète sont maintenant solides : joueurs et véhicules les heurtent au lieu de passer au travers.
- **PlanetTech** : Une option de débogage montre en boîtes cyan les rochers qui ont une collision, avec leur nombre autour de vous.
- **PlanetTech** : Les gros rochers éparpillés sur une planète sont maintenant solides : joueurs et véhicules les heurtent au lieu de passer au travers.
- **PlanetTech** : Une option de débogage montre en boîtes cyan les rochers qui ont une collision, avec leur nombre autour de vous.
- **Interface** : Un nouveau réglage coupe les effets de secousse et de flou (séismes, ondes de choc) pour les joueurs sensibles au mal des transports.
- **Météo** : Une option de débogage affiche la météo là où l'on se trouve (vent en m/s et km/h, température, pression, poussière) et une boussole avec la flèche du vent.
- **PlanetTech** : Tarsis 3 a une météo : vents selon la latitude, dépressions, anticyclones et tempêtes de poussière envoyés par le service météo, les mêmes pour tous les joueurs.
- **Graphismes** : Tourbillons et murs de poussière sur Tarsis 3, qui suivent la météo : les murs tombent des falaises le soir et courent avec le vent.
- **PlanetTech** : Les plateaux de corindon de Tarsis 3 ont leur propre sol selon la roche, avec des frontières douces entre zones, et des rochers de toutes tailles posés dessus, à l'écart des routes, des bâtiments et des villages.
- **PlanetTech** : Les niveaux de détail du terrain se fondent maintenant les uns dans les autres au lieu d'apparaître d'un coup, et le terrain lointain est plus fin.
- **Interface** : Dans le créateur de personnage, des boutons en bas à droite du personnage le font sourire, rire ou cligner de l'œil, ou lui donnent un air surpris, triste, en colère, dégoûté ou effrayé.
- **Interface** : Dans le créateur de personnage, chaque ligne a un dé pour la tirer au hasard et un cadenas pour la garder lors des tirages ; un menu entier peut être verrouillé d'un coup.
- **Interface** : Dans le créateur de personnage, un bouton « Varier » bouge un peu les curseurs du menu ouvert, et « Tout déverrouiller » libère toutes les lignes verrouillées.
- **Commandes** : Dans le créateur de personnage, R ou X à la manette tire la ligne sélectionnée au hasard, L ou Y la verrouille.
- **Joueur** : Les personnages tirés au hasard ont désormais des visages inspirés de vrais visages européens, africains et est-asiatiques, selon le sexe et l'âge.
- **Interface** : Dans le créateur de personnage, les curseurs du visage s'arrêtent avant que le visage cesse de faire humain, selon les autres curseurs déjà bougés.
- **Interface** : Dans le créateur de personnage, le curseur « Maigreur » du corps s'arrête à 80 % de sa course.
- **Carte stellaire** : Les rues et les chemins à l'intérieur d'un village sont dessinés sur la carte.
- **Graphismes** : Les lampadaires et les lampes d'intérieur projettent des ombres, jusqu'à une distance réglable dans les options graphiques.
- **Interface** : Le menu principal prévient quand le pilote graphique est trop ancien pour faire tourner le jeu sans risque (NVIDIA), avec un lien pour télécharger le dernier.
- **Interface** : Le formulaire de rapport de bug affiche vos coordonnées dans le monde et sur la planète, et les envoie avec le rapport.
- **Interface** : Un rapport de bug peut porter jusqu'à cinq captures : « Joindre une autre capture » vous laisse aller montrer autre chose, puis rappuyer sur la touche de rapport de bug.
- **Interface** : « Continuer plus tard » garde le rapport de bug en cours de saisie ; la touche de rapport de bug le rouvre.
- **Interface** : Un rapport de bug peut être ajouté à un bug déjà signalé, retrouvé par quelques mots dans le formulaire.

### Changed

- **Météo** : Les murs de poussière prennent la couleur du sol qu'ils traversent et cachent le soleil derrière eux ; leur vent monte en rafale après une courte accalmie au lieu d'arriver d'un coup, et s'arrête à leur sommet.
- **Météo** : Les tourbillons sont rares sous la mer de poussière, où peu de soleil chauffe le sol.
- **Météo** : Au-dessus de la mer de poussière, le ciel reste clair à l'opposé du soleil, éclairé par-dessous par la mer blanche ; dessous, le disque du soleil ne transparaît plus.
- **Audio** : Le vent du sol s'estompe quand on vole haut au-dessus.
- **Véhicules** : Le vent de la météo claque désormais une portière de véhicule ouverte : un vent de face la ferme plus tôt, un vent arrière plus tard, et une forte rafale peut claquer une portière laissée ouverte sur un véhicule garé.
- **Météo** : Les vents de Tarsis 3 sont un peu plus faibles et ses pôles plus doux : le climat suit l'albédo corrigé de la planète.
- **Graphismes** : Un volcan en éruption éclaire désormais ses flancs et le sol alentour en orange, rougeoie à sa bouche, laisse descendre des coulées incandescentes sur ses pentes et projette des bombes de lave plus lumineuses.
- **Graphismes** : Sous la lune, le panache d'un volcan prend désormais la lumière des lunes comme le paysage, et son bord reste net vu de loin.
- **Audio** : Les fortes éruptions secouent désormais le sol de brefs séismes ressentis jusqu'à une vingtaine de kilomètres, et l'onde de choc de chaque explosion fait sursauter la vue à l'arrivée de son bruit.
- **Audio** : Une explosion lointaine sonne désormais comme le coup sourd de son onde de choc, plus grave et plus faible avec la distance, et un séisme gronde sous les pieds.
- **Audio** : On entend désormais les bombes de lave et les pierres s'écraser, rebondir et rouler autour de soi, et la cendre et les lapilli crépiter quand on se tient sous le panache d'une éruption.
- **Graphismes** : Sous le panache d'une éruption, on voit désormais la cendre et les lapilli tomber autour de soi, portés par le vent.
- **Graphismes** : Chaque explosion volcanique illumine désormais la bouche, tout le bas du panache et les pentes sur des kilomètres d'un éclair blanc qui vire au rouge, vu avant l'arrivée de son bruit.
- **Graphismes** : L'onde de choc d'une explosion proche secoue désormais la vue et fait onduler l'écran à son arrivée.
- **Interface** : Dans le rapport de bug, un bug déjà corrigé pour le prochain build s'affiche avec un carré bleu.
- **Performances** : Rejoindre la partie fige beaucoup moins longtemps à l'apparition de la planète et de son personnage.
- **Performances** : Meilleur framerate et bien moins de CPU utilisé dans le village minier ; les rochers alentour apparaissent plus tôt.
- **Graphismes** : Tout le plateau de corindon de Tarsis 3 a le sol de roche craquelée posé en hex-tiles, ses pierres et ses fissures visibles aussi en plein soleil.
- **Performances** : Le terrain près des bords des zones de biome se construit plus vite, sur les clients comme sur le serveur.
- **Interface** : Dans le créateur de personnage, les tirages gardent le sexe et l'origine du personnage sauf s'ils les tirent, et tirent les curseurs de détail du visage au lieu de les remettre à zéro.
- **Joueur** : Les visages tirés au hasard sont plus naturels : fini les lèvres boudeuses et les yeux de poupée.
- **Carte stellaire** : Les routes, chemins, autoroutes et voies ferrées sont dessinés plus larges et plus foncés sur la carte, et les canyons suivent leurs virages sans accroc.
- **Carte stellaire** : Les pentes qui descendent dans un canyon apparaissent sur la carte, plus pâles à mesure que le canyon est moins profond.
- **Graphismes** : Le jeu tourne sur Godot 4.7.2.
- **Interface** : Quand votre personnage ne peut pas apparaître dans le monde, le message d'erreur dit maintenant ce qui manque vraiment, ou que l'ordinateur n'arrive pas à suivre.

### Fixed

- **Interface** : Le DataPad, la carte stellaire et les autres panneaux fonctionnent de nouveau aux commandes d'un vaisseau, et les touches du véhicule n'agissent plus sous l'aide des commandes ou le rapport de bug.
- **PlanetTech** : Une route retracée sur une planète apparaît en entier, au lieu de s'arrêter au bord d'un sol construit avant elle.
- **PlanetTech** : Les rochers éparpillés prennent la couleur du sol sur lequel ils reposent au lieu d'un beige pâle.
- **Serveur** : Les PNJ qui ne peuvent pas atteindre leur destination s'en approchent au plus près au lieu de rester immobiles.
- **Graphismes** : La nuit, le panache d'un volcan n'apparaît plus comme un nuage gris éclairé par un soleil couché : son sommet est sombre et seule la lave l'éclaire par en dessous.
- **Météo** : La bande de poussière soulevée par le vent à l'horizon ne grossit plus et ne se résorbe plus toute seule, et ne luit plus la nuit.
- **Performances** : Les villes ne paient plus quelques millisecondes de plus toutes les quatre secondes pour garder les ombres des lampes en place.
- **Performances** : Le jeu ne reste plus figé en quittant après être passé dans un village.
- **Graphismes** : Le sol d'une planète garde son aspect sur les parties construites quand on en était encore loin.
- **Graphismes** : Le sol autour de la mine du village minier ne montre plus de plaques d'une ancienne texture unie.
- **Joueur** : Les cheveux à raie sur le côté ne tracent plus de fins traits en travers des joues.
- **Joueur** : Un visage vu de près ne se fige plus un instant quand son apparence change, et garde son expression pendant qu'on bouge un curseur du créateur.
- **Joueur** : Les visages africains ont une bouche moins large et des lèvres moins épaisses, plus proches de vrais visages.
- **Joueur** : Les visages est-asiatiques ont des yeux plus grands et plus ouverts, plus proches de vrais visages.
- **Joueur** : Les visages tirés au hasard sont un peu moins larges et leur nez mieux formé, plus proches de vrais visages.
- **Joueur** : Le dos ne paraît plus cassé au bas du dos et sous la nuque sur les corps ronds ou minces.
- **Joueur** : Les visages européens ont une bouche plus pleine et un nez moins pincé.
- **Interface** : Le formulaire de rapport de bug a son curseur de souris quand il est ouvert depuis un lit.
- **Interface** : Le bouton sélectionné d'un écran de service montre un anneau visible.
- **Joueur** : Allongé, la lampe torche éclaire là où vous regardez.
- **Bâtiments** : Une téléportation vers un village vous dépose devant sa cabine de téléportation, et plus dans le dépôt.
- **Bâtiments** : Le distributeur de rations porte les couleurs d'ARES Living.
- **Bâtiments** : Le compte à rebours d'un distributeur démarre à la bonne seconde, quelle que soit l'heure réglée sur votre ordinateur.
- **PlanetTech** : La bande noire en travers du haut des pentes qui descendent dans un canyon a disparu.
- **Bâtiments** : Les monte-véhicules se chargent de nouveau dans le jeu publié : leurs paliers ne se chargeaient pas.
- **Graphismes** : Les lampes, projecteurs et phares projettent de nouveau l'ombre de ce qui bouge sous eux, dès que ça bouge.
- **Serveur** : Un ordinateur lent n'affiche plus « l'objet parent n'est jamais arrivé du serveur » alors que le monde est encore en train de charger.

## [0.1.0-dev.202611200651] - 2026-11-20

### Added

- **Interface** : Un bug se signale sans quitter le jeu : F9 prend une capture et ouvre un formulaire (titre, sévérité, description, étapes, résultat obtenu et attendu), envoyé à l'équipe QA avec votre version, la configuration de votre machine et la fin du journal du jeu. Cela marche aussi dans les menus, et une ligne en bas à droite de l'écran rappelle la touche.
- **Audio** : Le camion a un nouveau klaxon et les plateformes d'ascenseur un nouveau bruit de marche.
- **Audio** : Les boutons de l'écran d'un ascenseur font un son quand on les presse, entendu par les joueurs autour.
- **Audio** : Les volcans s'entendent désormais : de la vapeur près du cratère, un grondement et des craquements de roche qui montent avant une éruption, puis des explosions tant qu'elle dure.
- **Audio** : Un volcan lointain s'entend en retard, le temps que son bruit arrive, et de plus en plus étouffé avec la distance.
- **PlanetTech** : Le sol tremble sous vos pieds près d'un volcan en éruption.

### Changed

- **Performances** : Le menu principal s'affiche quelques secondes plus tôt au démarrage.
- **Économie** : Un entrepôt ARES plein ne prend plus ce que vous apportez hors mission : son écran de stock indique ce qu'il n'achète plus, ses étagères et son magasinier refusent la caisse, et vous la gardez.
- **PlanetTech** : Les éléments du terrain (biomes, routes, montagnes, volcans) sont chargés à la demande depuis le serveur de tuiles au lieu d'un fichier de 1,4 Go livré avec le jeu.
- **Bâtiments** : Amélioration des routes des villes et villages miniers: nouveaux tracés, courbes améliorées, ajustement de la position de certains éléments décoratifs.

### Fixed

- **Performances** : Les shaders du jeu sont maintenant livrés prêts à l'emploi : le premier lancement et le premier lancement après une mise à jour ne gèlent plus plusieurs secondes d'affilée pendant leur compilation.
- **Véhicules** : Un appui bref sur le klaxon le fait sonner ; il ne sonnait que touche maintenue.
- **Véhicules** : Se téléporter assis dans un camion ne fige plus le joueur : on voyage avec le camion et on arrive à sa place.
- **Bâtiments** : Les lampadaires ne restent plus allumés en plein jour quand on revient dans un village.
- **Carte stellaire** : Le menu du clic droit de la carte ne reste plus affiché quand on quitte son onglet, et les onglets du DataPad répondent après un clic droit sur la carte.
- **Performances** : La préparation du jeu au menu va maintenant jusqu'au bout : dans les versions publiées elle s'arrêtait en chemin, et les lieux, véhicules et objets n'étaient jamais prêts d'avance et figeaient le jeu à leur première apparition.
- **Performances** : Au premier lancement ou après une mise à jour, le jeu ne gèle plus plusieurs secondes au menu pendant sa préparation.
- **Graphismes** : Sur les PC peu puissants, le jeu ne gèle plus au menu jusqu'à ce que Windows le ferme : le décor animé du menu y est désactivé par défaut.
- **Graphismes** : Les cartes GeForce GT d'entrée de gamme démarrent maintenant sur le préréglage graphique Bas.
- **Interface** : La borne de missions repropose une mission abandonnée ou expirée, au lieu d'annoncer que vous l'avez déjà.
- **Minage** : Les morceaux de rocher ne passent plus à travers le sol quand on coupe un rocher ou qu'on casse un front de mine : un morceau qui traverse est remis sur le sol, ou sur le sol de la mine.
- **Graphismes** : Le jeu ne plante plus pendant la préparation du jeu au menu quand un village ou une ville ne peut pas être lu.
- **Graphismes** : Les ombres projetées par les lampes (appartements, entrepôt, projecteurs, phares) ne disparaissent plus pour revenir quelques secondes plus tard.

## [0.1.0-dev.202611171930] - 2026-11-17

### Changed

- **Joueur** : Un personnage ne peut plus se retrouver sans vêtements : le torse et les jambes sont toujours habillés.
- **PlanetTech** : Les rochers volcaniques soulèvent poussière et mottes de terre, de la couleur du sol touché, à chaque impact et à chaque rebond.

### Fixed

- **PlanetTech** : Les grottes à l'entrée large et basse ne cachent plus leur galerie derrière un mur : le sol y entre de plain-pied.
- **Joueur** : Une erreur à l'apparition n'empêche plus la mise en place de votre propre personnage.

## [0.1.0-dev.202611171246] - 2026-11-17

### Added

- **Interface** : Le panneau de debug affiche votre ping avec le serveur, rafraîchi chaque seconde.
- **Joueur** : Les personnages portent plusieurs vêtements à la fois, choisis zone par zone et couche par couche dans le créateur de personnage.
- **Joueur** : Un vêtement choisi dans le créateur retire ceux qui ne se portent pas avec lui.
- **Social** : Les joueurs peuvent désormais parler aux personnes autour d'eux sur le nouveau canal « Dire (autour) » : la ligne s'affiche au-dessus de leur tête, comme cel

### Changed

- **Joueur** : Les chaussures se choisissent à part des habits, et les personnages existants gardent la tenue qu'ils portaient.
- **Social** : Un message trop long, trop rapide ou envoyé alors que trop de lignes attendent est désormais refusé avec une explication dans le chat, au lieu d'être coupé ou ignoré sans rien dire.

### Fixed

- **Social** : Une notification sans titre affiche de nouveau son message.
- **PlanetTech** : Les routes vues de loin ne disparaissent plus par endroits.
- **Performances** : Le jeu ne se fige plus et ne se ferme plus (« ne répond pas ») sous Windows pendant le chargement du menu principal.
- **Performances** : Le menu principal ne se fige plus plusieurs secondes la première fois qu'il s'affiche après une mise à jour.

### Security

- **Joueur** : Le log du jeu n'affiche plus le jeton de connexion du joueur : un log partagé pour signaler un bug peut être publié sans risque.

## [0.1.0-dev.202611161605] - 2026-11-16

### Added

- **Joueur** : Un créateur de personnage, depuis le menu principal et à la première entrée en jeu : corps, visage, peau, yeux, cheveux, barbe et tenue.
- **Joueur** : Votre personnage peut être créé à partir de photos de votre visage, ou de votre webcam sous Linux.
- **Joueur** : Les autres joueurs voient votre personnage tel que vous l'avez fait, et il est gardé pour votre prochaine session.
- **Joueur** : Chaque personnage non joueur a un visage et un corps bien à lui.
- **Graphismes** : Les cheveux, les sourcils et les barbes sont faits de poils, et les cheveux bougent avec le vent et vos mouvements.
- **Graphismes** : Les visages clignent des yeux, regardent autour d'eux et bougent quand ils parlent.

### Changed

- **Graphismes** : La peau, les yeux et les lèvres paraissent réels : taches de rousseur, grains de beauté, rides qui viennent avec l'âge, iris coloré.

### Fixed

- **Graphismes** : Les routes ne sont plus noires avec un reflet qui change quand on tourne la tête.
- **Carte stellaire** : Une icône de maintenance ne reste plus au milieu de la carte stellaire près d'une mine.
- **Bâtiments** : On ne passe plus à travers les mains courantes des escaliers d'habitation.
- **Graphismes** : Les montagnes lointaines ne deviennent plus noires quand on lève la tête après un trajet en véhicule.

## [0.1.0-dev.202611141220] - 2026-11-14

### Added

- **Bâtiments** : Le garage a trois bornes de véhicules, chacune avec sa place.
- **Économie** : La fiche d'une mission a un bouton qui montre son lieu sur la carte stellaire, à la borne et sur le DataPad.

### Changed

- **Carte stellaire** : Les ascenseurs de mine et de canyon ont leur propre nom et leur propre couleur sur la carte stellaire.
- **Carte stellaire** : Un groupe de lieux sur la carte stellaire affiche le nom de celui où vous vous trouvez.
- **Carte stellaire** : Une machine en panne a son marqueur sur la carte stellaire.
- **Économie** : Une mission de réparation dit quel ascenseur est en panne et quelle partie.

### Fixed

- **Carte stellaire** : Une icône d'ascenseur ne reste plus au milieu de la carte stellaire près d'une mine.
- **Carte stellaire** : L'icône d'un groupe de lieux n'a plus de bavure en haut.
- **Audio** : Les pas sur l'ascenseur d'une mine jouent leur son.
- **Interface** : Les joueurs autour voient une réparation faite sur un écran mural.
- **Interface** : Une borne de missions ne garde plus les missions d'un autre joueur après l'avoir regardé s'en servir.
- **Carte stellaire** : Un village est un seul marqueur sur la carte stellaire, plus un groupe avec son propre entrepôt.
- **Carte stellaire** : Montrer le lieu d'une mission sur la carte stellaire ne dit plus que le lieu n'est pas sur la carte.
- **Carte stellaire** : Aller à un lieu sur la carte stellaire ne dézoome plus quand vous êtes déjà plus près.
- **Économie** : Une machine réparée refonctionne quand le service des missions tarde à répondre.
- **Interface** : La trésorerie d'une corporation s'affiche sans appuyer sur Charger.
- **Interface** : Le panneau de la bourse dit « Aucun échange » pour une ressource que personne ne détient ni ne demande.
- **Interface** : Sauter devant un écran n'appuie plus de nouveau sur le dernier bouton cliqué.
- **Joueur** : S'accroupir après s'être allongé ne met plus la vue au ras du sol.
- **Bâtiments** : Les escaliers des habitations ont des poteaux sous leurs mains courantes, et leurs marches ne dépassent plus.
- **Carte stellaire** : La carte stellaire ne montre plus de canyons qui n'existent pas sur le terrain.
- **Interface** : Le DataPad ne tremble plus quand on le lit depuis un véhicule.
- **Graphismes** : Les routes d'asphalte sont éclairées de la même façon dans les deux sens, et la route de corindon n'a plus l'air mouillée.

## [0.1.0-dev.202611121027] - 2026-11-12

### Added

- **Bâtiments** : Les machines tombent en panne : l'écran affiche une panne, la machine fait des étincelles, et ARES Machinery propose une mission pour la réparer.
- **Bâtiments** : Une machine en panne se répare sur son propre écran en alignant trois jauges liées, à la vue des joueurs présents, puis redémarre pendant 30 secondes.
- **Bâtiments** : La salle des pendus des mines est ouverte, et les distributeurs d'outils de minage sont maintenant à l'intérieur.
- **Audio** : Une mission prête à valider, une mission payée ou une vente en entrepôt joue un seul carillon au lieu du bip répété.
- **Audio** : Les écrans des machines et des bâtiments bourdonnent doucement quand on s'en approche.
- **Audio** : Les grottes et les mines ont leur propre ambiance, et le vent et les tempêtes ne s'y entendent plus.
- **Joueur** : Garder le clic enfoncé sur un écran garde le bras tendu, le doigt suivant le viseur.

### Changed

- **Minage** : Une caisse de minerai concassé compte pour le métal qu'elle contient : un minerai plus pur paie plus, et le raffinage rend autant de kilos de lingots qu'il en est entré.
- **Économie** : Le tableau des cours distingue une pénurie d'un marché saturé, par une couleur et un mot, à part de la tendance du prix sur un jour.
- **Interface** : Le message affiché sans outil de minage nomme la salle des pendus.
- **Minage** : La paroi de la mine se casse partout où frappe le marteau-piqueur ; la fissure montre seulement la couche qui va tomber.
- **Minage** : Après avoir cassé une couche, le joueur recule de quelques mètres, à l'écart des blocs qui tombent.

### Fixed

- **Minage** : La poussière de la mine avance dans la galerie en nuage déchiqueté et non plus en bulle ronde.
- **Minage** : La poussière masque désormais les autres joueurs comme elle masque la roche.
- **Minage** : Un rocher assez petit pour être porté n'affiche plus de trait de fissure.
- **Objets** : « Porter » apparaît de tous les côtés d'un rocher ou d'une caisse.
- **Minage** : Plus de marche dans le sol entre l'ascenseur et les galeries.
- **Véhicules** : La rampe de l'ascenseur à camions de la mine ne secoue plus la plateforme, et le pont arrive au niveau de chaque sol.
- **Véhicules** : Un camion ne sautille plus sur l'ascenseur de la mine et n'apparaît plus ailleurs en y montant ou en en descendant.

## [0.1.0-dev.202611111658] - 2026-11-11

### Added

- **Minage** : Les villages miniers ont une mine : un puits profond avec plusieurs niveaux et des galeries, droites ou sinueuses, à explorer en camion.
- **Minage** : Percez le front d'une galerie pendant 20 secondes : il se fissure et ses blocs tombent, des rochers chargés d'or à découper jusqu'à pouvoir les porter.
- **Minage** : Une couche qui tombe remplit la galerie d'une poussière qui se dissipe en 40 secondes.
- **Véhicules** : Un ascenseur à camions descend le puits de la mine en s'arrêtant à chaque niveau ; la borne d'un niveau l'y appelle, et sa rampe se relève pendant qu'il roule.
- **Économie** : Un tableau des cours à l'hôtel de ville affiche le prix de chaque matériau, sa variation sur un jour et sa courbe.
- **Interface** : Les tableaux de l'entrepôt affichent pictogrammes, étagères et poids, page par page.
- **Audio** : Deux nouvelles musiques passent dans les villages.
- **Économie** : Le minerai rangé dans un entrepôt hors mission est acheté au cours du marché, avec une notification.
- **Économie** : ARES Security propose des inspections : rejoindre une zone affichée sur la carte stellaire, à 5 à 40 km d'un village, et être payé à l'arrivée.
- **PlanetTech** : Les grottes creusées dans le corindon ont des parois d'un blanc laiteux et se couvrent de cristaux de la couleur de leur roche, des rubis dans le corindon blanc.
- **Joueur** : La lampe torche a un mode UV (Alt+U) qui fait luire les cristaux et la pierre laiteuse.
- **Graphismes** : Les cristaux renvoient la lumière de la lampe comme de vraies gemmes : reflets vifs et éclats de leur couleur qui bougent quand on tourne autour.

### Changed

- **Graphismes** : La lumière du jour n'atteint plus le fond d'une mine : seule votre lampe l'éclaire.
- **Véhicules** : Les caisses et morceaux de roche posés dans une benne s'alignent sur une grille ; ce qui n'a pas de place se cale tout seul, en tas compris, et ne bouge plus sur la route.
- **Interface** : Une mission de transport liste ses étapes, chargement, raffinage et livraison, et les coche au fur et à mesure.
- **Joueur** : Les objets s'atteignent à 2 m au lieu de 1,5 m.
- **Minage** : L'outil de minage est à la ceinture à la connexion.
- **Graphismes** : La lumière du jour n'entre plus dans les grottes : seules votre lampe et les cristaux lumineux les éclairent.

### Fixed

- **Véhicules** : Les camions qui entrent dans une grotte ou une mine ne sont plus renvoyés à la surface.
- **Performances** : Plus de long blocage la première fois qu'on regarde au fond d'une mine.
- **Interface** : Une mission terminée ou abandonnée ne reste plus ouverte dans le DataPad.
- **Économie** : Les transactions de la banque affichent la mission qu'elles paient, un type lisible et leur date.
- **Objets** : Une caisse de mission garde son bandeau de mission à travers la raffinerie, et sa plaque s'affiche plus tôt.
- **Minage** : L'invite Porter s'affiche sur le morceau de roche regardé, son trait part de ce morceau, et c'est ce morceau qui est pris.
- **Minage** : L'outil de minage ne se retourne plus pendant la coupe.
- **Interface** : L'invite pour déposer l'outil ne pointe plus un objet voisin.
- **Interface** : L'émetteur d'une mission se lit par son nom et ce qu'il est, ARES · Corporation, au lieu de « politics ».
- **Véhicules** : Un morceau de roche posé dans une benne repose sur le plancher au lieu de flotter.

## [0.1.0-dev.202611092135] - 2026-11-09

### Added

- **Économie** : Une caisse réservée ou transportée pour une mission l'indique sur sa plaque, avec le nom de la mission.
- **Économie** : Une mission affiche son délai avant d'être prise, et la durée restante une fois prise.
- **Interface** : F4 ouvre le DataPad directement sur vos missions ; la touche se change dans les commandes.

### Changed

- **Performances** : Les coulées de lave n'envoient plus que quelques kilo-octets aux joueurs proches au lieu de centaines, et s'affichent tout de suite pour un joueur qui arrive en pleine éruption.
- **Économie** : Les caisses d'un entrepôt ont des poids différents.
- **Interface** : Les listes de missions du DataPad ouvrent leur première mission quand vous changez d'onglet.
- **Bâtiments** : Le village minier compte quatre concasseurs.
- **Bâtiments** : Les lampadaires de la ville usine font face à la route.

### Fixed

- **PlanetTech** : La lave coule désormais sur les volcans en éruption pour tous les joueurs à proximité.
- **Performances** : Les coulées de lave et la fumée des volcans ne font plus chuter les images par seconde près d'un volcan en éruption.
- **Serveur** : Un serveur ne se déconnecte plus en boucle quand une coulée de lave est en cours dans sa zone.
- **Économie** : Prendre une caisse de mission ne vous en réserve plus une autre sur une autre étagère.
- **Économie** : Une caisse de mission reposée sur une étagère reste celle de la mission.
- **Économie** : L'écran des retraits nomme l'étagère tampon.
- **Interface** : Lever le DataPad pose ce que vous portez, et aucune invite ne s'affiche par-dessus.

## [0.1.0-dev.202611082200] - 2026-11-08

### Added

- **Économie** : Les caisses sur les étagères d'un entrepôt sont son stock : elles disparaissent quand le village consomme et apparaissent quand il reçoit des marchandises.
- **Économie** : Une caisse rangée dans un entrepôt change de propriétaire et devient assicé à la Corpo/organisation qui détient l'entrepôt. Si mission de transport, l'entrepot réserve des caisses aux joueurs.
- **Économie** : Les étagères des entrepôts sont numérotées et leurs allées peintes au sol.
- **Économie** : Un écran de l'entrepôt liste ce qu'il contient, et un autre les caisses qui attendent chaque transporteur.
- **Véhicules** : La plaque d'un camion porte le nom du joueur qui l'a fait livrer.
- **Audio** : La voix passe par une touche à maintenir par défaut, et le micro peut rester ouvert dans les réglages.
- **Joueur** : Vous voyez votre propre outil à votre ceinture.

### Changed

- **Interface** : Le DataPad change de look : une interface sombre aux accents ambrés, le titre et les sections de chaque application dans son en-tête, et des onglets soulignés en dessous.
- **Interface** : L'accueil du DataPad affiche votre solde, des raccourcis vers vos missions, vos demandes d'amis et votre inventaire, et vos missions en cours avec leur étape actuelle.
- **Interface** : Les écrans du DataPad montrent leurs listes à côté du détail de l'élément choisi ou à côté de leur formulaire.
- **Interface** : Les signalements et le diagnostic sont regroupés dans l'application Plus du DataPad.
- **Interface** : Une liste vide du DataPad dit ce qui y apparaîtra, avec un bouton quand il y a quelque chose à faire.
- **Économie** : Vos cartes de mission montrent le trajet, l'étape actuelle et son avancement, et une mission se partage depuis un bouton Partager dans son détail.
- **Économie** : Une pile de votre inventaire se met en vente directement depuis son détail.
- **Économie** : Un virement affiche un récapitulatif du montant et du solde restant avant l'envoi.
- **Minage** : La raffinerie prend plusieurs caisses d'un même propriétaire et affiche son métal en kilogrammes.
- **Véhicules** : Un camion surchargé vide sa batterie trois fois plus vite.
- **Bâtiments** : Un téléporteur utilisé montre aux autres ce que son utilisateur choisit.
- **Bâtiments** : Le liseré doré de l'hôtel de ville reste allumé de jour.

### Fixed

- **Carte stellaire** : La carte stellaire s'ouvre de nouveau dans l'onglet Navigation du DataPad après un changement de langue.
- **Minage** : La raffinerie explique pourquoi elle refuse des caisses de propriétaires différents.
- **Économie** : Le lieu d'une mission s'affiche par son nom au lieu d'un code.
- **Économie** : L'onglet En cours d'une borne n'affiche plus les missions terminées.
- **Carte stellaire** : Les marqueurs d'une mission quittent la carte quand elle se termine.
- **Social** : Une notification nomme le joueur qui l'envoie.
- **Interface** : Les marchandises de l'inventaire s'affichent par leur nom et leur poids.
- **Interface** : Un distributeur montre une livraison commandée par un personnage au lieu de son économiseur d'écran.
- **Véhicules** : La carte de l'écran de cabine du camion n'affiche plus l'aide des touches.

## [0.1.0-dev.202611071908] - 2026-11-07

### Added

- **Minage** : La raffinerie cumule plusieurs caisses de minerai concassé jusqu'à une caisse de lingots pleine, que l'on peut aussi extraire avant.
- **Interface** : Un écran utilisé par un joueur montre aux autres ce qu'il fait, sans qu'ils puissent y toucher.
- **Économie** : Vos missions sont rangées en onglets En cours, Terminées et Arrêtées, et un objectif nomme le lieu où il se passe.
- **Objets** : Une caisse de transport montre aussi sa plaque sur son dessus, et les caisses rangées la montrent vers l'allée.
- **Objets** : Une charge lâchée en l'air montre un trait et une croix là où elle va tomber.

### Changed

- **Minage** : Le concassage et le raffinage durent 5 secondes, et un concasseur plein attend qu'on extraie sa caisse.
- **Économie** : Les quantités des missions sont dans l'unité de la marchandise : kilos et tonnes, litres et mètres cubes.
- **Économie** : L'avancement de votre mission se met à jour sur le DataPad au fil des livraisons.
- **Véhicules** : La batterie d'un camion se vide selon la charge transportée et les pentes montées.
- **Véhicules** : L'écran central du camion montre la caméra de recul avant la carte.
- **Bâtiments** : Le grand écran de l'hôtel de ville est un tiers moins haut.
- **Interface** : Les applis du DataPad n'ont plus de bouton Accueil, et leur titre est au-dessus de leurs onglets.

### Fixed

- **Véhicules** : Seuls les objets qu'un joueur peut porter se chargent dans la benne d'un camion.
- **Joueur** : S'allonger dans un lit ne fait plus tourner la tête.
- **Joueur** : Le message Lâcher ne reste plus affiché après une reconnexion.
- **Interface** : Le voyant de notification du DataPad clignote jusqu'à ce que vous ouvriez la nouvelle.
- **Performances** : Les écrans hors de vue ne coûtent plus de temps d'image.
- **Serveur** : Marcher ou rouler vers une nouvelle zone ne fait plus saccader un instant les déplacements de tout le monde.
- **Minage** : Un champ minier qui se remplit de rochers ne fige plus le serveur.
- **Performances** : Arriver près d'un village ne fige plus le jeu pendant que son sol se met en place.

## [0.1.0-dev.202611070913] - 2026-11-07

### Changed

- **Performances** : Les villages et les villes sont bien plus fluides : les écrans des machines ne s'animent plus quand personne ne les regarde.

## [0.1.0-dev.202611061946] - 2026-11-06

### Added

- **Minage** : Les villages miniers ont un Concasseur qui transforme les morceaux de roche découpés en caisses de minerai concassé, et les villes usines une Raffinerie qui transforme une caisse de minerai concassé en lingots.
- **Objets** : Les caisses de transport affichent sur une plaque e-ink leur contenu, leur poids, leur pureté et leur propriétaire, éclairée la nuit.
- **Économie** : Les caisses rangées dans un dépôt de marchandises remplissent son entrepôt, et les missions de livraison comptent ce que vous y apportez.
- **Économie** : Les missions se valident à l'hôtel de ville du village de livraison, qui montre leur avancement dans un nouvel onglet En cours.
- **Économie** : Une mission prise peut être partagée avec son groupe ou un joueur : avancement et récompense partagés.
- **Interface** : L'onglet du DataPad concerné par une notification clignote jusqu'à son ouverture, et les catégories de mission ont des pictogrammes.
- **Bâtiments** : L'hôtel de ville est désormais un bâtiment ARES modélisé : une halle brutaliste avec son portail, sa tour de contrôle, son parvis et sa stèle, pensée pour le froid polaire.
- **Bâtiments** : À l'intérieur de l'hôtel de ville, un bureau de superviseur domine la salle, au-dessus des archives, avec un poste de garde près de la porte.
- **Bâtiments** : L'hôtel de ville affiche toutes les missions proposées sur un grand panneau de petites annonces qui défile sans fin, une nouvelle mission s'allumant à son arrivée.
- **Bâtiments** : Quatre bornes de missions dans l'hôtel de ville listent les missions par type et par donneur, les trient, montrent le détail de chacune et permettent de l'accepter.
- **Interface** : Une mission acceptée à une borne fait clignoter votre DataPad, qui s'ouvre dessus.
- **Objets** : Les distributeurs et les bornes attendent derrière un écran de veille aux couleurs de leur marque, déverrouillé par un léger carillon.

### Changed

- **Interface** : Le DataPad montre les missions prises ; les missions se prennent désormais à un hôtel de ville.
- **Bâtiments** : Les bornes de missions sont placées à côté du grand panneau des missions.
- **Performances** : L'arrivée dans une ville est bien plus fluide : bâtiments, étagères et enseignes ne font plus chuter les FPS.
- **Performances** : Les petites pièces des bâtiments ne sont plus affichées de loin, ce qui améliore les FPS en ville.
- **Performances** : Rouler ne provoque plus de rafales d'images lentes.

### Fixed

- **Audio** : Les bruits de pas sur le sol d'un bâtiment modélisé jouent le bon son partout.
- **Commandes** : La molette fait défiler l'écran que vous regardez au lieu de changer votre vitesse de marche.
- **Objets** : Les logos sur les côtés du terminal des véhicules ne sont plus déformés.
- **Serveur** : Arriver dans une ville ne gèle plus le serveur pendant plusieurs secondes.
- **PlanetTech** : Les joueurs ne passent plus à travers le sol d'une ville pendant le calcul de sa collision.
- **Bâtiments** : Les clôtures des villages et des villes arrêtent désormais les joueurs et les véhicules.

## [0.1.0-dev.202611042208] - 2026-11-04

### Added

- **Bâtiments** : Les villages miniers suivent le plan du village MVP : la mine, une avenue, des allées piétonnes, une trentaine de bâtiments au nom en néon.
- **Bâtiments** : Les villes factory suivent le plan du village MVP : un centre civique, des habitations, une usine clôturée avec ses cours de minerai, ses fours et ses quais de chargement, la logistique, une raffinerie de Dédurium clôturée et un champ d'éoliennes.
- **Bâtiments** : Seize nouvelles icônes sur la carte : école, cimetière, prison, tribunal, lieu de culte, stade, cinéma, banque, police, pompiers, poste de contrôle, bar, motel, auto-école, administration, parking.
- **PlanetTech** : Un village repose sur un sol commun en pente douce, avec ses routes, ses allées et ses barrières tracées dessus.

### Changed

- **PlanetTech** : Le réseau routier et ferroviaire de Tarsis III est mis à jour et ses volcans sont retouchés.
- **Interface** : Les bulles d'action montrent le bouton de la souris à presser par une image de la souris au lieu de son nom.
- **Graphismes** : Les enseignes au néon prennent la couleur de la filiale ARES qui gère le bâtiment, et ne dépassent plus de leur mur, dans aucune langue.
- **PlanetTech** : La pente autour d'un bâtiment nivelé est une courbe en S douce.
- **PlanetTech** : Le terrain autour du joueur apparaît plus vite : générer une portion de sol prend environ 30 % de temps en moins.
- **PlanetTech** : Le terrain autour du joueur apparaît bien plus vite : générer une portion de sol prend environ quatre fois moins de temps.

### Fixed

- **Graphismes** : L'ampoule du lampadaire de 3,4 m s'allume avec sa cellule photoélectrique.
- **Audio** : Les pas sur les bâtiments provisoires sonnent comme de la roche au lieu d'une erreur.
- **Graphismes** : Tous les joueurs voient les éoliennes au même angle.
- **Joueur** : Sortir de son habitation ne vous envoie plus parfois dans l'espace.
- **PlanetTech** : Les grottes ne sont plus placées à la position d'une autre grotte quand un joueur s'éloigne pendant qu'une grotte s'ajuste au terrain.

## [0.1.0-dev.202611032229] - 2026-11-03

### Fixed

- **PlanetTech** : Le jeu ne plante plus, dans de rares cas, en roulant près des grottes, villages, ponts ou voies ferrées, ou avec la carte stellaire ouverte.
- **Joueur** : La marche ne fait plus de petit retour en arrière tous les quelques pas quand la connexion est irrégulière.

## [0.1.0-dev.202611030700] - 2026-11-03

### Added

- **Interface** : Quand la connexion échoue ou se coupe, le jeu dit pourquoi : serveur injoignable ou réseau qui bloque l'UDP, connexion perdue, ou mise à jour du jeu nécessaire.

### Changed

- **Serveur** : Le jeu dialogue avec le serveur par une connexion plus rapide et plus légère : les positions prennent une fraction de la bande passante, et un paquet perdu ne retarde plus ceux qui le suivent.

## [0.1.0-dev.202610312141] - 2026-10-31

### Fixed

- **PlanetTech** : Le premier joueur qui entre dans une grotte est maintenant invité à lui donner un nom, et le bandeau de la grotte indique qui l'a découverte.

## [0.1.0-dev.202610312001] - 2026-10-31

### Added

- **PlanetTech** : Le premier joueur qui entre dans une grotte en devient le découvreur et peut lui proposer un nom, qu'ARES examine avant de le publier.
- **Interface** : Une grotte que vous avez découverte apparaît sur votre carte stellaire, et un bandeau nomme la grotte où vous entrez.

### Changed

- **Performances** : Les grottes se construisent plusieurs fois plus vite à votre approche.
- **Performances** : Quand une grotte ne peut pas être posée sur le relief, les grottes suivantes n'attendent plus plusieurs minutes avant d'apparaître.

### Fixed

- **PlanetTech** : Le sol rejoint de nouveau l'entrée des grottes : plus de rebord autour de l'ouverture sur terrain plat.
- **PlanetTech** : Les parois des entrées de grottes ne dépassent plus du sol sur les pentes de montagne.

## [0.1.0-dev.202610302025] - 2026-10-30

### Added

- **PlanetTech** : 200 grottes à explorer sur Tarsis III, avec des entrées en pente, des dolines et des puits de lumière naturelle.
- **PlanetTech** : Des formations rocheuses variées autour des entrées de grottes et le long des parois des dolines.

## [0.1.0-dev.202610272312] - 2026-10-27

### Added

- **Bâtiments** : Les téléporteurs des villages et des villes sont de nouveau en service.

### Changed

- **PlanetTech** : Les routes, biomes et montagnes de Tarsis 3 sont mis à jour, avec deux nouveaux villages miniers.

## [0.1.0-dev.202610261740] - 2026-10-26

### Changed

- **Graphismes** : Les étoiles sont des points nets au lieu de taches floues, et seule une poignée d'entre elles brille fort.

### Removed

- **Bâtiments** : Les téléporteurs des villages et des villes sont hors service pour le moment.

### Fixed

- **Véhicules** : Les PNJ reprennent un camion à la borne du garage pour rouler jusqu'à leur usine.

## [0.1.0-dev.202610252104] - 2026-10-25

### Changed

- **Bâtiments** : Le container d'une habitation n'a plus qu'une porte, toujours fermée, à côté d'une entrée ouverte.
- **Interface** : Le panneau de debug serveur indique la frontière du serveur jusqu'à 30 km et ne liste plus toutes les zones.

### Fixed

- **Bâtiments** : Les PNJ sortent de chez eux et longent les coursives sans être bloqués par les portes des containers.
- **Bâtiments** : La porte et les murs des containers n'ont plus de texture étirée.
- **Interface** : Le chat n'affiche plus de barre de défilement quand il est plein de messages ; elle n'apparaît plus que pendant l'écriture.
- **Interface** : Au-delà de 100 messages, le chat garde les 50 derniers avec leur heure, au lieu d'un seul.
- **Serveur** : Les joueurs n'avancent plus par à-coups quand un PNJ proche n'arrive pas à rejoindre sa destination.

## [0.1.0-dev.202610251555] - 2026-10-25

### Fixed

- **Joueur** : La vue à la première personne ne voit plus à travers les murs, en s'en approchant comme debout, accroupi ou allongé contre eux.
- **Objets** : Une caisse ou un rocher porté ne peut plus être posé à plat contre un mur : visé, il va au sol au pied du mur.
- **Véhicules** : Les caisses et rochers chargés dans la benne du camion ne s'enfoncent plus dans le plancher.
- **Véhicules** : Une charge posée dans la benne du camion reste entre ses ridelles au lieu de dépasser ou d'entrer dans la cabine.
- **Interface** : Sous Linux, le jeu ne se ferme plus au démarrage sur les systèmes sans ICU (NixOS, distributions minimales).
- **Audio** : Sous Linux, le jeu ne se ferme plus à l'entrée en jeu quand libva manque : le chat vocal reste coupé à la place.
- **Joueur** : Les PNJ ne restent plus bloqués à la porte du dépôt cargo quand ils vont travailler.
- **Audio** : Le jeu ne plante plus à sa fermeture sous Windows.

## [0.1.0-dev.202610251000] - 2026-10-25

### Changed

- **Bâtiments** : Les cabines de douche et de toilettes sont retirées des habitations pour le moment.

### Fixed

- **Bâtiments** : Le jeu ne plante plus en traversant un village d'habitations.

## [0.1.0-dev.202610250910] - 2026-10-25

### Security

- **Serveur** : Un joueur ne peut plus prendre le contrôle des commandes réservées aux personnages non joueurs.

## [0.1.0-dev.202610232347] - 2026-10-23

### Changed

- **Objets** : Les admins peuvent ouvrir la roue d'apparition dans toutes les versions du jeu, pour faire apparaître des objets et remplir les dépôts de fret.

### Fixed

- **Interface** : Le panneau de debug affiche le nombre de serveurs et de joueurs de l'univers en nombres entiers.
- **Joueur** : Les rochers et les camions gardent leur poids : un joueur ne fait plus glisser un rocher, et monter sur un camion ne le renverse plus ni ne le fait tourner sur lui-même.
- **PlanetTech** : Plus de mur invisible dans les canyons sous les ponts d'autoroute.

## [0.1.0-dev.202610231800] - 2026-10-23

### Added

- **Objets** : Les admins peuvent remplir de caisses les étagères du dépôt de fret le plus proche, depuis la roue d'apparition.
- **Bâtiments** : Les maisons ont une lumière au plafond, qu'on allume et éteint depuis la porte ou depuis le lit.
- **Bâtiments** : Une veilleuse près du lit évite qu'une maison soit plongée dans le noir.
- **Joueur** : Vous vous réveillez allongé dans votre lit à la connexion.
- **Véhicules** : Le garage a une borne tactile de véhicules : choisissez un véhicule sur son écran, il sort aussitôt sur la place de stationnement.
- **Objets** : Chaque garage a un transpalette (sans feature)
- **Interface** : L'action possible sur un objet s'affiche dans un cadre près du viseur, reliée à l'objet par un trait ; elle se désactive dans Réglages › Général.
- **Véhicules** : Chaque trappe de composant du camion porte son numéro, affiché à côté de sa case sur le tableau de bord.

### Changed

- **Bâtiments** : La lampe de chevet ne s'allume plus seule à la nuit : on l'allume à la main.
- **Joueur** : Allongé dans votre lit, vous pouvez utiliser la lampe ou l'interrupteur à portée ; sans rien viser, la touche d'action vous lève.
- **Véhicules** : Le plateau et la plaque arrière du camion sont repeints.
- **Audio** : Le camion électrique a de nouveaux sons : un son d'alimentation plus doux à l'allumage et à l'extinction, et un ronronnement qui monte en douceur au démarrage.
- **Bâtiments** : Tout le monde peut fermer la porte d'entrée d'un logement restée ouverte, qui ne bloque donc plus une coursive ; seul son occupant peut l'ouvrir.

### Removed

- **Véhicules** : La borne « Demander un camion » du garage, remplacée par la borne de véhicules.

### Fixed

- **Objets** : Les caisses rangées sur une étagère ne passent plus au travers quand la zone change de serveur.
- **Performances** : Un dépôt de fret rempli de caisses ne ralentit plus le jeu à quelques images par seconde.
- **Interface** : Quand ta session a expiré, l'erreur de connexion dit de relancer le jeu depuis le launcher.
- **Graphismes** : La lumière du soleil ne traverse plus les toits : une maison fermée reste sombre en plein jour.
- **Bâtiments** : Les portes métalliques des maisons ne reflètent plus le ciel ni le soleil.
- **Bâtiments** : Les immeubles d'habitation d'un village font au plus trois niveaux : un rez-de-chaussée et deux étages.
- **Bâtiments** : La plaque rouge ou verte d'un logement garde sa couleur vue de loin.
- **Minage** : L'outil de minage montre son nouveau modèle en main, comme au sol.
- **Audio** : Le jeu ne plante plus en quittant après une discussion vocale.
- **Carte stellaire** : Le jeu ne plante plus de temps en temps avec la carte stellaire ouverte.
- **Joueur** : Lire le DataPad ne montre plus votre propre bras devant son écran.
- **Bâtiments** : Les portes ouvertes des logements des PNJ ne bloquent plus le passage comme un mur invisible.
- **Bâtiments** : Une porte trouvée ouverte propose de la fermer, et non plus de l'ouvrir.
- **Interface** : La borne de commande de camion du garage, les panneaux du garage et du dépôt de fret, l'écran du dépôt de roches et celui de l'ascenseur à véhicules sont traduits.
- **Véhicules** : Un siège derrière une portière fermée ne demande plus d'ouvrir d'abord la porte : sa poignée le propose.
- **Commandes** : L'aide F1 montre les touches pour diriger un véhicule.
- **Véhicules** : Le verre des phares du camion ne s'allume plus qu'avec ses phares.

## [0.1.0-dev.202610221715] - 2026-10-22

### Fixed

- **Performances** : Les personnages ne font plus un bond en avant toutes les dix secondes sur les serveurs qui enregistrent leurs performances.

## [0.1.0-dev.202610221135] - 2026-10-22

### Added

- **Objets** : Added materials and decals to the Hammerdrill

### Changed

- **Performances** : Les cabines de douche et de WC pèsent beaucoup moins sur les serveurs.
- **Performances** : Les toits des containers d'habitation coûtent beaucoup moins cher à afficher, avec la même forme.
- **Bâtiments** : La texture de la peinture se voit désormais sur les toits des containers d'habitation.
- **Performances** : Le jeu tourne plus vite dans les villages, de jour comme de nuit, surtout vu d'en haut.
- **Performances** : Le sol, la brume et les éclairages de nuit coûtent moins cher à afficher, avec le même rendu.

### Fixed

- **Performances** : Les serveurs ne ralentissent plus quand des joueurs sont dans des villages : la gravité de la planète ne vérifie plus que ce qui peut bouger.
- **Objets** : On ne traverse plus les toilettes ni le pommeau de douche.
- **Performances** : Arriver dans un village ne fige plus le jeu pendant sa construction.
- **Performances** : Le menu principal ne saccade plus chaque seconde.
- **Performances** : Le sol ne saccade plus pendant son chargement, le long de la voie ferrée comme ailleurs.

## [0.1.0-dev.202610220605] - 2026-10-22

### Added

- **Joueur** : Un journal de déplacement (client.ini) enregistre à quel rythme et avec quelle régularité votre propre position vous parvient, pour signaler les saccades.
- **Interface** : Le panneau de debug indique à quelle distance se trouve la frontière du serveur actuel dans la direction de la caméra.
- **Carte stellaire** : Les emplacements de vos missions, d'autres joueurs et des corporations sont maintenant sur la carte stellaire, chacun avec son icône.
- **Carte stellaire** : Quand un formulaire attend un emplacement, cliquer-en un sur la carte le choisit — il n'est plus nécessaire de viser une planète.
- **Interface** : Un objectif indique maintenant l'emplacement où il se déroule et vous y emmène sur la carte.
- **Interface** : Les biens et les unités demandés par un contrat se choisissent dans le catalogue du marché au lieu d'être saisis.

### Changed

- **Minage** : Une extraction emballe maintenant un seul minéral : le bouton ne s'allume que lorsqu'un minéral tient une caisse entière, et le minerai se compte en litres.
- **Interface** : Les missions que vous avez émises sont signalées dans la liste des missions.

### Fixed

- **Joueur** : Votre personnage ne fait plus d'embardée en avant quand plusieurs mises à jour de position arrivent en même temps.
- **Objets** : Le conteneur d'expédition retravaillé est de nouveau jaune au lieu de noir.
- **Objets** : Les conteneurs empilés reposent de nouveau l'un sur l'autre au lieu de s'enfoncer.
- **Interface** : Les invites d'interaction ne s'affichent plus à travers les murs.
- **Véhicules** : Un composant derrière une trappe fermée ne peut plus être pris ni vu à travers elle.
- **Joueur** : Se lever de son lit ne fait plus passer à travers le mur chez le voisin, et la vue revient droit devant.
- **Carte stellaire** : Votre logement s'affiche par-dessus les étages au-dessus de lui sur la carte stellaire.
- **Carte stellaire** : La carte stellaire ne fait plus chuter les images par seconde dans un village.
- **Joueur** : Le DataPad s'ouvre en mode Dieu.
- **Performances** : Le jeu ne plante plus quand on le quitte.
- **Performances** : La première ration, le premier outil ou le premier lieu rencontrés ne figent plus le jeu un instant.
- **Serveur** : Les missions de transport de passagers et de livraison lisent votre siège et vos biens directement, au lieu d'une présence rafraîchie chaque minute sans l'un ni l'autre.
- **Serveur** : Votre position, un emplacement et une zone de mission sont enregistrés par rapport à leur planète : ils ne s'écartent plus d'elle quand elle orbite.

## [0.1.0-dev.202610211614] - 2026-10-21

### Added

- **Bâtiments** : Les logements d'arrivée sont des conteneurs d'habitation, chacun avec un lit, une table de chevet et une armoire.
- **Bâtiments** : Les logements en conteneurs montent sur plusieurs étages, desservis par des coursives et des escaliers.
- **Bâtiments** : La plaque d'un conteneur affiche son numéro, en rouge s'il est occupé et en vert s'il est libre, et le nom de son occupant est sur la porte.
- **Objets** : Les portes, les tiroirs et la lampe de chevet de votre logement s'ouvrent, se ferment et s'allument, et tout le monde les voit comme vous les avez laissés.
- **Objets** : Les étagères de l'armoire accueillent ce que vous portez.
- **Joueur** : Vous pouvez vous allonger sur votre lit et vous relever.
- **Joueur** : Les garde-corps et les barrières peuvent être franchis d'un saut.
- **Carte stellaire** : Votre logement apparaît sur la carte stellaire, depuis n'importe où sur sa planète.
- **Interface** : Toucher un écran y porte votre main, avec un son de contact.
- **Audio** : Les portes de conteneur, les armoires et les tiroirs ont leurs propres sons.
- **Bâtiments** : Chaque logement a une douche, des toilettes et un miroir.
- **Objets** : Le miroir montre la pièce et vous-même, et ses lumières s'allument comme un néon.
- **Objets** : La lumière de la douche et des toilettes s'allume quand leur porte s'ouvre et s'éteint quand plus personne n'est dedans.
- **Bâtiments** : Un village minier compte environ 250 logements.

### Changed

- **Interface** : Les écrans se cliquent de plus près.
- **Interface** : Un meuble qui ne vous appartient pas affiche une invite en rouge.
- **Objets** : Les portes s'arrêtent quand elles rencontrent un mur ou un meuble.
- **Interface** : L'invite d'interaction s'affiche à côté du viseur.
- **Performances** : Seuls les logements proches de vous sont meublés : un village de logements coûte moins cher à afficher.

### Fixed

- **Graphismes** : Un village de logements ne manque plus de place pour ses effets de shader.

## [0.1.0-dev.202610201627] - 2026-10-20

### Changed

- **Performances** : Les serveurs restent fluides autour des villages animés : les foules de personnages ne recalculent plus leur trajet toutes en même temps.

## [0.1.0-dev.202610201544] - 2026-10-20

### Added

- **Interface** : L'écran de chargement affiche votre place dans la file quand les serveurs sont pleins.
- **Objets** : Lit
- **Objets** : Table de chevet
- **Objets** : Armoire
- **Objets** : Cabine de douche
- **Objets** : Cabine de toilettes
- **Objets** : Lavabo
- **Objets** : Miroir

### Changed

- **Objets** : Les conteneurs standard ont leurs vraies dimensions, avec des collisions qui épousent leur forme.
- **Objets** : Les conteneurs standard coûtent moins cher à afficher de loin.

### Fixed

- **Objets** : Les conteneurs standard ne disparaissent plus quand on les regarde de loin.
- **Objets** : La peinture jaune des conteneurs s'affiche de nouveau correctement.

## [0.1.0-dev.202610192155] - 2026-10-19

### Fixed

- **Performances** : Les serveurs de jeu sans personne dessus n'occupent plus chacun un cœur de processeur entier.

## [0.1.0-dev.202610192045] - 2026-10-19

### Added

- **Joueur** : Un DataPad porté au poignet gauche : levez-le pour lire la tablette des services sur son écran, même au volant ; un voyant vert et un bip signalent qu'un message attend.
- **Véhicules** : Le régulateur de vitesse maintient la vitesse à laquelle vous roulez : activez-le avec Ctrl+T, ajustez-le à la molette, et reprenez la main en appuyant sur une pédale.
- **Véhicules** : L'écran central du camion peut afficher la carte stellaire ou la caméra de recul, ou rester en veille avec le logo ARES Hauling : visez-le et appuyez sur F pour changer, pour tout l'équipage.
- **Véhicules** : En marche arrière, l'écran central affiche la caméra de recul, quel que soit son mode.
- **Véhicules** : La carte stellaire de l'écran du camion est partagée : quand un passager zoome ou la déplace, tout l'équipage voit la même vue.
- **Carte stellaire** : Les bâtiments, distributeurs, ascenseurs, téléporteurs et véhicules apparaissent sur la carte stellaire, avec leur pictogramme et leur nom au survol.
- **Carte stellaire** : La carte stellaire se zoome jusqu'au mètre autour de vous.
- **Carte stellaire** : La carte stellaire se manie comme une carte en ligne : glisser pour tourner, glisser au clic droit pour zoomer, clic droit pour copier les coordonnées ou poser un repère, Tab pour chercher.
- **Audio** : L'ascenseur à véhicules fait retentir une alarme aux deux paliers pendant qu'il roule.
- **Audio** : Les suspensions des véhicules émettent un choc pneumatique sur une bosse, un nid-de-poule ou une réception de saut, entendu par tous les joueurs proches depuis la roue concernée, plus fort et plus grave selon la violence du choc.

### Changed

- **Véhicules** : Les véhicules subissent une vraie résistance de l'air et du roulement : le moteur travaille encore à pleine vitesse, et un air plus rare laisse aller un peu plus vite.
- **Joueur** : Votre personnage se lance et s'arrête de courir plus vivement, et avance de façon fluide au lieu de petites saccades.
- **Joueur** : Passer de la marche à la course ne donne plus d'à-coup à la vue.
- **Objets** : Les caisses métalliques, batteries et moteurs sonnent comme du métal quand on les prend et qu'on les pose.
- **Commandes** : Le limiteur de vitesse se règle désormais à la molette seule.
- **Audio** : Le bruit des pneus devient plus fort et plus aigu avec la vitesse, et s'efface quand les roues quittent le sol.
- **Audio** : Le frottement des pneus quand on braque est plus discret.
- **Véhicules** : Les phares du camion éclairent la route devant lui au lieu d'une tache juste devant le pare-chocs.

### Fixed

- **Véhicules** : Les caisses déposées dans la benne du camion sont détectées là où se trouve vraiment la benne.
- **Carte stellaire** : Les routes et les canyons ne tremblent plus sur la carte stellaire en zoom rapproché.
- **Performances** : Le serveur de jeu ralentit beaucoup moins quand beaucoup de joueurs arrivent ou quand une région du monde passe sur un autre serveur.
- **Serveur** : Le serveur de jeu ne plante plus au hasard pendant le chargement des villages.
- **Audio** : Le conducteur n'entend plus les pneus à plein volume quelle que soit la vitesse.
- **Véhicules** : L'écran de recul du camion montre la route derrière dans le bon sens, comme les rétroviseurs.
- **Graphismes** : Les routes goudronnées renvoient la lumière des phares au lieu de rester d'un noir total la nuit.

## [0.1.0-dev.202610161255] - 2026-10-16

### Added

- **Audio** : Les propulseurs de la combinaison soufflent quand on se déplace dans l'espace, et les joueurs proches les entendent.
- **Audio** : Les vêtements froissent quand on ramasse un objet, actionne une porte, monte ou descend d'un siège, s'accroupit ou s'allonge.
- **Joueur** : Le conducteur tient le volant à deux mains, et ses mains le suivent quand il tourne.
- **Véhicules** : La barre de puissance du tableau de bord passe du vert au rouge selon la puissance demandée aux moteurs.

### Changed

- **Véhicules** : Les portes s'ouvrent quand la main atteint la poignée, plus à l'instant de l'appui.
- **Véhicules** : Le conducteur du camion est assis un peu plus près du volant.

### Fixed

- **Performances** : Le serveur de jeu ralentit moins quand beaucoup de personnages arrivent en même temps.
- **Véhicules** : Un camion qui tombe d'une falaise n'ajoute plus de vitesse ni de distance à son tableau de bord.
- **Véhicules** : La poussière des roues s'arrête quand le camion quitte le sol.
- **Joueur** : Les joueurs assis peuvent de nouveau utiliser les écrans.
- **Audio** : Les bruits de pas ne rejouent jamais deux fois de suite le même son.
- **Interface** : La liste des crédits affiche de nouveau chaque auteur à côté de son œuvre.
- **Bâtiments** : Le distributeur de rations repose sur un sol aplani.

## [0.1.0-dev.202610151839] - 2026-10-15

### Fixed

- **Bâtiments** : L'ascenseur à véhicules n'a plus de morceaux manquants à certaines distances quand la distance d'affichage des structures n'est pas à sa valeur par défaut.
- **Joueur** : Monter sur l'ascenseur à véhicules ne vous fait plus faire de salto aux yeux des autres joueurs et ne vous ralentit plus.
- **Performances** : Plus de petit gel en montant sur l'ascenseur à véhicules ou en entrant dans un bâtiment.
- **Véhicules** : Un camion qui monte sur l'ascenseur à véhicules ne reste plus bloqué comme s'il était cassé.

## [0.1.0-dev.202610142314] - 2026-10-14

### Added

- **PlanetTech** : Nouvelle vue de débogage des filets de sécurité sous le sol (Réglages > Debug), en rouge là où le sol de secours dépasse du terrain, en magenta là où le rattrapage de chute passe au-dessus.
- **Carte stellaire** : Sous 6 500 km, la vue suit la rotation de la planète : le sol ne glisse plus.
- **Objets** : Distributeurs ARES : pièces de véhicule au garage, rations dans les villages miniers, outil de minage au dépôt de cargo. Choisissez sur l'écran, attendez la livraison, prenez vos objets dans la trappe.
- **Audio** : L'ascenseur à ses sons: son treuil, le roulement de la plateforme sur le rail, et un lourd choc au départ et à l'arrêt.
- **Véhicules** : Nouveau tableau de bord pour le camion
- **Véhicules** : Une porte ouverte clignote et bipe au tableau de bord, de plus en plus vite quand le vent va la claquer.
- **Véhicules** : « Relevez-vous pour installer ou retirer un composant » quand on est accroupi ou allongé devant une pièce.
- **Joueur** : Votre propre tête projette maintenant son ombre.
- **Interface** : L'écran d'accueil indique que le jeu est en développement et que beaucoup d'éléments sont provisoires.
- **Véhicules** : Ajout d'un dossier "vehicle_lift" et son contenu dans "addons" (scripts, modèles, textures...)
- **Interface** : Ajout d'un test dans guid_3d pour être certain de la présence d'un viewport
- **Économie** : « Mes contrats » liste ce que tu as créé, et un objectif à validation manuelle se confirme.
- **Joueur** : Franchissement automatique** : le personnage franchit les obstacles tout seul — vault par-dessus les bas, grimpe sur les rebords (y compris surélevés), et enjambe en douceur les petites marches qui bloquaient.

### Changed

- **Commandes** : La lampe torche a sa propre touche, U (croix haut à la manette) : allumer les phares n'allume plus la torche.
- **Commandes** : Les phares des véhicules restent sur L et passent sur la croix bas à la manette.
- **Carte stellaire** : Les canyons sont plus légers et tracés en courbes, comme le sol les montre.
- **Minage** : On ne commence plus avec un outil de minage : allez le chercher à la machine ARES Mining du dépôt de cargo. La touche d'action le prend ou le pose ; il reste à vous.
- **Interface** : Les écrans 3D s'utilisent au viseur : passer devant une console ne bloque plus la vue.
- **Objets** : Les petits objets posés au sol se ramassent debout.
- **Véhicules** : Les pièces moteur et batterie portent les mêmes icônes que le tableau de bord.
- **Bâtiments** : Téléporteur : destinations regroupées par type et triées, astres marqués planète / lune / géante, utilisable à la manette.
- **Bâtiments** : Les lumières des bâtiments s'allument au crépuscule (1900 lux), le garage est éclairé la nuit.
- **Météo** : La poussière soulevée par le vent prend la couleur du sol et passe en douceur d'un biome à l'autre
- **Véhicules** : Activation de l'addon dans les paramètres du projet
- **Serveur** : Modification du paramètre "rollForward" du fichier global.json pour laisser le projet C# se construire si le SDK est dans une version supérieur à celle recommandée
- **Serveur** : La ligne "websocket_url" du fichier "client.ini" a également été modifiée, elle ne devrait probablement pas l'être
- **Interface** : Regroupe les onze apps de la tablette en Social, Économie et Propriétés — huit onglets à la barre, Signalements et Système restent dans Plus.
- **Carte stellaire** : Les points d'intérêt ne demandent plus de coordonnées — prends ta position, ou place le point sur la carte.
- **Économie** : Les zones de mission acceptent un système ou un de tes POI ; les anciens kinds scène et aire étaient toujours rejetés.
- **Économie** : La ligne de partage par groupe n'apparaît que sur tes missions, et nomme le groupe.
- **Bâtiments** : Bâtiments collés : quand deux bâtiments sont assez proches pour que leurs zones plates se touchent, le plus petit se met au niveau du plus grand.
- **Véhicules** : Écrans de cabine** des véhicules (rétroviseurs et tableau de bord) : éteints moteur coupé, rallumés à l'allumage.

### Fixed

- **PlanetTech** : La paroi du canyon n'a plus de grand trou triangulaire à côté de la route.
- **PlanetTech** : Le sol ne scintille plus au bord des canyons.
- **PlanetTech** : Le canyon sous un pont n'est plus comblé de terrain.
- **Minage** : Les tapis du dépôt amènent les roches et les caisses jusqu'au bout, même quand le serveur est chargé.
- **Interface** : Avec une taille d'interface agrandie, les réglages ne sortent plus par la gauche de l'écran : les noms de réglages trop longs passent sur deux lignes.
- **Joueur** : Le joueur ne sautille plus sur place sur les crêtes de montagne et les bords de cratère.
- **Véhicules** : Un camion garé sur une crête de montagne n'est plus relâché dessus en boucle.
- **PlanetTech** : Sur Tarsis 3, plus de trous dans le sol au bord des routes qui longent une fissure.
- **PlanetTech** : Sur Tarsis 3, les petites marches et fentes là où deux portions de sol se rejoignent ont disparu, en pleine nature comme dans les villages.
- **Interface** : Les noms de périphériques audio trop longs ne font plus sortir les réglages Audio par la gauche de l'écran ; ils sont raccourcis et affichés en entier au survol.
- **Interface** : Dès le lancement du jeu, Paramètres, Crédits et Retour fonctionnent de nouveau dans le menu principal.
- **Joueur** : Un joueur qui a quitté le jeu accroupi, allongé, en apesanteur ou au volant n'est plus bloqué dans cette posture à la reconnexion.
- **Minage** : Les joueurs n'apparaissent plus avec l'outil de minage à la ceinture avant de l'avoir pris à la machine ARES Mining.
- **Bâtiments** : Les joueurs ne restent plus sur « Apparition » près du dépôt de cargo, dont le sol était recalculé sans fin.
- **Carte stellaire** : Le panneau de debug s'affiche de nouveau par-dessus la carte stellaire.
- **Carte stellaire** : Les canyons n'ont plus de taches plus foncées là où ils se rejoignent.
- **Interface** : Les bulles d'aide ne couvrent plus le chat ni les boutons vocaux ; Échap ferme la tablette ouverte par F2.
- **Interface** : Corrige une tablette qui ne dessinait rien : une section hébergée était imbriquée trop profond et n'avait pas de hauteur.
- **Objets** : Étagères des cargo_depot : chaque dépôt crée une seule fois ses 193 étagères réseau, et un drapeau enregistré empêche de les recréer au redémarrage du serveur.
- **Bâtiments** : Apron des bâtiments : la zone plate autour d'un bâtiment n'est plus déformée par les bâtiments voisins.
- **PlanetTech** : Texture du sol : elle ne s'étire plus sur les pentes raides autour des bâtiments.
- **Social** : Corrige les joueurs affichés hors ligne dans la liste des contacts et sur les profils : le client
  utilise désormais le `sub` du token comme identifiant, au lieu d'un UUID aléatoire régénéré à
  chaque session. Cela supprime aussi la duplication de profils (`Player_xxxxxxx`) à chaque
  reconnexion.
  Corrige les noms des joueurs dans le social : ils viennent désormais du compte
  (`preferred_username`) au lieu du pseudo généré par le serveur de jeu.
  Corrige la position de présence qui utilisait le nom réseau de la planète : un joueur sur SandBox
  annonce maintenant `tarsis · tarsis_3` au lieu d'un système vide et d'une scène inconnue.
  Corrige le chat qui ne s'ouvrait pas avec F12. Le chat n'était jamais relié au broker de messages :
  aucun message ne pouvait donc être reçu ni envoyé.
  Messages privés : une conversation épinglée à la fois dans la zone de message, avec le nom du
  correspondant. L'en-tête est cliquable et liste toutes les conversations, celles ayant un nouveau
  message en premier, et se ferme avec le ✕.
  Le journal n'affiche plus que la conversation épinglée au lieu de mélanger tous les messages privés.
  Écrire à un contact directement depuis sa fiche, Entrée pour envoyer, sans quitter la fiche.
  Les notifications sociales (demande d'ami, demande acceptée, adhésion à une corporation)
  s'affichent en pile en haut de l'écran. Un clic ouvre l'écran où elles peuvent être traitées.
  Diagnostics : un nouveau bloc indiquant l'état de la connexion au broker du chat et de la salle
  vocale, rafraîchi chaque seconde tant que le panneau est ouvert.
- **Interface** : Menu pause** : plus possible de bouger, agir, percer ou regarder autour tant qu'il est ouvert.

## [0.1.0-dev.202610112359] - 2026-10-11

### Added

- **Météo** : Le vent soulève la poussière des plaines : elle défile autour de vous, voile le relief lointain et s'illumine dans le faisceau des lampes la nuit.
- **Météo** : La poussière des pas et des roues dérive avec le vent.
- **Météo** : On entend le vent, étouffé dans une cabine ou derrière un mur.
- **Graphismes** : Nouveau réglage « Poussière soulevée par le vent » (Désactivé / Bas / Élevé).
- **Météo** : Les véhicules et les joueurs soulèvent désormais la poussière du sol : une traînée derrière les roues du camion et une bouffée à chaque pas, plus épaisse sur le sable et la terre, plus légère sur la roche, aucune sur le métal. Les phares du camion projettent maintenant des ombres.
- **Graphismes** : Les autres planètes et lunes montrent désormais leur atmosphère de loin : un monde voilé paraît plus clair, un air épais plus pâle ou plus blanc, et le bord de l'air s'illumine quand il est assez grand à l'écran.
- **Social** : Ajoute de la connection client au service de jeux
  ajout du service social
  ajout du service economie
  ajout du service mission
  ajout du service inventory
  ajout du service market
  création d'une interface (F3)  avec des application qui appel ces service
  init du code pour que le server godot puisse s'authentifier sur keycloak pour acceder a des api interne des services
- **Interface** : Une courte liste à gauche de l'écran montre les touches utiles du moment — à pied, au volant, en portant, foreuse en main — et apprend : chaque ligne disparaît une fois sa touche utilisée, puis les suivantes (limiteur de vitesse, allure de marche, roulis…) arrivent après les bases.
- **Carte stellaire** : La carte stellaire affiche ses commandes de la même façon, à sa gauche.
- **Audio** : Un volume à part pour la musique du menu (Paramètres > Audio), et la musique ne se coupe plus net en arrivant dans une ville.
- **Commandes** : Accélérer et ralentir au volant ont leurs propres commandes configurable à lamanette : on peut les mettre sur les gâchettes de la manette sans changer les actions à pied.
- **Véhicules** : Une porte de véhicule restée ouverte claque toute seule au-delà d'une certaine vitesse — plus tôt dans un air épais, plus tard sur les plateaux.
- **Graphismes** : Chaque planète et chaque lune dotée d'une atmosphère a maintenant son propre ciel basé sur les calculs de physique des matériaux, gazs présents, taille etc...
- **Bâtiments** : Les villages miniers reçoivent des parcs à conteneurs, empilés jusqu'à trois, et des bennes à minerai.
- **Bâtiments** : Villes-usines : zones industrielles avec dépôts miniers, dépôts de fret, garages, deux téléporteurs et parcs à conteneurs.
- **Bâtiments** : Chaque village minier a sa cabine de téléportation, et la station orbitale retrouve la sienne.
- **Bâtiments** : Les bâtiments des villages portent des enseignes néon (garage, téléporteur, dépôts de fret et minier), dans votre langue.
- **Bâtiments** : Les villages miniers reçoivent projecteurs, lampadaires et caisses ; les groupes électrogènes des projecteurs ronronnent.
- **Commandes** : Nouvelle aide des commandes : F1 (ou maintenir View à la manette) affiche vos touches et ce que fait chacune.
- **Interface** : Nouvel écran Crédits dans le menu principal et le menu pause : toutes celles et ceux qui ont fait les musiques, sons, modèles et textures du jeu, en défilement comme un générique de film, sur une musique de la communauté.
- **Interface** : Chaque musique de l'écran Crédits a un bouton pour l'écouter.
- **Audio** : Dix nouvelles musiques : dans l'espace, en pleine nature, au menu, et dans les villages miniers et usines, jusqu'ici sans musique. Les morceaux dont on ne connaît pas l'auteur le disent dans les crédits : si l'un d'eux est à toi, contacte-nous sur Discord.

### Changed

- **PlanetTech** : Le cache terrain passe en v60 pour prendre en compte les routes ré-exportées.
- **Performances** : Chaque export (serveur, Linux, Windows) reçoit son propre numéro de build (date, heure et nombre aléatoire), qui invalide le cache de chunks au premier lancement. Dans l'éditeur, il n'y a pas de numéro et rien ne change.
- **PlanetTech** : Modifications QGIS : les nouveaux types de POI, le remplissage auto de population/radius et les zones colorées par roche.
- **PlanetTech** : Nouvel export de tarsis_3 depuis QGIS
- **Minage** : Poids des rochers : un facteur réduit la densité des rochers (WEIGHT_REDUCTION_FACTOR, réglé à 25). Ils sont plus légers, on peut les porter plus tôt et il faut moins de découpes.
- **Minage** : Couleur des rochers : les rochers prennent la couleur du sol où ils apparaissent, avec sa luminosité et son aspect mat. Les morceaux cassés gardent cette couleur.
- **Véhicules** : Le camion atteint la même vitesse maximale quel que soit le nombre de moteurs installés (environ 100 km/h) ; plus de moteurs donnent plus de force en côte, pas plus de vitesse.
- **Véhicules** : Le camion ralentit toujours de lui-même quand on lâche l'accélérateur.
- **Carte stellaire** : La carte stellaire s'ouvre désormais dans l'onglet Navigation du DataPad (F2, ou F3 ▸ Navigation), dans le cadre de la tablette.
- **Commandes** : Le DataPad (F3) apparaît maintenant dans Réglages > Contrôles sous son nom, dans l'aide des commandes (F1) et dans les indications de jeu.
- **Joueur** : Le vol libre de développement s'appelle désormais « Mode Dieu » : la molette règle sa vitesse (affichée en haut de l'écran) et le clic molette vous pose au sol juste en dessous ; votre corps est masqué pendant le vol.
- **Performances** : Les bâtiments des villages passent par le streaming au lieu d'être tous construits d'un coup ;
- **Bâtiments** : $BoxDetectorEnd est retiré de mining_depot.gd ;
- **PlanetTech** : Feat(planet), ton travail en cours (85 fichiers) : la convention de longitude alignée sur QGIS, avec les scènes et les tests qui suivent, plus le nouvel export de tarsis_3 et son grade_profiles.pack re-baké.
- **Véhicules** : La touche de décélération freine désormais en roulant vers l'avant et ne recule qu'une fois à l'arrêt, et les freins arrêtent un camion chargé aussi fort qu'un camion vide.
- **Véhicules** : Composants de véhicule : « Installer » s'affiche en vert, « Enlever » en jaune, et chaque invite d'interaction repose sur un fond sombre qui la garde lisible.
- **Véhicules** : On monte dans un véhicule en regardant le siège, plus besoin d'être dans la zone, qui interférait parfois avec les composants et la benne
- **Bâtiments** : Les lampadaires, projecteurs et enseignes néon s'allument quand il fait sombre, plus seulement au coucher du soleil : dans les vallées sous le voile de corindon, ils s'allument en plein jour.
- **Bâtiments** : Projecteurs plus lumineux.
- **Objets** : Les conteneurs portent le logo ARES et gardent leurs détails bien plus loin.
- **Bâtiments** : Lampadaires, projecteurs et enseignes s'allument au crépuscule et s'éteignent à l'aube, l'un après l'autre.
- **Véhicules** : Le camion se démarre et se coupe à toute vitesse, et son régime suit maintenant ses roues.
- **Véhicules** : Les composants d'un véhicule ne peuvent plus être retirés moteur allumé.
- **Audio** : Les pas sur le sable, la terre et le gravier jouent un son provisoire pour l'instant (leurs sons n'avaient pas de source connue).

### Fixed

- **Minage** : Portage : un morceau cassé est maintenant tenu par son centre réel, et non plus par l'origine du rocher entier. Il n'est plus décalé dans les mains et tourne sur lui-même.
- **Minage** : Éclairage des rochers : le relief des textures est corrigé. Un rocher n'est plus tout clair ou tout noir selon la façon dont il est posé.
- **Véhicules** : Les moteurs et batteries du camion rentrent dans leurs trappes (60 × 40 × 30 cm) au lieu de dépasser du flanc.
- **Joueur** : Correction reparent en sortie d'habitation ou ça nous propulsait dans l'espace
- **Interface** : Menu principal : Correction de la scène du menu après réimport QGIS
- **Performances** : Plus d'à-coup de 400 ms toutes les 2 s côté client ;
- **PlanetTech** : L'outil de bake et hole_probe.gd sont réparés.
- **Graphismes** : Les planètes et lunes vues d'orbite sont désormais entièrement éclairées : plus de carrés noirs sur les régions rocheuses ou herbeuses, ni de quadrillage dans l'air des mondes voilés.
- **Graphismes** : La lumière du soleil ne suivait plus l'heure ni le trajet une fois assis dans un véhicule, et sautait à la sortie.
- **Serveur** : Fix crash du jeu dans certaines conditions
- **Véhicules** : Le camion n'a plus de lumière dans sa cabine.
- **Carte stellaire** : Cliquer sur une planète, une lune ou un point d'intérêt affiche de nouveau sa fiche.
- **Objets** : Les conteneurs reposent désormais sur des aires de stockage aplanies dans les villages miniers et les villes-usines, et ne flottent plus ni ne s'enfoncent dans les pentes.
- **Bâtiments** : La téléportation vers la station orbitale fonctionne de nouveau.
- **Objets** : Les caisses moyennes ne se portent plus à la main, et l'invite « Porter » n'apparaît que sur ce qu'on peut porter.
- **Joueur** : Le faisceau de votre lampe torche n'est plus coupé par l'ombre de vos propres épaules.
- **Véhicules** : Plus de crash serveur sur une batterie supprimée
  batteries() et l'affichage véhicule ignorent une batterie déjà supprimée.
  L'écran de bord ne tourne plus sur le serveur, ce qui supprime aussi le spam « String formatting error ».
  fix(vehicle) : une pièce montée ne collisionne plus avec son camion
  La pièce (batterie, moteur) exclut la collision avec son camion dès sa création, ce qui supprime l'envol du camion au changement de serveur.
  fix(server) : un camion qui change de serveur continue de rouler
  À la frontière, le camion reçu reprend son état et sa vitesse. Ce n'est pas fait au chargement depuis la base.
  La vitesse est appliquée dès que le camion n'est plus figé, dans la limite de 1,5 s.
  Une copie restée active est adoptée, ce qui supprime le retour en arrière du conducteur.
  Le gel « pas de sol » est levé à l'adoption.
- **Joueur** : Le personnage pouvait continuer à monter une pente après avoir relâché la touche.
- **Interface** : Les captures prises après avoir redimensionné la fenêtre étaient coupées.
- **Commandes** : En AZERTY et autres dispositions, l'aide F1 allumait la touche du micro au mauvais endroit.
- **Commandes** : Dev : les touches + / - de l'heure changent à nouveau l'heure instantanément.

## [0.1.0-dev.202610042359] - 2026-10-04

### Added

- **Serveur** : Nouveau système lors de la création d'un nouveau serveur (maillage de serveurs dynamique) et transfert des objets et des joueurs vers ce nouveau serveur
- **Bâtiments** : Ajout du garage
- **Véhicules** : Nouveau : la batterie T1. Le camion roule désormais à l'énergie : il ne démarre pas sans batterie chargée, et la batterie se vide selon l'effort des moteurs (les pentes et les lourdes charges la vident plus vite).
- **Véhicules** : Un camion utilise une batterie à la fois et passe à la suivante quand elle est vide ; la batterie en service ne peut pas être retirée moteur allumé.
- **Véhicules** : Chaque batterie affiche sa charge (en kWh) sur ses flancs, et le tableau de bord du camion montre une barre par batterie avec son pourcentage (vert, orange, rouge).
- **Véhicules** : Les batteries peuvent être apparues avec la roue d'apparition.
- **Audio** : Nouvelles musiques : « Balade » (LRC), « A starry night » et « Meloncholia » (Koothka), « EVA Atmo 1 » (Solstium), « Syd where are you » (spaceman), en EVA, en station spatiale et en pleine nature.
- **Carte stellaire** : Toutes les commandes (clic, double-clic, clic droit, clic molette, molette, manette) sont réassignables dans Paramètres > Contrôles, et la ligne d'aide en bas de la carte affiche vos propres touches.
- **Carte stellaire** : Le bouton X de la manette réinitialise la vue.
- **Véhicules** : Le camion a une plaque d'immatriculation.
- **Audio** : Nouvelle musique en pleine nature, par Plx.
- **Bâtiments** : Villages POI : le serveur crée les bâtiments d'un village et peut le réveiller quand Horizon demande des logements pour de nouveaux joueurs.
- **Bâtiments** : Ajout d'un sous-sol et d'un escalier pour y accéder.
- **Graphismes** : Création d'une nouvelle scène de lumière "led_panel_1x1m.tscn".
- **Graphismes** : Si vous rencontrez des problèmes de perf, nouveau benchmark en jeu (Paramètres > Graphismes > Benchmark) : la vue tourne lentement sur place pendant que chaque option graphique est baissée tour à tour, puis vos réglages sont remis. Il écrit un rapport de ce que coûte chaque option sur votre machine (copié aussi dans le presse-papiers) à envoyer à WarpZone/KiFouine ; « Ouvrir le dossier » affiche les rapports.
- **Commandes** : Support de la manette : jouer à la manette (disposition Xbox par défaut), réattribuer ses boutons dans Contrôles (colonnes Clavier / souris et Manette séparées), et les indications à l'écran suivent l'appareil utilisé.
  Les menus se pilotent à la manette : croix / stick pour se déplacer, A pour valider, B pour revenir, LB / RB pour les catégories, LT / RT pour la barre du haut.
  La carte stellaire affiche longitude, latitude et altitude sous le curseur près d'un astre.
  FPS / GPU affichés dans la rangée d'onglets des paramètres ; nouveau curseur de volume Interface.
  Menu Audio : nouveau slider pour changer le volume de l'interface
- **Audio** : La musique change selon où vous êtes : menu, espace, points d'intérêt et lieux avec leur propre musique, avec des fondus entre les morceaux. Mise en place de l'architecture permettant l'ajout facile de nouvelles musiques.
- **Audio** : Nouveaux morceaux : Beyond the Horizon et Tin Can.
- **Audio** : Bruits de pas sur le métal.
- **Audio** : Panneau de debug : une section Musique indique quel morceau joue et pourquoi.
- **Serveur** : Ajout de l'ESG (EntityStreamingGodot)
- **Carte stellaire** : Carte stellaire (F2) : les canyons sont maintenant visibles, en vrai relief près du sol et en bandes sombres vus de plus haut.
  Carte stellaire : les tunnels et les ponts sont indiqués sur les routes et les voies ferrées quand on est assez près (environ 30 km d'altitude) ; les voies ferrées sont dessinées avec leurs traverses.
  Carte stellaire : les points d'intérêt qui se chevauchent sont regroupés sous un seul repère avec leur nombre ; ils se séparent en zoomant, et un clic sur un groupe zoome dessus.
  Carte stellaire : au-dessus d'une station orbitale sélectionnée, le clic molette fait tourner la vue autour de la station.
  Corrigé : les routes et les voies ferrées apparaissaient en morceaux sur la carte vue de haut.
  Contrôles : on peut attribuer des combinaisons de touches (Ctrl, Alt, Maj + une touche) et n'importe quel bouton de souris, clic molette compris.
  Contrôles : une combinaison ne déclenche plus aussi l'action liée à la touche seule (Ctrl+E ne déclenche plus E).
  Paramètres graphiques : les FPS et le temps GPU s'affichent en haut de l'onglet, avec un code couleur ; le curseur d'heure est de retour dans le menu.
  Corrigé : le détail du sol en Moyen perdait le pavage hexagonal du terrain.
  Panneau de debug : la Boîte serveur liste toutes les zones dans un tableau qui défile tout seul.
  Camion : direction plus douce.
  Fusion du travail de The_Moye sur les panel de debug
- **Interface** : Nouveau réglage : taille de l'interface (Paramètres > Général).
- **Interface** : Le menu principal est maintenant une scène vivante sur Tarsis 3 au lever du soleil, avec un avant-poste, des ouvriers et des camions sur la route ; la caméra se déplace selon l'écran du menu. Désactivable dans Paramètres > Général.
- **Graphismes** : Une scène de réglage pour comparer les options graphiques sur le vrai terrain, à toute heure, depuis Paramètres > Graphismes ou l'accueil.
- **Interface** : Une barre de progression sur les écrans de chargement.
- **Graphismes** : Nouvelles options graphiques : préréglages (détectés selon votre carte au premier lancement), mise à l'échelle FSR 1 / FSR 2.2, échelle de rendu, MSAA / FXAA / SMAA / TAA, qualité des ombres, SSAO / SSIL / SSR, halo lumineux, filtrage anisotrope, réduction du banding, qualité de l'atmosphère et du sol, et distances d'affichage du terrain / des bâtiments / de la végétation. Chaque option s'explique au survol.
- **Graphismes** : Un panneau graphique en jeu (Paramètres > Général) pour comparer les options en direct, avec FPS et temps GPU ; maintenir AltGr pour utiliser la souris.
- **Interface** : Les dossiers de captures et de vidéos s'ouvrent depuis le haut de Paramètres > Graphismes.
- **PlanetTech** : Bords organiques : méandres (domain warp) et bords rongés (fBm)
- **PlanetTech** : [volcans] Nouveaux types de pack : volcans (8), coulées de lave (9), fumerolles (10), dessinés dans QGIS
- **PlanetTech** : [volcans] Volcans : 5 presets (strato, bouclier, caldera, cône de scories, dôme), lac de lave et panache côté client
- **PlanetTech** : [volcans] Lave : ne remonte jamais les pentes (règle DESCENT), shader actif / en refroidissement / solide
- **PlanetTech** : [volcans] Fumerolles : évents placés de façon déterministe, dépôts de gaz dans les couleurs de sommets
- **Performances** : [Performances ] Précalcul : un nouvel outil, tools/bake_grade_profiles.tscn, calcule une fois pour toutes les profils des lignes, les franchissements de crevasses et les tabliers de pont. Il les écrit dans grade_profiles.pack, que le jeu charge au démarrage : 827 ms au lieu de plusieurs minutes.
- **Bâtiments** : Nouveau : la Station orbitale Palaka-Pital, sur une vraie orbite autour de SandBox (400 km, 1 h 44 par tour), accessible par téléporteur avec une cabine à bord pour revenir, et des anneaux qui tournent pour donner de la gravité à leur plancher.
- **Joueur** : Nouveau : une EVA avec une vraie inertie : roulis (A/E), monter/descendre (Espace/Ctrl), frein (X), un onglet EVA dans les touches, une animation de flottement, et la dérive orbitale près d'une station.
- **Carte stellaire** : Nouveau : la carte stellaire montre les stations et un cône de vue, et s'ouvre sur vous la première fois et après un voyage.

### Changed

- **Véhicules** : Les camions sortent désormais d'usine avec deux moteurs T1 et une batterie T1.
- **Carte stellaire** : Ses chiffres de debug passent dans le panneau de debug, avec leur propre case dans Paramètres > Debug.
- **Commandes** : Les boutons de la souris sont nommés dans votre langue dans la page des contrôles.
- **Joueur** : Plus de balancement de la caméra : la vue à la première personne reste stable en marchant, en courant, à l'arrêt ou en tournant sur place, et descend toujours quand vous vous accroupissez ou vous couchez.
- **Interface** : Le OK de la fenêtre « Manette détectée » a l'allure d'un bouton.
- **Interface** : Chaque réglage de l'inspecteur Godot s'explique désormais au survol (pour les créateurs).
- **PlanetTech** : Au premier lancement, le sol autour de vous apparaît en premier au lieu du paysage lointain.
- **Performances** : Le terrain se charge environ trois fois plus vite au premier lancement ou dans une nouvelle zone.
- **PlanetTech** : En vol rapide, le sol nouveau est affiché avec moins de détails pour suivre votre vitesse ; le sol déjà vu reste détaillé, et le détail complet revient quand vous ralentissez.
- **PlanetTech** : Le terrain que vous regardez arrive désormais en premier.
- **Joueur** : Décollage et arrêt plus fluides en vol rapide.
- **Performances** : Le terrain se charge environ trois fois plus vite au premier lancement ou dans une nouvelle zone : ses données sont désormais téléchargées par plusieurs connexions à la fois.
- **Performances** : Perf serveur : le TPS remonte de 7 à 55 environ et les entrées des joueurs ne sont plus en retard.
- **Performances** : NPC bloqués : ils espacent leurs nouvelles tentatives, ce qui divise environ par 10 les requêtes de navigation.
- **Performances** : NPC en attente de route : ils passent en veille comme les NPC inactifs, pour économiser de la physique.
- **Graphismes** : Mise à jour de la scène de lumière "led_panel_1x0.3m.tscn" (notamment un ajustement de l'intensité lumineuse).
- **Performances** : Fréquence d'images bien plus élevée dans une atmosphère : le ciel et le voile sont calculés avec une table précalculée au lieu d'une boucle par pixel (environ 41 → 70 FPS en Ultra sur une RTX 3090 au spawn).
- **Performances** : Moins d'à-coups réguliers dus à la rotation de la planète.
- **Performances** : Les tableaux de bord des camions et la StarMap sont dessinés que quand on les regarde.
- **Commandes** : Couper tout le son du jeu (N) et couper votre micro (M) apparaissent dans Contrôles > Général et peuvent être réattribués.
- **Interface** : Le chat et le HUD sont masqués quand le menu pause est ouvert.
- **PlanetTech** : Cache disque des chunks : il est passé de v56 à v58, donc les anciens chunks troués ou décalés sont reconstruits.
- **Interface** : Rework complet des menus
- **Interface** : Échap en jeu ouvre directement les paramètres, par-dessus le jeu.
- **Interface** : Les options de débogage ont leur propre onglet Debug.
- **Interface** : Les menus tiennent dans une zone centrale 16:9 sur les écrans larges, et suivent le passage entre fenêtré et plein écran.
- **Interface** : Les boutons de l'accueil et du menu pause partagent le même style ; ceux de l'accueil sont sur une seule ligne.
- **Interface** : Les panneaux de débogage (Alt+²) forment maintenant un seul panneau à droite, sans chevauchement, qui regroupe les relevés du sol, du déplacement et du véhicule, et le nombre de chunks de terrain affichés.
- **Interface** : L'alerte d'horloge de dev apparaît désormais dans ce panneau.
- **PlanetTech** : [Crevasses] Murs verticaux nets : diagonale des quads corrigée, portée du snap 1,6 pas, normales dédiées aux murs
- **PlanetTech** : [Crevasses] Hash entier à la place de sin : résultat identique au bit près sur toutes les plateformes
- **PlanetTech** : [Crevasses] Jumeaux C# bit-exacts (TileFrameNative, CrackVoronoiNative)
- **PlanetTech** : [volcans] Le bord du cratère s'abaisse du côté de la coulée : la lave déborde de 2 m au lieu de creuser un canyon de 203 m
- **Performances** : [Performances ] Creusement des lignes en C# (GradeCarveNative) : 32 → 12 µs par appel
- **Performances** : [Performances ] Chunks sous une coulée de lave : de −30 à −50 % de temps de génération
- **Performances** : [Performances ] Passe des chunks périmés indexée : 200–440 ms → 1–5 ms (le 1–3 FPS près de la lave)
- **Performances** : [Performances ] Cache disque des chunks lu et écrit hors du thread principal : ~330 ms/s → < 7 ms/s
- **Performances** : [Performances ] Construction d'un chunk près d'une ligne : elle ne lit plus que le morceau de profil qui la concerne, au lieu de reparcourir toute la ligne (212 000 nœuds pour le rail en anneau). Le résultat est identique au bit près.
- **Performances** : [Performances ] Mémoire : les relevés de terrain tous les 5 m ne sont plus gardés une fois le profil calculé, soit ~140 Mo de libérés.
- **PlanetTech** : [Performances ] Données périmées : si le bake ne correspond plus aux données (nouvel export, crevasses ou routes modifiées), le jeu recalcule lui-même et affiche un avertissement. Un test échoue, et link_modifiers.py rappelle la commande à relancer.
- **Serveur** : [Divers] limite de lint portée à 6 000 lignes, et deux nouvelles suites de tests (découpage des profils, bake).
- **Commandes** : Modifié : `action` passe de E à F, et la touche `interact` séparée disparaît : F ne fait qu'une chose à la fois.

### Removed

- **Graphismes** : La scène de réglage graphique disparaît : on voit le jeu à droite
- **PlanetTech** : [volcans] Suppression des anciens biomes volcaniques (script de migration fourni)
- **Bâtiments** : Retiré : le bouton Retour du téléporteur.

### Fixed

- **Serveur** : Si ton corps sort de l'arbre de scène pendant un transfert, il est remis sous le camion recréé (sinon sous la planète).
- **Serveur** : Tu es rassis au volant et la caméra revient sur toi. Tu ne vois plus à travers les yeux d'un autre joueur.
- **Serveur** : Le siège est libéré avant d'effacer un conducteur transféré, et son corps est retiré du camion.
- **Serveur** : Le camion est détruit au moins 2 frames physiques après son conducteur, et sorti de l'espace physique avant. Ça doit corriger les crashs du serveur Godot.
- **Serveur** : Le conducteur enregistré en base est maintenant l'occupant réel du siège. Un conducteur parti est effacé au bout de 10 s
- **Véhicules** : Les moteurs remis dans un camion restent dans leur baie après un redémarrage du serveur.
- **Performances** : Beaucoup moins d'à-coups à pied et en véhicule : le niveau de détail du terrain est désormais calculé en arrière-plan.
- **Performances** : Voler vite (EVA) ne fige plus le jeu pendant des secondes le temps que le terrain suive.
- **PlanetTech** : Plus de trous qui clignotent dans le sol devant vous quand vous avancez.
- **Performances** : Plus de gel du jeu quand vous vous éloignez d'une zone chargée.
- **Interface** : Correction d'un plantage quelques secondes après l'ouverture du menu principal au premier lancement.
- **Performances** : Plus de long gel en ralentissant ou en arrivant sur un sol déjà vu.
- **Bâtiments** : Terrain : sur une pente, les bâtiments reposent bien sur leur plateau et le sol entre eux n'est plus en dents de scie.
- **Graphismes** : Les lampes des bâtiments ne clignotent plus : seules les plus proches projettent une ombre (les autres éclairent toujours), ce qui est aussi plus rapide la nuit.
- **Interface** : Mise à jour du menu avec la position des PNJ et des camions
- **PlanetTech** : Un corps planétaire attend sa collision avec le terrain avant de devenir dynamique.
- **Commandes** : N et M ne pouvaient pas être tapés dans les champs de texte, comme la recherche des touches.
- **Interface** : Paramètres : la ligne survolée est de nouveau visible, et le fond derrière les paramètres est plus sombre et s'estompe plus doucement.
- **PlanetTech** : Trous devant le téléporteur : au village, les sommets du terrain n'étaient plus décalés vers la lèvre d'une fissure qui n'est pas creusée, et le terrain autour des bâtiments se rejoint à nouveau, en mesh comme en collision.
- **PlanetTech** : Marche entre chunks : de chaque côté d'une frontière de tuile élaguée, les deux chunks lisent maintenant la même hauteur. La marche de 24,5 cm a disparu, en GDScript comme en C#.
- **Interface** : Les infobulles sont lisibles : fond sombre, texte à la ligne.
- **Interface** : Les menus ne se redimensionnaient pas en passant du mode fenêtré au plein écran.
- **Performances** : Le jeu pouvait se figer en entrant dans l'univers depuis le menu principal.
- **Interface** : Le décalage de l'horloge de dev restait actif à la connexion suivante.
- **Commandes** : Maintenir AltGr faisait descendre en EVA ; les photos F7 montraient le panneau graphique.
- **Performances** : [Performances ] Bug de performance corrigé : le cache des tuiles de modificateurs faisait un parcours linéaire, sous verrou, à chaque lecture de hauteur. Tous les threads s'attendaient les uns les autres, et c'était de pire en pire avec le temps.
- **Joueur** : Quitter l'atmosphère d'une planète ne vous envoie plus au milieu du système.
- **Objets** : Une caisse portée à travers le téléporteur (ou le chargement d'un camion envoyé vers un autre astre) n'est plus supprimée et peut être posée.

## [0.1.0-dev.202609272359] - 2026-09-27

### Added

- **Véhicules** : Direction progressive. Un appui bref ou maintenu sur les flèches tourne les roues petit à petit ; elles gardent leur angle quand on relâche, et se redressent doucement en roulant.
- **Véhicules** : Limiteur de vitesse. T l'active ou le désactive, Alt + molette règle la limite par crans de 5 km/h. Affiché sur le tableau de bord : vert quand il est actif, rouge quand il retient le camion.
- **Véhicules** : Compteur kilométrique sur le tableau de bord, conservé entre les sessions et les redémarrages du serveur.
- **Interface** : F7 prend une photo sans aucune interface ; F8 prend une capture avec les panneaux de débogage pour les rapports de bug. Les deux sont rangées dans le dossier screenshots du jeu et copiées dans le presse-papiers.
- **Interface** : Réglages › Vidéo : un bouton ouvre la galerie de captures.
- **Carte stellaire** : Amélioration de la StarMap. Les planètes ont leur biomes, leur reliefs, leur ville, villages, gare, routes etc....
- **Graphismes** : Les objets posés sur une planète se fondent désormais dans le sol : la couleur et la texture du terrain remontent sur la base des bâtiments, rochers, caisses et props, avec une limite irrégulière façonnée par le vent. Les murs intérieurs et les surfaces horizontales restent propres, et la frange est éclairée comme le sol qu'elle imite. Elle ne s'assombrit donc pas contre un mur à l'ombre.
- **Interface** : Ajout d'un choix de langue (Automatique / Anglais / Français) dans Paramètres ▸ Général, appliqué immédiatement et conservé d'une session à l'autre.
- **Véhicules** : Le HUD de debug des véhicules affiche désormais la pente sur laquelle vous êtes, à côté des stats que vos moteurs peuvent franchir. Les composants de véhicule portent le pictogramme et numéro de série de ce qu'ils sont,  lisible des deux côtés du camion, et du dessus quand la pièce est posée au sol.
- **Véhicules** : Les véhicules sont mus par des moteurs qu'on peut voir. Le moteur T1 est un objet qu'on ramasse, qu'on porte et qu'on boulonne dans l'une des quatre trappes du camion — et ce qui est installé détermine sa force de traction, la pente qu'il franchit et son accélération. Retirez-en un et le camion s'essouffle ; retirez-les tous et il ne démarre plus. Une nouvelle option des réglages masque le tableau de bord du conducteur.
- **Bâtiments** : Ajout d'une cabine de téléportation pour les tests : on choisit un système, un corps et un point
  d'intérêt sur son écran, ou on saisit une longitude, une latitude et une hauteur, et on est posé au
  sol à cet endroit. Les véhicules garés dans la cabine et les joueurs qui s'y trouvent voyagent avec
  vous, et RETOUR ramène au point de départ. Corrige aussi un défaut préexistant qui faisait
  disparaître un véhicule pour le passager qui venait d'en descendre. Remplace les sept anciens pads fixes. Limite connue :
  descendre du véhicule avant de sauter — la vue et les commandes d'un passager assis peuvent ne pas
  survivre au trajet.

### Changed

- **Performances** : Amélioration des performances sur les segments
  Amélioration de la StarMap
  Ajout/correction de l'intégration continue pour les tests GUT
- **Interface** : Les enregistrements F6 sont désormais rangés dans screenshots/records.
- **PlanetTech** : Modification de la route pour qu'elle ne dépasse pas une pente de 10 degrés.
- **Interface** : L'interface en jeu est désormais traduite en anglais et en français. Les invites d'interaction affichent la touche réellement configurée, selon votre disposition de clavier, au lieu d'une touche figée.
- **Interface** : Les menus sont désormais entièrement traduits en anglais et en français. Les touches sont regroupées par familles (Général, À pied, En véhicule, En vol, Débogage), et les lignes de réglages se surlignent au survol.
- **PlanetTech** : Gestion du snap à la surface de la planète + mise à jour du mesh de terrain dans l'éditeur et runtime
- **Performances** : Optimistions joueur quand on a beaucoup de joueurs près de nous
- **Minage** : Impuretés rocheuses : couleur et minerai issus de la montagne pour chaque corindon
- **PlanetTech** : Mise à jour des montagnes pour intégrer des canyons dans les zones de corindon ; correction des bordures des canyons et raccordement à la base des montagnes

### Fixed

- **Commandes** : Une touche souris avec modificateur (ex. Alt + molette) perdait son modificateur une fois remappée.
- **Interface** : Panneaux de débogage affichant « Soon™ » juste après leur activation.
- **Interface** : S'approcher d'un écran n' "aspire" plus votre regard en mode sticky. Vous pouvez désormais déplacez le pointeur contre le bord de la fenêtre pour balayer un écran trop large, la vue reste stable pendant la lecture, et taper dans un champ ne déclenche plus les touches de jeu . Échap rend le clavier. Les panneaux ne se redessinent plus que lorsqu'ils sont visibles, et une touche frappée va à la console utilisée, non à tous les écrans du monde (oupsy)
- **Carte stellaire** : Le téléporteur et la carte du système affichent de nouveau la liste des planètes dans les builds exportés.
- **Audio** : Les pas sur le sable et la pierre ont enfin leur son, au lieu d'un marqueur d'erreur. Les pas sur le métal jouent toujours ce marqueur, en attendant un son sous licence libre.
- **Véhicules** : Fix le problème lié au siège du véhicule.
- **Véhicules** : Fix du dispositif de sécurité du véhicule : il semble ne pas monter suffisamment au-dessus du chunk lorsqu'il passe en dessous.

## [0.1.0-dev.202609202359] - 2026-09-20

### Added

- **Serveur** : [serveur] Ajout une sécurité pour les véhicules (similaire à celle des joueurs)
- **PlanetTech** : Ajout des montagnes
- **Serveur** : Rig de perf serveur ([debug] perf=true) : anatomie de la frame ([Perf/frame]), attribution par script ([Perf/bands], opt-in), recensement des nœuds, messages Horizon, ventilation du tick PNJ — chacun de ces postes a été trouvé grâce à lui.

### Changed

- **Serveur** : [serveur] Augmentation du nombre d'objets gérés dans Jolt
- **Serveur** : Cache de fichiers atomique pour le server meshing dynamic  (mesh de collision pour le serveur)
- **Performances** : Cache navmesh partagé (NpcNavCache) : tuiles de 72 m sur un treillis, une map par bloc de 5×5 cellules pour que les routes traversent les tuiles ; géométrie collectée par requête physique et extraite sur un worker ; TTL, invalidation, éviction ; les camions garés creusent le mesh.
- **Performances** : PNJ allégés : tick à 30 Hz entrelacé, sous-arbres inutiles désactivés côté serveur (UI, outil de minage, rayons, NavigationAgent3D), réplication seulement quand la pose change.
- **Performances** : Coûts annexes réduits : props statiques et véhicules garés à 6 Hz, anneaux HEALPix des pins mis en cache, balayage des pins cadencé au temps, planificateur de minage sans les PNJ.
- **Performances** : Mesuré : 47 PNJ → de 5 fps / 43 TPS à 60 / 60 ; 93 PNJ → 60 TPS.

### Fixed

- **Serveur** : [serveur] Correction stdout
- **Performances** : Problème : 50 à 90 PNJ marcheurs faisaient tomber le serveur à 5 fps. Chaque PNJ bakait son propre navmesh (parse de toute la planète sur le main thread, bake Recast à 0,1 m, re-bake tous les 18 m).
- **PlanetTech** : Correction d'un problème de « chunk »
  Correction du maillage de sécurité du joueur pour les tunnels
  Optimisations : évitement du rendu des rails et des routes trop éloignés et invisibles
  Correction du sol du tunnel
- **PlanetTech** : Autoroute en relief
  Correction : activation des éléments de débogage
  Correction : tuiles hexagonales sur les cartes AMD

## [0.1.0-dev.202609132359] - 2026-09-13

### Added

- **PlanetTech** : PlanetTech avec routes, exportation QGIS, refactorisation
- **PlanetTech** : Éditeur uniquement : un bouton « Fly in planet frame » dans la barre d'outils de la vue 3D fait survoler un corps avec le haut toujours en haut et l'avance qui suit la courbure, au lieu de la caméra alignée sur le monde qui part de travers dès qu'on s'éloigne du pôle.

### Changed

- **Performances** : Amelioration du calcul des chunks de -26 a -66 %
- **PlanetTech** : Utilisation des tuiles (points) sur un serveur web et utiisation en streaming.
- **Performances** : Amélioration du débogage des performances côté client

### Fixed

- **Véhicules** : Correction de la vue passager trop basse en véhicule : les poses conducteur et passager ne placent pas la tête au même endroit, et chacune a désormais sa propre hauteur d'œil.
- **Véhicules** : Un joueur à bord d'un véhicule appartient désormais au repère de ce véhicule : le trajet est fluide pour le conducteur comme pour le passager, et sa position n'est plus renvoyée sur le réseau à chaque tick pendant que le véhicule roule.
- **Interface** : Le panneau de debug affiche désormais l'altitude réelle au-dessus de la sphère de référence en plus de la hauteur au-dessus du sol, et les coordonnées du joueur continuent de se mettre à jour en véhicule.
- **Interface** : Correction du menu pause qui pouvait s'ouvrir par-dessus un jeu resté actif (la caméra continuait de tourner en dessous), de l'impossibilité de quitter Réglages > Contrôles avec Échap, et des étiquettes de nom qui restaient à hauteur d'homme debout quand le joueur était accroupi ou allongé. Les touches réassignées sont de nouveau appliquées au démarrage, et non plus seulement après avoir ouvert la page des contrôles. Échap annule désormais une réassignation de touche au lieu d'être assigné, et la touche de saut s'appelle « Jump / Vault ».
- **Joueur** : Le dernier cran de la molette ne fait plus passer le personnage au petit trot : toute la plage reste une marche, jouée plus vite, et seul le sprint change de démarche.
- **Véhicules** : Un joueur assis dans un véhicule est désormais affiché assis pour tout le monde, y compris pour les joueurs qui se connectent ou qui s'approchent après qu'il se soit assis.
- **Performances** : Correction du blocage du client à 6 FPS : la taille de la file d'attente du micro LiveKit était exprimée en millisecondes et non en échantillons
  Ajout de code de débogage
- **Joueur** : La vue à la première personne ne dérive plus quand on regarde autour de soi, et on ne voit plus son propre cou en courant ou en tournant la tête.
- **Joueur** : Les marches basses, bordures et escaliers se franchissent de façon fiable, y compris dans les portes et sous les plafonds bas où ils bloquaient.
- **Véhicules** : Les camions ne se retournent plus en virage serré, leurs roues bougent désormais avec la suspension pour tous ceux qui les voient, et leurs pneus s'entendent — ils crissent quand on braque sur place et roulent quand on prend de la vitesse. Le mini camion arrive avec un nouveau modèle et quatre bennes interchangeables.

## [0.1.0-dev.202609062359] - 2026-09-06

### Added

- **Performances** : Les utilisateurs peuvent activer le débogage des performances dans les journaux lorsqu'ils ont peu d'images par seconde.
- **Audio** : Les bruits de pas et les caisses posées sonnent selon la surface — métal, sable, pierre, béton — au lieu d'un échantillon unique partout. Les caisses s'entendent à la prise et à l'impact.

### Changed

- **Joueur** : Les joueurs sont desormais representes par un vrai modele de personnage au lieu du mannequin provisoire, en conservant toutes les animations existantes. La lampe torche est fixee a la tete, son faisceau suit donc le corps.
- **Joueur** : Le franchissement et l'escalade se déclenchent maintenant en APPUYANT SUR SAUT devant un obstacle, au lieu de se produire tout seuls quand on marche dedans. Les marches et petits rebords se montent toujours automatiquement.
- **Véhicules** : On ne peut plus monter dans un véhicule les mains pleines, et monter range vos outils.
- **PlanetTech** : Sandbox est desormais le troisieme monde du systeme Tarsis, plus proche de son etoile et protegee par son voile de corindon ; Gaea prend la quatrieme orbite. Sandbox et ses lunes Korax et Xarok sont renommees en consequence.
- **Graphismes** : Le ciel est désormais calculé à partir de l'atmosphère réelle de chaque monde — ses gaz, sa pression,
  sa poussière — au lieu d'un dégradé peint. Les couchers d'étoile, la couleur de l'éloignement et le
  voile sur les montagnes lointaines découlent tous de la même physique, et changent d'une planète à
  l'autre. Deux bugs qui éclairaient le monde la nuit, et donnaient aux bâtiments et aux sommets
  lointains un air rétroéclairé, sont corrigés.

### Fixed

- **PlanetTech** : Correction des ponts
  Désactivation de l'apparition de ressources par le joueur
  Augmentation de la probabilité d'apparition de rochers sur un chunk de 70 % à 90 %
- **PlanetTech** : Correction de la détection des falaises : les parois raides sont désormais reconnues correctement partout, au lieu que tout l'hémisphère éclairé soit rendu comme une falaise et que de vraies parois verticales soient ignorées.
- **Carte stellaire** : La carte stellaire (F2) et les affichages de debug fonctionnent désormais assis dans un véhicule, et la carte est réellement modale : plus rien ne réagit tant qu'elle est ouverte, et le camion se met en roue libre au lieu de garder les gaz.
- **Commandes** : Alt+L et Alt+I n'allument plus les phares et le moteur en même temps que leur outil de debug.
- **Audio** : Le curseur de volume SFX agit enfin sur tous les sons du jeu, et le réglage propre à un son fonctionne même quand il vient de vos mains ou de vos pieds.
- **Véhicules** : Un camion dont une porte est restée ouverte ne vous éjecte plus quand vous essayez de vous y asseoir.
- **Serveur** : Correction d'un démarrage du serveur de jeu sans aucun monde, qui laissait les joueurs immobiles.
- **Serveur** : Fix la rotation joueur et joueurs sort de sa zone (gorc)

## [0.1.0-dev.202608232359] - 2026-08-23

### Added

- **Carte stellaire** : Les planètes et les lunes du système Tarsis parcourent leurs véritables orbites, et une carte du système, sur F2, montre où se trouve chaque astre — et vous avec.
- **Graphismes** : Les nuits ont un ciel étoilé, et le crépuscule dure, en s'éteignant au-dessus du point où l'étoile s'est couchée.
- **PlanetTech** : Ajout de bornes kilométrique (posé à la main donc c'est du à peu près)

### Changed

- **Performances** : Limitation du nombre de threads pour le serveur pour améliorer les performances sur Kubernetes.
- **Serveur** : Mise à jour de la version de Godot sur le serveur vers la 4.7 ; j'avais oublié d'utiliser la 4.7 comme pour le client ;(

### Removed

- **Interface** : La roue de spawn de développement, l'outil de suppression d'objets et le vol libre EVA ne sont plus accessibles en jeu, et leurs raccourcis n'apparaissent plus dans les réglages de contrôles.

### Fixed

- **Interface** : Correction du problème de chargement infini de la page
- **Performances** : Les performances du serveur près des villes sont nettement améliorées, et les joueurs comme les véhicules ne tremblent plus sur place.
- **Véhicules** : Les camions placés dans le monde apparaissent enfin, au lieu de traverser le sol sans que personne ait pu les voir.
- **Joueur** : On ne traverse plus le sol de son habitation à la première connexion suivant un redémarrage du serveur.
- **Interface** : Les écrans 3D, comme celui du dépôt minier, sont de nouveau utilisables : le curseur ne tremble plus et ne revient plus se coller au milieu de l'écran, et les boutons se cliquent sur toute la surface.
- **Bâtiments** : Emprunter un téléporteur s'affiche maintenant correctement pour les autres joueurs.
- **Serveur** : Correction de la compilation et de la version. Le problème est désormais identique pour les clients Linux et Windows (essayez de corriger le lanceur et de mettre à jour le jeu).

## [0.1.0-dev.202608162359] - 2026-08-16

### Added

- **Serveur** : Gestion des PNJ
  ajout des propsync (objet réseau)
- **Audio** : Nouveaux sons** : les 3 types de vault, le perforateur (boucle de perçage, fin, raté, équiper/ranger), la torche du joueur, les phares du camion / moteur électrique.

### Changed

- **Joueur** : La marche, le sprint et l'accroupi se déplacent désormais aux vitesses décrites dans le document de design, et la vitesse de marche à la molette progresse régulièrement entre 0,5 et 3 m/s au lieu de faire des bonds.
- **Social** : Chat** : affiché par défaut, ordre des messages plus clair, lisible sur fond clair.
- **Interface** : Les icônes son/micro à l'écran sont en bas à gauche et plus petites.

### Fixed

- **Interface** : La roue d'emotes (T) ne fait plus apparaître d'objet lorsque la roue de spawn (Alt+T) a été utilisée auparavant.
- **Joueur** : Enchaîner les sauts en sprintant n'accumule plus une vitesse illimitée : un saut conserve l'élan qu'on avait au décollage.
- **Joueur** : L'animation des personnages ne clignote plus entre la marche et le trot lorsqu'on se déplace à allure constante près d'un changement d'allure.
- **Social** : Chat : maintenir TAB ne fait plus défiler les boutons de l'interface, et taper un message ne déclenche plus d'actions de jeu comme s'accroupir ou s'allonger.
- **Social** : Chat vocal : couper son micro coupe réellement l'émission, et la voix n'est plus captée en double.
- **Social** : Chat vocal : à plusieurs, toutes les voix sont entendues, et un joueur qui s'en va cesse d'être audible au lieu de persister ou d'être entendu deux fois à son retour.
- **Joueur** : Spawn** : un écran « Spawning... » tient jusqu'à ce que le monde soit prêt — plus de flash de jour ni de caméra qui se redresse juste après l'apparition.

## [0.1.0-dev.202608092359] - 2026-08-09

### Added

- **Joueur** : Les personnages ont un corps animé : vous voyez votre propre corps en 1re personne et les autres joueurs sont entièrement animés — marche/course/saut, accroupi (C) et allongé (W), pivot sur place, assis/conduite en véhicule, emotes (roue T) et port d'objets. Porter une caisse n'est possible que debout, et les outils rangés suivent le corps.

## [0.1.0-dev.202608022359] - 2026-08-02

### Added

- **Graphismes** : 🌌 Système stellaire
  Le monde est désormais entièrement éclairé par Starsis, l'étoile du système.
  Le cycle jour/nuit est maintenant calculé à partir de la position réelle de Starsis.
  Les couleurs des levers et couchers de l'étoile sont désormais dynamiques et physiquement cohérentes.
  Les planètes et les lunes sont correctement éclairées, même à des distances astronomiques.
  Le ciel suit désormais la position de Starsis, aussi bien dans la vue principale que dans les rétroviseurs des véhicules.
  La voûte céleste s'estompe progressivement vers le noir de l'espace en fonction de l'altitude.
  Chaque corps céleste tourne désormais sur son axe selon sa période de rotation réelle.
  🛰️ Interface
  Le HUD affiche maintenant la longitude, la latitude et l'heure locale du corps céleste sur lequel vous vous trouvez. (Debug)
  🛠️ Outils
  Ajout d'un mode de vol libre ($) pour explorer le système sans contrainte.
  Ajout de marqueurs de navigation permettant d'inspecter rapidement les planètes, lunes et autres objets du système stellaire. (A activer dans les settings)

## [0.1.0-dev.202607192359] - 2026-07-19

### Added

- **Graphismes** : Ajout de réglages Graphics pour activer/désactiver les ombres temps réel et régler la distance d'affichage des ombres du soleil (persistés, appliqués en direct).
- **Objets** : Les nouveaux containers de stockage verrouillent toute caisse qui se pose sur leur sol (impossible à bouler) ; on la reprend pour la libérer.
- **Audio** : Les joueurs ont du son : bruits de pas (échantillons aléatoires, cadence qui suit votre vitesse), interrupteur de la lampe torche et saut. Ils sont spatialisés et répliqués : vous entendez les joueurs autour de vous marcher, sauter et allumer leur lampe.

### Changed

- **Serveur** : Mise à jour des URL des serveurs vers la nouvelle infrastructure.
- **Objets** : Le portage d'objets est bien plus agréable : plus de « snap » dans les mains à la prise — l'objet rejoint la main en douceur et traîne quand on bouge, réagit aux chocs, et est solide tout de suite. Regarde en bas pour poser un objet au sol, en haut pour le placer en hauteur.
- **Joueur** : La portée d'interaction est désormais une valeur configurable sur le joueur.
- **Objets** : La roue de spawn de dev est désormais gérée par le serveur : les objets apparaissent devant vous, posés au sol et droits, et c'est le serveur qui décide où. La molette tourne un objet porté par paliers de 15°, et maintenir le clic molette permet de le faire pivoter librement sur tous les axes à la souris — le tout autour du centre de l'objet.
- **Minage** : Le dépôt de minerai n'est plus spawnable et empaquette son minerai dans une caisse de transport.
- **Véhicules** : Les véhicules se braquent et freinent moteur éteint, et le moteur peut être coupé à toute vitesse.
- **Interface** : Dans le menu des paramètres, Échap fait maintenant « retour » au lieu de libérer la souris.
- **PlanetTech** : Mise à jour des technologies planétaires. Génération de cartes de hauteur pour chaque niveau de détail. Correction du téléporteur vers une autre planète/un autre point.
- **Serveur** : Sur le réseau, les planètes sont désormais des objets génériques.

### Fixed

- **Social** : Correction du chat texte (connexion avec le serveur)
- **Performances** : Correction d'un pic de charge CPU physique au démarrage du serveur : les props rechargés depuis la persistance ne recalculent plus tous leurs collisions d'un coup — ils repartent gelés et se réveillent à l'approche d'un joueur.
- **Objets** : Un objet porté ne te repousse plus, et lever la tête dans un container ne l'envoie plus sur le toit.
- **Joueur** : Utiliser un écran 3D ne laisse plus votre caméra perdue dans l'espace.
- **Véhicules** : Une caisse qui tombe ou est jetée dans la benne d'un camion est désormais pesée comme si elle avait été chargée à la main.
- **Objets** : On ne peut plus attraper un objet ni ouvrir une porte de véhicule à travers un mur de bâtiment.
- **Véhicules** : Les phares de camion plus lumineux et une famille de crashs client corrigée.

## [0.1.0-dev.202607122359] - 2026-07-12

### Added

- **Audio** : Les véhicules ont du son : portes, démarrage et coupure du moteur, un régime moteur qui monte avec les tours, un klaxon (H) et un klaxon spécial (Alt+H), frein à main et phares. Le moteur doit désormais être démarré avec la clé de contact (I), à l'arrêt, avant que le véhicule puisse rouler.
- **Interface** : Le changement de résolution d'écran nécessite désormais une confirmation sous 10 secondes et est automatiquement annulé en cas de non-respect de cette consigne. Ainsi, une résolution trop élevée ne peut plus vous bloquer.
- **Interface** : Vous pouvez désormais afficher/masquer les panneaux de débogage à l'écran depuis Paramètres → Général, ou avec une touche réattribuable (par défaut Alt+²) disponible dans le menu Commandes.
- **Objets** : Les conteneurs de test sont désormais sensibles aux collisions.

### Changed

- **Véhicules** : Le modèle du mini-camion a été mis à jour (correction de l'axe de rotation des roues et de la zone de poids de la benne).
- **Objets** : Les objets transportés interagissent désormais physiquement avec le monde : vous pouvez les heurter et les poser contre le sol, les murs et les véhicules, et les empiler en regardant vers le haut ou vers le bas pour lever ou abaisser un objet tenu. Un objet hors de portée (par exemple, coincé derrière un mur) est automatiquement lâché.
- **Interface** : La roue d'apparition des développeurs (T) est désormais un menu à deux niveaux (catégorie → variante)
- **Objets** : Les caisses-palettes qu'elle génère peuvent être ramassées et transportées.
- **Performances** : Mise à jour de la physique à 60 FPS.
  Correction des collisions par chunk pour Jolt aux coordonnées astronomiques.
  Correction de l'exportation des données de terrain, de la validation du cache et de la mise en veille de la physique en cas d'inactivité.

### Fixed

- **Interface** : Le menu pause ne se ferme plus lorsque vous cliquez dans le vide : utilisez la touche Échap ou le bouton Reprendre.
- **Véhicules** : Camion : le volant tourne désormais dans le bon sens à une vitesse raisonnable, et l'image de la caméra de recul n'est plus inversée.
- **Véhicules** : Correction d'un bug : les portes des camions pouvaient refuser de s'ouvrir lorsqu'un élément de décor apparaissait à proximité, et le transport des caisses à distance normale est désormais possible les objets tenus en main flottent désormais un peu plus loin.

## [0.1.0-dev.202607052359] - 2026-07-05

### Added

- **PlanetTech** : Mise à jour de la planet tech, ajout de vallées, texture...
- **Objets** : Éditeur uniquement : ajout d'un outil DyingStar pour importer/exporter les props serveur d'une scène vers le startup_items.json d'horizonserver.

### Changed

- **PlanetTech** : Mettre à jour les options d'exportation pour les planètes
- **Véhicules** : La direction du véhicule est désormais progressive et auto-centrante, avec un angle de braquage sensible à la vitesse (plus précis à basse vitesse, plus stable à haute vitesse).

### Fixed

- **PlanetTech** : Correction du dossier de la planète et compilation
  Ajout de la maison Bardok pour les tests
  Ajout des conteneurs Kankan pour les tests
- **Objets** : Vous ne pouvez plus interagir avec quelque chose que vous ne pouvez pas voir : ramasser un objet nécessite désormais une ligne de vue dégagée, et une portière de véhicule ne s'ouvre par la poignée de votre côté (à l'extérieur à pied, à l'intérieur en position assise) que si elle n'est pas obstruée.
- **Joueur** : Un joueur qui se connecte voit désormais l'état actuel de tous les joueurs déjà présents (lampe allumée/éteinte, outil équipé, objet porté…), au lieu de ne le voir qu'au prochain changement.
- **Véhicules** : Corrections véhicule : un véhicule sans conducteur ne repart plus tout seul (il ralentit jusqu'à l'arrêt), les véhicules apparaissent frein à main serré, une porte laissée ouverte est visible par les joueurs qui se connectent ensuite, et le volant du camion tourne correctement autour de sa colonne.

## [0.1.0-dev.202606282359] - 2026-06-28

### Added

- **Véhicules** : Les véhicules peuvent désormais utiliser un vrai modèle 3D : roues et volant animés, portes ouvrables via leur poignée (visée + E), collision réalisée sous Blender, et écrans dans la cabine. Il faut ouvrir une porte (viser la poignée + E) avant de pouvoir monter ou descendre.
- **Bâtiments** : Test des conteneur / habitations

### Fixed

- **Bâtiments** : Correction du LOD de l'appartement VIP qui causait un soucis visuel. Le bon modèle est désormais affiché quand le joueur est proche de celui-ci.

## [0.1.0-dev.202606212359] - 2026-06-21

### Added

- **Minage** : Fonctionnalité : les zones minières génèrent des champs rocheux côté serveur à l’entrée du joueur (ensemencés et renouvelables).
  Fonctionnalité : variantes de roches exploitables de petite, moyenne et grande taille.
  Fonctionnalité : chaque zone contient un minéral répliqué via `mineral_id` (or, fer, cryptonite).
- **Graphismes** : Ajout d'un cycle jour/nuit de 30 minutes et d'un ciel physique (couleurs de lever/coucher) au sandbox.
- **Graphismes** : Feat: FPS limit + field-of-view graphics settings (persisted)
- **Audio** : Feat: working audio settings (bus volumes, input/output device, mic test)
- **Joueur** : On voit désormais les autres joueurs allumer et éteindre leur lampe torche.
- **Véhicules** : Modification du fret : déposez un objet dans la benne d'un camion (ou par-dessus le bord) pour le charger, roulez avec, et renversez le camion pour le décharger. Modif des rétroviseurs / caméra de recul au niveau des perf client.
- **Interface** : Nouvelle case "Dev mode" dans les réglages Vidéo : elle ignore la résolution/plein écran sauvegardés au lancement (pratique pour lancer plusieurs fenêtres de jeu en même temps).
- **Véhicules** : Allumer/éteindre sa lampe torche assis dans un véhicule (conducteur ou passager).
- **Véhicules** : Se tenir dans la benne ajoute son poids à la charge, et on charge une caisse en la déposant dans la benne ; porter une caisse ne renverse plus un camion.
- **Social** : Ajout d'un chat textuel en jeu : affiché par défaut à gauche, F12 pour masquer/afficher, Entrée pour écrire et envoyer, Échap pour annuler, Tab pour changer de canal.
- **Objets** : Ajout des props de rations alimentaires (biscuit, nutrigris).
- **Interface** : Écran d'accueil : bouton Quitter. Le curseur apparaît à l'ouverture du menu pause. L'overlay de debug reste dans le coin à toute résolution.
- **Véhicules** : Les véhicules peuvent afficher une caméra de recul et des rétroviseurs en direct sur des écrans de cabine (drop-in RearCamera réutilisable ; "mirror" inverse gauche/droite). Le camion embarque une caméra de recul + deux rétros.
- **Véhicules** : Phares de véhicule : le dev pose juste des Light3D dans le groupe "vehicle_light" de sa scène (aucun code) ; le conducteur les bascule avec L. Affichés sur le HUD et le tableau de bord.
- **Véhicules** : La benne déverse tout son chargement quand le véhicule se renverse.

### Changed

- **Serveur** : Mise jour du projet sous Godot 4.7
  Activation du HDR
- **Interface** : Tes réglages vidéo (moniteur, résolution, plein écran, v-sync) sont conservés d'une session à l'autre.
- **Minage** : Les morceaux de rocher pèsent désormais selon leur taille, et en porter un dans la benne ajoute son poids à la charge.
- **Commandes** : Toutes les touches gameplay (reset/phares véhicule, frein & frein à main, l'outil « Zapette », la roue de spawn) sont reconfigurables dans Réglages → Contrôles.
- **Commandes** : E permet d'embarquer ; Y pour descendre ; une seule roue de spawn sur T.
- **Interface** : Menu pause réordonné (Reprendre / Réglages / Retour menu / Quitter) ; Réglages ouvre le menu complet.
- **Commandes** : L est contextuel : phares en conduite, torche du joueur à pied. La torche est maintenant visible par les autres joueurs et démarre éteinte.

### Fixed

- **Minage** : Fix bug visuel quand joueur sort de l'appartement
  fix rocher insaisissable (petit morceau)
  optimisation du réseau
  ajout du moteur frein sur le camion
  amélioration de l'affichage de l'écran de chargement
- **Minage** : Corrige la duplication des dépôts de minage en base à chaque redémarrage du serveur.
- **Interface** : Fix: settings menu active-category highlight + title; V-Sync label fix: main-menu and ERROR 1337 layouts no longer shift on window resize fix: pause menu button SFX
- **Joueur** : Le pseudo des autres joueurs ne tremble plus, et se masque quand ils sont trop loin.
- **Véhicules** : Spammer la touche de reset du véhicule ne fait plus décoller le camion.
- **Objets** : On ne peut plus ramasser d'objets à travers les murs ; l'invite de ramassage n'apparaît que si l'objet est réellement atteignable.
- **Interface** : Le menu réglages fonctionne : liste des contrôles, plein écran/fenêtré, résolution auto-remplie depuis ton écran, choix du moniteur.
- **Véhicules** : Un camion à l'arrêt ne flue plus avec le frein à main (il se fige une fois stoppé).

## [0.1.0-dev.202606142359] - 2026-06-14

### Added

- **Véhicules** : On peut désormais récupérer une caisse ou un rocher déposé dans la benne d'un véhicule.
- **Objets** : Invites « [E] Carry » / « [E] Drop » quand on vise un objet ou qu'on en porte un.
- **Véhicules** : Nouveau frein à main du camion : appui long sur Espace sous 3 km/h, relâché par l'accélération, reste actif quand on sort. Affiché sur le tableau de bord, le HUD et l'aide.
- **Minage** : Les rochers minables peuvent contenir différents minéraux (or ajouté) ; l'aspect du minerai est piloté par des données.
- **Véhicules** : Ajout d'un camion réseau pilotable (sièges conducteur et passager, groupe motopropulseur, tableau de bord, vue libre) ; l'outil de nettoyage d'administration peut désormais supprimer les véhicules et les caisses de dépôt.
- **Objets** : Ajout d'un outil de nettoyage pour les administrateurs : un rayon partant de la main du joueur, une ligne de visée rouge/jaune, cliquez pour supprimer l'élément ciblé (rocher/boîte/dépôt uniquement).
  Suppression autorisée par le serveur : libère le nœud (ou le transfère à Horizon) -> supprimé de GORC et de la base de données. L'infrastructure du monde est protégée.
  Les outils 1 (perforateur) et 2 (nettoyage) sont désormais incompatibles.
  L'emplacement réservé au dépôt minier génère sa copie réseau sur le serveur de jeu (logique de collision et de collecte/envoi), avec un UUID déterministe (optionnel :
  stable_id) pour éviter l'accumulation de doublons ; placé dans Sandbox Capital.
- **Interface** : Appuyez sur F6 pour enregistrer l'écran de jeu (report de bug ou clips) ; les enregistrements sont sauvegardés en AVI dans Documents/DyingStar/records.
- **Minage** : Add a mining depot: deposit mined ore, refine it by volume (ore purity, stock and per-crate fill shown on the depot screen) and extract a carryable crate of ore.
- **Minage** : Les rochers miniers montrent désormais leur minerai : quelques petites traces en surface, et la vraie quantité se révèle en cassant le rocher — les morceaux les plus riches contiennent plus de minerai.

### Changed

- **Véhicules** : Les passagers comptent dans la charge du véhicule (SURCHARGE).
- **Objets** : Les objets portés sont solides pour le monde et les autres joueurs (pas pour le porteur).
- **Véhicules** : Les passagers assis ajoutent leur poids (75 kg) à la charge et au poids total ;
- **Véhicules** : SURCHARGE prend en compte passagers + chargement de la benne.
- **Interface** : L'interface du véhicule est désormais en anglais.
- **Performances** : Réduction du calcul de collision de 50 fois (testé sur 200 boites et rochers)
- **Véhicules** : Fluidification des véhicules et des joueurs en réseau (interpolation côté client), et possibilité pour l'outil de nettoyage d'administration de supprimer les véhicules et les caisses de dépôt.

### Fixed

- **Véhicules** : Le chargement posé en benne ne disparaît plus en multijoueur.
- **Véhicules** : Un véhicule ne peut plus être chargé dans la benne d'un autre véhicule.
- **Véhicules** : Un siège de véhicule se libère quand son occupant se déconnecte.
- **Véhicules** : Conduite plus fluide : plus de tremblement de caméra une fois assis, et le camion bouge de façon lisse pour tout le monde (conducteur compris).
- **Véhicules** : Message « Driver seat taken » quand le siège conducteur est occupé ; l'invite pour monter ne s'affiche plus quand on est déjà assis. On ressort à côté du siège utilisé.
- **Véhicules** : Correction : le chargement ne disparaît plus quand on le pose dans la benne en multijoueur.
- **Objets** : Correction du problème de disparition des objets transportés (caisses, minerai) pour les autres joueurs au fil de la distance.
- **Objets** : Corrige le problème des collisions fantômes laissées par l'outil de nettoyage d'administration après la suppression d'un élément.
- **Minage** : Unify how player and prop properties replicate to nearby players, and fix mining rocks sometimes appearing at the world origin.

## [0.1.0-dev.202606072359] - 2026-06-07

### Added

- **Minage** : E** pour **porter** ou **lâcher** un minerai (un seul à la fois).
- **Minage** : Extraction minière V0 : équipez-vous d'un perforateur, visez les failles prédéfinies d'une roche et forez pour la briser en morceaux, visible et synchronisé en multijoueur
- **Interface** : Ajout d'un bouton dans l'UI de pause pour retourner au menu (déconnexion du serveur)
- **PlanetTech** : Ajout du téléchargement des données planète pour le build et en local pour les développeurs

### Changed

- **Minage** : Seul un minerai **entièrement miné** (sans faille) est portable ; impossible de prendre celui d'un autre joueur.
- **Minage** : Porter **ralentit**, le minerai **flotte devant** soi (sans collision) et **tout est visible des autres joueurs**.
- **Minage** : Le **perforateur** est toujours là : **rangé** par défaut/pendant le port, **sorti** quand on l'équipe.
- **Minage** : Voir https://github.com/DyingStar-game/DyingStar/pull/186
- **Serveur** : Amélioration des messages d'erreur du serveur
- **Serveur** : Mise à jour vers dotnet 9, suppression de la page de connexion (auth par JWT)
- **Audio** : Suppression de Wwise, remplacé par l'audio natif Godot
- **Interface** : Révision de l'interface et des paramètres : son, livekit (proximité vocale)

### Removed

- **Joueur** : Supprime également la caméra à la troisième personne (F4) qui entrait en conflit avec l'extraction minière basée sur la visée

### Fixed

- **Joueur** : Correction du pseudo sur le joueur et le parent lors du changement de parent (correctif serveur et client)
- **Bâtiments** : Correction du spawn dans les appartements
- **Serveur** : Correction du crash sur le jeu compilé (mauvaise version dotnet)
- **Serveur** : Correction de la suppression du joueur à la déconnexion

## [0.1.0-dev.202605312359] - 2026-05-31

### Added

- **Bâtiments** : Gestion du spawn dans les appartements

### Fixed

- **Graphismes** : Correction de la lumière de l'univers
- **Serveur** : Correction du serveur Godot (nombreuses erreurs)

## [0.1.0-dev.202605102359] - 2026-05-10

### Added

- **Serveur** : Ajout du build du jeu dans GitHub Actions
- **PlanetTech** : Planet tech v1

### Changed

- **Serveur** : Installation du runtime dotnet dans le docker serveur
- **Serveur** : Réécriture du code pour les joueurs hors zone serveur
- **Serveur** : Mise à jour Godot 4.6.1
- **Serveur** : Mise à jour du docker pour le build serveur
- **Serveur** : Nouvelle architecture

### Fixed

- **Serveur** : Correction des logs dans /tmp (crash sur Windows)
- **Serveur** : Correction du déploiement SSH
- **Serveur** : Correction du build et du déploiement
- **Serveur** : Correction de Wwise pour le serveur dédié

## [0.0.1-test5] - 2025-12-16

- Version pour le test5
