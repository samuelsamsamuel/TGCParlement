# TGCParlement — note de reprise

Jeu de cartes à collectionner sur les parlementaires français depuis 1789 (« Hémicycle »).
Site dans `site/` (HTML et JavaScript natifs, sans compilation) : `index.html` (interface), `regles.js` (règles
du jeu), `jeu.json` (cartes, écrit par `export_jeu.py`), `serveur.json` (catalogue réduit du serveur, écrit par
`scripts/catalogue_serveur.js`). Publié par Cloudflare Workers Builds à chaque commit sur main, à l'adresse
https://jeu.hemicycle.workers.dev (Worker « jeu », sous-domaine de compte « hemicycle », octobre 2026) ; un build resté
« queued » (limite du compte atteinte, octobre 2026, levée par l'utilisateur en changeant d'offre) ne repart pas de
lui-même : le relancer depuis le tableau de bord de Cloudflare ou par un nouveau commit sur main. Le Worker
`worker/index.js` (configuration `wrangler.jsonc`) sert le site et l'API `/api/`, avec la base D1 « hemicycle ».
Données construites par les scripts Python de `scripts/` (bibliothèque standard uniquement), lancés par
le workflow `.github/workflows/listes.yml` (« Listes fermées et cartes »), chaque nuit à 2 h 41 UTC ou à la main, une
exécution à la fois, qui enregistre `data/` et `site/` (même après une annulation : l'enregistrement est `always()`).

## Méthode de travail (conventions établies avec l'utilisateur)

- Réponses en français, en prose, sans tiret cadratin ; tableaux quand ils conviennent ; chaque fait vérifié sur une source
  officielle ou fiable et cité par un lien. Proposer plutôt qu'imposer une liste.
- Une demande = une branche de travail `claude/…` (celle que la session indique), un commit, une pull request vers main, puis,
  tests verts (`regles` et `api-et-interface` de `tests.yml`), fusion en « squash » avec `expectedHeadSha` (l'utilisateur a
  approuvé ce circuit pour chaque fonctionnalité). Ensuite : `git fetch origin main && git checkout -qB <branche> origin/main &&
  git push -qf`, puis vérifier la mise en ligne (chercher une chaîne nouvelle dans `https://jeu.hemicycle.workers.dev/regles.js`
  ou `index.html` ; quelques minutes de déploiement). Ne pousser que sur la branche indiquée par la session (pousser ailleurs
  crée une branche que Claude ne peut pas supprimer, 403).
- Pied des commits : `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` puis la ligne `Claude-Session:` de la session ;
  corps de PR terminé par « 🤖 Generated with [Claude Code](https://claude.com/claude-code) », une ligne vide et le lien de la
  session. Aucun identifiant de modèle dans les commits ou PR. Ne jamais committer `scripts/__pycache__/`.
- Avant de pousser : `node tests/regles.test.js` ; pour le serveur, `tests/api.test.js` contre `npx wrangler dev --port 8787
  --test-scheduled --var CODE_ESSAI:1 --var ANNONCE_TOUTE_HEURE:1 --var CLASSEMENT_SANS_CACHE:1 --persist-to /tmp/d1-gouv`
  (`WR="npx wrangler" ETAT=/tmp/d1-gouv NODE_PATH=$(npm root -g)`) ; parcours du navigateur avec le site servi par
  `(cd site && python3 -m http.server 8765)`. Arrêter un processus par son nom, jamais par un motif qui vise le shell :
  `ps -eo pid,comm | awk '$2=="workerd" {print $1}' | xargs -r kill`.
- Après une modification de `regles.js` ou des données : `python3 scripts/export_jeu.py && node scripts/catalogue_serveur.js`
  (le workflow de la nuit le refait de toute façon).
- Base de production : Claude n'y a pas accès. Il donne à l'utilisateur les requêtes SQL à coller dans la console D1
  (« hemicycle ») : pas de `CREATE TEMP TABLE` (refusé, SQLITE_AUTH), sous-requêtes à la place ; table `joueurs` (`id`, `pseudo`
  sans casse, `cree`, `points` = voix, `offerts` = paquets offerts, `differentes`, `sanction`), `journal`, `possessions`.
  Exemples : liste des comptes `SELECT j.id, j.pseudo, j.cree, j.points, j.differentes, (SELECT MAX(date) FROM journal WHERE
  joueur = j.id) FROM joueurs j ORDER BY j.cree DESC;` ; paquets offerts `UPDATE joueurs SET offerts = offerts + 2 WHERE pseudo = '…';`.
- Codes promotionnels : jamais en clair (dépôt, commits, PR, messages) ; empreinte par `node scripts/code.js "CODE"` dans
  `worker/codes.js`. E-mail de l'utilisateur jamais publié. Identité vérifiée avant toute réinitialisation de mot de passe.
- Enquêtes de triche : requêtes de lecture d'abord (journal, échanges, horaires, comptes liés), conclusion motivée, sanction
  par la colonne `sanction` seulement si la triche est établie (Misterpopovic sanctionné, Liber blanchi, novembre 2026).
- Recherches longues (sources, images) : agents en parallèle sur un modèle moins coûteux, consigne écrite commune, lots de
  30 à 50, puis relecture de toutes les fiches page par page par d'autres agents (une fiche sur cinq ajoutait un fait non
  attesté) ; Commons répond 429 au conteneur : passer par l'API lue avec WebFetch ou par le workflow.
- Droit d'auteur : pas de photo de presse sous droits, même sourcée (la reproduction intégrale d'une photographie n'est pas
  une courte citation, article L122-5 du code de la propriété intellectuelle) ; images libres de Commons (domaine public, CC0,
  CC BY, CC BY-SA, Licence Ouverte ; ni NC ni ND) ou illustrations fournies par l'utilisateur.

## Règles du projet

- Sources officielles uniquement (Assemblée nationale : Sycomore et open data ; Sénat : data.senat.fr ;
  data.gouv.fr ; info.gouv.fr ; Insee via geo.api.gouv.fr). Wikidata seulement pour les noms d'usage, les
  portraits et quatre distinctions, toujours rattachés par identifiant officiel (Sycomore P1045, Sénat P1808) ;
  Wikipédia seulement pour l'image principale de l'article rattaché de la même façon (`portraits_wikipedia.py`) ;
  Commons seulement pour les fichiers dont la fiche dit ne représenter (P180) que cet élément (`portraits_commons.py`,
  demande de l'utilisateur d'améliorer la couverture photo, octobre 2026).
- Rien d'inventé : une information non vérifiable est omise ; un cas douteux est tranché par une décision
  motivée intégrée au script concerné (`DECISIONS_INTEGREES`, `RETIRES_DU_PANTHEON`, etc.).
- Chaque script écrit un rapport dans `data/listes/rapports/` : le lire après chaque exécution.
- Mesurer avant de lire un format inconnu (étape qui liste colonnes et valeurs), puis écrire la lecture.
- Aucun coût, aucune installation sur le poste de l'utilisateur.

## Chaîne de construction (ordre du workflow)

1. `senateurs.py` (open data du Sénat, sénateurs actifs), puis `senateurs_iiie.py` (sénateurs de la IIIe République, demande
de l'utilisateur, novembre 2026, après Amaury de La Grange absent du jeu : liste alphabétique et fiche de chacun sur senat.fr,
`senateur-3eme-republique/…`, liste close, 1 747 fiches lues une fois par reprise, une par seconde, gardées dans
`data/senat/senateurs_iiie.json` ; champs lus : état civil, département ou « Inamovible », lignes « Elu le », « Réélu le »,
« Devenu Sénateur le », « Elu du … au … », « Fin de mandat le … (motif) », département ou « inamovible » d'une période entre
parenthèses ; biographie non lue ; ni groupe ni portrait propre ; matricules « r3 », « r4 » ou de l'open data ; cartes
« S » + matricule, que `portraits.py` et `distinctions.py` rattachent déjà par P1808 ; rapprochement par `cartes.py` : nom et
date de naissance, puis orthographes voisines à la même date (`noms_proches`), puis même nom, prénom et année ; un sénateur
de la Ve République déjà présent reçoit ses mandats d'avant-guerre (`completer_iiie`) ; mesure, novembre 2026 : 786 cartes
nouvelles, 225 cartes de la IIIe République changent de rareté, dont Doumergue, Fallières, Moch et Le Royer mythiques) ;
2. `cartes.py` (première passe, écrit aussi
`data/senat/correspondances.json`) ; 3. `gouvernements_ive.py` (1944-1959, RTF officiel) ;
4. `gouvernements_an.py` (open data AN : fonctions récentes, fonctions au sein de l'Assemblée,
circonscriptions ; présidence de l'OPECST, organe `OFFPAR` commun aux deux chambres, dont l'open data de l'Assemblée porte les
présidents des deux chambres depuis 2004, liste `presidence-opecst` à 6 points, demande de l'utilisateur, novembre 2026 : huit
cartes, Revol, Birraux, Sido, Le Déaut, Villani, Longuet, Henriet, Piednoir ; présidents d'avant 2004 absents, faute de source
officielle structurée ; intitulés gouvernementaux transcrits d'info.gouv.fr dans `COMPOSITIONS`, à compléter à
chaque remaniement) ; 5. `senat_fonctions.py` (commissions et groupes) puis `senat_bureau.py` (Bureau du
Sénat, lu dans l'export complet `export_sens.zip`, tables `bur` et `senbur`) ; 6. `gouvernements.py`
(Ve République et rattachements ; le jeu de données de data.gouv.fr, arrêté au gouvernement Bayrou, laisse ses
fonctions sans fin : elles sont closes la veille de l'entrée en fonction du Premier ministre suivant, comme dans
l'open data de l'Assemblée, sans quoi ses membres passaient pour « en exercice ») ;
7. `quatre_vingts.py`, `doyens.py`, `presidences.py`, `presidences_senat.py`, `distinctions.py` ;
8. `cartes.py` (version finale : score, rareté par époque, bonus des élus en exercice) ;
9. `portraits.py` (libellé français, sinon le libellé commun « mul » que Wikidata utilise désormais pour beaucoup de
personnes ; membres du Gouvernement sans mandat : libellé ou autre nom, homonymes départagés par les dates de vie
et de fonction puis par la nationalité française ; image déjà retenue gardée tant qu'elle reste valable ; garde : une réponse de Wikidata très inférieure à la précédente n'écrase rien),
`portraits_sycomore.py` (portraits officiels de Sycomore pour les députés sans portrait
Wikidata, sondés par reprise, 20 minutes par exécution), `portraits_assemblee.py` (photos officielles des députés
depuis la XIe législature, `static/tribun/<législature>/photos/<numéro PA>.jpg`, rattachement de `gouvernements_an.py` ;
187 photos à la première exécution, octobre 2026), `portraits_senat.py` (photos officielles des anciens
sénateurs sur senat.fr, adresse reconstruite avec le matricule et vérifiée ; aussi pour les cartes Sycomore des
sénateurs qui ont été députés, par `correspondances.json`), `portraits_wikipedia.py` (image principale libre de
l'article Wikipédia rattaché par P1045 ou P1808, pour les cartes sans autre portrait ; décision de l'utilisateur,
octobre 2026 ; seulement si la fiche Commons dit représenter la personne (P180), plus un filtre de mots ; une seule
image retenue à la deuxième exécution sur 550 images principales libres, le reste étant tombes, armoiries, pages de titre ; rapport des
retenus et écartés), `portraits_commons.py` (fichiers de Commons qui ne dépeignent que la personne, recherche
`haswbstatement:P180=…` par lots de 16, reprise de 10 minutes par exécution, jamais sondés d'abord, dates dans
`data/portraits_commons_sondes.json` ; nom de famille exigé dans le nom de fichier ; premier passage complet : 35
personnes sur 6 761 ont un fichier qui les dépeint, 2 portraits retenus), `villes_circonscriptions.py`, `commissions.py` (appartenances aux
commissions permanentes, après `senat_bureau.py` dans le workflow : Sénat par ODSEN_COMS.csv depuis 1959, Assemblée par AMO30
(mandats COMPER) depuis 2002 ; périodes renouvelées fusionnées ; familles lois, finances, affaires étrangères, défense,
affaires sociales, culture et éducation, économie, territoires, tirées de l'intitulé officiel, `DECISION_FAMILLES` ;
première exécution, octobre 2026 : 3 283 cartes, 14 587 périodes, 26 députés sans carte ; écrit
`data/gouvernement/commissions.json`, exporté dans `jeu.json` (table `commissions` et 19e champ des cartes), verso
« Commissions » : une ligne par commission et par chambre, réunies par domaine malgré les changements de nom (`NOM_COMMISSION`,
`export_jeu.py`), périodes à la suite, passages de moins de trois mois non affichés, demande de l'utilisateur), `numeros_departements.py` (numéros des départements pour la recherche de
l'ordre du jour, Code officiel géographique de l'Insee par l'API Métadonnées sans clé, départements en vigueur au 1er janvier
de chaque année depuis 1943, anciens noms compris ; écrit `site/departements.json`), `fiches_gouvernement.py` (fiches du jeu du
Gouvernement : stature de 1 à 5 par tranches de score, `TRANCHES`, un point de moins sans mandat ; étoiles par thème lues dans
l'intitulé de la fonction, partie « chargé de… » seulement, motifs de `POLITIQUES` ; présidences de commission, Bureau, groupes et
années de commission comptés depuis le 19 juin 2002 ; territoires par les régions actuelles du Code officiel géographique,
`DECISION_TERRITOIRES` ; parti, départements et périodes de gouvernement pour les liens ; parti : famille politique du
groupe affiché sur la carte (`DECISION_FAMILLES`, demande de l'utilisateur, octobre 2026 : groupes d'un même parti réunis
malgré les renommages et d'une chambre à l'autre, UMP, RPR et LR du Sénat par exemple ; coalitions à part ; autres intitulés
réunis s'ils ne diffèrent que par l'écriture ; non-inscrits sans parti ; 372 intitulés pour 246 partis), table `groupes` de
`gouvernement.json` = noms des partis ; écrit `site/gouvernement.json`,
première exécution : 19 816 fiches, entre 180 et 650 cartes étoilées par politique publique), `export_jeu.py` (écrit
`site/jeu.json`), puis
`node scripts/catalogue_serveur.js` (écrit `site/serveur.json`).

## Décisions de notation

- Groupe affiché sur la carte (`groupe_principal`, `cartes.py`) : groupe du mandat en cours pour un élu en
  exercice, sinon groupe où il a siégé le plus longtemps.

- Symétrie des fonctions au sein des chambres (`DECISION_SYMETRIE`, `senat_fonctions.py`) : l'open data de
  l'Assemblée ne porte ces fonctions (Bureau, présidences de commission et de groupe, rapporteur général)
  qu'à partir de la XIIe législature (19 juin 2002 ; AMO30 n'a aucun mandat au Bureau avant). Aucune source
  officielle structurée ne couvre 1958-2002. Une fonction du Sénat ne donne donc des points que si elle a été
  exercée le 19 juin 2002 ou après ; les fonctions antérieures restent dans le détail des cartes, sans points.
  Les listes concernées sont reconstruites à chaque exécution (membres de l'Assemblée + sénateurs retenus).
- Export du Sénat parfois vide (444 octets, plusieurs nuits fin octobre 2026) : `senat_bureau.py` s'arrête alors sans écrire ;
  `gouvernements_an.py`, qui réécrit avant lui les listes du Bureau, de présidence et le détail des fonctions, conserve donc
  les membres et lignes du Sénat de l'exécution précédente (remplacés par les scripts du Sénat quand ils réussissent). Sans
  cela, les listes du Bureau passaient d'une nuit à l'autre de 104 à 224 membres et une centaine de cartes changeaient de
  rareté (constaté par l'utilisateur, novembre 2026).
- Libellés des listes du Bureau communs aux deux chambres (« de l'Assemblée ou du Sénat »), définis dans
  `LISTES_ASSEMBLEE` (`gouvernements_an.py`) et repris par les scripts du Sénat.

## Jeu : règles et préparation d'une vraie application

- `site/regles.js` porte toutes les règles, sans interface ni stockage : tirage des paquets, recyclage,
  échange de points, objectifs. Chaque action est une opération nommée (`ouvrirPaquet`, `recycler`,
  `echangerPoints`, `reclamer`) qui vérifie, modifie l'état et renvoie son résultat ; l'interface n'écrit
  jamais l'état elle-même. Le fichier s'exécute aussi sous Node : le futur serveur (comptes, échanges,
  marché) le reprendra pour devenir seul juge des tirages et des récompenses.
- L'état du joueur est versionné (`VERSION_ETAT`, `migrer`) et passe par l'objet `depot` d'`index.html`
  (navigateur aujourd'hui, serveur demain). Un journal des dernières opérations est tenu dans l'état.
- Rythme : un paquet toutes les 30 minutes dans une réserve de dix (décision de l'utilisateur, octobre 2026, au lieu
  d'un par heure et huit ; `RECHARGE_MS`, `RESERVE_MAX`, état `reserve` et `ancre`), puis les paquets offerts. Le plafond
  n'est plus dans la contrainte de la colonne `stock` (`CHECK (stock >= 0)`) : `leverPlafondStock` (worker) a reconstruit
  une fois la table `joueurs`, à l'identique, qui portait `CHECK (stock BETWEEN 0 AND 8)`. Questions au Gouvernement (sous les paquets de la Séance) : cinq
  questions tirées des fiches (`questions`, graine déterministe), depuis 1958 seulement et une de chaque type par série
  (`TYPES_QUIZ`, demande de l'utilisateur, octobre 2026) : « Qui est-ce ? » sur un portrait (cartes de score 40 et plus,
  `SCORE_PHOTO`), « Qui est actuellement… ? » (poste sans date de fin à titulaire unique), département, « Qui a été… ? »,
  fonction (score 35 et plus, libellés de 90 signes au plus) ; « Qui est actuellement… ? » seulement pour les élus et ministres
  en exercice (des fonctions anciennes n'ont pas de date de fin dans la source : Maurice Couve de Murville était donné
  pour l'actuel ministre des Affaires étrangères, signalé par l'utilisateur, novembre 2026) ; mauvaises réponses du même sexe ; 2 voix par bonne réponse et 5 pour un
  sans-faute, une fois par jour de Paris (`validerQuiz`) ; le navigateur connaît les réponses, d'où le plafond
  de 15 voix par jour. Duels (demande de l'utilisateur, octobre 2026 : « servir à quelque chose » et plus accessibles) : mise
  facultative de 10 à 100 voix ou de 1 à 3 paquets offerts (`MISES_DUEL`, `MISE_VOIX_MAX`, `MISE_PAQUETS_MAX`), retenue au
  lanceur dans le lot qui crée le duel (statut `propose`) ; l'adversaire relève (`/relever`, même mise retenue, clôture
  `duel-releve`) ou refuse (mise rendue, `duel-clos`) ; le lanceur peut annuler tant que le défi n'est pas relevé. Le serveur
  garde la graine et juge chaque réponse dans l'ordre (`GET /api/duels/:id/questions` sans les réponses,
  `POST /api/duels/:id/reponse`), d'après `site/quiz-serveur.json` (`compacterQuiz`, mêmes questions que le catalogue
  complet, vérifié par le test) ; à la dixième réponse, `cloreDuel` (clôture `duel-fini`) : le gagnant emporte les deux
  mises, une égalité rend la sienne à chacun. Tâche horaire `expirerDuels` : défi ignoré trois jours remboursé (`expire`),
  duel relevé non fini au bout de trois jours clos avec les réponses données. Vingt duels en cours au plus par joueur.
  Accès : onglet Duels (demande de l'utilisateur, octobre 2026 : plus d'historique des duels en Séance) avec défis reçus,
  duels à jouer, « Lancer un défi » (amis et mise), en attente et historique ; la partie d'un duel s'y joue aussi (`majQag`
  rend la Séance et l'onglet, `htmlQuestion`, `clicQuiz` commun) ; la Séance garde les questions du jour et un renvoi quand un
  duel attend ; pastille sur l'onglet large, sur Plus et sur l'entrée Duels du menu ; bouton Défier de l'onglet Amis qui y mène, formulaire prérempli.
- Cartes évènements (demande de l'utilisateur, novembre 2026) : 500 évènements politiques et parlementaires de 1789 à 2026,
  chacun relu sur ses sources (`data/evenements/evenements.json` : titre, date, époque, retentissement 3 à 5, résumé, citation
  mot pour mot avec auteur, acteurs, sources ; typographie française, espaces insécables avant les deux-points et dans les
  guillemets) ; ajouts à la demande de l'utilisateur (Bastille, sacre, Commune, Mai 68, élections de 1995, 2007 et 2012, marche
  du 11 janvier 2015, gilets jaunes) compensés par le retrait des évènements simples les plus anciens. Cartes « E-<id> »
  ajoutées par `export_jeu.py` (`cartes_evenements`, table `evenements` de `jeu.json`) ; trois raretés en fin d'`ORDRE`
  (`RARETES_EVENEMENT` : évènement ★, marquant ★★, historique ★★★ ; 91, 268 et 141 cartes), dissolution 120, 150 et 200 voix ;
  hors des objectifs des parlementaires, lois, quiz, thèmes du jour et lots (`estEvenement`, `cat.parlementaires`), objectif
  propre « Les grands évènements ». Sixième carte (demande de l'utilisateur) : un évènement s'ajoute aux cinq cartes d'un paquet
  sur 70 (`CHANCE_EVENEMENT`, rareté par les poids relatifs de `POIDS` : 40, 48 et 12 %), sans en prendre la place ; les cinq
  autres sont tirées parmi les parlementaires seuls (`parRareteParlementaires`). Doubles d'évènements (demande de l'utilisateur, novembre 2026 : 5 à 6 % chez deux joueurs à quelque 10 000 paquets, ce que la simulation retrouve) : un évènement déjà possédé laisse la place, 97 fois sur 100, à un évènement jamais obtenu de la même rareté (`tirerEvenement`, `RELANCE_EVENEMENT`) ; simulation : 0,1 % de doubles à 6 000 paquets, 0,6 % à 12 000 (avant : 3,1 et 8,6 %). Paquet évènement offert (`paquetsEvenement`
  de l'état, colonne `paquets_evt`, ouvert avant la réserve, sixième carte toujours un évènement) : un à chaque compte par la
  migration unique `paquet-evenement-offert` (à l'arrivée des cartes), annonce `annonce-evenements` (`ANNONCES`) ; paquet
  noir et or « Paquet spécial, un évènement garanti », case dorée dans la réserve. Paquet de Noël (demande de l'utilisateur, décembre 2026) : un paquet évènement de plus à chaque compte le 25 décembre 2026 à midi à Paris (`offrirNoel`, `NOEL`, clé `noel-2026` de `reglages` écrite dans le même lot que le don, donc une seule fois), notification « Joyeux Noël ! … » à chaque abonné par lots de 15 (clé `annonce-noel-2026`), à chaque passage de la tâche planifiée : cron supplémentaire `*/5 11-18 25 12 *` de `wrangler.jsonc` (le seul cadeau de Noël, toutes les cinq minutes de midi à 20 h à Paris), puis l'horaire ; `--var NOEL_DEBUT:<date>` avance la date pour un essai local ; du 25 décembre au 6 janvier (`periodeNoel`), le paquet devient le « Paquet de Noël » : papier rouge pailleté de neige, ruban vert liseré d'or en croix, soudures vertes, cartes de l'éventail rouges et vertes, flocons qui tombent dans le paquet et autour (classe `noel`, demande de l'utilisateur), case de la réserve rouge et verte. À retirer ou à redater pour un autre Noël. Illustrations dessinées par une autre IA
  d'après `data/evenements/consignes_illustrations.csv` (style « full art », visages en illustration, décision de
  l'utilisateur), en WebP 600 × 900 dans `site/evenements/<id>.webp` ; recto « fresque dorée » (image pleine, double liseré
  d'or, reflet), verso : titre, date, citation encadrée, résumé à lettrine, deux sources et la mention « Illustration » (bulles
  des acteurs retirées à la demande de l'utilisateur) ; galerie privée des 500 cartes pour la relecture
  (https://claude.ai/artifact/K7FGX4ARdGR3azXJGoWcUq). Ouverture (`entreeEvenement`, `index.html`) : lumière d'or à la
  déchirure du paquet qui contient un évènement ; à la carte évènement, rideau sombre, rayons d'or, millésime qui défile et se
  pose sur l'année, étoiles une à une avec le nom du niveau, éclair et éclats, puis la carte arrive et se retourne (environ
  3 s, un toucher abrège ; roulement de tambour et cymbale, `Sons.roulement`, `Sons.etoile`). Candidats libres de Commons
  pour 120 évènements (`candidats_images.json`, licences relues par `illustrations_evenements.py`), gardés pour un usage futur.
- Carte présidentielle (demande de l'utilisateur, novembre 2026) : Emmanuel Macron, « édition Jupiter », remise une fois
  au joueur dont l'hémicycle réunit toutes les cartes de parlementaires et de ministres (objectif `hemicycle`, évènements
  exclus, Charles de Gaulle compris, cartes déposées pour une loi comprises) : `remettreCartePresidentielle` appelée par
  `reclamer(…, "hemicycle")`, état `trophee` (date), colonnes `trophee` et `trophee_rang` (rang d'arrivée, calculé à l'écriture
  par `appliquer`, relu par `/api/reclamer` pour la cérémonie), `presidentielle` du profil. Trophée hors collection : ni vendu,
  ni échangé, ni dissous, gardé même si des cartes partent ensuite. Interface : encart en tête de l'Hémicycle, seulement une
  fois la carte reçue (miniature ; ni silhouette ni avancement avant, demande de l'utilisateur), fenêtre `presidentielle-fenetre` (cérémonie : arrivée en tournoyant, roulement et fanfare ;
  ensuite contemplation), carte en couches 3D inclinées au doigt (`htmlPresidentielle`, `animerPresidentielle`, classes
  `p-…`) : ciel d'orage, drapeau tricolore translucide qui ondule (SVG `feTurbulence`), éclairs, cadre d'or qui pulse, portrait
  détouré (rembg, modèle isnet) dont la tête sort du cadre, `site/speciales/macron-jupiter.webp`. Photo : Commission
  européenne, sommet de l'ONU sur l'océan, Nice, 8 juin 2025, CC BY 4.0 (« Emmanuel Macron - June 2025.jpg » sur Commons),
  crédit affiché sous la carte (`CREDIT_PRES`) ; le portrait officiel de l'Élysée (© Présidence de la République, Soazig de La
  Moissonnière) n'est pas libre. Règlement à jour.
- Doubles réduits (demande de l'utilisateur, octobre 2026 : 10 % entre le 700e et le 1 500e paquet) : une carte déjà
  possédée ou déjà sortie dans le paquet est retirée dans la même rareté avec la probabilité `RELANCE_DOUBLE` (0,9) ;
  l'élu en exercice garanti, s'il est déjà possédé, laisse la place à une carte de la même rareté parmi toutes
  (`tirerActuel` ; le millier d'élus en exercice, presque tous possédés vers le 700e paquet, faisait l'essentiel des
  doubles). Raretés inchangées, aussi au serveur (même `regles.js`). Simulation de 1 500 paquets, douze joueurs : 0,1 %,
  0,7 %, 2,8 % et 9,9 % de doubles sur les paquets 1-100, 101-300, 301-700 et 701-1 500 (avant : 3, 9, 19 et 33 %) ;
  vérifié par le test (entre 7 et 13 % du 701e au 1 500e).
- Journée (demande de l'utilisateur, octobre 2026), en tête de l'ordre du jour (`majJournee`) : série de connexion « Choix »
  (`SERIE`, `reclamerSerie`, `choisirLot` : 10 voix, 1 commune parmi 3, 1 paquet, 25 voix, 1 parmi 5 peu communes ou mieux,
  2 paquets, 1 parmi 5 dont une épique ; cartes proposées jamais possédées ; un jour manqué redescend d'un palier, le
  lendemain du 7e on recommence ; lot à choisir en attente bloque le suivant ; cartes proposées en grand dans un carrousel
  sans recherche (`carrouselLot`, fenêtre `choix-lot` : glisser, flèches sur ordinateur, points), « Garder cette carte » ouvre
  la fenêtre `confirmer-lot`, « Confirmer mon choix » ou « Revenir aux cartes proposées », demande de
  l'utilisateur) ; objectifs du jour (`objectifsDuJour`,
  mêmes pour tous, tirés de la date : deux tâches de `TACHES` à 10 voix, comptées par les opérations des règles,
  `compter` (durcies à la demande de l'utilisateur, novembre 2026 : 6 ou 10 paquets, 10 cartes dissoutes, 15 nouvelles
  cartes, compteur `nouvelles`, questions, 3 récompenses), et des cartes recherchées à 1 paquet : plusieurs nouvelles cartes
  d'un thème (époque, Sénat, Gouvernement, femmes, rare ou mieux ; `cible` par thème, environ ce que donnent huit paquets,
  de 2 à 12) de plus que le compte noté au premier passage du jour, `preparerJour`, appelé à l'ouverture et par
  `ouvrirPaquet`) ; présentés dans le même cadre que la série, une case par objectif (`cases-objectifs`, demande de
  l'utilisateur). État `quotidien` (colonne `quotidien` de `joueurs`, écrite par `appliquer`), routes `POST /api/jour`,
  `/api/serie`, `/api/lot`, `/api/objectif-du-jour`. Le catalogue du serveur porte époque, chambres et sexe pour les thèmes.
  Pastille de l'ordre du jour : objectifs ordinaires plus lot et objectifs du jour à recevoir (`aReclamerDuJour`).
- Économie : Recyclage d'un exemplaire en trop : commune 1,
  peu commune 2, rare 5, épique 15, légendaire et hors catégorie 40, mythique 100 points ; 25 points font un
  paquet. Un paquet de doubles rapporte en moyenne 21 points : le prix doit rester au-dessus, sans quoi le
  recyclage créerait des paquets sans fin (vérifié par le test). Par défaut, seules les raretés commune à
  rare sont cochées pour le recyclage : les doubles plus rares serviront aux échanges entre joueurs.
- Rareté « unique » (demande de l'utilisateur, octobre 2026) : au-dessus de toutes, pour la seule carte de Charles de
  Gaulle (`CARTES_UNIQUES`, `cartes.py` ; jusque-là hors catégorie). Ajoutée en dernier dans `RARETES` (`export_jeu.py`)
  et `ORDRE` (`regles.js`) pour ne pas décaler les indices publiés ; poids de tirage 0,002 (`POIDS`, 0,004 jusqu'en novembre 2026 : quatre
  sorties sur 21 087 paquets, réduit à la demande de l'utilisateur), sous celui d'une mythique donnée (0,4 pour 95 cartes ;
  vérifié par le test), soit une carte sur 50 000 environ, un paquet sur 12 500 ; dissolution 250 voix ;
  cadre tricolore et or (`.r-unique`) ; en tête de « Toutes les cartes », avant le tri par score (demande de l'utilisateur).
- Paliers (`PALIERS`) hauts et modestes pour les législatures (50, 150, puis 250 à 800 par centaines, ajoutés à la demande
  de l'utilisateur, novembre 2026) et les départements (15, 40) ; « Remplir l'hémicycle » de 1 500 à 17 500 cartes au-delà de
  1 000 (même demande) : des
  paliers bas s'auto-entretenaient (simulation : la moitié des cartes dès le premier jour). Un test vérifie
  qu'un premier jour avec toutes les récompenses en cascade reste borné.
- Récompenses : les tâches simples paient en voix (premiers pas, 10 voix chacun ; « Remplir l'hémicycle » à 10, 25,
  50 et 100 cartes), les plus dures en paquets offerts (`PALIERS` : [seuil, quantité] ou [seuil, quantité, "voix"]).
  `reclamer` et `recompensesEnAttente` renvoient {paquets, voix}.
- Premiers pas, pour des récompenses rapides : premier membre du Gouvernement, premier député, premier sénateur,
  première femme parlementaire, premier élu en exercice, premier chef de l'État ou du Gouvernement, première
  carte de chaque rareté (rare à mythique), premier parlementaire de chaque époque (un paquet chacun) ; et
  « Remplir l'hémicycle » (10, 25, 50, 100, 250, 348, 577, 1000 cartes différentes). Bouton « Tout réclamer ».
- Objectifs : Quatre-vingts, Compagnons de la Libération, présidents de l'Assemblée, chaque législature
  (table `assemblees` de `jeu.json`), chaque département d'au moins cinq cartes. Paliers dans `PALIERS` ;
  la collection complète donne 5 paquets et a sa propre clé (`@complet`), pour ne se réclamer qu'une fois.
- Tests : `node tests/regles.test.js` (sans installation) ; `tests/api.test.js` contre un serveur local
  (`npx wrangler dev`, mode d'emploi en tête du fichier) ; parcours Playwright `tests/ui.test.js` (sans compte),
  `tests/ui-compte.test.js` (deux joueurs) et `tests/accueil.test.js` (première ouverture). Tous lancés par
  `.github/workflows/tests.yml` à chaque pull request et à chaque commit sur main (Wrangler et Playwright aux
  versions fixées, installés sur la machine de GitHub seulement) ; captures en artefact « captures ».

- Propositions de loi (demande de l'utilisateur, novembre 2026, sur le modèle des « SBC » de FIFA : garder ses cartes et
  donner de l'intérêt à la buvette) : déposer des cartes, les « cosignataires », qui remplissent des conditions (époque,
  département, législature, chambre, en exercice, femmes, rareté, Quatre-vingts, Compagnons, présidents de l'Assemblée),
  chaque carte pour une seule condition, autant de cartes que la somme des conditions ; plus de note minimale ni de place
  libre (demande de l'utilisateur, novembre 2026 : la note n'était pas claire), la valeur exigée s'écrit en conditions de
  rareté (« 1 rare ou mieux », « 1 épique ou mieux ») ; les cartes déposées quittent l'hémicycle. Seuls les Quatre-vingts sont
  expliqués sous la condition (`aideCondition`, sous-titre de l'objectif ; demande de l'utilisateur) ;
  présentation allégée, récompenses en texte sans pictogramme (même demande). Conditions croisées (demande de
  l'utilisateur, novembre 2026 : presque tout se remplissait dès 150 paquets) : une condition peut réunir plusieurs critères,
  tous exigés (`remplit`), « 2 sénatrices », « 1 élu de Côte-d'Or, rare ou mieux » (`libelleCondition` : sujet, complément,
  rareté ; « de cette époque » quand le sous-titre la nomme) ; lois de la semaine plus grosses. Cartes déposées (même
  demande) : elles comptent toujours pour les objectifs, comme acquises (état `deposees`, colonne `deposee` de
  `possessions`, migration unique `deposees-anciennes` lue dans le journal) ; une carte vendue ou échangée ne compte plus,
  sans quoi une même carte passée de main en main remplirait les objectifs de chacun. Lois rangées par
  thème (`THEMES_LOI`, difficulté de 1 à 4) : chaque jour (`loisDuJour`, graine de la date), loi de finances (10 communes ou
  peu communes contre 1 paquet, trois fois), ordinaire (6 cartes d'une époque dont une rare, 40 voix), régionale (5 d'un
  département actuel dont une rare, une femme, 2 paquets), organique (4 d'une législature dont une rare, 2 sénateurs, un
  membre du Gouvernement, une épique, 2 paquets et une carte parmi 3 épiques ou mieux) ; chaque semaine (graine de la
  semaine), une loi par époque (5 à 7 cartes, plus 2 rares et une épique de l'époque ; 1 paquet et une rare ou mieux à
  choisir), quatre d'institutions (Sénat avec 2 sénatrices, Gouvernement avec une femme et une épique, élus en exercice dont
  2 rares : 2 paquets ; parité avec 2 rares et une femme de la IVe République : 1 paquet et une rare ou mieux), trois de
  grandes figures (2 de la distinction, une épique de la distinction, légendaire pour le perchoir, une légendaire : 2 paquets
  et une épique ou mieux) et la loi constitutionnelle (11 cartes, dont une légendaire et une mythique ; toutes les deux semaines, `quinzaineDuJeu`,
  quinzaines comptées depuis le mardi 3 novembre 2026, état `quotidien.loisQuinzaine` ; 5 paquets, 50 voix et une légendaire ou
  mieux à choisir parmi 3, une mythique ayant été jugée de trop ; demande de l'utilisateur, novembre 2026, avant 3 paquets et une légendaire chaque semaine). Semaine du mardi au
  lundi (`semaineDuJeu`, même demande ; le lundi auparavant) ; date de fin affichée sur les lois de la semaine et de la quinzaine. Simulation (novembre 2026, sans dépôt préalable) : Quatre-vingts 0 % à 150 paquets, 38 % à 300 ;
  Libération 13 % puis 88 % ; constitutionnelle 19 % puis 88 % ; régionale 72 % à 150 ; les autres dès 150. Tout adopter en
  une semaine coûte 110 à 130 cartes, presque toutes des derniers exemplaires jusqu'à 300 paquets. Libellés courts (« 2 élus de cette
  législature », intitulé complet en sous-titre). Règles : `verifierLoi` (chaque carte remplit au plus une condition),
  `remplirLoi` (doubles d'abord ; favoris et vitrine jamais pris, sauf leurs doubles, `exclure`, demande de l'utilisateur,
  novembre 2026 ; cartes gardées en dernier ; « Remplir autrement » : hasard entre cartes
  de même coût et cartes de la proposition précédente écartées si possible, `aleatoire` et `precedents` ; six essais, puis
  repli sur le remplissage sans hasard, qui seul peut réussir quand une carte prise au hasard en prive une autre condition), `manquesLoi` (ce qui manque, condition par
  condition, affiché sur la carte de la loi avec un lien vers la buvette), `adopterLoi` (`quotidien.lois` pour le jour,
  `quotidien.loisSemaine` pour la semaine ; carte à choisir par le lot de la série du Gouvernement, refusée tant qu'un lot
  attend, bandeau « Une carte vous attend », retiré dès le choix fait : `majTout` redessine la page des lois si elle est
  ouverte, signalé par l'utilisateur, novembre 2026). Interface : mode d'emploi en un paragraphe (ouvert à la première visite,
  `hemicycle-lois-vu`), filtres par thème, cartes de loi ouvertes d'un toucher sur tout le rectangle (difficulté en étoiles
  et liseré de couleur, récompenses en pastilles, statut « Vous avez les cartes » ou « Il vous manque »), composition avec
  compteurs (conditions, cartes), choix d'une carte limité aux cartes éligibles, avec tri (rareté, score croissant ou
  décroissant, nom, doubles d'abord) et filtres (doubles, sans favoris ni gardées, rareté, époque) communs à toute
  fenêtre `choisirCarte` (`choix-tri`, `choix-filtre`),
  « Remplir pour moi » en tête, cases à remplir (doubles, derniers exemplaires et favoris signalés), barre d'adoption.
  Route `POST /api/lois` ; vue `vue-lois` du menu Plus (onglet
  « Lois » sur grand écran). Ouvertes à tous les comptes (demande de l'utilisateur, novembre 2026, après une mise au point réservée aux comptes
  Samsam et alh ; champ `lois` de l'état, toujours vrai). Annonce : notification unique à chaque joueur abonné, texte choisi par
  l'utilisateur, lien `vue:lois` qui ouvre l'onglet (`ouvrirLien`) ; les annonces se suivent dans `ANNONCES` (worker,
  `annoncerGouvernement`, une clé d'avancement par annonce dans `reglages`, `annonce-gouv` puis `annonce-lois`, un lot de 15 joueurs
  par heure entre 10 h et 20 h à Paris).

## Vocabulaire du jeu (références parlementaires)

Onglets : Séance (paquets du jour), Hémicycle (collection), Ordre du jour (objectifs, synthèse et rubriques
repliables, toutes repliées à l'ouverture (demande de l'utilisateur) ; un objectif par ligne : marque, titre, bouton « + gain » ou prochaine récompense, jauge pour ceux à compter ;
en-tête de rubrique sur une ligne, terminés/total et nombre à réclamer ; législatures et départements limités aux
huit plus avancés, `LIMITE_RUBRIQUE`, avec « Afficher les autres » ; départements cherchés par nom ou numéro, « 1 » et « 01 »
trouvant l'Ain, numéro affiché à côté du nom, `departements.json` chargé à la première ouverture), Buvette (sous-onglets Échanges : propositions en attente en fiches « Vous donnez / Vous recevez », et proposer ; Comptoir en
étals, grille de tuiles portrait, rareté, prix, vendeur, Acheter ou « Pas assez de voix » ; ses propres cartes en tête du
comptoir avec Retirer et les offres reçues sur l'étal même (plus de liste « Mes cartes au comptoir », demande de
l'utilisateur), puis « Vendre une carte » avec la tuile « Mettre une carte en vente » ; filtre « Pas dans votre hémicycle » du comptoir (`filtre-marche`, demande de l'utilisateur, novembre 2026 : cartes dont on n'a aucun exemplaire, ses propres annonces toujours en tête) ;
Historique : échanges terminés, ventes et achats au comptoir, par mois, filtre Tout / Échanges / Comptoir, cartes nommées
avec miniature ; `GET /api/annonces` renvoie aussi les achats, index `annonces_acheteur`), Amis, Plus : six onglets sur téléphone ; Duels est dans le menu Plus (demande de l'utilisateur : onglets gardés à leur taille) ; le menu Plus ouvre cinq vues, Duels, Mon siège (chiffres et vitrine en six cases, libellé du
pseudo une fois connecté), « Toutes les cartes » (catalogue complet, cartes non obtenues grisées),
Règlement (règles et sources) et Paramètres (infos du compte, déconnexion et suppression, thème sombre, clair ou comme
l'appareil gardé dans le navigateur, notifications, contact, mentions légales). Pas de pied de page. Au-delà de 1 260 px
de large (1 180 avant l'onglet Duels), ces cinq vues sont des onglets (`onglet-large`) et « Plus » disparaît ; sur iPhone, la barre d'onglets du bas est recalée à la fermeture du clavier (Safari la laissait au milieu de
l'écran, signalé par l'utilisateur, novembre 2026 : `visualViewport`, sortie d'un champ) ; sur ordinateur, la barre d'onglets se
fixe en haut de l'écran une fois l'en-tête passé (`nav-flottante`, demande de l'utilisateur : changer d'onglet à tout
moment, après un paquet). Après le dernier paquet, le récapitulatif propose « Revenir en séance » et « Voir mon hémicycle ». Boutons du récapitulatif (« Ouvrir un autre paquet ») fixés au bas de l'écran, au-dessus des onglets
(`actions-recap`, demande de l'utilisateur, octobre 2026 : il fallait descendre sous les cinq cartes). Série de connexion et
objectifs du jour en mode clair : fond clair, cases blanches, texte foncé (illisibles sur le bordeaux translucide).
Hémicycle : les pastilles du haut filtrent (favoris, doubles, une rareté) et se désélectionnent au second toucher ;
le bouton « Voir mes doubles » pose le même filtre (`doubles`) ; l'échange de voix contre un paquet n'y figure pas
(Séance et encart des voix seulement, demande de l'utilisateur) ; toucher une carte l'ouvre en grand (`apercu`) avec ses exemplaires, la dissolution de ses doubles (`dissoudre`,
`POST /api/dissoudre`) ou, sans double, de la carte elle-même avec sa valeur en voix (`tout`, confirmation demandée ;
retirée de la vitrine), la vente au comptoir et « Mettre en vitrine » ou « Retirer de ma vitrine » (vitrine pleine : choix de la carte à
remplacer, qui cède sa case, demande de l'utilisateur) ; tri par défaut par rareté puis par score. Sélection multiple (demande de l'utilisateur, octobre 2026) : bouton « Sélectionner »,
cases sur les cartes, barre du bas (« Tout sélectionner » des cartes affichées, « Garder un exemplaire de chaque » coché par
défaut, total en voix), `dissoudreSelection` des règles (200 cartes au plus, une ligne de journal), `POST /api/dissoudre` avec `cartes`
et `garder` ; les cartes sorties de la collection quittent la vitrine.
Cartes gardées (« Ne pas dissoudre », demande de l'utilisateur, octobre 2026) : bouton de la barre de sélection et de la grande
carte, état `gardes` (1 000 au plus, `garderCartes`, colonne `gardes` de `joueurs`, `POST /api/gardes`) ; leurs doubles sortent
du compte de l'atelier, de la dissolution par rareté et du filtre des doubles, mention « gardée » sur la carte, filtre « Cartes
gardées » ; dans l'atelier, « Ne pas dissoudre » à côté de « Dissoudre » garde d'un coup les doubles des raretés cochées
(demande de l'utilisateur : un simple bouton, pas la sélection) ; la dissolution choisie carte par carte reste possible. Reflets de l'unique, des mythiques et
légendaires toutes les 6, 8 et 11 s (rapprochés à la demande de l'utilisateur, octobre 2026, après 8, 11 et 15 s), dégradé sans répétition pour que la carte reste nette entre deux passages.
Première ouverture (`demarrerAccueil`, étape gardée dans `hemicycle-accueil`) : fenêtre d'accueil (créer un compte,
recommandé ; ouvrir ses cartes dans le navigateur ; « J'ai déjà un compte ») ; après le compte, tutoriel
d'installation selon l'appareil (iPhone : bouton Partager puis « Sur l'écran d'accueil » ; Android et ordinateur :
invitation `beforeinstallprompt` ou menu du navigateur) ; puis visite guidée (`ETAPES_VISITE`) qui éclaire chaque
élément et attend certains gestes (ouvrir le paquet, retourner la carte, finir le paquet). Au récapitulatif du deuxième paquet
ouvert sur l'appareil (`paquetTermine`, compteur `hemicycle-paquets-ouverts`), une fois (`hemicycle-preferences`) et
jamais pendant la visite, la fenêtre `preferences` propose le thème et l'activation des notifications (demande de
l'utilisateur). Les tests du navigateur
posent `hemicycle-accueil = fait` pour passer l'accueil. Pendant la visite, rien ne défile (`recentrer` suspendu) :
la classe `presentation` de `html` resserre l'interface le temps de la visite seulement (séance et découverte
sans défilement sur 390 × 844) ; hors visite, les tailles habituelles, jugées plus lisibles par l'utilisateur.
Cadrage des portraits (demande de l'utilisateur, novembre 2026 : recadrer les photos) : règle commune centrée, calée à 20 % du
haut ; images très hautes (photos en pied, tableaux) remontées à 8 % ou 3 % selon leurs proportions, lues au chargement (`cadrer`) ;
cadrage choisi à l'œil par Claude pour les photos de Commons en largeur, `data/cadrages.json` : fichier -> [cx, cy, zoom] (centre du
visage en fractions de l'image ; l'image est placée en absolu, agrandie, visage centré un peu au-dessus du milieu, vignette de
500 px au-delà d'un zoom de 1,4), null (règle commune confirmée) ou « retirer » (image qui ne représente pas la personne : plaque de
rue, vue aérienne, scène de meeting ; la carte revient aux initiales) ; exporté dans la table `cadrages` de `jeu.json` (`CADRAGES`) ;
revue complète, novembre 2026 : 536 photos en largeur, 275 cadrages, 249 confirmées, 12 retirées ; `dimensions_portraits.py` (workflow, reprise de 10 minutes) mesure les fichiers de Commons et
liste dans son rapport ceux en largeur ou très hauts, à revoir ; `revue_portraits.py` (workflow, après lui) dépose dans `data/revue_portraits/` la vignette de
250 px de chaque photo en largeur sans cadrage décidé, avec un index, et efface celles dont le cadrage est décidé (position
choisie, ou « 50% 20% » pour confirmer la règle commune), pour une revue à l'œil par Claude ; depuis le conteneur de Claude, l'API de Commons répond trop souvent
429. Portraits : vignettes Wikimedia en largeur standard (330 px ; 320 px est refusé, 400), connexions ouvertes d'avance,
portraits Wikimedia et Sénat demandés en CORS et gardés par le service de travail (cache `hemicycle-portraits`,
800 au plus) ; ceux de l'Assemblée, sans CORS, restent au cache du navigateur (une réponse opaque gonflerait le
quota et risquerait l'effacement des données du site, collection locale comprise). Un toucher sur les voix ouvre un encart qui explique leur usage. Choix d'une carte
(vitrine, vente, lots d'un échange) : fenêtre `choisirCarte` en miniatures, favoris d'abord ; à la vente, toute la
collection y figure, les cartes verrouillées grisées avec leur raison. Buvette et Ordre du jour allégés : pas de
paragraphes d'introduction, historique et objectifs déjà reçus repliés. Pendant la découverte d'un
paquet et son récapitulatif, les questions au Gouvernement sont masquées. Pendant la découverte (`decouverte`, du
déchirement au récapitulatif), l'ordre du jour, sa pastille et le rappel de la séance restent figés : rien ne dévoile dès la
première carte ce que la dernière débloque ; un paquet déchiré ou une carte affichée n'est jamais remplacé par
`afficherPaquet()` appelé ailleurs (réclamation, dissolution), seulement par ses boutons (`afficherPaquet(true)`) (demande de
l'utilisateur, octobre 2026 : le paquet disparaissait après un passage par l'ordre du jour).
Classements (demande de l'utilisateur, novembre 2026, après un premier classement retiré : les meilleurs joueurs, pas
seulement ceux qui ont le plus de cartes) : vue `vue-classement` du menu Plus (onglet large « Classements »), menu déroulant
(`type-classement`, prestige par défaut à chaque chargement, demande de l'utilisateur) : prestige de la collection (valeurs de dissolution des cartes
différentes), légendaires et plus, victoires au jeu du Gouvernement (obtenues en jouant soi-même : contre l'ordinateur ou un joueur au hasard,
seulement celles du lanceur de la partie, le propriétaire du gouvernement adverse n'ayant pas joué ; entre amis, les deux ;
demande de l'utilisateur), duels gagnés, voix gagnées au comptoir, objectifs
atteints, cartes différentes ; vingt premiers, les trois premiers sur un podium (deuxième, premier, troisième ;
médailles et socles or, argent, bronze, reflet, `podium-classement`, demande de l'utilisateur), noms sans soulignement, rang du joueur (« vous ») même hors des vingt,
pseudo qui ouvre le profil. Serveur : `GET /api/classements?type=` (`CLASSEMENTS`, liste complète gardée dix minutes dans le
cache du Worker, `--var CLASSEMENT_SANS_CACHE:1` pour les tests) ; colonnes `prestige`, `rares`, `differentes` de `joueurs`
tenues par `appliquer` (`chiffresCollection`, cartes possédées et déposées) : lire `possessions` à chaque classement
coûterait trop de lignes ; un compte inactif depuis la mise en service reste à zéro jusqu'à sa prochaine opération, un
échange ou une vente n'est compté qu'à l'opération suivante. Ouverts à tous les comptes (demande de l'utilisateur, novembre 2026,
après une mise au point réservée ; champ `classements` de l'état, toujours vrai). Ordre du menu voulu par l'utilisateur :
prestige, cartes différentes, légendaires, Gouvernement, objectifs, duels, comptoir. Dissoudre des doubles (recyclage) rapporte des voix, la
monnaie du jeu (« acheter des voix est parfaitement réglementaire ») ; à la buvette, les joueurs échangent
des cartes et se les vendent au comptoir. Pas plus de termes : compte, connexion et échanges gardent des mots
simples (« prendre séance » et consorts ont été écartés). Les noms de code (fonctions, API, base, champ
`points`) gardent les termes techniques. Les voix restent visibles en haut à droite. Pendant la découverte d'un
paquet, toucher la carte la retourne (plus de bouton Verso) ; « Précédente » et « Suivante » naviguent ; l'étoile
la met en favori (`favoris` de l'état, 300 au plus, `basculerFavori` ; colonne `favoris` et `POST /api/favori` côté
serveur), filtre « Mes favoris » dans l'Hémicycle. Pas de zoom au double toucher
(`touch-action: manipulation`).
Sons (demande de l'utilisateur, novembre 2026) : fabriqués par le navigateur (Web Audio, objet `Sons` d'`index.html`, aucun
fichier) : déchirement du paquet (centaines de craquements brefs en deux élans, un premier bruit lisse ne sonnait pas comme une
déchirure), retournement d'une carte, note selon la rareté (rien pour commune et peu commune, carillon rare et épique, fanfare
légendaire et hors catégorie, plus ample mythique et unique) ; réglage « Sons » des Paramètres (`hemicycle-sons`, actifs par défaut).

## Serveur : comptes, échanges, marché

- Gratuit dans les limites des plans de base de Workers et D1. Le serveur juge tout : tirages (aléa
  cryptographique), recyclage, objectifs, échanges, marché. Le navigateur sans compte garde le mode local.
- Intégrité : chaque écriture est une variation sous contraintes de la base (`CHECK` sur possessions, points,
  paquets du jour ; clés uniques des paliers réclamés et des clôtures d'annonce ou d'échange), dans un lot D1
  exécuté comme une transaction. Une demande croisée viole une contrainte et n'écrit rien (409). SQLite
  vérifie les `CHECK` d'une insertion avant le conflit : un retrait de cartes est donc toujours un `UPDATE`
  sur une ligne vérifiée au préalable (les lignes de possession ne sont jamais supprimées).
- Mots de passe : étirés dans le navigateur (PBKDF2-SHA-256, 600 000 tours, sel « hemicycle|pseudo »), le
  serveur ne garde que SHA-256(sel aléatoire + preuve) ; le calcul lent hors du Worker tient dans la limite de
  10 ms de calcul du plan gratuit. Pas de récupération de mot de passe faute d'envoi d'e-mails. Changement dans Paramètres
  (`POST /api/mot-de-passe`, ancien vérifié, 10 essais par quart d'heure, sel neuf, autres sessions fermées). En cas
  d'oubli, réinitialisation à la main par l'éditeur dans la console D1 (nouveau sel et empreinte de la preuve d'un
  mot de passe provisoire, sessions et tentatives du joueur effacées), après s'être assuré de l'identité du joueur.
- Reprise de la collection locale à l'inscription, une fois : décision de l'utilisateur (octobre 2026), les cartes
  reprises sont des cartes ordinaires, vendables et échangeables, alors que le serveur ne peut pas vérifier une
  collection locale (risque accepté : un joueur peut s'écrire des cartes dans son navigateur avant l'inscription).
  Colonne `importes` gardée à 0 (migration unique `importes-liberes`, table `reglages`) ; paliers déjà atteints
  marqués réclamés ; voix reprises aussi (demande de l'utilisateur, octobre 2026), 1 000 au plus (`MAX_VOIX_REPRISES`) ;
  paquets offerts non repris. Une carte en vente est « réservée », verrouillée. Depuis novembre 2026 (faille exploitée : la
  collection du navigateur, jamais vidée, a été reprise par sept comptes secondaires d'un même joueur, 159 à 422 cartes et
  jusqu'à 220 voix chacun, puis donnée au compte principal) : 50 exemplaires au plus, les plus communs d'abord
  (`MAX_CARTES_REPRISES`), plus de voix (`MAX_VOIX_REPRISES` à 0), collection du navigateur vidée après la reprise.
- Monnaie du marché : les voix (champ `points`), gagnées en dissolvant des doubles. Pas d'argent réel.
- Voix dans les échanges (demande de l'utilisateur, octobre 2026) : colonnes `voix_donne` et `voix_recoit` d'`echanges`,
  d'un seul côté, une carte au moins dans l'échange ; vérifiées à la proposition pour celui qui donne (pas pour l'autre,
  ce serait dévoiler son solde), virées à l'acceptation sous la contrainte `points >= 0`, qui annule tout l'échange.
- Contre-offres au comptoir (demande de l'utilisateur, octobre 2026) : table `offres` (`AUTOINCREMENT`, clôture `offre`),
  prix de 1 au prix demandé moins un, une offre en attente par acheteur et par annonce (index unique partiel, la nouvelle
  remplace l'ancienne : `remplacee`), 20 au plus par acheteur, voix non retenues (vérifiées à l'acceptation) ; acceptée
  (`cloreOffre`), elle vaut achat au prix offert (`prix` de l'annonce réécrit, pour l'historique et les prix médians) ;
  achat, retrait ou offre acceptée closent les autres (`offresCaduques`, statut `caduque`). Routes
  `POST /api/annonces/:id/offre`, `POST /api/offres/:id/(accepter|refuser|annuler)` ; offres reçues et faites dans
  `GET /api/annonces` (`offres`, `mesOffres`), compte `offres` de `/api/attente` ajouté à la pastille de la buvette.
  Notifications : offre reçue (vendeur), offre acceptée ou refusée (acheteur).
- Alertes de vente (demande de l'utilisateur, octobre 2026) : bouton « M'avertir quand elle est en vente » de la grande
  carte ouverte depuis « Toutes les cartes » seulement (`apercu(id, true)`, pas depuis l'hémicycle), table `alertes` (50 par joueur), `GET` et `POST /api/alertes` ; à la mise en
  vente, notification à chaque joueur qui guette la carte (200 au plus, après la réponse). Le nom de la carte, envoyé par
  le navigateur, ne sert qu'au texte de la notification de ce joueur (le catalogue du serveur n'a pas les noms).
- Lignes lues (limite gratuite de D1 : 5 millions par jour) : `appliquer` garde l'état écrit (`env.etatEcrit`), la
  réponse ne relit donc pas la collection (mesure, joueur de 300 cartes : 745 lignes par paquet avant, 372 après) ;
  pastilles d'attente relues seulement quand la page est visible. Mesurer : `wrangler dev --var MESURE_LECTURES:1`,
  en-tête `x-lignes-lues` de chaque réponse.
- Catalogue du serveur : membres des objectifs codés en plages et décodés à la demande ; le catalogue n'est
  chargé que par les routes qui en ont besoin (environ 12 ms au premier chargement, en cache ensuite).
- D1 accepte au plus 100 paramètres par requête (le serveur local n'a pas cette limite) : insertions groupées par
  `insertionsGroupees`. L'inscription avec reprise part en un seul lot (transaction) ; un compte resté vide
  (aucune possession, aucun journal) est repris par une nouvelle inscription avec le même mot de passe.
- Concurrence des opérations des règles : version du joueur incrémentée dans le même lot ; une insertion dans la
  table `garde` (contrainte `ok = 0`) n'a lieu que si la version a changé (`changes() = 0`) et annule tout.
- Échanges (demande de l'utilisateur, novembre 2026) : `GET /api/joueurs/:pseudo` renvoie aussi `possede` (cartes de son
  hémicycle, même lecture que ses exemplaires libres) ; le choix des cartes à donner s'ouvre sur « Absentes de l'hémicycle de
  … » et dit sous chaque carte si l'autre l'a déjà ; celui des cartes à recevoir, sur « Absentes de mon hémicycle » (options
  `filtres`, `defaut` et `marque` de `choisirCarte`, passées par `lot`).
- Choix d'un ami (échange, duel) : une seule rangée de pastilles (initiale, pseudo) qui défile de côté (`rangeeAmis`, demande de
  l'utilisateur : le nuage de puces était lourd), au-dessus du champ de pseudo.
- Amis (table `amis`, une ligne par sens) : `GET /api/amis`, `POST /api/amis/(demander|accepter|retirer)` ; une demande
  croisée vaut acceptation, retirer efface les deux sens (refus, annulation, fin d'amitié) ; `GET /api/amis` renvoie
  aussi `vitrines` (trois premières cartes de la vitrine de chaque ami, lues dans la même ligne, sans lecture de plus).
  Onglet Amis : ajout en une ligne, fiche par ami (pastille de couleur tirée du pseudo, aperçu de la vitrine qui ouvre
  le profil, Échanger, Défier, Retirer en lien discret), demandes reçues mises en avant ; « Vous connaissez peut-être » :
  `suggestions` de `GET /api/amis`, amis d'amis sans lien avec le joueur, les plus d'amis en commun d'abord (6 au plus).
  « Qui a cette carte ? » (demande de l'utilisateur, octobre 2026) : champ de l'onglet Amis, six cartes proposées par nom,
  puis les amis qui l'ont (`GET /api/amis/carte?carte=`, exemplaires et libres) avec « Lui demander », qui ouvre l'échange
  avec la carte déjà demandée (`proposerEchangeA(pseudo, carte)`) ; même liste sous la grande carte (« Chez vos amis »).
  Identifiants de carte acceptés par ces routes : `ID_CARTE` (tirets compris, cartes « G- » du Gouvernement).
- Notifications (Web Push, RFC 8030 et 8292) : poussée sans contenu, signée VAPID (ES256, clés créées à la première
  demande et gardées dans `reglages`) ; le texte attend dans `notifications` et le service de travail le lit
  (`GET /api/notifications`, qui le supprime). Abonnements par appareil (`abonnements`, services de poussée connus
  seulement), préférences « buvette » (échanges, amis, défis de duel, ventes, offres, alertes de vente) et « réserve » ; plus de
  notification de résultat de duel (retirée à la demande de l'utilisateur, octobre 2026 : le défi et son refus restent). Déclencheur planifié horaire
  (`triggers.crons` de `wrangler.jsonc`, `scheduled`) : réserve pleine, une fois par remplissage (`reserve_vue`),
  seulement si la moitié au moins de la réserve s'est remplie depuis le dernier paquet (`RESERVE_MIN_AVIS` ; un paquet
  ouvert d'une réserve pleine la remplissait en une heure, d'où une notification presque à chaque paquet) ; un
  message identique non lu est remplacé ; testé par `api.test.js` (`wrangler dev --test-scheduled`).
  Signature vérifiée contre FCM (jeton juste : 410 pour un abonnement inconnu ; jeton faux : 403). Sur iPhone,
  seulement dans l'application installée sur l'écran d'accueil.
- Codes (demande de l'utilisateur, octobre 2026) : saisis dans Mon siège (`POST /api/code`, 10 essais par quart d'heure,
  casse indifférente), créés par l'éditeur dans la console D1, table `codes` (`voix`, `paquets` offerts, `cartes` en
  liste JSON d'identifiants, `limite` d'utilisations et `fin` facultatives, « 2026-12-31 » valant jusqu'au soir UTC) ;
  `codes_utilises` (clé code + joueur) : une fois par compte. Choix de cartes (demande de l'utilisateur, octobre 2026) : champ `choix` ({choix, raretes}) d'un code de
  `worker/codes.js` et colonne `choix` de `codes` : une carte à garder parmi trois, comme les lots de la série du Gouvernement
  (`offrirChoixGouv` des règles, lot `quotidien.gouv.lot`, `choisirLotGouv`), carrousel ouvert aussitôt ; refusé tant qu'un
  lot attend ; code d'essai local « essai-choix ». Exemple :
  `INSERT INTO codes (code, voix, paquets, cartes, limite, fin) VALUES ('NOEL2026', 50, 2, '["4567"]', 100, '2026-12-31');`
  Méthode retenue par l'utilisateur : il donne les codes voulus et leurs récompenses, Claude les ajoute dans
  `worker/codes.js` (empreinte SHA-256 du code en minuscules, `node scripts/code.js "CODE"`, jamais le code en clair, ni
  dans le dépôt ni dans les messages de commit ou de PR ; note sur l'usage du code), puis PR et fusion : le code marche
  dès le déploiement, recopié dans D1 à la première saisie (récompenses et limites suivent ensuite le fichier). Tests :
  `--var CODE_ESSAI:1` du Worker local ajoute le code d'essai « essai-depot ».
- Détenteurs (demande de l'utilisateur, octobre 2026) : sous la grande carte (`apercu`, Hémicycle et « Toutes les cartes »),
  nombre de comptes qui en ont au moins un exemplaire, sans dire lesquels (`GET /api/detenteurs?carte=`, sans connexion,
  index `possessions_carte`, cache de dix minutes) ; une carte cédée sort de la collection, les objectifs déjà
  réclamés restent acquis, et elle n'est pas grisée dans « Toutes les cartes » (demande de l'utilisateur) : `deja` de
  l'état, cartes dont la ligne de possession est à zéro (jamais supprimée), lue avec les autres par `chargerEtat`. Comparaison en texte dans le navigateur (`majCatalogue`) : les identifiants Sycomore du catalogue
  sont des nombres, ceux du serveur du texte, et les cartes cédées restaient grisées (signalé par l'utilisateur, novembre 2026).
- Sanctions (demande de l'utilisateur, novembre 2026, après les comptes secondaires de Misterpopovic) : colonne `sanction` de
  `joueurs`, JSON écrit par l'éditeur dans la console D1, `{"fin": date ISO, "buvette": true, "recharge": minutes, "message":
  texte}` ; sans effet passé `fin` (`sanctionActive`). `buvette` : échanges proposés ou acceptés, ventes, achats et offres refusés
  au joueur et avec lui (`verifierBuvette`, 403) ; `recharge` : réserve rechargée d'un paquet toutes les `recharge` minutes (champ
  `recharge` de l'état, `intervalle` des règles, jamais plus rapide que `RECHARGE_MS`) ; `message` : écran à chaque ouverture tant
  que dure la sanction (`montrerSanction`, fenêtre `sanction`), mesures et date de fin rappelées sous le texte.
- Migrations uniques : `MIGRATIONS` (worker), notées dans `reglages`.
- Colonnes ajoutées après la mise en service : déclarées dans `COLONNES` (worker), ajoutées à la volée.
- Vitrine (six cases, chacune remplie ou vidée à part, enregistrée aussitôt ; ordre changé par glisser-déposer à la souris
  ou au doigt, événements de pointeur, `glisserVitrine`, `touch-action: none` sur les cases pleines), profil, prix du comptoir
  (dernières ventes, médiane par rareté), compteur d'attente (échanges reçus, demandes d'ami, duels à jouer), suppression du
  compte, formulaire de contact (table `messages`, effacée après un an) ; signalement de pseudo retiré à la demande de
  l'utilisateur (octobre 2026 ; table `signalements` gardée pour les lignes déjà écrites, effacées avec le compte).
  Modération des pseudos : `MOTS_INTERDITS` (cherchés dans le pseudo) et `NOMS_RESERVES` (pseudo entier).
  Lire les messages : console D1 du tableau de bord Cloudflare.
- Site : application installable (`manifest.webmanifest`, `sw.js` réseau d'abord, copie hors connexion ; icônes
  écrites par `scripts/icone.py` : éventail de trois cartes bleue, blanche et rouge sur fond de marbre, choisi par
  l'utilisateur, avec une version « maskable » réduite pour la zone sûre d'Android ; changer `CACHE` dans `sw.js`
  à chaque changement d'icône ; nouvelle version : chaque réponse de l'API porte l'identifiant du déploiement
  (`x-version`, liaison `CF_VERSION_METADATA` de `wrangler.jsonc`, route `/api/version` sans base) ; la page retient celui de
  son chargement et, s'il change (déploiement, données de la nuit), se recharge au premier moment sûr, changement d'onglet
  ou retour au premier plan (`/api/version` au plus une fois par minute), hors découverte d'un paquet, visite guidée,
  fenêtre ouverte ou saisie, puis rouvre l'onglet demandé (`hemicycle-vue` de `sessionStorage`) ; demande de
  l'utilisateur, octobre 2026 : une page restée ouverte faisait tourner l'ancien code face au nouveau serveur),
  polices servies par le site (`site/polices/`, licence OFL), page `mentions.html` (mentions légales,
  conditions d'utilisation, dont l'interdiction de vendre cartes, voix ou comptes contre de l'argent hors du jeu,
  confidentialité ; date de la version des sources, Licence Ouverte 2.0, lue dans `maj.json`, écrit par `export_jeu.py`,
  aussi dans le champ `maj` de `jeu.json` et affichée dans le Règlement). `jeu.json` pèse 6,5 Mo mais 1 Mo compressé par Cloudflare.
- Limites connues : un joueur peut ouvrir plusieurs comptes et faire passer leurs cartes vers un seul
  (inscriptions limitées à 100 par heure et par adresse IP, connexions à 300 par quart d'heure et par adresse, pour ne
  pas gêner les connexions partagées ; 10 essais par quart d'heure et par pseudo) ; pas de modération des pseudos.

## Prochaines tâches

0. Jeu du Gouvernement (décidé avec l'utilisateur, octobre 2026) : 50 thèmes (environ 36 politiques publiques et 14
   territoires ; thèmes historiques écartés), dix annoncés, sept tirés ; gouvernement d'un Premier ministre (« chef » dans le code) et huit ministres
   (cinq gouvernements enregistrés au plus, le premier offert, 10 voix les suivants) ; force = stature (1 à 5, score, un point de moins sans mandat
   parlementaire) + 2 par étoile de spécialité (3 à l'origine) (1 : cinq ans dans la commission liée ou élu de la région ; 2 : présidence
   de la commission ou secrétariat d'État ; 3 : ministre du domaine) + liens (même département, même parti que le chef,
   même gouvernement réel, a servi sous le chef ; +1 chacun, +3 au plus) ; plafond de stature 24 ; gouvernement adverse
   visible, choix cachés ; 49.3 une fois (stature du chef ajoutée) ; égalité : stature puis années de mandat ; premier à
   quatre manches. Mise contre un ami, série 1 à 5 contre un joueur au hasard ou l'ordinateur. Lien de parité non tranché.
   Validé par l'utilisateur : 34 thèmes de politiques publiques (dont Relations avec le Parlement, étoiles par les
   fonctions dans les chambres) et 16 territoires (13 régions actuelles, Paris, Outre-mer, Français de l'étranger) ; années
   en commission comptées depuis juin 2002 seulement (symétrie) ; lacune acceptée des ministres d'avant 1944.
   Règles partagées dans `site/gouvernement.js` (force, liens, plafond, manche ; réglages `ETOILE`, `PLAFOND_STATURE`,
   `LIENS_MAX`), simulation `node scripts/simulation_gouvernement.js [parties]` (collections tirées par `regles.js`,
   réglages par variables d'environnement). Mesure (octobre 2026, 100 parties par duel) : à 3 points par étoile, spécialiste
   trois étoiles contre vedette sans étoile 98 %, mythiques et légendaires composés contre collection sans légendaires 47 %,
   égalités après départage 0,9 % ; à 2 points, 90 % et 53 %. Retenu : 2 points par étoile (décision de l'utilisateur,
   octobre 2026 : le spécialiste reste favori, la vedette garde une chance avec ses liens et le 49.3).
   Jeu (octobre 2026) : ouvert à tous les comptes (demande de l'utilisateur, après une mise au point réservée à quatre
   testeurs ; champ `gouvernement` de l'état, toujours vrai pour un compte). Annonce (même demande) : notification unique
   `ANNONCE_GOUV` (premier gouvernement offert, récompenses de la série) à chaque joueur dont un appareil accepte une
   notification (buvette ou réserve), par la tâche horaire entre 10 h et 20 h à Paris, par lots de 15 joueurs, avancement
   dans `reglages` (`annonce-gouv`, « fini » à la fin ; `annoncerGouvernement`, `--var ANNONCE_TOUTE_HEURE:1` pour les
   tests). Pour un compte, l'onglet Gouvernement prend la place d'Amis, qui passe dans le menu Plus (classe
   `gouv-ouvert` de `html`, `vuesPlus`, pastille d'amis sur Plus et sur l'entrée du menu ; accès retenu dans le navigateur,
   `hemicycle-gouv`, pour placer les onglets dès le chargement, `majAccesGouv` n'agissant qu'une fois `/api/moi` lu) ; menu
   Plus toujours ouvert par le profil (Mon siège) ; au-delà de 1 420 px, les vues de Plus en onglets. Mode clair vérifié
   (fonds clairs, verts et rouges assombris).
   Tables `gouvernements` (cinq, 10 voix la création, recomposition gratuite, postes vacants si une carte quitte la
   collection) et `parties` (modes `ordi`, `hasard`, `ami` ; statuts `preparation`, `propose`, `en-cours`, `fini`, `refuse`,
   `annule`, `expire` ; camps figés au choix, coups [ministre, 49.3] jugés par `site/gouvernement.js`). Contre l'ordinateur :
   un gouvernement réel (chef et membres qui ont servi sous lui, `site/fiches/gNN.json`), niveau = palier de la série
   (`imprevu`, part du vivier composée pour les thèmes ; simulation, joueur régulier : 71, 63, 61, 55, 44 et 36 % de
   victoires des paliers 0 à 5). Contre un joueur : gouvernement enregistré d'un autre joueur, joué par l'ordinateur, au moins aussi fort que le gouvernement
   de l'ordinateur tiré pour la même partie (colonne `force` de `gouvernements` : note moyenne sur 60 tirages de thèmes fixes,
   `forceGouvernement`, calculée à l'enregistrement, au passage pour les anciens ; mesure : ordinateur de 56 à 75, médiane 66,
   à tous les paliers), tiré au hasard parmi eux, sinon l'ordinateur joue (demande de l'utilisateur, novembre 2026 : un joueur
   gagnait 89 % de ses parties au hasard et a encaissé 131 séries en quelques jours, gains laissés ; pas de plafond quotidien), son
   propriétaire jamais averti du résultat (demande de l'utilisateur, octobre 2026) (repli sur l'ordinateur si aucun). Une partie de série à la fois ; l'adversaire est vu
   avant le choix du gouvernement, renoncer vaut défaite. Série (refaite à la demande de l'utilisateur, octobre 2026 :
   récompense reçue à la fin de la série, cartes à choisir) : `SERIE_GOUV` de `regles.js` (15 voix, une carte parmi 3 rares ou
   mieux, 1 paquet (paliers 2 et 3 échangés à la demande de l'utilisateur, novembre 2026), une parmi 3 épiques ou mieux et un paquet, une parmi 3 légendaires ou mieux et deux paquets) ;
   après une victoire, encaisser (`encaisserSerieGouv`, `POST /api/gouvernements/encaisser`, la série repart de zéro) ou
   continuer (choix explicite, demande de l'utilisateur, octobre 2026 : « Continuer » en bouton principal, « Encaisser » discret
   avec confirmation ; le seul bouton doré « Encaisser » faisait encaisser chaque victoire), la défaite fait tout perdre ; premier palier
   à 15 voix trois fois par jour de Paris, ensuite une carte commune tirée au hasard, sans choix, ajoutée aussitôt (`tirerPalier1`, une carte déjà possédée retirée jusqu'à deux fois, une fois en paquet : environ 17 % de doubles pour une collection de la moitié des communes, 27 % en paquet ; demande de l'utilisateur, novembre 2026 : la carte à choisir, toujours nouvelle et sans limite, permettait de finir le jeu par le seul palier 1 ; auparavant une carte parmi 3 communes ou peu communes) (`PALIER1_VOIX_PAR_JOUR`,
   `PALIER1_CARTE`, `lotPalier`, compteur `p1` de `quotidien.gouv`, `palier1Voix` de `serieGouv` ; demande de l'utilisateur, novembre
   2026 : un joueur encaissait chaque première victoire et ouvrait des paquets avec les voix) ; complète au palier 5, encaissée d'elle-même ; cartes d'un lot à choisir tirées parmi les seules cartes jamais possédées, et, si les raretés demandées sont épuisées (toutes les légendaires et mythiques déjà possédées), complétées parmi toutes les raretés sauf l'unique (`propositions`, demande de l'utilisateur, novembre 2026 : plus rien n'était proposé au palier 5) ; un lot vide laissé par l'ancienne règle est refait au premier passage du jour (`reparerLots`, appelé par `preparerJour`, `POST /api/jour` à chaque chargement de la page ; le carrousel d'un lot vide relance ce passage) ; pas de limite d'encaissements par jour
   (trois à l'origine, limite retirée à la demande de l'utilisateur) ;
   carte choisie dans le carrousel du lot (`choisirLotGouv`, `POST /api/gouvernements/lot`) ; état `quotidien.gouv`,
   écrit par `appliquer` dans le même lot que la clôture de la partie (`liees`). Interface refaite (demande de l'utilisateur) :
   règles en tutoriel illustré de neuf écrans, explication avant le dessin (fenêtre `tuto-gouv`, `ecransTuto`, ordre voulu par
   l'utilisateur : principe, former son gouvernement et limite de stature, deux qualités d'une carte, liens (quatre cas), force
   (formule, même ministre sur deux thèmes), une manche (trois ministres), la partie (frise), le 49.3, la série ; lisible sur
   téléphone) ; « Premier ministre » partout dans l'interface (« chef » seulement dans le code) ; premier gouvernement offert,
   les suivants à 10 voix même après suppression de tous (`prixGouvernement`, colonne `gouv_formes`, garde de concurrence ; migration unique
   `gouv-formes-anciens` pour les comptes d'avant la colonne, sans quoi supprimer leur dernier gouvernement rendait le
   suivant gratuit ; les colonnes sont désormais ajoutées avant les migrations), ouvert de lui-même
   à la première visite puis par « Comment jouer ? » (demande de l'utilisateur : règles beaucoup plus claires) ; échelle de la
   série (`echelleSerie`) aussi sur la page de résultat, paliers dépassés grisés, palier atteint en or, prochain en pointillé ;
   récapitulatif des manches en tableau (`recapManches` : thème, ministres face à face, forces, résultat, 49.3 signalé) ;
   49.3 sous la liste des ministres ; suggestions en tête du
   choix d'une carte (`suggerer` : thèmes apportés à l'équipe, liens avec le chef et l'équipe, stature qui laisse de quoi
   pourvoir les autres postes ; pour le chef, stature et cartes du joueur qui ont servi sous lui), couverture de l'équipe
   (thèmes étoilés, points forts) ; rubriques dépliées gardées au rendu (`replisOuverts`) ; choix des cartes en liste triable (stature, étoiles, liens avec l'équipe, parti,
   années de mandat, compétence sur un thème) et filtrable par parti, parti affiché sur chaque ligne, fenêtre `choix-ministre`
   (demande de l'utilisateur) ; « Compléter pour moi » (demande de l'utilisateur : toujours le meilleur gouvernement avec
   les cartes et les postes restants) : `meilleurChef` si le Premier ministre manque, puis `composerMieux` (`gouvernement.js`) :
   note moyenne sur 60 tirages équilibrés de dix thèmes (forces affectées aux thèmes, liens compris, plus la stature du chef),
   évaluation rapide (`evaluateur` : liens précalculés, thèmes étoilés seulement), vivier (meilleurs par thème et par
   stature, liés au chef par stature), glouton puis échanges d'un et de deux ministres, relances dans 0,6 s ; mesure
   (octobre 2026) : égale à une recherche exhaustive sur sept collections sur huit, note réelle de 60 à 80 contre 42 à 50
   pour l'ancienne composition, une à quatre secondes de calcul ; croix pour retirer une carte ; liens écrits en clair
   (« +1 a gouverné avec … », `avec` de `liens`) ; adversaire montré par stature et compétences, sans forces ; 49.3 en joker doré sobre
   (léger reflet, demande de l'utilisateur) ; barre d'envoi collante ; chaque manche révélée en grand (fenêtre `revelation`, détail des forces ;
   manches déjà vues gardées dans `hemicycle-manches-vues`). Entre amis : mise
   comme aux duels, paquets pris d'abord dans la réserve puis dans les paquets offerts (`retenirMise` des règles, par
   `appliquer`, demande de l'utilisateur, novembre 2026 ; gains et remboursements en paquets offerts), coups à son rythme ou en direct (demande de l'utilisateur, octobre 2026) : présence par partie (colonnes
   `vu_a`, `vu_b`, notées à chaque consultation, au plus toutes les 5 s ; « en direct » si l'adversaire l'a consultée depuis moins
   de 15 s, `enDirect`), page de la partie relue seule (2,5 s en direct, 6 s sinon, page visible), coup adverse révélé aussitôt ;
   bandeau de tour (`bandeauTour` : « À vous de jouer » doré, « En attente de … » avec point vert en direct) ; notification
   de coup seulement si l'adversaire n'a pas la partie ouverte, avec le score ; notifications à lien (colonne `lien` de
   `notifications`, « partie:12 ») : la toucher ouvre la partie (service de travail : message à la page ouverte, sinon
   `?ouvrir=`) ; rappel dans l'application hors de la partie (`appel-gouv`, défi reçu ou coup à jouer) ; rapidité (demande de
   l'utilisateur) : colonne `signal` de `joueurs`, augmentée par `notifier` à chaque événement, relue toutes les 5 s page visible
   (`GET /api/signal`, une ligne) ; s'il change, compteurs, rappel et partie ouverte relus aussitôt ; à chaque poussée, le service
   de travail prévient la page ouverte ; `attente` relue de toute façon toutes les 120 s ; thème d'une manche révélé quand la précédente est jouée des deux côtés ; tâche
   horaire `expirerParties` (défi oublié remboursé, partie en cours close au bout de trois jours, la manche jouée d'un
   seul côté lui revenant). Le serveur lit les fiches découpées (`site/fiches/pNNN.json`, 256 paquets par empreinte
   FNV-1a, `paquetDeFiche`) : le fichier complet coûterait 40 ms de calcul par requête. Routes `GET/POST /api/gouvernements`,
   `POST /api/gouvernements/:id/supprimer`, `GET/POST /api/parties`, `GET /api/parties/:id`,
   `POST /api/parties/:id/(gouvernement|coup|refuser|annuler|abandonner)` ; `attente` compte `gouvernement`.

1. Application en service. À confirmer par l'utilisateur : l'éditeur reste anonyme dans `mentions.html`
   (article 1-1 de la loi du 21 juin 2004, texte officiel non consulté, Légifrance refusant les requêtes
   automatiques), ce qui suppose que Cloudflare connaisse son identité. Écarté pour l'instant : adresse
   e-mail vérifiée (récupération du mot de passe, frein aux comptes multiples).
2. Portraits : 6 600 cartes sans portrait, surtout avant 1870 (un tiers de couverture pour la Révolution et les
   monarchies constitutionnelles) ; Wikidata, Sycomore, Sénat, Assemblée, Wikipédia et Commons (P180) épuisés.
   Piste non retenue : catégorie Commons de la personne (Wikidata P373), 396 cartes sans portrait, surtout des
   signatures numérisées des Archives nationales.
3. Cumul de mandats dans une même fonction (souhaité par l'utilisateur, novembre 2026, à faire plus tard, barème inchangé
   pour l'instant) : aujourd'hui chaque liste ne compte qu'une fois par carte. Ajouter des points pour un second mandat de
   chef de l'État (piste : une part des 70 points, la moitié par exemple, ces cartes étant déjà en tête ; mandats à compter
   d'après la source officielle de la liste `chef-etat`) et pour une seconde présidence de l'OPECST (piste : 3 points ; Villani
   et Henriet l'ont présidé deux fois, d'après l'open data de l'Assemblée). Mesurer l'effet sur les raretés avant de choisir.
4. Lacunes connues, faute de source officielle structurée : conseillers de la République (1946-1948 ; le Sénat publie
   aussi leurs fiches, `senateurs-4eme-republique/senatl.html`, 718 noms, même méthode possible), gouvernements antérieurs à 1944, villes des circonscriptions avant 2012,
   fonctions au sein de l'Assemblée avant juin 2002 (seuls les comptes rendus de séance en PDF les portent ;
   leur lecture lèverait la règle de symétrie).
5. Questions laissées en suspens par l'utilisateur (novembre 2026) : ajouter les hors catégorie (180 membres du Gouvernement
   sans mandat, 40 voix) aux cartes à choisir des paliers 4 et 5 du jeu du Gouvernement ; compléter un lot dont les raretés
   sont épuisées par des épiques puis des rares plutôt que par le tirage ordinaire (surtout des communes aujourd'hui).
