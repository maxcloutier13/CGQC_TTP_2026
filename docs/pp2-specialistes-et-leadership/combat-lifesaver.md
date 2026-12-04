---
icon: kit-medical
hidden: true
---

# Combat Lifesaver

Le **premier échelon médical** du fireteam. Le CLS est un soldat de ligne avec une formation médicale avancée. Contrairement au Squad Medic, il combat en première ligne, et prodigue des soins immédiats aux blessés de son élément en attendant le Medic.

## Le rôle

* **Soldat d'abord.** Le CLS combat avec son fireteam. Il ne court pas vers chaque blessé en plein combat.
* **Stabiliser, pas tout régler.** Son but : garder le blessé en vie et le remettre au combat ou le préparer pour le Medic.
* **Communiquer.** Il tient le TL au courant de l'état des blessés et demande le Medic quand c'est nécessaire.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Ce que le CLS peut faire de plus qu'un Soldat avec `cgqc_medical` et ACE Medical pour Reforger (sang / solutés? médicaments? restrictions par rôle?), et le contenu de son sac.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — L'inventaire médical standard du CLS dans l'arsenal Moderne.
{% endhint %}

***

## Les types de blessures

{% stepper %}
{% step %}

### Douleur

Dégrade l'efficacité au combat : visée qui tremble, recul plus fort. Se traite avec des **analgésiques** pour les cas légers, et de la **morphine** pour les cas lourds.
{% endstep %}

{% step %}

### Hémorragie

Causée par une balle ou un éclat. Plus elle est légère, plus il faut de temps avant qu'elle devienne invalidante ou fatale. Se traite avec des **bandages** (plusieurs pour une blessure grave) et des **tourniquets** sur les membres.
{% endstep %}

{% step %}

### Inconscience

Le choc d'une blessure grave peut mettre un joueur au sol, inconscient. S'il est stable, on peut le réveiller plus vite.
{% endstep %}

{% step %}

### Arrêt cardiaque

Après des dommages importants ou une hémorragie grave, le cœur peut s'arrêter. **CPR immédiat**, et médicament au besoin selon le protocole.
{% endstep %}
{% endstepper %}

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Comportement réel de chaque type de blessure dans ACE Medical pour Reforger (Core, Circulation, Breathing, Hitzones selon ce qui est dans `cgqc_ace_dev`). Comment réveiller un blessé stable? La doc A3 mentionnait la gifle, les sels d'ammonium et l'épinéphrine.

## Les médicaments

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Tableau à refaire avec les valeurs d'ACE Medical pour Reforger. Les valeurs ci-dessous viennent d'ACE3 (Arma 3) et **ne s'appliquent probablement plus**.

| Médicament      | Effet principal                           | Dose max (A3) |
| --------------- | ----------------------------------------- | ------------- |
| **Morphine**    | Réduit fortement la douleur, ralentit le cœur | 4         |
| **Analgésiques**| Réduit légèrement la douleur              | 5             |
| **Épinéphrine** | Accélère le cœur, aide au réveil          | 9             |
| **Adénosine**   | Ralentit le cœur                          | 5             |

{% hint style="warning" %}
Surveille toujours le **pouls** avant et après un médicament. Trop de morphine ou d'épinéphrine peut tuer ton patient.
{% endhint %}

***

## La procédure

Le CLS applique la même séquence que tout le monde — [MARCH](../pp1-linfanterie/cadet/med-i-les-premiers-soins.md#m-a-r-c-h) — mais va plus loin dans chaque étape.

1. **Sécurité** — Fini le combat immédiat. Mets le blessé à couvert.
2. **Hémorragie** — Tourniquets, bandages. Check Injury pour confirmer.
3. **Voies respiratoires et respiration** — Dégager, positionner, chest seal.
4. **Circulation** — Pouls, CPR au besoin, et les soins avancés de ton rôle.
5. **Évaluation** — Le blessé peut-il retourner au combat? Sinon, demande le Medic et prépare l'évacuation.

## Plus d'information

* [Med-I - Les premiers soins](../pp1-linfanterie/cadet/med-i-les-premiers-soins.md)
* [Med-II - Soins et Évacuation](../pp1-linfanterie/caporal/med-ii-soins-et-evacuation.md)
* <https://anvil.acemod.org/components/medical/>
