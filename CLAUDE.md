# GW2RP Overlay

L'application bureau du hub [GW2RP Nexus](https://www.gw2rp.eu) : des éléments
posés par-dessus Guild Wars 2, nourris de la position du personnage joué.
Tauri 2 (Rust) + React 19 + Tailwind v4. Windows seulement, comme le jeu.

Le hub vit dans le dépôt `nexus` ; ses règles de conception s'appliquent ici
telles quelles, et ce fichier n'en redit que ce que l'overlay change.

## Ce qui ne se discute pas

- **Les jetons font foi.** `src/styles/tokens.css` est **le même fichier** que
  celui du hub, copié tel quel : une sortie du design system, jamais éditée à la
  main. Aucune couleur, taille ou espacement en dur ; les styles de texte sont
  ceux des jetons (`.meta`, `.caption`, `.eyebrow`…), pas un `text-[Npx]`.
- **Le trait plutôt que l'ombre**, angles vifs, aucun dégradé. Un élément
  d'overlay est un panneau opaque `bg-surface` bordé de `rule` : par-dessus un
  jeu, un fond translucide rend le texte illisible dès que la scène s'éclaire.
- **Les capitales s'écrivent dans le contenu** (`toLocaleUpperCase("fr-FR")`),
  jamais avec `text-transform`.
- **Rien d'inventé.** Un état sans donnée porte son titre et rien d'autre :
  « Jeu non détecté », « Relevé… », « Aucun lieu à proximité ». Une distance
  se calcule depuis les coordonnées réelles et s'arrondit à la centaine
  d'unités : la position du lien n'est pas plus précise.
- **L'interface est en français**, code, commentaires et journaux compris. Les
  noms de champs qui viennent du jeu ou de l'API du hub gardent le leur.

## Les fenêtres

**Chaque élément est une fenêtre**, déclarée dans `src-tauri/tauri.conf.json`
sous l'étiquette `overlay-<id>`, cachée au départ : transparente, sans bordure,
toujours au-dessus, absente de la barre des tâches, sans ombre. Toutes chargent
la même page ; l'ancre de leur adresse (`index.html#/meteo`) dit laquelle elles
sont, et `ELEMENTS` (`src/lib/overlays.ts`) est la seule table qui relie l'ancre,
l'étiquette et le titre. Pas de routeur : une fenêtre ne navigue jamais.

**Rust montre, cache et décide** (`src-tauri/src/overlays.rs`). Le front invoque
`montrer_overlay` / `cacher_overlay` et écoute ; il ne crée pas de fenêtre et ne
touche pas à ce qu'elle laisse passer.

**Ce qu'une fenêtre fait du curseur est tenu par Rust**, en trois régimes,
dans cet ordre. **L'édition** concerne toutes les fenêtres : chacune prend le
curseur, se glisse par sa barre (`data-tauri-drag-region`), se redimensionne
par son bord, se déplace aux flèches — d'un pas de dix pixels, d'un pixel avec
`Maj` — et se ferme par sa croix. Le mode (`Edition`) se bascule au raccourci
global `Ctrl+Maj+O` qui tombe pendant que le jeu a le clavier, et une fenêtre
encore cachée doit le connaître quand elle s'ouvre. **Le cadenas** est propre à
chaque élément (`Verrous`). Fermé, l'élément est une image : le curseur le
traverse (`set_ignore_cursor_events`) et un clic dessus atteint le jeu, sinon un
panneau posé sur l'écran volerait au jeu chaque clic dans sa zone — sauf sur
son **bouton de cadenas**, le seul chemin du retour. Une fenêtre qui ignore le
curseur ne le voit plus jamais, donc c'est Rust qui suit la position du curseur
(`suivre_les_cadenas`) et ne lui rend la souris que le temps qu'il survole la
zone que le bouton a déclarée (`BoutonVerrou`, en pixels CSS, ramenés à l'écran
par `outer_position` et le facteur d'échelle). Ouvert, l'élément prend le
curseur : on y choisit un lieu, on y tape une recherche. La météo et le
personnage **naissent fermés** (`VERROUILLEES_AU_DEPART`), sans zone : rien à y
cliquer ; « À proximité » et « Aujourd'hui » naissent ouverts. **Sans cadenas
déclaré**, la fenêtre prend le curseur : c'est la fiche. Le régime s'applique **avant** de montrer
une fenêtre : une fenêtre qui apparaîtrait un instant en prenant le curseur
volerait le clic qui vient de l'ouvrir.

**La fiche d'un lieu est une fenêtre à part** (`overlay-fiche`, `#/fiche`),
pas un élément : elle n'est pas dans `ELEMENTS`, ne se coche pas depuis la
principale et ne se rouvre pas au démarrage. Un lieu de « À proximité » la
demande à Rust (`ouvrir_fiche`), qui la pose **au milieu de l'écran du jeu** —
celui de « À proximité », à défaut l'écran principal (`ecran_du_jeu`) — si
elle n'était pas déjà visible, la montre, et lui émet le slug (`fiche`) ; la
fiche le relit au montage (`fiche_courante`), parce qu'elle a pu naître après
l'émis. Un seul lieu à la fois : en choisir un autre remplace le contenu, et la
fenêtre ouverte ne bouge pas. Elle **ne range pas son cadre** : une fenêtre de
lecture se rouvre au milieu, à sa taille par défaut, pas là où on l'avait
laissée. Elle a ses onglets — fiche, plans, scènes — et rien de plus :
modifier, s'inscrire, signaler restent sur le hub, ouvert dans le navigateur
(`ouvrirSurLeHub`, greffon `opener`, `http(s)` seulement). Personnages, groupes,
scènes et rumeurs s'ouvrent de même : l'overlay ne montre en fenêtre que la
fiche d'un lieu.

**L'opacité se règle sur le fond, jamais sur le texte.** Le curseur de la
fenêtre principale (`opacite`, en pourcent, borné à la lecture) change l'alpha
du fond et du bord du panneau (`.panneau-overlay`) ; le texte reste entier, sans
quoi il deviendrait illisible dès que la scène s'éclaire. En édition, le panneau
redevient plein : on le saisit par son cadre, et un cadre à demi effacé se
cherche. **La fiche ne suit pas ce réglage** : les éléments restent posés sur
le jeu et doivent le laisser voir, la fiche s'ouvre pour être lue et se
referme ; ouverte, son fond est toujours plein.

Un élément **reprend sa place** au démarrage : son cadre s'écrit dans les
réglages à chaque déplacement (`ecrireCadre`), en pixels physiques d'écran, et
`useCadrePersistant` le relit au montage — la fiche, elle, n'en a pas, elle se
rouvre au milieu. Les éléments laissés ouverts se
rouvrent depuis la fenêtre principale une fois la session confirmée — ceux que
cette version connaît seulement : un réglage écrit par une version d'avant peut
nommer une fenêtre qui n'existe plus.

**Fermer la fenêtre principale la range**, elle ne quitte pas : l'application
continue derrière son icône de zone de notification (`plateau.rs`), et les
éléments restent à l'écran. Quitter est un choix du plateau.

Le jeu doit être en **fenêtré plein écran**, pas en plein écran exclusif : en
exclusif, rien ne se dessine par-dessus, et ce n'est pas un défaut de
l'application.

## Le lien Mumble

Guild Wars 2 publie un bloc de mémoire partagée nommé `MumbleLink` — le
protocole du logiciel de voix Mumble, complété d'un contexte propre au jeu. On
le lit ; on n'injecte rien dans le jeu et on ne lit pas sa mémoire à lui.
**Un seul lecteur**, côté Rust (`src-tauri/src/mumble.rs`), lit le bloc quatre
fois par seconde et l'émet à toutes les fenêtres sur l'évènement `mumble` :
chaque fenêtre qui lirait de son côté ferait autant de copies du bloc.

La disposition du bloc est documentée en tête de `mumble.rs` et **ne se
réordonne pas** : le jeu écrit à ces décalages-là. Trois garde-fous : un bloc
plus court que `TAILLE` ne se lit pas (relu en zéros, il donnerait une position
crédible et fausse) ; un bloc dont le nom n'est pas « Guild Wars 2 » ne se lit
pas (un autre jeu parlant Mumble remplirait les mêmes champs d'un autre sens) ;
une identité JSON illisible n'invalide pas la position (le jeu l'écrit parfois à
moitié pendant un changement de carte).

**`tick` dit si le jeu tourne** : le compteur d'images avance à chaque image,
donc un compteur immobile entre deux lectures veut dire que rien n'écrit plus le
bloc — jeu fermé, ou figé sur un chargement. `actif` porte ce jugement, et tout
l'écran le suit (« Jeu non détecté »).

Le bloc se **crée** s'il n'existe pas encore (`CreateFileMappingW`) : c'est la
façon convenue de le lire avant que le jeu ne soit lancé, et le jeu, en
démarrant, ouvre celui qui existe.

Hors Windows, le lecteur rend `None` : l'application se développe sans lien, et
l'écran le dit.

## Du repère du jeu à celui du hub

Le hub range ses lieux en **pixels de continent** — ceux du continent 1 (la
Tyrie), à l'échelle de `continent_dims` : 81 920 × 114 688, portée par le zoom
7. Le lien donne la position du personnage (`playerX` / `playerY`) **dans ce
même repère** : c'est celui de la carte du jeu, et le jeu l'y projette
lui-même. `positionContinent` dans `src/lib/carte.ts` la lit telle quelle,
arrondie au pixel. **Ne pas la reprojeter** par `map_rect` / `continent_rect` :
la règle de trois s'applique aux pouces du jeu, pas à des pixels déjà
projetés, et rendait un point crédible et faux — dans la bonne carte, à
quelques cellules de là, parfois hors de son rectangle. Mesuré au Marais de
Lumillule : « plaine, hors région » là où le personnage nageait en mer, sous
l'orage que la carte du hub montrait au même endroit.

Ce n'est **pas** `fAvatarPosition` non plus, qui est en mètres dans un repère à
trois axes dont le deuxième est la hauteur : elle, il faudrait la projeter, et
le lien donne déjà le résultat.

La description d'une carte se range dans les réglages (`cartes`) : une carte ne
change pas de rectangle, et l'API n'a pas à être rappelée à chaque lancement
pour la même Kryte. Un personnage sur un autre continent — les Brumes — est
« Hors de Tyrie » : le hub n'a rien à en dire.

**Une distance s'affiche en unités du jeu**, celles des portées de compétence :
`unitesParPixel` se lit sur la carte courante (`map_rect` / `continent_rect`,
vingt-quatre partout dans le jeu de base) plutôt que de s'écrire, et le résultat
s'arrondit à la centaine.

## Les lectures du hub

**La session est un jeton, pas un cookie.** Les requêtes passent par
`@tauri-apps/plugin-http`, exécutées côté Rust : pas de CORS, et pas de cookie
de vue web à espérer. Le hub porte le greffon `bearer` de Better Auth : à la
connexion, il rend le jeton dans l'en-tête `set-auth-token`, l'application le
range dans les réglages et le représente en `Authorization: Bearer` à chaque
appel (`src/lib/nexus.ts`). Une réponse 401 à la relecture de session efface le
jeton.

Les adresses de hub acceptées (`URLS_HUB_AUTORISEES`) et la capacité `http` de
`src-tauri/capabilities/default.json` **doivent dire la même chose** : une
adresse acceptée ici et refusée là échouerait à la première requête sans dire
pourquoi. L'adresse rangée se revalide à chaque lecture — un fichier de réglages
édité à la main ne pointe pas l'application ailleurs.

**Une lecture ne part que fenêtre visible et jeu détecté.** Les fenêtres
d'éléments naissent cachées et chargent leur page au démarrage ; sans cette
règle, la météo et « À proximité » interrogeraient le hub dès la première
position, ouvertes ou non. `useVisible` descend la visibilité en prop
(`actif`), et `useLecturePeriodique` (`src/lib/lecture.ts`) porte la cadence
pour les trois éléments : cachée, la fenêtre garde sa dernière lecture et ne
demande rien ; remontrée dans la période, elle attend le reste ; sans jeu, le
point disparaît et la minuterie avec lui. `lire` y est une fonction de module,
parce qu'elle entre dans les dépendances de l'effet.

**« Aujourd'hui » est la seule lecture qui ne suit pas le jeu** : les scènes
du jour (`/api/evenements/aujourdhui`) sont les mêmes où que soit le
personnage, donc elles se lisent dès que la fenêtre est visible, jeu détecté
ou non, et toutes les cinq minutes. Trois au plus, les scènes en cours
d'abord, et le chemin vers l'agenda complet du hub. Entre deux lectures,
l'horloge avance sur place : une scène commencée passe « en cours », une scène
dont la fin annoncée est passée disparaît. Cadenas fermé, le bouton de
l'agenda ne s'affiche pas — il ne recevrait pas le clic.

**Connecté, « Aujourd'hui » est l'agenda du compte** : avec un jeton, la
lecture passe par `/api/evenements/aujourdhui/pour-moi`, qui ajoute aux
scènes publiques les privées où l'on est invité, inscrit, organisateur ou
membre du groupe — celles que l'agenda du site montre au même compte. Une
adresse à part, que le CDN ne ressert pas. Refusée (session expirée, hub
d'avant cette adresse), la lecture retombe sur la publique plutôt que de
mettre l'élément en panne. Elle se refait à chaque changement de jeton
(`useSessionCourante`) : une connexion faite depuis la fenêtre principale
fait apparaître ses scènes sans attendre cinq minutes. Ce changement repart
d'un élément vide, **sans garder la lecture d'avant** : elle porte les scènes
privées de l'ancien compte. Une scène privée se dit « Privée » : le navigateur
où elle s'ouvre n'a pas le jeton, il faut y être connecté au même compte.

**Une lecture ne se redemande que quand elle peut changer, et depuis un point
arrondi.** La météo (`/api/meteo/point`) se relit quand le personnage change de
**cellule** de simulation — 256 px de continent, `CELL_SIZE` comme au hub — ou
toutes les cinq minutes ; la suivre à chaque lecture du lien ferait quatre
requêtes par seconde pour le même ciel. Elle demande le **centre de la
cellule** (`centreCellule`), pas le point : le relevé est le même par
construction, et deux personnages sous le même ciel demandent la même adresse,
que le CDN du hub ressert sans la recalculer. Les alentours — lieux, scènes et
rumeurs de la région, en **une lecture** (`/api/alentours`) — partent d'une
**ancre** posée au centre d'une case de `GRILLE_ANCRE` (512 px), qui ne bouge
que quand le personnage s'en éloigne de plus de `SEUIL_DEPLACEMENT`, et se
relisent toutes les cinq minutes. Le hub cherche jusqu'à `RAYON_DEMANDE`, le
rayon élargi du seuil, et l'écran mesure depuis le personnage : distances et
directions se recalculent sur place, et seul ce qui est à moins de `RAYON`
reste — des soustractions, pas des requêtes. La région des rumeurs est celle
de l'ancre, à 362 px au plus du personnage : le hub la juge déjà par cellule.
Une recherche (`/api/recherche`) part après un temps d'arrêt de la frappe, à
partir de deux caractères, et remplace les alentours tant que le champ n'est
pas vide.

**Toutes ces routes sont publiques**, sauf les scènes du jour, les
personnages du compte et la présence à un lieu : l'overlay ne
montre que ce que le hub montre à qui n'est pas connecté. Le jeton sert à la
session — savoir qui est là — et n'ouvre de scène privée que dans
« Aujourd'hui », à celui qui pourrait déjà la lire sur le site.

**Sauf le statut des lieux qu'on tient**, la seule chose que l'overlay écrive
avec la présence à un lieu (plus bas).
Un lieu se déclare actif ou inactif, avec un court message (`Activite`,
`src/lib/activite.ts`), et redevient inactif de lui-même à son échéance
(`until`) : les alentours arrivent jugés, mais resservis par le CDN, donc
l'écran **rejuge l'échéance** à chaque rendu (`activiteA`, la règle du hub).
`useLieuxGeres` lit `GET /api/lieux/geres` avec le jeton — fenêtre visible,
toutes les cinq minutes, et à chaque changement de jeton — pour savoir sous
quels lieux de « À proximité » poser l'interrupteur (`ReglageStatut`) ; leur
statut y est plus frais que celui des alentours, et le prime. L'interrupteur
agit tout de suite sans toucher au message, le crayon ouvre le message sur
place, et ce que le hub rend (`POST /api/lieux/[slug]/activite`) s'applique
sans attendre la lecture suivante. **Cadenas fermé, ni l'un ni l'autre ne
s'affiche** : ils ne recevraient pas le clic. Le statut se lit aussi dans la
recherche et sur la fiche. Un lieu inactif sans message n'affiche rien
(`statutAffiche`, la règle du hub) : `INACTIF` ne se montre que pour porter un
message.

Le relevé d'avant **reste affiché** pendant que le suivant arrive : on voit ce
qu'on quitte, pas un panneau vide. Les textes longs du hub — description,
accès — sont du **markdown**, rendus par `Markdown` avec les règles du site :
une image ne s'affiche que si elle vient du magasin (`estImageDuMagasin`), et un
lien s'ouvre dans le navigateur, jamais dans la fenêtre.

## La présence Discord

**Sous le nom du joueur, ses amis lisent le personnage qu'il joue**, ce qu'il
fait en jeu de rôle, et où — s'il le partage. Le client Discord de la machine
écoute un canal local, `discord-ipc-N` (un tube nommé sous Windows) : on s'y
présente avec l'identifiant de l'application « GW2 Roleplay », **sans OAuth**,
poser une présence n'en demande pas. Le protocole et le fil qui la tient vivent
dans le crate `src-tauri/presence-discord`, sans dépendance, testé hors de
Windows ; `src-tauri/src/discord.rs` n'en déclare que les commandes.

**Le front compose, Rust pose.** Le front connaît le nom des cartes, la fiche
du personnage, le lieu déclaré et les choix du joueur : il compose l'activité
(`composerActivite`, `src/lib/presence.ts`) depuis la **fenêtre principale**,
qui vit tant que l'application tourne, et la confie à `regler_presence`.
Rust la borne aux limites de Discord — 128 caractères par ligne, deux
boutons, des liens `https` seulement : au-delà, Discord refuse l'activité
entière, pas le champ —, tient la seule connexion, la reprend quand Discord
redémarre, et **n'envoie pas plus d'une activité toutes les quatre
secondes** : Discord en accepte cinq par vingt secondes et ignore le reste
sans le dire. Une frappe dans la description n'est donc pas un envoi ; c'est
la dernière version qui part. `regler_presence` ne bloque jamais, Discord
absent ou figé.

L'identifiant de l'application est **écrit dans le code** (`ID_PAR_DEFAUT`,
`discord.rs`) : il est public, le hub le sert dans chaque page de
l'activité. La construction peut le remplacer (`GW2RP_DISCORD_ID`, variable
ou secret du dépôt lu par `publier.yml`), jamais le retirer : la v1.6.0 est
partie sans présence parce que la variable n'avait pas été lue.

Trois réglages (`discord` dans le magasin) : la présence, **allumée** par
défaut ; la carte, **éteinte** par défaut — une position ne se partage que
parce qu'on l'a choisi, et ce n'est jamais que la carte et sa région ; la
description, une ligne libre. Un **lieu déclaré s'affiche même carte
cachée** : se déclarer à la taverne, c'est déjà le dire. La ligne RP passe
avant le lieu, qui glisse alors au survol de l'image. « Fiche du personnage »
n'apparaît que si le personnage joué porte le nom d'une fiche du compte
(`/api/personnages/miens`) ; « depuis 12 min » compte depuis que ce
personnage est en jeu, pas depuis le dernier changement de carte.

## « Je suis à ce lieu »

La présence à un lieu du hub, d'où le hub tire la fréquentation en direct.
Elle vit **au hub** ; sa copie dans le magasin (`lieuDeclare`) la partage
entre la principale, qui l'**entretient** (`useEntretienPresence`), « À
proximité », qui la **propose**, et la présence Discord, qui l'affiche.

À moins de `RAYON_PROPOSITION` d'un lieu, « À proximité » demande « Êtes-vous
à … ? » — connecté et cadenas ouvert seulement. Oui, on s'y déclare sous le
nom en jeu du personnage, que le hub relie à sa fiche s'il en a une ; non, la
question ne revient plus pour ce lieu tant que la fenêtre vit. Une
déclaration de l'overlay vit **un quart d'heure** au hub : la principale la
renouvelle tant qu'on reste à moins de `RAYON_MAINTIEN`, et la **retire** au-delà
ou quand le personnage joué change. Le jeu fermé, plus rien ne la renouvelle,
et elle tombe d'elle-même. Une déclaration faite **sur le site** vit deux
heures et ne suit pas la position : le lieu peut se tenir dans une instance
que la carte du continent ne situe pas. La principale relit la déclaration au
hub (`/api/presence`) toutes les cinq minutes et à chaque changement de
session : ce que le hub dit fait foi.

## Les réglages

Un seul magasin (`reglages.json`, greffon `store`), et un seul handle par
fenêtre (`lireMagasin`) : deux handles sur le même fichier gardent chacun leur
copie en mémoire, et la dernière écriture l'emporterait sur un changement jamais
relu. Le greffon propage les changements d'une fenêtre à l'autre :
`surChangement` suffit pour qu'un overlay suive ce que la principale a réglé, et
pour qu'une déconnexion faite dans une fenêtre se voie dans les autres.

## L'éditeur de pavillon

**Une fenêtre à part, à chrome** (`pavillon`, `#/pavillon`), qu'on ouvre depuis
la principale et qui n'est pas un élément : elle ne se pose pas sur le jeu, elle
se lit à côté. On y importe la disposition que le jeu exporte en XML, et on la
voit en trois dimensions, la liste de ses sortes à côté. Elle charge three.js
**à part** (`React.lazy`) : les éléments d'overlay ne le téléchargent pas. Et
elle ne naît qu'à la première demande (`create: false`, construite par
`ouvrir_pavillon`) : née cachée au démarrage, elle rouvrirait l'archive à
chaque lancement sans qu'on ait rien demandé.

**On l'y corrige, et on l'enregistre.** Les dispositions vivent dans un
dossier choisi — à défaut `Documents\Guild Wars 2\Homesteads`, que le système
situe, sous OneDrive compris : il change d'une machine à l'autre. **Rust tient
ce dossier** (`DossierDispositions`, `src-tauri/src/dispositions.rs`) : seule
la boîte de choix le change, et il se range dans un fichier à lui, à côté des
données de l'application — pas dans le magasin, que le front écrit. Le front ne
fait que le montrer ; il ne passe qu'un **nom de fichier**, jamais un chemin,
et Rust ne répond qu'à la fenêtre `pavillon`. Une écriture confirme le dossier
que l'écran montrait (`attendu`) : changé entre-temps, rien ne s'écrit. Les
boîtes de dossier et d'enregistrement s'ouvrent depuis Rust — le greffon
`dialog` en crate seul, sans paquet npm ni permission au front —, donc l'export
est la seule écriture hors du dossier, et son chemin sort de la boîte du
système, `.xml` compris : on n'y ajoute pas d'extension après la
confirmation. Enregistrer écrit par défaut un **nouveau** fichier, qui n'en
écrase aucun ; remplacer l'original se choisit, ne s'offre que dans le dossier
d'où la disposition vient, et passe par un fichier voisin renommé par-dessus.

**L'écriture rend l'octet d'un export du jeu** : `ecrireDisposition` reprend
l'en-tête lu tel quel et écrit chaque prop au gabarit du jeu — quatre espaces,
six décimales, `\n`. Une disposition exportée par le jeu, lue puis enregistrée
sans retouche, ressort identique, et c'est ce qui garantit que l'éditeur ne
change que ce qu'on a touché. Un fichier retouché ailleurs — BOM, fins de ligne
`\r\n`, attributs inconnus, plus de six décimales — ressort, lui, au gabarit du
jeu. L'échelle va par **252e** (`PAS_ECHELLE`) : chaque échelle des exports du
jeu en est un multiple entier, ce que 1/63 ne tient pas (2,003968 = 505/252). Un
angle s'écrit dans [0, 2π).

**Une décoration a une clé** (`cle`), donnée à la lecture ou à l'ajout et
jamais reprise : sélection, inspecteur et scène s'y accrochent, pas au rang dans
le fichier, qui bouge avec un retrait. Chaque geste pose une nouvelle liste
(`useHistorique`) et « annuler » rend la précédente. Un **déplacement** n'ajoute
que la translation — angles et échelle restent ceux du fichier, au chiffre
près —, une rotation ou une échelle repasse par `decomposer`, l'inverse exact de
`matriceDe`. Les poignées tiennent un pivot au centre de la sélection : pendant
le glissé la scène suit seule, rien ne s'y reconstruit — un lot de modèles
qui arrive attend le relâché —, et le geste ne remonte qu'au relâché. Le pas
des poignées compte depuis le départ du glissé, pas depuis l'origine. La caméra
se cadre à l'ouverture d'une disposition (`cadrage`), jamais après un geste.
Une décoration ajoutée se pose au point que la vue regarde, ramené au sol.

Un fichier dont une décoration est illisible **se refuse entier** : en sauter
une montrerait un pavillon qui n'est pas le sien. `pos` est en pouces dans le
repère de la carte, z vers le **bas** ; `rot` en radians. La convention des
rotations n'est écrite nulle part : elle est **mesurée** (`matriceDe`), sur un
toit de murs inclinés sur deux axes : chaque mur doit rester dans l'axe de la
rangée qu'il forme avec ses voisins, ce que seul l'ordre z, x, y donne — z, y, x
paraissait juste de loin et les tordait de 14°. Ne pas la « corriger » sans
refaire la mesure sur une disposition qui en a.

**Les modèles viennent de l'archive `Gw2.dat` de la machine**, jamais d'un
serveur : rien n'en est redistribué, et rien n'en est rangé à côté. Le crate
`src-tauri/archive-gw2` la lit — décompression, fichiers PF, contenu de jeu,
géométrie —, sans dépendance. Une décoration est une entrée de contenu de
type 30 : son identifiant (celui de l'API) à +40, son modèle à +64. Le type
n'a pas de nom stable d'une version du jeu à l'autre ; un décalage n'est retenu
que s'il porte un vrai renvoi de fichier, et une mise à jour qui le
déplacerait donne une décoration sans modèle, pas un modèle faux. Le premier
fichier du contenu se range dans les réglages (`archiveGw2`) : retrouvé, il
évite de parcourir l'archive. Un modèle voyage en **binaire**
(`modele_decoration`), pas en JSON.

**L'archive ne reste pas ouverte** entre deux lectures : le jeu ouvre la sienne
en exclusif, et un handle gardé l'empêcherait de démarrer — dans l'autre sens,
jeu lancé, l'ouverture échoue et le dit (`-shareArchive`). Le lanceur la met à
jour en place, donc l'index se juge sur la taille et la date du fichier, et se
refait quand elles changent. Rien ne s'alloue sur la foi d'un compte lu dans
l'archive : un tableau doit tenir dans son fichier (`tableau_de`), une lecture
dans l'archive — sinon un octet abîmé réclame des gigaoctets, et un échec
d'allocation emporte toute l'application, éléments compris.

Une décoration sans modèle lisible reste un **repère** à sa place et à sa
taille de repère : on voit qu'elle est là, sans lui inventer de forme.

**Un maillage porte la texture de couleur de son matériau**, celle dont le
jeton vaut `0x67531924` dans le bloc `MODL` (versions 65 à 70) ; sans elle,
ou tant qu'elle est en route, il prend l'or des jetons — on ne lui prête pas
la première texture venue. Une texture voyage **à part**
(`texture_decoration`), une demande par fichier : plusieurs sortes partagent
la même écorce. Elle se décode côté Rust (`texture.rs`, `bc7.rs`) — la
compression des blocs du jeu, puis DXT1, DXT3, DXT5, DXTL et BC7 — et descend
en RGBA, au plus grand niveau de détail qui tienne dans 512 pixels de côté.
L'alpha d'une texture de couleur **ne dit pas toujours la transparence** :
la pierre et l'écorce y rangent un reflet, jamais nul. Elle ne découpe sa
forme que si un vingtième de ses pixels au moins est transparent
(`decoupee`) ; un seul pixel ne suffit pas, sinon une pierre se trouerait.
Le sommet se lit à la disposition que dicte son `fvf` — la position
compressée vient **après** les coordonnées de texture, pas en tête —, et un
sommet qui ne pèse pas ce qu'elle annonce ne livre que sa position.

`examples/decouverte.rs` est l'outil qui a trouvé ces décalages — à reprendre
après une mise à jour qui les casserait —, `examples/modeles.rs` écrit un
modèle en OBJ pour le regarder ailleurs, et `examples/textures.rs` relève les
formats de texture des décorations et en écrit quelques-unes en TGA.

## Le serveur MCP de l'éditeur

**Claude pilote l'éditeur sans prendre la souris.** L'application sert un
serveur MCP sur la boucle locale (`http://127.0.0.1:47823/mcp`) : ouvrir une
disposition — un fichier du dossier ou un texte XML —, lister ses décorations,
en relever une image PNG, tourner la caméra, choisir, modifier, annuler, lire
le XML, enregistrer. Le protocole et ses garde-fous vivent dans le crate
`src-tauri/serveur-mcp`, sans dépendance au reste, testé hors de Windows ;
`src-tauri/src/mcp.rs` déclare les outils et **relaie** chaque appel à la
fenêtre `pavillon` (`mcp-appel` → `mcp_repondre`), où vivent la disposition et
la scène. La fenêtre se crée et se montre à la demande, sans prendre le
focus : cachée ou réduite, la vue web suspend ses images, et les modèles
n'arriveraient jamais.

**Éteint par défaut**, il s'allume depuis l'éditeur (« Claude (MCP)… »), qui
donne la commande `claude mcp add` à copier. Ce choix et le jeton se rangent
dans un fichier à Rust (`mcp.json`), hors du magasin que le front écrit. Une
page web ouverte sur la machine atteint aussi un port local : le serveur
n'écoute que `127.0.0.1`, refuse un `Host` qui ne nomme pas la boucle locale
(un domaine rebranché sur elle) et une `Origin` étrangère, et chaque requête
porte le jeton (`Authorization: Bearer`).

Le repère des outils est **celui du fichier** — pouces, z vers le bas,
radians —, et une décoration se désigne par sa `cle`, jamais par son rang. Les
gestes de Claude passent par l'historique, comme ceux de la souris : un seul
appel, un seul « annuler ». Enregistrer crée **toujours** un nouveau fichier ;
remplacer l'original reste un choix fait à l'écran.

Le relevé se dessine **hors écran**, dans une cible flottante : three.js
n'encode en sRGB que ce qu'il dessine à l'écran, et une cible sur huit bits
recevrait des couleurs linéaires écrasées dans les sombres. Il attend par
défaut que l'archive ait donné les modèles de toutes les sortes (`prets` de
`useModeles`, posé dans la même image que la dernière table) : relevé trop
tôt, il montrerait des repères là où le jeu a des murs.

## Frontières

- `src-tauri/**` ne connaît ni le hub ni l'API du jeu : il lit le lien,
  l'archive et le dossier des dispositions, tient les fenêtres, écoute le
  serveur MCP local, pose la présence Discord que le front a composée, et
  c'est tout. Les requêtes réseau partent du front, par le
  greffon `http`, sous la capacité qui les borne.
- Le vocabulaire du hub (`src/lib/domaine.ts`) recopie ses valeurs et ses
  libellés ; une valeur inconnue s'affiche telle quelle plutôt que de faire
  tomber l'élément — le hub a pu ajouter un type que cette version ne connaît
  pas.
- Les hooks qui écoutent Rust (`useMumble`, `useEdition`, `useVisibilites`,
  `useVisible`, `useVerrou`, `useFicheCourante`) demandent l'état au montage **puis**
  écoutent : la fenêtre a pu être créée cachée bien avant, et l'évènement seul
  la laisserait sur sa valeur par défaut jusqu'au premier changement.

## Avant de pousser

```bash
npm run typecheck && npm run lint && npm run build
cargo fmt --manifest-path src-tauri/Cargo.toml --all -- --check
cargo clippy --manifest-path src-tauri/Cargo.toml --workspace --all-targets -- -D warnings
```

Le crate ne se compile entièrement que sous Windows : `ring`, tiré par le
greffon `http`, demande la chaîne MSVC. Ailleurs, `cargo test` sur le module
`mumble`, sur `archive-gw2`, sur `serveur-mcp` et sur `presence-discord` passe, et le reste se vérifie par le workflow `verifier.yml`.

## Publier

**Les greffons Tauri vont par deux**, un crate et un paquet npm, et le CLI
refuse de construire si leurs versions majeure et mineure diffèrent.
`Cargo.toml` et `package.json` écrivent la même mineure pour chacun ; une montée
se fait des deux côtés, et les deux verrous suivent.

**La mise à jour automatique** lit `latest.json` sur la dernière release
publiée et refuse ce qu'elle ne peut pas vérifier : la clé publique est dans
`tauri.conf.json`, la privée dans les secrets du dépôt, et `publier.yml` signe
les installeurs avec `--config src-tauri/updater.conf.json` — tenu hors de la
configuration principale pour que `verifier.yml`, sans clé, construise encore.
Le greffon s'enregistre **dans `setup`, et faillible** : une configuration
qu'il refuse ne doit pas coûter le lancement. Il n'est accordé qu'à la fenêtre
principale, la seule qui ait un écran où proposer une mise à jour.

**La version s'écrit à trois endroits** — `package.json`, `tauri.conf.json`,
`Cargo.toml` — et `publier.yml` refuse de construire si le tag de la release ne
les égale pas tous : le nom de l'installeur vient de `tauri.conf.json`, et un
tag `v1.1.0` publierait sinon un installeur `1.0.0`. Le workflow n'écrit pas la
release, il y attache les installeurs : les notes sont écrites à la main, et une
release créée par le workflow doublerait celle qui vient de le déclencher.
