---
icon: '3'
hidden: true
---

# Tir de Combat

Cliquer sur la souris, c'est facile. Tout le monde peut faire des pew-pews partout. Ce qui compte, c'est d'**atteindre sa cible** — ou au moins d'être assez proche pour avoir un effet. Ça demande du savoir-faire, de la pratique et des compétences.

Le tir de base est une compétence que tout le monde devrait pratiquer. Le champ de tir de la map de training est toujours disponible.

***

## Balistique et Zérotage

Une balle ne voyage pas en ligne droite : elle suit une **trajectoire courbe** influencée par la gravité et la résistance de l'air.

Comme le canon est situé sous la mire, les deux sont légèrement inclinés l'un par rapport à l'autre. La balle croise donc ta ligne de visée **deux fois** :

1. À courte distance, peu après la sortie du canon. Ensuite elle passe légèrement **au-dessus** du point de visée.
2. À la **distance de zérotage** — la distance pour laquelle ta mire est réglée. Ensuite elle tombe **sous** le point de visée.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Schéma de la trajectoire d'une balle vs la ligne de visée (on peut réutiliser l'image de la doc A3 si elle est générique).
{% endhint %}

### Ajuster ton zéro

{% columns %}
{% column %}
Avec la plupart des mires ajustables et des optiques, tu peux régler la distance :

* <mark style="color:$primary;">**Page Up**</mark> — augmenter la distance
* <mark style="color:$primary;">**Page Down**</mark> — diminuer la distance

La distance réglée est affichée dans l'info de l'arme.

Choisis une distance qui correspond à celle où tu t'attends à combattre, et fais-en ton **réglage de combat**. Si tu commences à engager plus loin et que tu as besoin de précision, ajuste.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Keybinds *Sight Range Up / Down* tirés de listes communautaires. Valider en jeu, et préciser quelles armes du kit Moderne ont une mire fixe (non ajustable).
{% endcolumn %}

{% column %}
{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — L'affichage de l'arme en bas à droite avec la distance de zérotage visible (ex. 300 m).
{% endhint %}
{% endcolumn %}
{% endcolumns %}

### L'image de visée

L'image de visée de base, c'est le <mark style="color:$primary;">**centre de masse**</mark> : le haut de la poitrine de l'ennemi, ou le centre de ce que tu vois de lui.

Ça te donne la meilleure chance de toucher. Si l'ennemi est plus loin que tu pensais et que la balle tombe plus que prévu, tu touches quand même son corps. Même chose s'il est plus proche.

Plus la cible est petite ou loin, plus tu devras **compenser** (*holdover*) : viser au-dessus si tes balles tombent court, ou sur le côté si elles dérivent. C'est surtout nécessaire avec les optiques à point rouge, qui n'ont pas de réglage de distance.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Distance fiable sur une cible debout avec un fusil standard du kit Moderne. La doc A3 disait 300-400 m; à valider au champ de tir avant de le remettre.

### Les optiques à réticule BDC

Plusieurs optiques grossissantes ont un **réticule BDC** (*Bullet Drop Compensator*) : des marques horizontales sous le centre, souvent avec des chiffres. Les chiffres correspondent à des distances en centaines de mètres. Pour toucher une cible à une distance donnée, aligne-la avec la marque correspondante.

Sur beaucoup de BDC, la largeur de chaque marque correspond à la largeur d'épaules d'un humain à cette distance — pratique pour estimer la distance.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Vue à travers une optique BDC du kit Moderne (ex. ACOG/équivalent), avec une cible alignée sur une marque de distance. Identifier le modèle exact de l'optique.
{% endhint %}

### Viser bas, remonter

Quand tu tires sur une cible éloignée dont tu ne connais pas la distance, vise **bas** et remonte progressivement. Les impacts dans le sol te montrent de combien corriger.

### Le canon n'est pas ta mire

La balle part du **bout du canon**, pas du centre de ton écran. Ta mire est quelques centimètres plus haut. Si tu ne tiens pas compte de ça, tu vas parfois tirer dans un muret ou une fenêtre même si ta mire te donne l'impression d'avoir une ligne de tir dégagée. C'est encore plus marqué avec une mire de secours montée sur une optique.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Confirmer que Reforger simule bien le tir depuis le canon (et non depuis la caméra) avec nos armes.

### Armure et zones de touche

Certains ennemis portent une veste pare-balles. Si tes tirs au torse ne les arrêtent pas, vise la **tête** ou le **bassin**.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Comportement réel avec ACE Medical Hitzones (si inclus) et l'armure de notre modpack.

***

## Les Éléments d'un Bon Tir

Plus tu as d'éléments en ta faveur, plus tu es précis.

{% stepper %}
{% step %}

### Position

Plus ta position est stable, plus tu es précis : **couché > accroupi > debout**. Dans certaines postures inhabituelles, tu ne pourras pas obtenir une bonne image de visée.
{% endstep %}

{% step %}

### Endurance

Essoufflé après un sprint ou trop chargé? Ta mire va bouger jusqu'à ce que tu récupères. Voir la gestion du poids dans [Spécificités CGQC](../cadet/specificites-cgqc.md).
{% endstep %}

{% step %}

### Appui de l'arme

Tu peux **appuyer ton arme** sur une surface (muret, rebord de fenêtre, sacs de sable, capot de véhicule) ou **déployer un bipied**. Ça réduit énormément le mouvement de la mire et te permet de tirer précisément d'une position plus haute que couché.

L'appui ne fonctionne que tant que tu restes en place.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Keybind *Rest weapon / Deploy bipod* par défaut dans Reforger, et si l'équivalent du Ctrl+C de A3 (appui partiel) existe avec notre setup.
{% endstep %}

{% step %}

### Respiration

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Reforger de base n'a **pas** de bouton pour retenir son souffle (des mods l'ajoutent). Est-ce que notre modpack en a un? Sinon, retirer cette étape.
{% endstep %}

{% step %}

### Blessures

Blessé, surtout aux bras? Tu vas avoir de la difficulté à garder ton arme stable. La seule solution : te faire soigner.
{% endstep %}
{% endstepper %}

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Arme appuyée sur un muret avec l'indicateur d'appui visible à l'écran.
{% endhint %}

***

## Types de Feux

### Tir de précision (Point Fire)

Le type de tir le plus simple : tu vois l'ennemi assez clairement pour le viser directement. Il est plus efficace à un **rythme délibéré**, chaque tir étant visé.

On l'utilise contre des cibles bien visibles : une équipe ennemie à découvert, un véhicule non blindé, un bâtiment précis.

### Tir de zone (Area Fire)

Concentrer un volume de feu sur une **zone** plutôt que sur une cible précise. Utile contre un ennemi caché, regroupé, ou trop loin pour le tir de précision.

Chaque tireur vise les positions **connues, probables ou suspectées** de l'ennemi. Plus il y a de balles envoyées, plus les chances de toucher ou de supprimer l'ennemi sont grandes. Le rythme est plus rapide que le tir de précision, mais moins que le tir de suppression.

{% hint style="info" %}
**Leaders** — Le tir de zone ne vient pas naturellement. Il faut souvent le **demander explicitement**, surtout contre une cible cachée.
{% endhint %}

### Tir de suppression (Suppressive Fire)

Un volume de feu élevé sur une position ennemie pour l'**empêcher de riposter**. Tu n'as pas besoin de le toucher : tu dois lui faire croire que s'il sort la tête, il va se faire toucher.

La suppression sert souvent à **fixer** l'ennemi pendant qu'un autre élément le contourne par le flanc.

Le rythme est très rapide au départ pour obtenir la **supériorité de feu**, puis il ralentit pour économiser les munitions — tout en restant assez précis pour garder l'ennemi la tête baissée.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Un schéma ou une image par type de feu (3 au total). Les schémas de la doc A3 peuvent probablement être réutilisés.
{% endhint %}

### Angles de tir

* **Frontal** — frapper la cible de face.
* **Oblique** — frapper la cible en angle.
* **Flanc** — frapper la cible sur le côté.
* **Enfilade** — tirer dans l'axe long de la formation ennemie.

N'importe lequel peut devenir de l'**enfilade** selon l'orientation de l'ennemi. C'est le plus destructeur : un petit ajustement suffit pour passer d'une cible à l'autre, et une balle qui en manque une peut toucher la suivante.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Diagramme frontal / oblique / flanc / enfilade (réutiliser celui de la doc A3).
{% endhint %}

### Espaces morts et Défilement

* **Espace mort** — Une zone à portée de ton arme que tu ne peux pas atteindre, à cause d'un obstacle, du relief, ou de la trajectoire de l'arme. En défense, il faut le couvrir autrement : lance-grenades, mortiers, ou une mitrailleuse placée pour en couvrir la sortie.
* **Défilement** — En attaque, l'espace mort de l'ennemi devient ton ami : il te protège de ses tirs directs et de son observation.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Diagramme espace mort / défilement (réutiliser celui de la doc A3).
{% endhint %}

***

## Priorité des Cibles

Comme soldat, tu vas surtout faire de la suppression et de la sécurité de secteur. Mais tu auras parfois le choix de ta cible, et certaines cibles sont plus dangereuses ou plus importantes que d'autres.

### En combat rapproché

<mark style="color:$primary;">**L'ennemi le plus proche.**</mark> C'est la menace immédiate.

### Si tu engages d'assez loin, vise le plus dangereux

{% stepper %}
{% step %}

### Armes lourdes statiques

Mitrailleuses fixes, mortiers, lance-missiles sur trépied.
{% endstep %}

{% step %}

### Commandement

Officiers et leaders. Leur élimination désorganise l'ennemi.
{% endstep %}

{% step %}

### Anti-char

Les soldats avec un lance-roquettes menacent nos véhicules et nos positions.
{% endstep %}

{% step %}

### Opérateur radio

Coupe ses communications et ses demandes de renfort.
{% endstep %}

{% step %}

### Mitrailleurs

Ils peuvent infliger de lourdes pertes. Les neutraliser protège tout le monde.
{% endstep %}

{% step %}

### L'ennemi le plus proche

Si aucune des cibles ci-dessus n'est disponible.
{% endstep %}
{% endstepper %}

***

## Plus d'information

* [Sécurité, Couverture et Dissimulation](securite-couverture-et-dissimulation.md)
* [Objectifs Typiques](../../references/objectifs-typiques.md)
