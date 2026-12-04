# Révision — Brouillons TTP 2026

Ce fichier est à la racine du repo (hors de `docs/`) : il ne se synchronise pas dans GitBook.

**Total : 62 screenshots, 99 points à confirmer.**

Toutes les nouvelles pages ont `hidden: true`. Retire la ligne quand une page est prête à publier.

Recherche rapide : `grep -rn "SCREENSHOT REQUIS\|À CONFIRMER" docs/`

## Sections OneNote non extraites

Le lecteur OneNote web a arrêté de charger les sections en cours de route. Ces sections n'ont **pas** été lues; les pages correspondantes sont basées sur Notion, sur la doc 2026 existante et sur la doctrine générale :

- 2.0 Caporal (intro), 3.0 Caporal Chef (intro), 4.0 Sergent (intro)
- 4.1 Comms II, 4.2 Small-Team Tactics II, 5.3 Small-Team Tactics III
- 4.3 Centaure, 4.4 Sniper-Spotter, 4.5 Drone, 4.6 JTAC, 5.2 Pilote
- 5.0 / 5.1 Team Leader, 6.0 SL-HQ, 6.1 METT-TC, 6.2 TLP, Planifier un Convois
- 7.0 Zeus, 7.1 Déroulement d'une Mission, Références, Checklists, Mortiers, Mod Features, 8.x

## PP1 — Soldat — 19 screenshots, 24 à confirmer

### `pp1-linfanterie/soldat/exercices/q-sdt-e2-tir-de-combat.md`

- [ ] ⚠️ Nom du champ de tir et distances disponibles sur la map de training (cibles mobiles de `cgqc_rangeTools`?).

### `pp1-linfanterie/soldat/exercices/q-sdt-e3-identification-et-feux.md`

- [ ] ⚠️ Utiliser des munitions d'entraînement (simunitions) pour la portion avec des joueurs comme cibles?

### `pp1-linfanterie/soldat/exercices/q-sdt-e4-grenades-et-lat.md`

- [ ] ⚠️ Zone de la map de training où il y a des véhicules cibles et un endroit pour lancer des grenades.

### `pp1-linfanterie/soldat/grenades-et-lance-roquettes.md`

- [ ] 📸 Grenade en main, prête à lancer, avec l'indicateur à l'écran (s'il y en a un).
- [ ] 📸 Icône d'inventaire de chaque grenade frag disponible dans l'arsenal Moderne.
- [ ] 📸 Écran de fumée déployé entre une équipe et un bâtiment ennemi.
- [ ] 📸 Tireur LAT en position, binôme qui vérifie derrière lui. Idéalement une vue de côté avec la zone de backblast illustrée.
- [ ] 📸 Vue dans la mire du LAW, armé, avec la distance réglée.
- [ ] ⚠️ Mécanique de lancer dans Reforger avec notre modpack :
- [ ] ⚠️ Modèles disponibles dans le kit Moderne (M67? autre?), leur délai et leur rayon. La doc A3 avait la V40 (offensive, légère) et la M67 (défensive, lourde).
- [ ] ⚠️ Est-ce qu'il y a des flashbangs dans le kit Moderne? Si non, retirer cette section.
- [ ] ⚠️ ACE Backblast est inclus dans `cgqc_ace_dev`? Taille de la zone (longueur/angle) et effet dans un espace clos. La doc officielle d'ACE ne donne pas ces valeurs.
- [ ] ⚠️ (liste dans la page)
- [ ] ⚠️ Est-ce que l'AT4 (M136) ou un autre LAT est disponible dans le kit Moderne? Si oui, ajouter une section avec ses variantes de munitions. L'ancien tableau A3 de l'AT4 :

### `pp1-linfanterie/soldat/le-binome-et-le-fireteam.md`

- [ ] 📸 Deux joueurs en binôme sur le terrain, l'un qui couvre pendant que l'autre bouge. Idéalement avec le DUI visible pour montrer la même couleur.
- [ ] 📸 Interaction sur le torse d'un blessé montrant les options Drag / Carry.
- [ ] 📸 Radar DUI en jeu avec une escouade complète, les 4 couleurs visibles et la liste des noms.
- [ ] 📸 Vue du dessus (caméra GM) d'un fireteam en position de sécurité, chacun orienté vers un secteur différent. Ajouter des flèches de secteur au montage si possible.
- [ ] ⚠️ Basé sur la doc officielle d'ACE Carrying. Confirmer que le module est bien inclus dans `cgqc_ace_dev` et que le keybind par défaut n'a pas été changé.
- [ ] ⚠️ Ordre et couleurs repris de la doc A3. Valider que l'affichage dans Reforger suit la même logique, et si l'icône de quelqu'un qui parle est différente.

### `pp1-linfanterie/soldat/promotion-caporal.md`

- [ ] ⚠️ Nombre minimum de missions, délai minimum comme Soldat, ou vote interne?

### `pp1-linfanterie/soldat/qualifications/q-sdt-qualification-de-soldat.md`

- [ ] ⚠️ Nom et code de la qualification (Q-SDT est une proposition).

### `pp1-linfanterie/soldat/securite-couverture-et-dissimulation.md`

- [ ] 📸 Le ping ACE Finger vu par le binôme, pointant un bâtiment ou un contact.
- [ ] 📸 Comparaison côte à côte : un soldat derrière un buisson (dissimulation) vs derrière un mur de béton (couverture).
- [ ] 📸 Même soldat derrière un muret, 3 images : posture trop haute (tête et torse exposés), bonne hauteur (juste l'arme et les yeux), et penché sur le côté.
- [ ] ⚠️ Keybinds par défaut à valider dans *Options → Controls* : Abaisser l'arme (Ctrl double-tap?) et Cran de sûreté (Delete?). Ajouter au besoin dans [Keybinds](../cadet/keybinds.md).
- [ ] ⚠️ Basé sur la doc d'ACE Finger. Confirmer que le module est dans `cgqc_ace_dev`, le keybind, et la portée configurée sur notre serveur.
- [ ] ⚠️ Pénétration des matériaux dans Reforger : quels murs/clôtures sont réellement traversés par les balles avec notre modpack (`cgqc_rhs` / `cgqc_grs`)? Un test rapide au champ de tir donnerait des exemples concrets à ajouter ici.
- [ ] ⚠️ Keybinds par défaut de Reforger, tirés de listes communautaires (pas de doc officielle BI). Valider en jeu, et vérifier si `cgqc_animation` change quelque chose.
- [ ] ⚠️ Le passage « bloc moteur / carrosserie » est une règle générale. Valider le comportement réel des véhicules dans Reforger avec notre modpack.

### `pp1-linfanterie/soldat/tir-de-combat.md`

- [ ] 📸 Schéma de la trajectoire d'une balle vs la ligne de visée (on peut réutiliser l'image de la doc A3 si elle est générique).
- [ ] 📸 L'affichage de l'arme en bas à droite avec la distance de zérotage visible (ex. 300 m).
- [ ] 📸 Vue à travers une optique BDC du kit Moderne (ex. ACOG/équivalent), avec une cible alignée sur une marque de distance. Identifier le modèle exact de l'optique.
- [ ] 📸 Arme appuyée sur un muret avec l'indicateur d'appui visible à l'écran.
- [ ] 📸 Un schéma ou une image par type de feu (3 au total). Les schémas de la doc A3 peuvent probablement être réutilisés.
- [ ] 📸 Diagramme frontal / oblique / flanc / enfilade (réutiliser celui de la doc A3).
- [ ] 📸 Diagramme espace mort / défilement (réutiliser celui de la doc A3).
- [ ] ⚠️ Keybinds *Sight Range Up / Down* tirés de listes communautaires. Valider en jeu, et préciser quelles armes du kit Moderne ont une mire fixe (non ajustable).
- [ ] ⚠️ Distance fiable sur une cible debout avec un fusil standard du kit Moderne. La doc A3 disait 300-400 m; à valider au champ de tir avant de le remettre.
- [ ] ⚠️ Confirmer que Reforger simule bien le tir depuis le canon (et non depuis la caméra) avec nos armes.
- [ ] ⚠️ Comportement réel avec ACE Medical Hitzones (si inclus) et l'armure de notre modpack.
- [ ] ⚠️ Keybind *Rest weapon / Deploy bipod* par défaut dans Reforger, et si l'équivalent du Ctrl+C de A3 (appui partiel) existe avec notre setup.
- [ ] ⚠️ Reforger de base n'a **pas** de bouton pour retenir son souffle (des mods l'ajoutent). Est-ce que notre modpack en a un? Sinon, retirer cette étape.

## PP1 — Caporal — 26 screenshots, 29 à confirmer

### `pp1-linfanterie/caporal/anti-char-mat-hat.md`

- [ ] 📸 Les lanceurs MAT et HAT du kit Moderne côte à côte (vue d'inventaire ou arsenal).
- [ ] 📸 Vue dans l'optique du lanceur MAT, avec les graduations de distance visibles.
- [ ] 📸 Interface de visée du lanceur HAT avec une cible verrouillée.
- [ ] ⚠️ Quels lanceurs MAT et HAT sont dans le kit Moderne (Carl Gustaf? RPG-7? Javelin? autre?). Les sections ci-dessous sont à remplir pour chaque lanceur réellement disponible. La doc A3 couvrait le NLAW, le MAAWS Mk4 et le Javelin avec leurs keybinds A3.
- [ ] ⚠️ Section à remplir pour le lanceur MAT du kit Moderne :
- [ ] ⚠️ Section à remplir pour le lanceur HAT du kit Moderne s'il y en a un :

### `pp1-linfanterie/caporal/comms-ii-procedures-radio.md`

- [ ] 📸 Interface de la radio longue portée (152 ou équivalent) dans Reforger, avec le canal et la fréquence visibles.
- [ ] ⚠️ Radios longue portée disponibles dans le kit Moderne (`cgqc_radio` / RHS), leur portée réelle sur nos maps, et comment changer de fréquence/canal dans Reforger. La doc A3 décrivait l'interface ACRE (boutons de volume/canal), qui ne s'applique plus.
- [ ] ⚠️ Plan de fréquences repris de la doc A3. Valider qu'il est toujours utilisé avec notre setup Reforger.
- [ ] ⚠️ Ajouté d'après le manuel de communication du 1st RRF (ordre voix → radio → messager → signal visuel). Valider l'ordre standard du CGQC.
- [ ] ⚠️ Est-ce qu'on peut ajuster la portée de la voix dans Reforger avec notre setup (la doc A3 utilisait Tab + molette avec ACRE)? Sinon, adapter cette section : la seule option serait de couper le vive-voix (T) et de passer à la 343.

### `pp1-linfanterie/caporal/cqb-combat-en-milieu-clos.md`

- [ ] 📸 Un stack de 4 joueurs le long d'un mur à côté d'une porte, numérotés 1 à 4.
- [ ] 📸 Séquence de 3 images : le slice à 30°, 60° et 90° vu de la position du 1-man (ou un schéma vu du dessus).
- [ ] 📸 Schémas vus du dessus : single stack et split stack, avec les directions d'entrée de chaque joueur.
- [ ] 📸 Schémas vus du dessus : corridor en T, coin en L, intersection en T.
- [ ] ⚠️ Signal non verbal par interaction (tape sur l'épaule) : existe-t-il dans Reforger avec notre setup?
- [ ] ⚠️ Méthodes de breach disponibles dans Reforger (portes verrouillées? crochetage? charges de breach?).
- [ ] ⚠️ Comment marquer une pièce clear dans Reforger (chemlight? autre?).
- [ ] ⚠️ Est-ce que les flashbangs sont disponibles dans le kit Moderne? Sinon, retirer ou adapter les étapes qui en parlent.
- [ ] ⚠️ Sections et tableau ajoutés d'après le manuel MOUT du 1st RRF. Valider ce qui est disponible dans Reforger (chemlights? IR?) et les conventions de couleur du groupe. Le 1st RRF utilise aussi un « status check » à rebours (*« 4 up, 3 up, 2 up, 1 up »*) avant l'entrée — à comparer avec notre signal du 2-man.

### `pp1-linfanterie/caporal/landnav-i-navigation-terrestre.md`

- [ ] 📸 La carte Reforger zoomée avec un carré de 100 m mis en évidence et sa coordonnée à 6 chiffres annotée.
- [ ] 📸 La boussole en main avec la lecture ACE (azimut + direction) visible.
- [ ] 📸 Le menu de création de marqueur sur la carte Reforger.
- [ ] ⚠️ Confirmer qu'aucun mod de notre setup n'affiche la position du joueur sur la carte (GPS, BFT, etc.), et dans quels rôles il y en a un si c'est le cas.
- [ ] ⚠️ Intervalle entre les lignes de contour sur nos maps.
- [ ] ⚠️ Keybinds de la boussole dans Reforger (K? K maintenu?). Avec ACE Compass, prends la boussole en main et vise (clic gauche par défaut) pour afficher l'azimut et la direction cardinale.
- [ ] ⚠️ Dans Reforger avec notre setup : comment placer un marqueur, qui le voit (canaux?), comment le déplacer ou le supprimer, et si on peut dessiner sur la carte et partager les dessins.
- [ ] ⚠️ Comment l'ouvrir et l'utiliser, et s'il y a un outil pour mesurer les distances. La doc A3 utilisait Simple Map Tools et MapTools Remastered (distance, ligne de vue, relief), qui n'existent pas dans Reforger.
- [ ] ⚠️ Est-ce qu'on peut tracer des lignes sur la carte Reforger pour faire l'intersection? Sinon, adapter la méthode (rapporteur + marqueurs).

### `pp1-linfanterie/caporal/med-ii-soins-et-evacuation.md`

- [ ] 📸 Un soldat qui tire un blessé (drag) et un autre qui le porte (carry), avec un troisième qui couvre.
- [ ] 📸 L'action d'emprunter l'IFAK d'un blessé.
- [ ] ⚠️ Avec ACE Carrying dans Reforger : vitesse réelle de chaque méthode, si on peut tirer avec une arme pendant le drag ou le carry, et si le carry demande de commencer par un drag (comme dans A3). Actions sur le torse du blessé, relâcher avec Ctrl+X (doc ACE).
- [ ] ⚠️ Section à écrire à partir de `cgqc_medical` : le système d'IFAK partagé (emprunter / rendre un IFAK sur un blessé), ce que le Caporal peut faire de plus que le Soldat, et ce qui reste réservé au CLS et au Medic. La doc A3 (section 2.6 First-Aid) ne couvrait que les deux points ci-dessus.

### `pp1-linfanterie/caporal/promotion-caporal-chef.md`

- [ ] ⚠️ Critères exacts pour Caporal-Chef (missions minimum, délai, évaluation écrite?). La doc A3 mentionnait un formulaire d'évaluation obligatoire pour tous les Caporaux et plus.

### `pp1-linfanterie/caporal/qualifications/q-cpl-qualification-de-caporal.md`

- [ ] ⚠️ Nom et code de la qualification (Q-CPL est une proposition).

### `pp1-linfanterie/caporal/rapports-contact-et-ace.md`

- [ ] 📸 Vue à la boussole dans Reforger, montrant comment lire un azimut pour un rapport de contact.
- [ ] 📸 Tableau visuel du code de couleur de l'ACE report (l'image de la doc A3 peut être réutilisée).

### `pp1-linfanterie/caporal/small-team-tactics-i.md`

- [ ] 📸 Un soldat en silhouette sur une crête (skyline) vs le même soldat juste sous la crête.
- [ ] 📸 Vue du dessus d'un fireteam en sécurité 360, avec les secteurs de chacun et la MG sur l'axe principal.
- [ ] 📸 Schémas du bounding successif et en alternance (vue du dessus).
- [ ] 📸 Schémas du center peel et du side peel.
- [ ] 📸 Schéma vu du dessus d'une traversée délibérée de route : sécurités côté proche et côté éloigné.
- [ ] 📸 Vue du dessus d'un fireteam dans chaque formation : colonne, colonne décalée, wedge, en ligne.
- [ ] ⚠️ Section ajoutée d'après le manuel du 1st RRF (*Linear Danger Areas*). Valider les méthodes et les termes à utiliser au CGQC.
- [ ] ⚠️ Modes de déplacement de Reforger et leur vitesse (marche, jogging, sprint, arme baissée). La doc A3 avait un tableau des vitesses avec ses keybinds (Ctrl+C, double C…), qui ne s'appliquent plus.

### `pp1-linfanterie/caporal/vehicules-et-convois.md`

- [ ] 📸 Un fireteam qui embarque dans un véhicule du kit Moderne, avec le leader qui attend à l'extérieur.
- [ ] 📸 Interface radio / intercom d'un véhicule du kit Moderne.
- [ ] 📸 Vue du dessus d'un véhicule avec les secteurs de chaque passager (la figure MRAP de la doc A3 peut être refaite avec un véhicule Reforger).
- [ ] 📸 Vue du dessus (caméra GM) d'un convoi de 4 véhicules en arête de poisson, puis en coil.
- [ ] 📸 Une image de chaque véhicule ennemi courant (char, BMP, BTR, BRDM ou équivalents Reforger) et des véhicules alliés du kit Moderne.
- [ ] ⚠️ Régulateur de vitesse / limiteur dans Reforger (la doc A3 utilisait Insert/Delete + Ctrl+molette)?
- [ ] ⚠️ Intervalle des lignes de contour sur nos maps Reforger (le calcul ci-dessus suppose 10 m).
- [ ] ⚠️ Toute cette section doit être réécrite pour Reforger. La doc A3 décrivait l'intercom ACRE (Crew / PAX, knob WORK, racks AN/VRC-110), qui n'existe plus. À documenter :
- [ ] ⚠️ Réparation sur le terrain dans Reforger avec notre setup : qui peut réparer, avec quel outil, et quelles pannes sont réparables? Est-ce que le remorquage existe?
- [ ] ⚠️ Quels véhicules ennemis sont présents dans nos factions OPFOR actuelles? Ajuster la liste.

## PP2 — Spécialistes et Leadership — 15 screenshots, 39 à confirmer

### `pp2-specialistes-et-leadership/2ic-second-en-commandement.md`

- [ ] ⚠️ Rang associé au 2iC (Caporal-Chef? Sergent?). Dans la doc A3, le chapitre Sergent présentait le Sergent comme le pont entre l'infanterie et le commandement, typiquement 2iC ou membre d'une équipe de reconnaissance.
- [ ] ⚠️ Quelle radio pour le 2iC dans le kit Moderne (la doc A3 parlait d'une 148).

### `pp2-specialistes-et-leadership/README.md`

- [ ] ⚠️ Rangs associés à PP2 (Caporal-Chef → Sergent?), et qualifications par rôle ou une seule qualification PP2.

### `pp2-specialistes-et-leadership/combat-lifesaver.md`

- [ ] 📸 L'inventaire médical standard du CLS dans l'arsenal Moderne.
- [ ] ⚠️ Ce que le CLS peut faire de plus qu'un Soldat avec `cgqc_medical` et ACE Medical pour Reforger (sang / solutés? médicaments? restrictions par rôle?), et le contenu de son sac.
- [ ] ⚠️ Comportement réel de chaque type de blessure dans ACE Medical pour Reforger (Core, Circulation, Breathing, Hitzones selon ce qui est dans `cgqc_ace_dev`). Comment réveiller un blessé stable? La doc A3 mentionnait la gifle, les sels d'ammonium et l'épinéphrine.
- [ ] ⚠️ Tableau à refaire avec les valeurs d'ACE Medical pour Reforger. Les valeurs ci-dessous viennent d'ACE3 (Arma 3) et **ne s'appliquent probablement plus**.

### `pp2-specialistes-et-leadership/equipage-blinde-centaure.md`

- [ ] 📸 Vue du tireur dans le véhicule blindé principal, avec le réticule et l'affichage de distance.
- [ ] 📸 Un blindé en position hull-down derrière une crête.
- [ ] ⚠️ Véhicules blindés disponibles dans le kit Moderne et leurs postes d'équipage. Fonctionnement du système de conduite de tir (télémètre, correction automatique?) dans Reforger — la doc A3 décrivait le FCS d'Arma 3 (touche T, mode AUTO), qui ne s'applique plus.

### `pp2-specialistes-et-leadership/ingenieur.md`

- [ ] 📸 Le loadout de l'ingénieur dans l'arsenal Moderne : détecteur, explosifs, outils.
- [ ] 📸 Pose d'une charge sur une porte ou un véhicule, avec le menu de déclencheur visible.
- [ ] 📸 Réparation d'une roue ou du moteur d'un véhicule, avec l'action à l'écran.
- [ ] ⚠️ Outils de l'ingénieur dans le kit Moderne (détecteur de mines? outil de réparation? charges et détonateurs?), et si ACE Explosives est inclus dans `cgqc_ace_dev`.
- [ ] ⚠️ Fonctionnement du détecteur dans Reforger avec notre setup (préparation, activation, signal). La doc A3 décrivait le détecteur ACE3 (connecter un casque, activer par interaction, désactivé dès qu'on sort l'arme).
- [ ] ⚠️ Dans Reforger vanilla, n'importe quel soldat peut désarmer une mine. Est-ce qu'on restreint ça à l'ingénieur avec notre setup? Faut-il un outil?
- [ ] ⚠️ Procédure exacte dans Reforger (actions, déclencheurs disponibles), l'annonce standard du groupe, et la liste des explosifs du kit Moderne. Ancienne liste A3 : mine M14 (antipersonnel), charge M112 et M112×4 (démolition), Claymore M18A1 (directionnelle), SLAM M4A1 (multi-usage).
- [ ] ⚠️ Section à écrire : comment réparer un véhicule dans Reforger avec notre setup (outil, pièces réparables, roues, chenilles, incendie, carburant). Voir aussi [Véhicules et Convois - Véhicule down](../pp1-linfanterie/caporal/vehicules-et-convois.md).

### `pp2-specialistes-et-leadership/jtac.md`

- [ ] 📸 Le JTAC qui marque une cible avec son équipement.
- [ ] ⚠️ À écrire pour Reforger :
- [ ] ⚠️ Format standard du groupe. Proposition basée sur une version simplifiée du *9-line* :
- [ ] ⚠️ Procédure de correction utilisée avec nos mortiers (voir aussi la section mortiers de la doc A3 « WIP Arès - Mortiers »).

### `pp2-specialistes-et-leadership/machine-gunner.md`

- [ ] 📸 Le MG du kit Moderne déployé sur bipied, en position couchée derrière un couvert.
- [ ] ⚠️ Armes de mitrailleur disponibles dans le kit Moderne, et leurs capacités (chargeurs, bipied, changement de canon / surchauffe?).

### `pp2-specialistes-et-leadership/marksman.md`

- [ ] 📸 Le fusil de Marksman du kit Moderne avec son optique.
- [ ] 📸 Vue dans les jumelles avec un soldat mesuré sur la graduation en mils.
- [ ] ⚠️ Armes et optiques de Marksman du kit Moderne, et si ACE Ballistics / ACE Scopes sont utilisés (vent, température, tourelles). La doc A3 utilisait la Range Card, le Kestrel et l'ATragMX d'ACE3, qui ne s'appliquent probablement plus.
- [ ] ⚠️ Est-ce que le vent et la température affectent la balistique dans Reforger avec notre setup? Si non, simplifier cette section à la distance seulement.
- [ ] ⚠️ Taille d'un personnage dans Reforger, et graduations en mils des jumelles et optiques du kit Moderne.
- [ ] ⚠️ Est-ce que des optiques du kit Moderne (ou OPFOR récupérables) ont un télémètre stadiamétrique?

### `pp2-specialistes-et-leadership/operateur-de-drone.md`

- [ ] 📸 L'interface de pilotage du drone, avec une position ennemie visible.
- [ ] ⚠️ Tout ce qui est propre au jeu est à écrire pour Reforger :

### `pp2-specialistes-et-leadership/pilote.md`

- [ ] 📸 Un hélicoptère de transport en approche sur une LZ marquée par fumée.
- [ ] ⚠️ Section à compléter pour Reforger : appareils disponibles dans nos missions, commandes de vol recommandées (souris/clavier, HOTAS), et notions de vol de base. La section pilote de la doc A3 (5.2) était marquée WIP.
- [ ] ⚠️ Côté sûr pour sortir de chaque appareil du kit (rotor arrière).

### `pp2-specialistes-et-leadership/principes-de-leadership.md`

- [ ] ⚠️ Page adaptée des *Unit Leadership Principles* de UNITAF. Ajuster au ton et aux valeurs du CGQC.

### `pp2-specialistes-et-leadership/qualifications/README.md`

- [ ] ⚠️ Une qualification par rôle (proposé ici) ou une seule qualification PP2? Codes Q-XX proposés.

### `pp2-specialistes-et-leadership/qualifications/q-2ic-2ic.md`

- [ ] ⚠️ Exercices spécifiques à créer pour ce rôle.

### `pp2-specialistes-et-leadership/qualifications/q-cls-combat-lifesaver.md`

- [ ] ⚠️ Exercices spécifiques à créer pour ce rôle.

### `pp2-specialistes-et-leadership/qualifications/q-dm-marksman.md`

- [ ] ⚠️ Exercices spécifiques à créer pour ce rôle.

### `pp2-specialistes-et-leadership/qualifications/q-eng-ingenieur.md`

- [ ] ⚠️ Exercices spécifiques à créer pour ce rôle.

### `pp2-specialistes-et-leadership/qualifications/q-mg-machine-gunner.md`

- [ ] ⚠️ Exercices spécifiques à créer pour ce rôle.

### `pp2-specialistes-et-leadership/qualifications/q-tl-team-leader.md`

- [ ] ⚠️ Exercices spécifiques à créer pour ce rôle.

### `pp2-specialistes-et-leadership/small-team-tactics-ii.md`

- [ ] 📸 Schéma vu du dessus du drill 2 : base de feu, élément de manœuvre, direction de l'assaut et déplacement du feu.
- [ ] ⚠️ La section 4.2 de la doc OneNote (12 pages) n'a pas pu être extraite. Ce brouillon est basé sur les principes de base des drills d'infanterie : à comparer avec l'original et à compléter.
- [ ] ⚠️ Ajouté d'après les *battle drills* du 1st RRF. Valider les termes (anglais ou français) à utiliser au CGQC.
- [ ] ⚠️ Drills et terminologie standard du groupe (numérotation, calls exacts). Voir aussi [Objectifs Typiques](../references/objectifs-typiques.md).

### `pp2-specialistes-et-leadership/sniper-spotter.md`

- [ ] 📸 L'équipe Sniper/Spotter en position d'observation, camouflée.
- [ ] 📸 Vue dans l'optique de précision avec le réticule en mils et le réglage de tourelle visible.
- [ ] ⚠️ Équipement de l'équipe Orion dans le kit Moderne : fusil de précision, optique, longue-vue, télémètre, radio longue portée, tenue de camouflage.
- [ ] ⚠️ Est-ce que ACE Ballistics / ACE Scopes sont utilisés (tourelles en mils ou MOA, vent, température)? Comment ajuster les tourelles de l'optique de précision du kit Moderne?
- [ ] ⚠️ Format de rapport standard du groupe pour les équipes de reconnaissance (SALUTE? autre?). À ajouter ici.

### `pp2-specialistes-et-leadership/team-leader.md`

- [ ] ⚠️ La section 5.1 de la doc OneNote était marquée WIP et n'a pas pu être extraite. Rang associé au TL (Adjudant selon la doc A3?).
- [ ] ⚠️ Comment assigner une radio à une oreille dans Reforger avec `cgqc_radio` (le menu radio de Comms I a une option Gauche / Centre / Droite avec T).

## PP3 — Commandement — 2 screenshots, 7 à confirmer

### `pp3-commandement/README.md`

- [ ] ⚠️ Rangs associés à PP3 (Adjudant-Maître et plus?), et les sections OneNote 5.3, 6.0, 6.1, 6.2 et « Planifier un Convois », qui n'ont pas pu être extraites : ces pages sont basées sur la doctrine générale et doivent être comparées à l'original.

### `pp3-commandement/gestion-du-risque.md`

- [ ] ⚠️ Page adaptée du *Risk Management* de UNITAF.

### `pp3-commandement/planifier-un-convoi.md`

- [ ] 📸 Exemple de carte de planification de convoi : route principale, alternative, CP numérotés et points de ralliement.
- [ ] ⚠️ Canal radio standard pour les convois (la doc A3 suggérait le canal 1 HQ, ou les canaux 6 et 7 pour plusieurs convois).

### `pp3-commandement/small-team-tactics-iii.md`

- [ ] 📸 Vue du dessus d'une escouade en colonne, en ligne et en wedge.
- [ ] ⚠️ La section 5.3 de la doc OneNote n'a pas pu être extraite. Brouillon basé sur la doctrine générale.

### `pp3-commandement/squad-leader-et-hq.md`

- [ ] ⚠️ Composition standard du HQ au CGQC et rôle exact du XO. Le rôle décrit ici combine le *Platoon Sergeant* de UNITAF et de ShackTac.

### `pp3-commandement/succession-du-commandement.md`

- [ ] ⚠️ Ordre standard du CGQC. Proposition, d'après notre [Composition](../informations-generales/composition.md) :
- [ ] ⚠️ Comment réassigner les joueurs à un autre groupe dans Reforger (menu de groupe, couleur, DUI) avec notre setup.
