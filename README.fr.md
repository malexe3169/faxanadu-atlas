# Patchs Faxanadu

*[English version](README.md)*

Des patchs pour le jeu NES *Faxanadu*. Chaque dossier contient une version : ses
fichiers de patch et un README qui explique ce qu'elle fait et comment l'utiliser.
Un dossier est plutôt un guide : quels hacks de FaxEdit fonctionnent ensemble.

| Dossier | Version | Ce que c'est | Pour |
|---|---|---|---|
| [french-dialogue](french-dialogue) | 0.1 | Atlas — Dialogues français : français de France et québécois parlé / joual, adaptés du travail de traduction existant. Jouabilité originale conservée; saisie du nom en caractères latins compatibles au Japon. Expérimental. | USA, USA Rev 1, Europe, Japon |
| [qol-edition](qol-edition) | 1.3 | Le jeu original, plus agréable : transitions plus rapides, barre de vie ennemie, protection de l’onguent corrigée, menu d’options, sauvegardes sur batterie, clés et pioche automatiques. | USA |
| [speedrunner-training](speedrunner-training) | 5.1 | Le jeu original avec des outils d'entraînement au speedrun dans le menu de pause : chronomètre, splits, téléportation, points de départ et affichages à l'écran. Avec les réglages par défaut, il se joue exactement comme l'original. | USA, USA Rev 1, Europe |
| [faxoptions-showcase-9.2](faxoptions-showcase-9.2) | 9.2-1 | FaxOptions Showcase 9.2 (Crown Jewels) : les hacks généraux de FaxEdit 9.2 dans une seule ROM, avec un panneau dans le menu de pause qui les active et change leurs réglages pendant la partie. | USA, USA Rev 1, Europe |
| [faxoptions-debug-9.2](faxoptions-debug-9.2) | 9.2-1 | FaxOptions Debug 9.2 : Crown Jewels plus un exécuteur de scripts, pour lancer les commandes de script du jeu depuis le menu de pause. Pour les tests, pas pour jouer. | USA, USA Rev 1, Europe |
| [faxedit-hack-compatibility-9.2](faxedit-hack-compatibility-9.2) | 9.2-6 | Quels hacks généraux de FaxEdit 9.2 fonctionnent ensemble, plus les hacks pas encore dans FaxEdit, marqués : chaque paire bâtie dans les deux ordres, les paires qui ne marchent pas et pourquoi. | FaxEdit 9.2 |
| [movie-maker](movie-maker) | 2.1.1 | Atlas Movie Maker 2 : une seule image, glissez les acteurs et tracez leurs trajets, Jouer démarre le jeu dans la page avec le son, des modèles, des légendes dans la police du jeu, de l'art depuis vos images, annuler. Votre ROM reste dans votre navigateur ; vous recevez un IPS. La page 1.7 reste à movie-maker/classic. | USA, et les mods bâtis dessus |
| [custom-build](custom-build) | 9.2-4 | Demandez un patch avec les hacks de FaxEdit de votre choix : une page qui les vérifie, un formulaire de demande, et des patches IPS et BPS bâtis pour vous, simple ou avec le menu FaxOptions. | USA, USA Rev 1, Europe |
| [fax-battle](fax-battle) | 1.7 | Faxanadu Battle : un jeu de combat bâti sur Faxanadu — affrontez un ami ou le CPU — avec les modes Crown Scramble et Duel, sept combattants et neuf arènes. Expérimental. | USA |
| [titan](titan) | 1.0.1 | Faxanadu Titan : une seule vie. La mort relance le jeu et il n'y a pas de retour, pas de mot de passe ; les ennemis frappent plus fort et tiennent plus longtemps, et la pause n'allonge plus les compteurs d'objets. Deux patchs aux mêmes règles : l'original intact (Vanilla) ou la QoL Edition 1.3 (QoL). | USA |
| [hollow-tree](hollow-tree) | v53 | Faxanadu : Hollow Tree, une refonte à la Dark Souls : âmes et taches de sang, gourous en feux de camp, Estus, huit statistiques, endurance, parade et pas de recul, des monstres qui montrent leurs attaques, des classes, 21 nouveaux objets et une nouvelle trame sonore. Préversion, en cours. | USA |

## Comment appliquer un patch

1. Partez d'une ROM propre et non modifiée de la bonne version, et gardez-en une copie.
2. Choisissez le patch de votre version, `.ips` ou `.bps`. Un patch BPS vérifie
   d'abord que vous avez choisi le bon fichier; un patch IPS, non.
3. Appliquez-le avec un outil de patch, par exemple [Floating IPS](https://github.com/Alcaro/Flips)
   ou [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) dans votre navigateur.
4. Enregistrez le résultat dans un nouveau fichier.

### Quelle ROM il vous faut

Une ROM est la bonne si l'une des deux sommes correspond. La somme du fichier
couvre tout le `.nes`; la somme du corps couvre le même fichier sans son entête
de 16 octets, et c'est elle qui identifie le jeu peu importe l'entête de votre
copie.

| version | SHA-1 du fichier | SHA-1 du corps |
| --- | --- | --- |
| USA | `2e2b95db2be615cf588f0d758e0f7b1ccd81590a` | `5b05c8859f356013d37f0545f5de5fa1693da5da` |
| USA Rev 1 | `bfb085472127eecbe5d89cd8f35bfdda2b4153be` | `d0c6af83c44f2dc90bcb0792a69c93f8d167f988` |
| Europe | `9c178d2247045f0569bb7a86ddd2600a55d25f12` | `0711bc8d0bf42a0829391c2320393a0d3df2dd1f` |
| Japon | `2f3788f36bddd61c64c554ea64f3eda1ed373e65` | `6501f61fd717ae603c2265d0df074ac2a4dcb8c7` |

Vérifiez la somme du fichier avec `sha1sum votre.nes`, et celle du corps avec
`tail -c +17 votre.nes | sha1sum`. Atlas — Dialogues français prend en charge
le Japon; chaque autre build indique ses propres bases compatibles.

La QoL Edition, SpeedRunner Training et les versions FaxOptions gardent leurs
réglages ou leurs sauvegardes en mémoire sur batterie : utilisez un émulateur qui
conserve les sauvegardes sur batterie. Faxanadu Battle a besoin de 8 Ko de mémoire
de travail supplémentaire : il se joue sur émulateur, pas sur une cartouche originale.

## Crédits

Les versions FaxOptions sont construites avec les hacks généraux de la chaîne
d'outils [FaxEdit](https://github.com/kaimitai/faxedit) de Kai E. Frøland, et les
sauvegardes sur batterie et la correction de l'onguent de la QoL Edition en utilisent deux. L'essentiel de ce que
nous savons du code du jeu vient du [désassemblage de Faxanadu](https://github.com/chipx86/faxanadu)
de chipx86; toutes les autres personnes sont remerciées plus bas.

## Remerciements

Merci à toutes les personnes dont le travail nous a aidés à comprendre le jeu :

- chipx86, pour le [désassemblage de Faxanadu](https://github.com/chipx86/faxanadu) et
  [faxanatools](https://github.com/chipx86/faxanatools)
- Invariel, pour le [speedrun assisté par outils](https://tasvideos.org/5338S) publié sur TASVideos
- TASVideos, pour sa [page de ressources Faxanadu](https://tasvideos.org/GameResources/NES/Faxanadu),
  un [fichier d'affichage des ennemis](https://tasvideos.org/UserFiles/Info/35925051135496342) et le
  [générateur de mots de passe](https://web.archive.org/web/20210301103116/http://tasvideos.org/PasswordGenerators.html)
- Aeon Genesis, pour le [chapitre sur Faxanadu](https://web.archive.org/web/20080305153943/http://agtp.romhack.net/docs/tnrb/1-03.html)
  de The New Romhacker's Bible
- le [guide des sauvegardes d'état RockNES](https://web.archive.org/web/20190113213948/https://gamefaqs.gamespot.com/nes/587273-faxanadu/faqs/30344) sur GameFAQs
- la page [Faxanadu additional resources](https://kb.speeddemosarchive.com/index.php?title=Faxanadu/Additional_Resources)
  de Speed Demos Archive
- le [vidage de données de Faxanadu](https://web.archive.org/web/20160506024847/http://www.the-interweb.com/bdump/faxanadu/faxdump.rar)
  de 2005 publié sur the-interweb.com
- ElectronsAndCode ([FaxanaduPW](https://github.com/ElectronsAndCode/FaxanaduPW)),
  sleepy9090 ([FaxanaduShopPriceEditor](https://github.com/sleepy9090/FaxanaduShopPriceEditor)),
  rgeraldporter ([faxanadu-patcher](https://github.com/rgeraldporter/faxanadu-patcher)) et
  mstan ([FaxanaduRecomp](https://github.com/mstan/FaxanaduRecomp))

Faxanadu est une marque de commerce de ses détenteurs de droits respectifs. Ces
patchs sont des créations de fans non officielles, sans affiliation avec eux ni
approbation de leur part.
