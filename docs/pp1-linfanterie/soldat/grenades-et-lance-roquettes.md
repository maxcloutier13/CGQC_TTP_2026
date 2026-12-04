---
icon: '4'
hidden: true
---

# Grenades et Lance-roquettes

Deux outils que chaque soldat doit savoir utiliser — et surtout, utiliser **sans blesser ses coéquipiers**.

## Les Grenades

Comme pour tout le reste : <mark style="color:$primary;">**la pratique est essentielle.**</mark> Une grenade mal lancée est plus dangereuse pour ton équipe que pour l'ennemi.

### Lancer une grenade

{% columns %}
{% column %}
<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Mécanique de lancer dans Reforger avec notre modpack :

* Touche pour sortir / sélectionner une grenade
* Comment la distance est contrôlée (angle du regard? durée du clic? molette?)
* Est-ce qu'on peut faire un lancer par en dessous ou « cuire » la grenade?

D'après la communauté, Reforger de base contrôle la distance **avec l'angle** : environ 45° pour la distance maximale, plus haut ou plus bas pour un lancer plus court. À valider.
{% endcolumn %}

{% column %}
{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Grenade en main, prête à lancer, avec l'indicateur à l'écran (s'il y en a un).
{% endhint %}
{% endcolumn %}
{% endcolumns %}

### Types de grenades

#### Fragmentation

Le type le plus classique. Elle tue par l'explosion et par les éclats de métal projetés tout autour. La plupart ont un délai de **4 à 5 secondes**.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Modèles disponibles dans le kit Moderne (M67? autre?), leur délai et leur rayon. La doc A3 avait la V40 (offensive, légère) et la M67 (défensive, lourde).

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Icône d'inventaire de chaque grenade frag disponible dans l'arsenal Moderne.
{% endhint %}

#### Incapacitante (Flashbang)

Désoriente l'ennemi avec un flash aveuglant et un bruit assourdissant. Surtout utilisée en combat urbain, avec un délai court.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Est-ce qu'il y a des flashbangs dans le kit Moderne? Si non, retirer cette section.

#### Fumigène

Pas une grenade offensive. Elle sert à masquer les mouvements alliés, aveugler une position ennemie, ou marquer une position (fumée de couleur).

L'emploi tactique de la fumée sera couvert plus en détail dans un chapitre ultérieur.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Écran de fumée déployé entre une équipe et un bâtiment ennemi.
{% endhint %}

### Les annonces

| Annonce           | Quand                                                                                                     |
| ----------------- | --------------------------------------------------------------------------------------------------------- |
| **« Frag out! »** | Tu lances une grenade à fragmentation. Tes coéquipiers savent qu'une explosion s'en vient.                 |
| **« Grenade! »**  | Tu vois une grenade ennemie arriver. Tout le monde à couvert.                                             |
| **« Bad frag! »** | Ta grenade a rebondi ou est mal partie et peut blesser un coéquipier. Tout le monde à couvert.            |
| **« Smoke out! »** | Tu lances un fumigène. Indique la couleur si c'est pour marquer.                                         |

{% hint style="warning" %}
**Avant de lancer en attaque** — Assure-toi qu'aucun coéquipier n'est dans la zone visée, et qu'aucun ne risque d'y courir après ton lancer.
{% endhint %}

***

## Le Lance-roquettes Léger (LAT)

Comme rifleman, tu dois savoir utiliser un **lance-roquettes antichar jetable**. Tu vas parfois être le seul membre de l'équipe capable de régler un problème de véhicule.

### Le Backblast

Tous les lanceurs ont un **backblast** : une zone derrière le tireur qui est violemment soufflée au moment du tir. Avec notre setup, cette surpression peut <mark style="color:$danger;">**assommer ou même tuer**</mark> un coéquipier qui s'y trouve.

C'est aussi primordial d'y penser avant de tirer **depuis l'intérieur d'un bâtiment**.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — ACE Backblast est inclus dans `cgqc_ace_dev`? Taille de la zone (longueur/angle) et effet dans un espace clos. La doc officielle d'ACE ne donne pas ces valeurs.

{% stepper %}
{% step %}

### Le tireur

Avant de tirer, crie : <mark style="color:$primary;">**« CLEAR BACKBLAST! »**</mark>
{% endstep %}

{% step %}

### Le binôme

Vérifie visuellement la zone derrière le tireur et confirme : <mark style="color:$primary;">**« BACKBLAST CLEAR! »**</mark>
{% endstep %}

{% step %}

### Pas de réponse?

Retourne-toi rapidement et vérifie toi-même.
{% endstep %}

{% step %}

### Feu

Crie <mark style="color:$primary;">**« ROCKET! ROCKET! ROCKET! »**</mark> et fais feu.
{% endstep %}
{% endstepper %}

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Tireur LAT en position, binôme qui vérifie derrière lui. Idéalement une vue de côté avec la zone de backblast illustrée.
{% endhint %}

### Les lanceurs

#### M72 LAW

Le lanceur standard. Lance-roquettes léger américain à usage unique, conçu dans les années 1960. Il est assez puissant pour détruire la plupart des véhicules, à l'exception des chars les plus blindés.

{% columns %}
{% column %}

#### Préparer et régler la distance

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> :

* Faut-il déployer / armer le lanceur avant de tirer (le R de RHS dans A3)?
* Ajustement de la distance de la mire : Page Up / Page Down? Plage et incréments?
* Modèle exact dans notre arsenal (M72A3 vanilla ou une variante RHS?)
  {% endcolumn %}

{% column %}
{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Vue dans la mire du LAW, armé, avec la distance réglée.
{% endhint %}
{% endcolumn %}
{% endcolumns %}

#### Autres lanceurs

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Est-ce que l'AT4 (M136) ou un autre LAT est disponible dans le kit Moderne? Si oui, ajouter une section avec ses variantes de munitions. L'ancien tableau A3 de l'AT4 :

| Variante | Signification                | Usage                                    | Pénétration |
| -------- | ---------------------------- | ---------------------------------------- | ----------- |
| HEAT     | High Explosive Anti-Tank     | Antichar classique                       | 400 mm      |
| HEDP     | High Explosive Dual Purpose  | Anti-bunker / bâtiment / personnel       | 150 mm      |
| HP       | High Penetration             | Antichar avancé                          | 550 mm      |

### Estimer la distance

Pour toucher avec un LAT, il faut avoir une idée de la **distance de la cible**. Demande à un coéquipier qui a des jumelles ou un télémètre, ou estime-la avec ta carte, puis règle ta mire en conséquence.

***

## Plus d'information

* <https://anvil.acemod.org/components/backblast/>
* [Rôles](../../informations-generales/roles.md) — Rifleman LAT
