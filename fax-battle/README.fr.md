# Faxanadu Battle 1.7

*[English version](README.md)*

Un jeu de combat bâti sur le jeu NES *Faxanadu* : choisissez un combattant,
choisissez une arène et affrontez un ami ou le CPU. Expérimental; l'équilibre est
encore en ajustement.

## Utilisation

Appliquez le patch `fax-battle-1.7.ips` ou `.bps` sur une ROM propre de la version USA.
Jouez dans un émulateur comme Mesen : le jeu a besoin de 8 Ko de mémoire de travail
supplémentaire, il ne fonctionne donc pas sur une cartouche originale.

Votre ROM est la bonne si l'une des deux sommes correspond :

| somme | valeur | vérification |
| --- | --- | --- |
| SHA-1 du fichier | `2e2b95db2be615cf588f0d758e0f7b1ccd81590a` | `sha1sum votre.nes` |
| SHA-1 du corps | `5b05c8859f356013d37f0545f5de5fa1693da5da` | `tail -c +17 votre.nes \| sha1sum` |

La somme du fichier couvre tout le `.nes`; celle du corps couvre le même fichier
sans son entête de 16 octets, et c'est elle qui identifie le jeu peu importe
l'entête de votre copie.

## Lancer une partie

Allumez, appuyez sur Start et le panneau de préparation du match s'ouvre : Haut et
Bas passent entre Mode, Joueur 1, Joueur 2 et Difficulté, Gauche et Droite changent
la valeur, et A passe aux combattants depuis n'importe quelle ligne. Un côté peut
être une personne ou un CPU, alors vous pouvez jouer en un contre un, affronter un
CPU, ou regarder deux CPU se battre. Le Joueur 2 commence comme un CPU avec une
personnalité au hasard, en Facile.

Ensuite chaque joueur choisit un combattant et appuie sur A pour être prêt (B
annule). L'arène se choisit en deux temps sous l'Arbre-Monde : Haut et Bas
choisissent une région et A l'ouvre, puis vous choisissez une de ses arènes et A
montre le vrai écran, A encore pour combattre et B pour revenir. Les régions
écrites en vert n'ont pas encore d'arène jouable ; on peut quand même les ouvrir
pour voir leurs salles, et Start montre toutes les salles d'une région. Select
revient au panneau de préparation.

Laissez l'écran titre tranquille un moment et le jeu joue une courte
démonstration ; A ou Start vous fait entrer.

Start met le combat en pause. En pause, Haut/Bas et Gauche/Droite choisissent une
nouvelle personnalité et une nouvelle difficulté de CPU pour la prochaine manche,
A relance la manche, Select quitte vers le panneau de préparation, Start reprend.

## Adversaires CPU

Un CPU joue avec l'une de cinq personnalités, et ce ne sont pas des niveaux de
difficulté : ce sont des adversaires différents.

| Personnalité | Sa façon de se battre |
| --- | --- |
| Brawler | colle à vous et frappe sans arrêt |
| Counter | attend, garde, et punit ce que vous ratez |
| Hunter | fonce sur la couronne et les objets |
| Trickster | recule pour appâter une attaque, puis revient aussitôt |
| Survivor | prend ce dont il a besoin, recule quand il est blessé, protège son avance |

Il y a aussi Random, qui tire une nouvelle personnalité à chaque manche. La
difficulté est Easy, Normal ou Hard, et elle se règle séparément. Easy est le
réglage de départ : il réfléchit plus lentement et retient à peu près la moitié de
ses attaques de près.

## Modes

- **Crown Scramble :** gardez la couronne pendant 30 secondes au total. Un coup
  fait tomber la couronne de celui qui la tient, et elle ne peut pas être reprise
  tout de suite. Celui qui l'a laissée tomber doit attendre deux secondes; l'autre
  peut la prendre aussitôt.
- **Duel :** les deux joueurs commencent à 99 PV. Mettez l'autre K.-O.

## Commandes

| Touche | Action |
| --- | --- |
| A | Sauter (relâchez tôt pour un petit saut) |
| B | Attaquer |
| Tenir B, relâcher | Attaque chargée : dégâts doublés, plus lente, perce une garde |
| Haut + B | Attaque montante : soulève un combattant au sol et peut contrer un sauteur |
| B en l'air | Attaque aérienne |
| Bas + B | Coup spécial, utilise une jauge de puissance pleine |
| Bas en tombant | Tomber plus vite |
| Tenir Bas au sol | Se garder contre une attaque de face (coûte de la puissance) |
| Haut / Bas à une échelle | Grimper (Dartmoor Hall) |
| Start | Pause |
| Select | Retour au panneau de préparation |

Les coups que vous donnez et ceux que vous recevez remplissent votre jauge de
puissance.

## Le haut de l'écran

Chaque joueur a une barre sur la première ligne : la vie en vert dans un Duel, le
temps de couronne en or (jusqu'à 30 secondes) en Crown Scramble. Sous
le nom, les blocs cyan après `S` sont la jauge de puissance ; elle clignote en
blanc quand elle est pleine. Après la jauge, `DEF` s'affiche pendant que vous vous
gardez et `FLY` tant que dure le saut aérien supplémentaire.

La troisième ligne montre les commandes pendant les premières secondes d'une
manche, puis indique comment mettre en pause ; l'écran de pause liste toutes les
commandes. Les événements comme une couronne volée ou l'arrivée du boss
apparaissent sur cette ligne au moment où ils se produisent.

## Combattants

Six au départ, et ils se jouent différemment : vitesse, saut, portée, dégâts et
timing sont propres à chacun.

| Combattant | En une ligne | Coup spécial |
| --- | --- | --- |
| Hero | équilibré, récupère vite | Blade Beam, un projectile rapide |
| Sword Dwarf | rapide à pied, lent à frapper | Shoulder Rush, une charge vers l'avant |
| Skeleton Knight | la plus longue portée, les mains les plus lentes | Skewer, un long estoc |
| Wolfman | l'attaque la plus rapide, les dégâts les plus faibles | Pounce, un bond vers l'avant |
| Giant Strider | frappe le plus fort, rate le plus mal | Ground Slam, frappe tout autour de là où il atterrit |
| Grimlock | le marcheur le plus rapide, se bat à distance | Retreat Shot, recule et tire |

Il y a aussi un septième combattant secret. À vous de le trouver.

**[Guide complet des combattants](FIGHTERS.fr.md)** — les chiffres de chacun, ce
que fait vraiment son coup spécial, et comment marchent les coups communs.

## Objets

Une jarre cassable apparaît au sol dix secondes après le début du combat, et une
autre suit un moment après que chacune a été ramassée ou a disparu. N'importe
lequel des deux combattants peut la casser, au corps à corps ou avec un
projectile, et n'importe lequel peut ramasser ce qui en sort.

Les trois objets vous soignent, remplissent votre jauge de pouvoir, ou vous
donnent un saut aérien supplémentaire pendant huit secondes. Un objet laissé au
sol disparaît tout seul.

De temps en temps un oiseau traverse l'arène et laisse tomber du pain, avec un
cri pour chaque miche. Une miche sur quatre est un livre : ramassez-le et un
monstre de la région se bat à vos côtés pendant quinze secondes. Il encaisse
quatre coups et frappe à 8.

## Visiteurs

Trois personnages du jeu s'invitent dans un combat.

- **Le Hornet** (Courtyard, High Bridge, Mist Clearing, Trunk Hollow) : un objet
  laissé au sol cinq secondes, ou une miche quatre secondes, se fait voler. Il
  arrive en volant, l'attrape et repart. Touchez-le et il lâche ce qu'il porte.
- **Le Guru** (Ruins, Watchtower, Zenith Loop, Dartmoor Hall, Branch Link) : dix
  secondes après le début de la manche il apparaît à sa place et y reste
  vingt-cinq secondes. Restez immobile à côté de lui et il vous soigne, 4 PV
  chaque demi-seconde. Touchez un combattant qu'il est en train de soigner et il
  disparaît dans une explosion; il revient vingt secondes plus tard.
- **Bihoruda** (toutes les arènes) : vingt secondes après le début, puis toutes les
  trente secondes, il fond sur celui qui mène (le plus de PV en Duel, le porteur de
  la couronne ou le meilleur score en Crown Scramble), l'emporte sans défense
  pendant deux secondes, le lâche quelque part au-dessus du sol et repart très
  vite. Un combattant tenu en l'air peut encore être touché. En Crown Scramble,
  la prise fait tomber la couronne à l'endroit où il se tenait.
- **Sugata et Nash** (par le livre) : le monstre de la région de l'arène, Sugata à
  Eolis et dans la brume, Nash plus loin. Il marche vers votre adversaire, frappe
  de près, et repart après quinze secondes. Les deux combattants peuvent le
  toucher.

## Mort subite

Si une partie s'éternise, un boss arrive après 60 secondes (avec un avertissement à
55) et lance des boules de feu qu'on ne peut pas bloquer. À 135 secondes, une partie
non terminée prend fin : en Duel, le joueur qui a subi le moins de dégâts gagne; en
Crown Scramble, celui qui a le plus de temps avec la couronne. Une égalité s'affiche
comme un match nul.

Un K.-O., ou la trentième seconde de couronne, se termine par l'explosion et le
son de mort du jeu avant l'affichage des résultats.

## Arènes

Neuf arènes : Courtyard, Ruins, High Bridge et Watchtower (Eolis), Mist Clearing
(Mist), Trunk Hollow (Trunk), Zenith Loop, Dartmoor Hall et Branch Link. On peut
sauter sur les plateformes par en dessous, grimper aux échelles de Dartmoor Hall
(le CPU y grimpe aussi), et Zenith Loop est en boucle — sortez d'un côté et
revenez de l'autre. Passer à une autre région prend environ deux secondes de
chargement.

Chaque arène a son truc à elle :

| Arène | Truc |
| --- | --- |
| Courtyard | le puits : restez au sol tout à gauche pour regagner 1 PV chaque demi-seconde |
| Ruins | les deux corniches s'effritent après une seconde debout dessus, et reviennent trois secondes plus tard |
| High Bridge | le milieu du pont cède après une seconde et demie |
| Watchtower | le nid : l'oiseau au pain passe deux fois plus souvent |
| Mist Clearing | la brume tombe deux secondes à la fois |
| Trunk Hollow | des rafales poussent celui qui est en l'air, dans un sens puis dans l'autre |
| Zenith Loop | en boucle |
| Dartmoor Hall | des échelles |
| Branch Link | deux salles reliées par une échelle |

## Résultats

Après une partie, un panneau montre le gagnant (ou un match nul), le nom des deux
combattants et leur temps de couronne ou leurs PV, le score entre les deux joueurs
et qui a gagné les dernières parties. Une victoire peut mériter sa propre ligne,
par exemple une remontée. De là, vous pouvez rejouer, changer d'arène ou revenir à
la préparation du match. La musique de victoire tourne en boucle jusqu'à ce que
vous partiez.

## Versions

- **1.7** : la vie, la couronne et la puissance en barres de couleur, les arènes choisies par région sous l'Arbre-Monde avec une image de chacune, une courte ouverture avant chaque manche, un score et les derniers gagnants sur le panneau de résultats, une démonstration sur l'écran titre, des menus et des indications plus nets.
- **1.6** : un livre qui invoque un monstre, la couronne tombe quand Bihoruda saisit son porteur et celui qui l'a perdue attend deux secondes, les visiteurs dans leurs propres couleurs, le rayon du Hero est le sort Thunder du jeu, les corniches de Zenith Loop suivent la roche.
- **1.5** : panneau de préparation du match, menu de pause, un truc dans chaque arène, les échelles de Dartmoor, trois visiteurs, explosion de K.-O., coups plus nerveux.
- **1.1** : jouer contre le CPU, présentations des combattants, plus d'arènes, un écran d'objets et de résultats.
- **1.0** : première version publique.
