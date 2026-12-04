---
icon: '8'
hidden: true
---

# LandNav I - Navigation Terrestre

Dans Reforger, <mark style="color:$primary;">**ta position n'est pas affichée sur la carte**</mark>. Tu dois savoir où tu es avec la carte, la boussole et le terrain. C'est une compétence de base pour tout le monde — pas seulement pour les leaders.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Confirmer qu'aucun mod de notre setup n'affiche la position du joueur sur la carte (GPS, BFT, etc.), et dans quels rôles il y en a un si c'est le cas.

## Lire la carte

### Les coordonnées

N'importe quel point de la carte peut être désigné par ses **coordonnées** (grid). Une coordonnée à **6 chiffres** désigne un carré de 100 m × 100 m :

<mark style="color:$primary;">**054 212**</mark>

* Les **3 premiers chiffres** — l'axe horizontal (on lit les chiffres en bas ou en haut de la carte). On les lit **en premier**.
* Les **3 derniers chiffres** — l'axe vertical (sur les côtés de la carte).

Truc : **on entre dans la maison avant de monter l'escalier** — l'horizontale avant la verticale.

On peut être plus précis avec 8 chiffres (10 m × 10 m), voire 10 chiffres (1 m × 1 m).

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — La carte Reforger zoomée avec un carré de 100 m mis en évidence et sa coordonnée à 6 chiffres annotée.
{% endhint %}

### Le relief

* **Lignes de contour** — Chaque ligne relie des points de même altitude. Lignes serrées = pente raide. Lignes espacées = terrain plat.
* **Points d'élévation** — Les chiffres sur la carte indiquent l'altitude à un point précis, souvent au sommet d'une colline ou au fond d'une vallée. Combinés aux lignes de contour, ils donnent une bonne idée du relief.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Intervalle entre les lignes de contour sur nos maps.

***

## La boussole

La boussole est graduée de deux façons :

* **Points cardinaux** — N, NE, E, SE, S, SO, O, NO
* **Azimut** — de 0 à 359 degrés

{% columns %}
{% column %}

### Utiliser la boussole

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Keybinds de la boussole dans Reforger (K? K maintenu?). Avec ACE Compass, prends la boussole en main et vise (clic gauche par défaut) pour afficher l'azimut et la direction cardinale.

Pour une lecture précise, aligne ton point de référence avec le viseur de la boussole.
{% endcolumn %}

{% column %}
{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — La boussole en main avec la lecture ACE (azimut + direction) visible.
{% endhint %}
{% endcolumn %}
{% endcolumns %}

### Le radar DUI

La boussole simple en bas de ton écran te donne rapidement ta direction. Elle montre aussi la position de tes équipiers autour de toi : parfait pour garder un bon intervalle sans arrêter de couvrir ton secteur.

### L'azimut : précis, mais relatif

Un azimut est très précis, mais **il n'est utile qu'à ceux qui sont proches de toi**. Si tu vois un ennemi à 20° et que ton coéquipier est 100 m à l'ouest, ton azimut ne lui sert à rien. Dis *« 20 degrés de ma position »*, ou donne plutôt un repère sur le terrain.

### L'azimut inverse

Pour revenir sur tes pas ou indiquer la direction opposée :

* Entre 0 et 180 : **azimut + 180**
* Entre 180 et 360 : **azimut − 180**

### Les mils

Une graduation plus précise : **6400 mils** au lieu de 360°. Surtout utilisée pour les calculs de précision, comme avec les mortiers.

***

## Les outils de la carte

### Marqueurs

La carte est un outil de planification essentiel. Les marqueurs servent à indiquer des points clés, des positions ennemies, des objectifs.

* **Garde le texte court et clair.**
* **Évite d'encombrer la carte de tout le monde** : les marqueurs visibles par tous sont surtout utilisés par le commandement.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Dans Reforger avec notre setup : comment placer un marqueur, qui le voit (canaux?), comment le déplacer ou le supprimer, et si on peut dessiner sur la carte et partager les dessins.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Le menu de création de marqueur sur la carte Reforger.
{% endhint %}

### Le rapporteur

Reforger a un **rapporteur** sur la carte pour mesurer un azimut entre deux points.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Comment l'ouvrir et l'utiliser, et s'il y a un outil pour mesurer les distances. La doc A3 utilisait Simple Map Tools et MapTools Remastered (distance, ligne de vue, relief), qui n'existent pas dans Reforger.

***

## Trouver une position par intersection

Pour localiser un point **éloigné ou inaccessible** — une position ennemie, une zone dangereuse — à partir d'au moins deux positions connues (trois, c'est mieux).

{% stepper %}
{% step %}

### Première position

D'une position connue, marquée sur la carte, prends l'**azimut** vers le point inconnu avec ta boussole.
{% endstep %}

{% step %}

### Trace la ligne

Sur la carte, trace une ligne à partir de ta position, dans cet azimut.
{% endstep %}

{% step %}

### Deuxième position

Déplace-toi vers une deuxième position connue et recommence.
{% endstep %}

{% step %}

### L'intersection

Le point inconnu est là où les lignes se croisent. Détermine sa coordonnée.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
L'intersection est souvent faite par deux soldats à deux positions différentes en même temps. Chacun donne son azimut et sa position, et le leader trace les deux lignes.
{% endhint %}

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Est-ce qu'on peut tracer des lignes sur la carte Reforger pour faire l'intersection? Sinon, adapter la méthode (rapporteur + marqueurs).
