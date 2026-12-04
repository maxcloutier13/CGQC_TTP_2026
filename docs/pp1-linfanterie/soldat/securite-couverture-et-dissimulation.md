---
icon: '2'
hidden: true
---

# Sécurité, Couverture et Dissimulation

Deux réflexes qui te gardent en vie : <mark style="color:$primary;">**ne pas tirer sur tes amis**</mark>, et <mark style="color:$primary;">**ne pas te faire tirer dessus**</mark>.

## Sécurité et Identification

Quelques règles pour limiter le friendly fire et les teamkills.

{% stepper %}
{% step %}

### Doigt hors de la gâchette

Comme IRL : tant que tu n'es pas prêt à tirer, ton doigt n'est pas sur la gâchette. En jeu, ça veut dire garder ton index **à côté** du clic gauche, pas dessus. Ça réduit énormément les tirs accidentels.

Quand tu te déplaces dans la base ou en convoi, abaisse ton arme ou mets le cran de sûreté.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Keybinds par défaut à valider dans *Options → Controls* : Abaisser l'arme (Ctrl double-tap?) et Cran de sûreté (Delete?). Ajouter au besoin dans [Keybinds](../cadet/keybinds.md).
{% endstep %}

{% step %}

### Identification positive avant d'engager

Utilise ton jugement. Si quelque chose semble louche : <mark style="color:$primary;">**hold fire**</mark>.

Tenue inhabituelle, arme alliée, il ne te tire pas dessus? **Hold fire**, et essaie d'obtenir plus d'information avant d'agir.
{% endstep %}

{% step %}

### Dans le doute : ne tire pas

**Communique.** Demande une confirmation à ton binôme ou ton leader avant de faire quelque chose de drastique. Mais si on te tire dessus : retourne le feu.
{% endstep %}

{% step %}

### Connais la position des alliés — et annonce la tienne

Annonce ta présence quand tu approches d'unités alliées. Avertis avant d'entrer ou de sortir d'un bâtiment, ou quand tu conduis un véhicule qui approche de la zone.

Avec l'expérience, tu vas développer une bonne perception des positions alliées, des couleurs de leurs camouflages, et même du son de leurs armes.
{% endstep %}
{% endstepper %}

### Pointer du doigt

{% columns %}
{% column %}
Tu peux pointer dans une direction : les joueurs proches voient un **ping** à l'endroit pointé. Parfait pour montrer un contact à ton binôme sans avoir à tout décrire.

* **Pointer** : Ctrl + \~ (*Point with finger briefly*)
* **Sur la carte** : survole un endroit et maintiens Ctrl

Le ping est visible par les joueurs dans un rayon d'environ 10 m.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Basé sur la doc d'ACE Finger. Confirmer que le module est dans `cgqc_ace_dev`, le keybind, et la portée configurée sur notre serveur.
{% endcolumn %}

{% column %}
{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Le ping ACE Finger vu par le binôme, pointant un bâtiment ou un contact.
{% endhint %}
{% endcolumn %}
{% endcolumns %}

***

## Couverture VS Dissimulation

La meilleure façon de ne pas être touché, c'est de ne pas être là. Mais bon, on est sur le champ de bataille, alors on oublie cette option ;o)

La 2e meilleure façon, c'est que l'ennemi ne te voie pas. La 3e, c'est qu'il ne puisse pas t'atteindre avec son arme.

Un de tes objectifs principaux sur le terrain est de trouver des positions qui te protègent des tirs ou de l'observation, tout en te permettant de tirer efficacement. Pendant un combat, tu devrais **toujours** être à couvert ou dissimulé.

{% columns %}
{% column %}

### Dissimulation (Concealment)

Tout ce qui te cache de la vue de l'ennemi **mais n'arrête pas les balles**. Pas idéal, mais mieux que rien.

*Buissons, haies, herbes hautes, clôtures de bois ou de tôle, fumée.*
{% endcolumn %}

{% column %}

### Couverture (Cover)

Tout ce qui est assez solide pour **arrêter une balle**.

*Troncs d'arbre, murs de brique ou de béton, rochers, carcasses de véhicules, replis de terrain.*
{% endcolumn %}
{% endcolumns %}

{% hint style="warning" %}
Une couverture n'est efficace que **contre ce qu'on te tire dessus**. Un mur de brique arrête une mitrailleuse, mais un RPG ou un obus de char va le mettre en pièces — et toi avec.
{% endhint %}

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Pénétration des matériaux dans Reforger : quels murs/clôtures sont réellement traversés par les balles avec notre modpack (`cgqc_rhs` / `cgqc_grs`)? Un test rapide au champ de tir donnerait des exemples concrets à ajouter ici.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Comparaison côte à côte : un soldat derrière un buisson (dissimulation) vs derrière un mur de béton (couverture).
{% endhint %}

### Ajuster sa posture

Ne te lève jamais plus que nécessaire pour voir ou tirer. <mark style="color:$primary;">**Plus tu es une petite cible, moins l'ennemi a de chances de te voir ou de te toucher.**</mark>

En plus des trois positions de base (debout, accroupi, couché), tu peux ajuster ta hauteur et te pencher :

| Action                                | Keybind                                 |
| ------------------------------------- | --------------------------------------- |
| Debout / Accroupi                     | X                                       |
| Couché                                | Z                                       |
| Ajuster la hauteur de la posture      | Ctrl + molette                          |
| Se pencher à gauche / droite          | Q / E (maintenir)                       |
| Se pencher en continu (toggle)        | Double-tap Q / E                        |

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Keybinds par défaut de Reforger, tirés de listes communautaires (pas de doc officielle BI). Valider en jeu, et vérifier si `cgqc_animation` change quelque chose.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Même soldat derrière un muret, 3 images : posture trop haute (tête et torse exposés), bonne hauteur (juste l'arme et les yeux), et penché sur le côté.
{% endhint %}

### Utiliser les véhicules comme couverture

* **Garde tes distances.** Un véhicule gravement endommagé peut prendre feu ou exploser. Plus l'ennemi est loin, plus tu peux reculer en sécurité.
* **Les roues et le bloc moteur** sont la meilleure couverture d'un véhicule. Le reste de la carrosserie peut être traversé.
* **Ne te colle pas à un véhicule actif.** Un recul d'urgence peut t'écraser. Avertis l'équipage que tu es à proximité.
* **Avancer derrière un blindé** est utile en terrain ouvert, mais ne vous regroupez pas tous derrière : un seul obus et c'est toute la section qui y passe.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Le passage « bloc moteur / carrosserie » est une règle générale. Valider le comportement réel des véhicules dans Reforger avec notre modpack.

***

## Plus d'information

* [Tir de Combat](tir-de-combat.md) — pour les positions de tir et l'appui de l'arme
* [Comms I - Direct et Radio de base](../cadet/comms-i-direct-et-radio-de-base.md) — pour annoncer tes mouvements
