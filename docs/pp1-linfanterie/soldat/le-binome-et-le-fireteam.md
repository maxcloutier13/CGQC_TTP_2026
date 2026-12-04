---
icon: '1'
hidden: true
---

# Le Binôme et le Fireteam

Sur le terrain, tu ne seras (pratiquement) jamais seul. Il y aura toujours quelqu'un pour te couvrir et s'occuper de toi si tu es blessé — et vice-versa.

## Le Binôme

Un groupe de 2 (parfois 3) soldats associé à une couleur s'appelle un <mark style="color:$primary;">**binôme**</mark>. C'est la plus petite unité d'organisation qu'on utilise, et c'est la base de tout le reste.

Prends le temps d'apprendre le nom de ton binôme et de t'habituer à sa voix. C'est le joueur avec qui tu vas passer le plus de temps pendant la mission.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Deux joueurs en binôme sur le terrain, l'un qui couvre pendant que l'autre bouge. Idéalement avec le DUI visible pour montrer la même couleur.
{% endhint %}

### Tes responsabilités envers ton binôme

{% stepper %}
{% step %}

### Toujours rester ensemble

Quand il bouge, tu bouges. Et vice-versa. C'est difficile au début, mais trouvez une dynamique qui fonctionne. Si c'est trop confus, désignez un leader entre vous deux — mais d'habitude une dynamique plus fluide s'installe naturellement.
{% endstep %}

{% step %}

### Communique

Tu bouges? Dis-le, pour qu'il sache qu'il doit te couvrir ou se préparer à bouger aussi. Tu as besoin d'une pause? Dis-le. Tu vois quelque chose de suspect? Yup. Dis-le.

<mark style="color:$primary;">**La communication, c'est le nerf de la guerre.**</mark>
{% endstep %}

{% step %}

### Couvre ton buddy

S'il couvre d'un côté, couvre l'autre. Tes mouvements devraient réagir aux siens et vice-versa. S'il traverse un endroit dangereux — une route, un champ ouvert — couvre-le.
{% endstep %}

{% step %}

### Garde l'œil sur ton buddy

Quand tu changes de position, assure-toi qu'il te suit. Tu devrais toujours avoir une bonne idée de sa position et de sa situation, même si vous êtes séparés pour une bonne raison.
{% endstep %}

{% step %}

### Sors ton buddy du trouble

S'il est touché ou au sol, c'est ta job de le sortir de là. Il va faire la même chose pour toi.

* Signale immédiatement son état sur la 343.
* Si c'est trop corsé : fumigène, puis tire-le ou porte-le à couvert.
* Donne-lui les premiers soins (voir [Med-I - Les premiers soins](../cadet/med-i-les-premiers-soins.md)) et appelle le medic si nécessaire.
  {% endstep %}
  {% endstepper %}

### Tirer ou porter un blessé

{% columns %}
{% column %}
Un blessé inconscient peut être **tiré (Drag)** ou **porté (Carry)**. Approche-toi du blessé et utilise l'action sur son **torse** : les options `Drag` et `Carry` y apparaissent.

Pour le relâcher : <mark style="color:$primary;">**Ctrl + X**</mark> (keybind *Release*, catégorie ACE).

En portant un blessé, tu peux utiliser l'action sur la portière d'un véhicule pour le placer à l'intérieur.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Basé sur la doc officielle d'ACE Carrying. Confirmer que le module est bien inclus dans `cgqc_ace_dev` et que le keybind par défaut n'a pas été changé.
{% endcolumn %}

{% column %}
{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Interaction sur le torse d'un blessé montrant les options Drag / Carry.
{% endhint %}
{% endcolumn %}
{% endcolumns %}

***

## L'Escouade

Nos missions impliquent parfois des hélicoptères et des blindés, mais le noyau de toutes nos opérations reste toujours l'infanterie.

La majorité de nos missions utilisent une escouade composée de **2 fireteams de 4 à 6 joueurs**, dirigés par un **HQ**. Les éléments supplémentaires varient selon le type de mission et le nombre de joueurs disponibles.

<table><thead><tr><th width="200">Élément</th><th>Binômes</th></tr></thead><tbody><tr><td><strong>HQ</strong></td><td>Squad Leader · Medic · XO / Drone Op / Spécialiste</td></tr><tr><td><strong>Spartan-1</strong></td><td>🔴 <strong>Rouge</strong> — Team Leader + Rifleman<br>🟢 <strong>Vert</strong> — 2iC/MG + Ingénieur</td></tr><tr><td><strong>Spartan-2</strong></td><td>🔵 <strong>Bleu</strong> — Team Leader + Rifleman<br>🟡 <strong>Jaune</strong> — 2iC/MG + Combat Lifesaver</td></tr></tbody></table>

{% hint style="info" %}
Les couleurs et la composition exacte des binômes varient parfois selon la mission, mais on essaie de garder ce format. Pour l'organigramme complet du groupe, voir [Composition](../../informations-generales/composition.md).
{% endhint %}

### Le radar DUI

{% columns %}
{% column %}
Le **radar DUI** en bas de ton écran indique la position des membres de ton escouade avec leur code de couleur.

Les noms dans la liste suivent toujours un ordre logique :

* Premier nom = leader du groupe, en blanc
* Spartan-1 / Binôme 1 = **Rouge**
* Spartan-1 / Binôme 2 = **Vert**
* Spartan-2 / Binôme 1 = **Bleu**
* Spartan-2 / Binôme 2 = **Jaune**
* Les autres membres du HQ en blanc, à la fin

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Ordre et couleurs repris de la doc A3. Valider que l'affichage dans Reforger suit la même logique, et si l'icône de quelqu'un qui parle est différente.
{% endcolumn %}

{% column %}
{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Radar DUI en jeu avec une escouade complète, les 4 couleurs visibles et la liste des noms.
{% endhint %}
{% endcolumn %}
{% endcolumns %}

***

## Le Fireteam

Chaque fireteam est composé de rôles spécifiques qui varient un peu selon les besoins de la mission. La structure de base reste constante dans la grande majorité de nos opérations : un équilibre entre leadership, soutien et puissance de feu. Le fireteam travaille de concert avec l'autre fireteam, sous les ordres du HQ.

<mark style="color:$primary;">**Chaque membre du fireteam est responsable de couvrir son secteur.**</mark>

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Vue du dessus (caméra GM) d'un fireteam en position de sécurité, chacun orienté vers un secteur différent. Ajouter des flèches de secteur au montage si possible.
{% endhint %}

### Les membres du fireteam

#### 1 — TL · Team Leader

Le mantra du TL : <mark style="color:$primary;">**« Suivez-moi, et faites ce que je fais. »**</mark> C'est le leader le plus proche du combat. Il dirige sa section directement sur le terrain et donne l'exemple.

Il communique avec son équipe sur la **343**, et avec le commandement et l'autre fireteam sur la **152**. Il participe avec le SL à l'élaboration du plan et est responsable de la partie qui concerne son équipe. En début de mission, il s'assure que tout le monde a le bon équipement.

#### 2 — Rifleman / Grenadier

Le binôme du TL. C'est souvent <mark style="color:$primary;">**la position idéale pour un nouveau joueur**</mark> : la proximité avec le leader te met en confiance et te permet de poser des questions pendant la mission. Garde l'œil sur ton binôme et fais ce qu'il te dit.

#### 3 — 2iC / MG · Second en commandement

Un soldat expérimenté qui prend la relève si le TL tombe. Il dirige le deuxième binôme et coordonne les mouvements avec le TL.

Il porte souvent la **mitrailleuse légère (LMG)**, la principale source de puissance de feu du fireteam. Il choisit judicieusement sa position, gère son rythme de tir et cherche à obtenir la **supériorité de feu** le plus rapidement possible.

#### 4 — Spécialiste

Le binôme du 2iC. Il transporte souvent des munitions supplémentaires pour la MG et sert de **spotter** pour orienter ses tirs. Selon la mission, il occupe aussi un rôle de spécialiste qui rend le fireteam plus indépendant :

* **Combat Lifesaver** — Un premier répondant. Soins limités, surveillance des signes vitaux, administration de sang en attendant le medic.
* **Ingénieur** — Réparation des véhicules et/ou explosifs selon le rôle. Souvent un choix naturel pour le conducteur.

Pour la description complète de chaque rôle, voir [Rôles](../../informations-generales/roles.md).

***

## Plus d'information

* [Composition](../../informations-generales/composition.md)
* [Rôles](../../informations-generales/roles.md)
* <https://anvil.acemod.org/components/carrying/>
