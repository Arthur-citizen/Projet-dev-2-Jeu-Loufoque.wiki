# Cahier des charges
## Jeu de plateau numérique
### I.	Présentation du client.
	
Professeur Farfelu est un scientifique passionné par la conception de jeux de plateau hors-normes, si bien qu’il se qualifie d’architecte dans ce genre. En effet, il cherche à ce que ses créations sortent totalement des sentiers battus et surprennent ceux qui auront l’occasion de jouer avec par le biais de surprises, de règles surprenantes etc. Il est passionné par l’imprévu et le boost d’adrénaline qui en résulte car il estime que ce qui devrait faire la magie d’un jeu de plateau n’est non pas l’aboutissement d’une partie mais les différents éléments qui interviennent lors du jeu.

### II.	Présentation du projet

Le projet sera un jeu de plateau (généré de façon aléatoire) développé sur ordinateur qui se distinguera par le fait de posséder des règles dénuées de sens, qui sont modifiées en permanence non seulement par la façon dont le joueur joue mais aussi comment le jeu avance. Ce dernier présentera également des obstacles surprenant ayant pour principal objectif de déstabiliser le joueur.

Le jeu se jouant en mode solo, le principal adversaire du joueur serait donc une entité dotée d’une intelligence artificielle (dans l'univers du jeu) dont le rôle sera d’opposer le joueur à divers challenges, difficultés, etc. Le but ultime du jeu étant la victoire, celle-ci ne s’obtiendra pas simplement en atteignant une case finale. L’entité pourrait par exemple estimer qu’une victoire s’octroie au joueur s’il est en mesure de perdre 5 fois d’affilée.

Le rendu final du jeu sera fait par le biais d’une interface graphique relativement simple, aussi bien pour minimiser l’usage de ressources mais aussi pour une question d’ergonomie et de facilité de prise en main. Il est cependant explicitement demandé que la disposition de certains éléments de cette interface puissent changer de place lors d’une partie, ce notamment afin de dérouter le joueur.

### III. Objectif du client

La raison pour laquelle Professeur Farfelu souhaite que le développement d’un jeu de ce genre soit développé est purement motivée par un esprit de charité. En effet, il a émis la demande de conception de ce projet simplement car il estime que la vie de tous les jours manque parfois de désordre et est souvent trop dictée par des normes, conventions et règles. Il souhaite donc que les utilisateurs de ce jeu puissent bénéficier d’une porte sortie du quotidien afin de toucher à l’extraordinaire. Il insiste sur le fait que le jeu doit surprendre le joueur mais attention, il faut que cette surprise reste agréable pour ce dernier et surtout que le jeu ne finisse pas par être une épine dans le pied.

Professeur Farfelu souhaite également que ce jeu soit facile à prendre en main et facile à comprendre afin qu’il soit accessible facilement pour le plus de personnes possibles.

### IV. Intervenants

Les intervenants dans le développement du projet sont les suivants :

**• Professeur Farfelu :** S’agissant du client, il s’occupera de formuler sa demande et éclaircir les points potentiels qui pourraient porter à confusion à l’équipe de développement. Il sera aussi celui qui valider le produit final si ce dernier s’avère satisfaisant pour répondre à la demande initiale.

**• Les étudiants de l’EPHEC :** Développeurs principaux du projet, il s’occuperont d’effectuer les différentes étapes nécessaires à une conception fructueuse d’un projet, allant de cerner la demande du client, de la conception du code et de son écriture, jusqu’à la publication du produit final.

### V. Cible / utilisateurs

Le projet est destiné à un public commun. Effectivement, le jeu se voudra être simple à prendre en main et à comprendre, ce afin que n’importe qui puisse en profiter. Il devra être jouable sur un ordinateur de bureau classique, le système d’exploitation Windows étant étant le plus commun.

Il est à préciser que puisque le jeu doit être facile d’accès, il sera relativement léger graphiquement et logiquement afin de tourner sur la quasi totalité des ordinateurs de bureau et hors-ligne.

### VI. Demandes fonctionnelles

Le jeu sera doté de certaines fonctionnalités, certaines servant avant tout à le rendre surprenant et fidèle à sa philosophie, tandis que d’autres seront présentes afin de faciliter l’utilisation du jeu, sa maintenance voire son éventuelle amélioration.

**Fonctionnalités du jeu lui-même :**

• Un menu : Le menu permet au joueur de démarrer une nouvelle partie où de continuer celle précédemment commencer (si elle existe).

• Un plateau aléatoire : Chaque partie génèrera un nouveau plateau de jeu sur lequel le joueur évoluera, le plateau sera une suite de case suivant le principe d'un 'jeu de loi', ce afin de garantir que le joueur évolue constamment dans un environnement non familier afin de le surprendre plus efficacement. La case de départ est verte et celle de fin est rouge. 

• Des cases évènement : Des cases qui modifieront le plateau en changeant la forme de celui-ci. Ces cases sont bleu pour les défis insensés donné de manière aléatoire, orange pour les mini-jeux, mauve pour la modification du plateau de jeu et grise pour les cases neutres.

• Défis absurdes : Le joueur devra, pour progresser, répondre à des défis absurdes, allant de questions absurdes à des actions insensées. Les défis seront donnée par l'adversaire (le programme), lorsque le joueur atterrit sur des cases précises.

• Des cases mini-jeux : Des cases qui déclenche une mini-jeu qui doit être réussi par le joueur pour ne pas retourner en arrière.

• Intelligence artificielle insensée : Cette intelligence artificielle* servira avant tout de principal adversaire au joueur. Elle lui posera régulièrement des difficultés par le biais de défis qu’elle imposera au joueur pour progresser et ne manquera pas de faire preuve de sarcasme et d’inventivité pour le surprendre. C’est elle qui sera l’esprit du jeu, si ce n’est le jeu lui-même. C’est elle qui se maîtrise le tout. Bien entendu, c'est un programme avec des interactions programmées à l'avance par les développeurs mais pour l'immersion du joueur elle est décrite comme une IA toute puissante.

*Note concernant l'intelligence artificielle : Il ne s'agit pas d'une IA à proprement parler, soit celle-ci n'est pas pourvue d'une quelconque forme d'intelligence et n'est donc pas en mesure d'apprendre. Il s'agit principalement d'un algorithme au comportement pré-défini.

**Fonctionnalités techniques :**

• Système de sauvegarde: Le jeu bénéficiera d’un système de sauvegarde offrant au joueur la possibilité de nommer ses sauvegardes afin de faciliter la gestion de ces dernières.

• Musique, effets sonores et ambiance : Le jeu utilisera différents effets sonores et musiques afin de favoriser l'immersion.


**Mini-jeux :**

• Le concours de phrases à l’envers : Le joueur se voit donner un phrase et doit la réécrire à l’envers dans un temps imparti.

• La danse des doigts invisibles : Une combinaison de touche apparait à l’écran et le joueur doit la reproduire.

• Le jeu des énigmes illogiques : Le joueur reçoit une énigme loufoque et doit y répondre, il n’y a pas de réponse correcte c’est l’IA qui choisit de manière aléatoire.

• La case "musique des fous" : Le joueur écoute un son étrange et doit inventer un titre artistique pour ce « chef d’œuvre ». L’IA décide ensuite de manière aléatoire si la réponse est valide.

### VII. Contraintes

Le projet est confronté à certaines contraintes techniques, qui sont les suivantes :

• Langage et technologies : Le jeu sera majoritairement développé dans le langage de programmation Python et devra finalement être disponible sous forme de fichier exécutable Windows ;

• Pas de connexion internet : Le jeu doit être utilisable dans son entièreté hors-ligne ;

• Performance basse : Le fichier exécutable devra être en mesure d’opérer sur des machines aux performances plus basses que la moyenne, donc sans exiger des ressources graphiques et logiques trop importantes. Le code source devra donc être développé dans un esprit d’optimisation et de légèreté ;

• Contrôleurs / périphériques de contrôle : Le jeu utilisera les commandes classiques d’un clavier et d’une souris d’un ordinateur commun. 

### VIII. Enveloppe budgétaire 

Le client et le prestataire se mettent d’accord sur un budget de 7000€. Il y aurait 4000€ pour le développement, 1000€ pour les graphismes, 500€ pour les sons et bruitages, 1500€ pour les tests.

### IX. Organisation

Le premier retour vers le client aura lieu lors de la présentation du MVP (produit minimum viable) puis selon les avis émis par le client. La suite du développement adressera les modifications nécessaires. Les retours suivants auront lieu lors des tests et enfin la validation.

* Semaine 1 : Cahier des charges.
* Semaine 2 : Diagramme de classe ULM
* Semaine 3 : Minimal viable product
* Semaine 4 : Spec
* Semaine 5 & 6: Développement avancé  
* Semaine 7 : Test
* Semaine 8 : Validation

### X. Minimal Viable Product

Comme MVP, le joueur sera initialement placé sur une case verte au début d'une carte générée aléatoirement avec un nombre de case défini dans le code. La carte aura le format d'une matrice et les cases ne pourront pas se coller si elles ne se suivent pas dans l'ordre du chemin emprunté par le joueur. Par exemple la case 9 pourra toucher les cases 8 et 10 mais pas les autres cases du plateau.

Le joueur pourra lancer un dé et cela le fera avancer, il pourra alors tomber sur une des 4 types de cases :

* Neutre : Il ne se passe rien.
* Mini-Jeu : Un mini-jeu sera lancé et le joueur devra le réussir pour ne pas retourner en arrière. Ce mini-jeu apparaitra dans le terminal.
* Défi : Le joueur peut, de manière aléatoire, recevoir un défi farfelu à réaliser.
* Changement: Le plateau change de forme mais le joueur reste sur la case. S'il était sur la 10 case, il y restera même après modification du plateau.
* La case de fin: Une case rouge, que le joueur ne pourra pas dépasser. 

La victoire sera gérée quand le joueur tombe sur la case d'arrivée.