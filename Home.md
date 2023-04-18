_**suite du wiki situé dans Cart315-Exploratory-Prototype-3**_


**Première itération: Hypothèse**


Ce prototype cherche encore une fois à tester des concepts de base pour le jeu qui demeure assez fondamentale.

Suite au dernier test de jeu, voiçi ce que je changer:

- Les missiles qui frappent leur cible disparaissent. Cela permet au joueur de tester le gameplay sans être encombré des missiles qui sont ratés, en attendant que le système de "points" soit implémenté.
- J'ai remplacé le UI display par un intérieur physique pour le canon.
- Les missiles et les cibles sont maintenant disposé sur deux axes en trois dimensions. Une seconde caméra a été ajouté afin de communiquer au joueur la deuxième dimension. Je cherche a tester cette troisième dimension avec les deux radars avec ce prototype en partculier.
- La Skybox a été remplacé par un ciel texturé pour donner au joueur un meilleur sens de mouvement.

Le but principale du prototype est de tester la troisième dimension et si le joueur peut démêler la complexité que cela engendre.

************************************* 

**Première itération: Test de jeu**

Ce prototype avait pour but de tester deux choses en particulier. Un nouvel environnement en trois dimensions pour l’intérieur du canon plutôt qu’un affichage en deux dimensions par-dessus l’écran. Un troisième axe dimensionnel pour les missiles et des écrans de types radar permettant de témoigner et de viser avec cette nouvelle dimension.


Rare ont été les testeurs qui ont compris de manière effective cette troisième dimension avec les missiles. Le jeu, qui était déjà bien difficile pour beaucoup de joueur, s’est avéré encore plus impraticable. Pourtant, je crois qu’avec un bon tutoriel et une gradation très lente du niveau de difficulté et de la quantité de missiles, cette troisième dimension ajoute beaucoup au jeu et à son world building. Ces deux choses devront, sans l’ombre d’un doute, être les priorités du prochain prototype.


Dans un autre ordre d’idée, j’ai reçu plusieurs commentaires positifs sur les nouveaux visuels du canon. D’ailleurs, cela a permis de retirer le conflit et la confusion causé par le passage des contrôles de la souris au clavier.


Des points d’intérêts facilement reconnaissable devrait être ajouté dans le dessert afin de montrer clairement au joueur que les différentes vues des radars ne pointent pas dans la même direction. Par exemple, une montagne pourrait être présente sur un des radars, mais pas sur l’autre.


Notes-en-vrac :

-	Encore une fois, plusieurs joueurs n’ont pas apprécié les contrôles inversés dans le canon. Je vais renverser cela pour le prochain prototype, je crois qu’ils ont raison.

-	La caméra du canon devrait être limité à l’amplitude « réelle » du canon.

-	Peut-être que les écrans de radar et celui pour viser devraient être placer de façon à pouvoir apercevoir les deux en même temps.

-	Un message de confirmation pourrait être demandé au joueur s’il appui sur « E » pour sortir du canon. Il y a eu plusieurs sorti accidentel de la part des joueurs qui n’avaient pas beaucoup d’expérience avec les jeux sur PC.

-	Régler le bug qui empêche les joueurs de retourner dans le canon après en être sorti sans être forcé de quitter la trigger zone.

-	La plupart des joueurs regardaient seulement un écran à la fois.

-	Les missiles sont encore générés sur une ligne en 2 dimensions!

-	Des boutons différents pour lancer et détoner les missiles!


Deux testeurs ont proposé de montrer une flèche qui indiquerait où le canon vise sur les radars. Je crois que c’est une idée qui vaut la peine d’être testé. À prime-à-bord, j’ai l’impression que les joueurs vont arrêter de regarder l’écran de pointe et vont seulement se fier aux radars pour ajuster leurs tirs. Il est peut-être possible qu’avec une flèche assez petite, cette option ne soit pas viable. La flèche pourrait seulement servir d’indicateur et de coup de pouce plutôt que d’une fonctionnalité « brise jeu ».


******************************************


**Deuxième itération: Hypothèse**


Considérant le problème majeur où la grande majorité des testeurs n’arrivaient pas à comprendre la relation entre l’écran de visée ainsi que les écrans de type radars, ce prototype sert à tester un tutoriel simple et des repèrent visuels plus flagrants.


En demandant au joueur de défendre trois missiles solitaires consécutifs, je veux savoir si le joueur va comprendre la relation en trois dimensions qui existe entre les quatre écrans que l’on retrouve à l’intérieur du canon. En défendant un seul missile à la fois au début, j’espère aussi communiquer au joueur qu’il doit prévoir la trajectoire des missiles et détonner ses anti-missiles au moment opportun en se servant des radars pour juger des distances.


Changements :

-	J’ai retiré les contrôles inversés dans le canon puisque cela semblait rendre beaucoup de joueur confus.

-	Si le joueur sort du canon par accident, il peut maintenant y retourner sans avoir à sortir de la trigger zone.

-	Les missiles sont maintenant créés dans une zone en deux dimensions au-dessus du joueur plutôt que le long d’une ligne.

-	Une flèche, visible sur les radars, permet au joueur de voir dans quelle direction il vise.

-	La vitesse des projectiles anti-missiles a été augmenté pour que les erreurs soit plus facile à rattraper.

-	Des montagnes ont été ajouter dans l’espace. Elles sont visibles sur les radars et montre plus clairement les différences entre les vues de devant et de côté.

-	Une phase de tutoriel doit être complété avant que les missiles multiples commencent à être généré.

-	Un enregistrement sonore explique au joueur comment jouer pendant le tutoriel.


*******************************************


**Deuxième itération: Test de jeu**


Bien que le tutoriel que j’ai ajouté ainsi que les directions sonores ont permis à beaucoup plus de testeurs de comprendre les relations entre les différents écrans ainsi que les principes fondamentaux qui permettent de contrer les missiles, ce ne fut toujours pas un succès unanime.


Je remarque que les joueurs qui semblent détenir plus d’expérience en jeu vidéo semblent comprendre sans problèmes alors que ceux qui sont moins expérimentés ont besoin de beaucoup plus d’explications. Je crois qu’il me faudra faire un choix et diriger le design vers un seul de ces deux joueurs types.


Le tutoriel pourrait être plus spécifique et lent. Le jeu pourrait être mis sur pause alors que des pointeurs visuels montreraient au joueur exactement où regarder. Les messages audios pourraient être transcrits de façon concise, en anglais et sous la forme de texte à l’écran.


Cependant, je suis assez satisfait car, même sans ces améliorations au tutoriel, une majorité de joueurs semblaient avoir compris la relation entre le radar et l’écran de visée. 


La flèche qui permet au joueur de voir dans quelle direction le canon pointe sur les écrans radars a été, comme je le craignais, utilisée par beaucoup en substitution totale à l’écran de visée. Plusieurs testeurs ne regardaient pas du tout l’écran de visée et tentaient de se fier uniquement à la flèche pour prépare leurs tirs. Cette flèche avait pour but de clarifier la différence entre le radar frontal et les radars de côté. Selon le test de jeu, je réalise qu’il n’est pas intuitif de viser en utilisant cette flèche puisqu’elle représente seulement un axe cartésien à la fois. Il est beaucoup plus facile de viser dans l’espace en trois dimensions avec l’écran prévu à cet effet. Pourtant, plusieurs joueurs tentaient uniquement de visée avec les flèches et rataient leurs cibles lamentablement. (lol) Je réalise que la flèche pourrait être uniquement présente dans le tutoriel alors que la relation de visée et de radar est expliquée au joueur. Il faudrait ensuite la faire disparaître afin d’éviter la distraction inutile qu’elle peut causer.


J’ai aussi réalisé qu’il suffisait seulement de quelques missiles pour que le joueur se retrouve complètement débordé. Le prochain prototype devra se concentrer sur la _gameplay loop_. Je pense à un système de vagues de missiles. Le joueur pourra sortir du canon entre les vagues afin de réparer les dégâts et se préparer à la prochaine vague.

-------------------------------


**Troisième itération: Hypothèse**


Ce prototype a pour but de tester une première version de la gameplay loop. Le jeu doit être capable de se réinitaliser lui-même si le joueur ratte trop de missile. Des indicateurs doivent permettre au joueur de réaliser qu'il a perdu et que le jeu recommence. Les missiles doivent être généré en vagues, très facile au début et de plus en plus difficile.

Je veux tester le niveau de difficultés. J'ai choisis de me concentrer sur les joueur qui on un peu plus d'expérience en jeu vidéo. Il ne serait pas judicieux d'essayer d'accomoder tout les types de joueurs à la fois. Prenant pour acquis qu'avec un peu plus de temps, même les joueurs moins expérimentés finiraient par comprendre, comme les joueur possédant une meilleure littéracie de jeu. Les systèmes destinées à permettre à tout les types de joueurs de comprendre la relation entre les radars, tel que la flèche de visée, doivent être retiré étant donné qu'il vont à l'encontre du but recherché.


Changements:


- Le tutoriel peut maintenant être désactivé en appuyant sur "P"


- Le jeu se rappelle si le joueur a déjà fait ou sauté le tutoriel et l'omet automatiquement si c'est le cas.


- Les missiles qui touche les monolithes change la couleur de ceux-ci. S'il sont tous touché, le joueur doit recommencer du début.


- Le joueur peut sortir du canon et "réparer" les monolithes entre les vagues de missiles.


- Les missiles viennent maintenant en vagues. Un nombre fixe est atteint à une fréquence d'initialisation aléatoire. Ces valeurs augmentent après chacune des vagues. Le joueur a du temps entre les vagues pour réparer les monolithes.


- La flèche de visé est seulement visible pendant le tutoriel.


- Un nombre indiquant les vagues est présent sur un des écran du radar.


*******************************************


**Troisième itération: Test de jeu**


J'ai eu beaucoup de difficulté avec cette version du jeu. Une multitude de problèmes sont venus entraverez le bon fonctionnement des playtests.


Par contre, la fonctionnalité principale qui permet au joueur de sortir du canon et de réparer les monolithes avant le début de la vague suivante a été implémentée avec succès.


Les joueurs qui ont essayé cette fonctionnalité ont trouvé que, de manière générale, cela rajoutait un meilleur sens de progression et de variation au jeu. Certains m’ont fait part du fait qu’ils auraient aimé une interaction plus engageante pour effectuer la réparation. En ce moment, il suffit seulement d’appuyer sur une touche devant le monolithe que l’on souhaite réparer. J’ai pensé à la possibilité d’utiliser des objets/outils que le joueur devrait chercher dans le désert. Cela permettrait d’ailleurs, au désert de sembler moins vide.


Un chiffre représentant le numéro de la vague à laquelle le joueur s’est rendu n’a toujours pas été implémenté. C’était mon plan pourtant. Cela aurait permis de communiquer un meilleur sens de progression aux joueurs.


Plusieurs joueurs ont été déçus de ne plus avoir accès à la flèche de visée à partir du moment où les  vagues de missiles commencent. Je suis très content de cette réaction. C’était une mécanique qui était facilement exploitable et gâchait, selon moi, le gameplay ainsi que la difficulté du jeu. Je le rappelle, l’idée est que le joueur jongle entre différents écrans afin de viser ses tirs. La flèche est présente pendant le tutoriel afin de permettre au joueur de se familiariser avec les contrôles. Par la suite, le joueur doit apprendre à regarder à plusieurs endroits en même temps. Par contre, la quantité de missiles générés par chacune des vagues est,  encore une fois, trop élevée. Le jeu doit être plus facile au début pour permettre aux nouveaux joueurs de s’adapter et témoigner de leur propre progression.


Pendant le test, je me suis rendu compte que le système qui décide des cibles pour les missiles est erroné. Il ne permet pas aux missiles de choisir des cibles qui n’ont pas déjà été ciblées. Ceci doit être réglé rapidement.


Finalement, je crois qu’en ajoutant du son ainsi qu’un témoin visuel qui informe le joueur de l’arrivée de la prochaine vague est très important à implémenter avant la remise finale.





