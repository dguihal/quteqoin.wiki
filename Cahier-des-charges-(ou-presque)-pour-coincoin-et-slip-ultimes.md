http://mouletriton.free.fr/cahier_des_charges/

Cahier des charges (ou presque) pour coincoin et slip ultimes
=============================================================

Introduction
------------

Le présent document vise à définir de manière précise et systématique l'ensemble des fritures nécessaires au fonctionnement du coincoin ultime et du bouchot qui va avec.

L'ensemble des spécifications présentées ci-dessous est exposé sans aucune distinction de langage, de toolkit, de religion (IDE, indentation, ...), de race, de sexe ou de quoi que ce soit d'autre. La discrimination {_(mode chauvounet<)_ scrimination \[_(mode Kim<)_ MINATION\]} n'est pas une option disponible ici.

### Quelques définitions

backend _(n.m.)_

Partie d'un bouchot (voir ci-dessous) destinée à être lue par un coincoin, il en existe plusieurs saveurs, les principales étant (en gros) celle de dlfp et celle des autres.

bouchot, tribune, board _(n.m/f/n.)_

Lieu de discussions animées, un bouchot est mal défini dans le [lexique de moules.org](http://moules.org/le_lexique_moulesque). Il s'agit grosso-merdo d'un espace où viennent se fixer les moules (voir ci-dessous).

coincoin, canard, c² _(n.m.)_

Application destinée à improver la mouling experience et la productivité des moules et autre daicidors pressés d'où l'intérêt d'en faire un bien.

développeur _(n.m.)_

Entité physique capable de produire une application ressemblant de près ou de loin à un coincoin (ou à un bouchot). Les développeurs ayant déjà créé, modifié, adapté ou critiqué (sans argument) un coincoin ou un bouchot sont généralement des moules (Les élèves de moule sadique ne sont pas comptés ici pour des raisons évidentes de détournement de statistiques à des fins personnelles). Il existe des développeurs ayant créé un coincoin _ET_ un bouchot, cette variété de moule reste cependant anecdotique.

friture _(n.f.)_

Fonctionnalité généralement hautement indispensable, voire vitale.

moule _(n.f.)_

Entité physique ou psychique traînant sur les bouchots.

nhorloge _(n.f.)_

Élément principal de la supériorité indiscutable des bouchots face à IRC, elle permettent aux moules de savoir exactement à quelle heure un message a été publié.

parser XML _(n.m.)_

Une bonne raison, pour un développeur de coincoin, de s'arracher les cheveux. Nous pouvons y voir la raison de la haine irrationnelle de domi< pour le XML, seulement aucune trace de coincoin n'a été découverte sur son disque-dur à l'exception de celui qu'il utilise officiellement. Accessoirement, un parseur XML est au coeur de chaque slip et de chaque canard, celui du canard étant légèrement moins évident et plus ou moins proprement codé. L'exemple à **ne pas** suivre est sans aucun doute celui de [wmCoinCoin](http://hules.free.fr/wmcoincoin/).

slip _(n.m.)_

Moulinette interne au serveur qui produit le backend à partir des messages envoyés. Un slip est propre ou sale suivant la qualité du backend produit. Si le slip ultime doit être propre, le coincoin doit être capable de lire les slips sales malgré tout.

slip sale, troué _(expr.)_

Ceci n'a pas lieu d'être, seulement ça existe quand même, il faudra donc le prendre en compte.

ultime _(adj.)_

Personne n'a le droit de s'en plaindre pour quelque raison que ce soit.

Le canard
---------

### Fritures de base

Description

1.  Lecture de flux (ex : slip, rss, atom, pop3, imap, playlist, ...).
2.  Affichage de flux (avec style et élégance).
3.  Envoi de messages.

1.  Menus contextuels ou non (avec des options dedans).
2.  Raccourcis clavier (ex : auto-remplissage, activation de menu, d'appli extérieure, ...).
3.  Évènements souris (clic gauche, molette, droit, survol, ...).

1.  Plug-ins (qui utilisent les possibilités ci-dessus pour implémenter différents exemples cités).

#### Utilisation d'un bouchot

##### La lecture de flux

LA friture de base. C'est par ici que l'on va pouvoir récupérer un flux de messages.

Le coincoin se devra d'être agnostique quant au type de flux et accepter, via des plug-ins, toutes sortes de messages, comme (liste non exhaustive) :

1.  un backend (celui-ci ferait mieux de ne pas être un plug-in ou alors fourni et activé d'office parce que c'est vrai, quoi, zut, à la fin).
2.  un fil rss, atom, ...
3.  une liste des derniers mails reçus (pop, dossier imap, ...)
4.  une playlist (un message de plus quand un nouveau morceau commence, par exemple)
5.  que sais-je encore ?

##### L'affichage de flux

La lecture d'un flux est une chose, le présenter à une moule en est une autre, un soin tout particulier devra donc être apporté à cette partie du coincoin.

Afin d'improver efficacement la mouling expérience, un certain nombre de fritures est obligatoire pour acquérir entre une once et demie et un gallon de reconnaissance de la part des moules.

1.  Un pinnipède teletype pour l'affichage proprement dit des flux.
2.  Une mise en valeur (coloration, styles, ...) permettant l'identification certaine de chacun des éléments (login, ua, message, nhorloge, url...) dans le pinnipède.
3.  Des éléments actifs tels que les nhorloges ou les liens. L'action pourra être effectuée au survol par le curseur, au clic ou par tout autre événement géré par le c².
4.  Et bien sûr un palmipède editor permettant la saisie des messages qui seront postés sur les bouchots.

D'autres fritures ne sont pas indispensables mais apportent énormément à la notoriété du canard. Notons qu'une friture optionnelle peut être considérée comme indispensable par certaines moules, il conviendra donc de prendre en compte ce paramètre si l'on veut reigner en maître sur les statistiques user-agent des bouchots grâce à un canard extrêmement répandu.

1.  Le multi-tribune permettant de lire plusieurs flux simultanément (bien que la création d'un canard mono-tribune soit aujourd'hui considéré comme venant d'un autre temps), par exemple sous forme d'onglets comme le fait [koinkoin](http://tifauv.homeip.net/).
2.  Le multiview, longtemps l'apannage de wmCoinCoin, permet de voir plusieurs flux entremelés (l'ordre est chronologique sur l'ensemble des posts). Il pourra être mixé avec des onglets comme le fait [PyCoinCoin](http://pycoincoin.free.fr/dotclear/) depuis la version 0.9.0.
3.  Le bigornophone permet d'être prévenu quand un message répond à l'un des notre (la nhorloge est citée) ou lorsqu'une moule nous appelle en tapant _mon\_nom<_.

##### L'envoi de message

#### Gestion des événements

##### Menus

##### Raccourcis clavier

##### Événements souris

##### Événements contenus dans les posts

Le contenu d'un post peut être générateur d'événement, nous en avons déjà eu un aperçu avec le bigornophone qui détecte notre nom ainsi que les posts répondant (par le biais d'une nhorloge) aux notres. Nous allons donc présenter ici quelques événements pouvant être générés si un post répond à certains critères.

La chasse aux canards

L'apparition d'un canard à l'écran quand un post contient _coin ! coin !_, _\\\_o<_ ou l'une des variantes acceptées (un certain nombre de normes ont été émises sur de nombreux sujets concernant le moulage mais nous y reviendrons) est un plus appréciable et apprécié, surtout s'il est possible de flinguer le-dit canard en cliquant dessus (ce qui post automatiquement _pan ! pan !_ ou, de manière aléatoire comme le fait wmcoincoin, _clic-clic (fusil enrayé)_ ce qui a le don d'énerver le tireur et de lui attirer les moqueries des autres moules présentes).

##### Autres fritures indispensables et/ou inutiles

Voici en vrac quelques éléments qui peuvent apporter énormément à la reconnaissance d'un canard. Il faut toutefois préciser que cette reconnaissance supplémentaire n'a aucun lien direct ou indirect avec l'utilité réelle de la fonctions apportant cette reconnaissance.

Multi-plateforme

Un coincoin qui tourne nativement (c'est-à-dire sans nécessiter cygwin, wine ou tout autre élément de compatibilité) sous plusieurs OS sera forcément plus facilement accepté. Voici une liste non exhaustive des systèmes d'exploitation qui devraient être supportés de base. Certains, plus utilisés que ce soit par choix ou sous la contrainte sont **indiqués**.

*   UNIX (**Linux**, \*BSD, Aix, Solaris, ...)
*   Windows (9x, NT, 2000, **XP**, **Vista\[1\]**)
*   **MacOS X\[2\]**

Il est bien sûr inutile de préciser que ceci est un énorme avantage pour le canard qui en est doté puisque la population _admissible_ s'en trouve fortement augmentée, d'autant plus que beaucoup préfèrent utiliser le même logiciel dans tous les cas de figure, même s'ils sont en environnement hétérogène (maison, boulot, portable, ...).  
On pourra à cette fin utiliser un langage interprété qui soit stable sur chacune des plateformes citées (Java, Python et PERL sont quelques exemples de langages interprétés, la stabilité n'est pas prise en compte dans cette liste) ou un toolkit qui soit multi-plateforme (Qt, GTK, ... une fois encore, seul le critère multi-plateforme est pris en compte).

##### Plug-ins

Le bouchot
----------