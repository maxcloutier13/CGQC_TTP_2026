---
icon: '1'
hidden: true
---

# Comms II - Procédures Radio

Dans [Comms I](../cadet/comms-i-direct-et-radio-de-base.md), tu as appris **quand** utiliser le vive-voix et la 343. Ici, on voit **comment** parler sur la radio pour que tout le monde se comprenne du premier coup — même quand ça tire de partout.

## S'identifier

### Le format complet

<mark style="color:$primary;">**« (Destinataire), ici (expéditeur), (message) »**</mark>

Suivi d'une réponse dans le même format, ou d'une confirmation si c'est un ordre.

{% columns %}
{% column %}

#### Sur la 343

Il n'y a que ton leader et ta section sur la fréquence. Inutile de nommer le destinataire : nomme-toi et envoie ton message.

> **Sdt. Beaulieu** : *« Ici Beaulieu, contacts armés côté ouest, 600 m. »*
>
> **TL Spartan-1** : *« Copy, contacts 600 m. »*

{% endcolumn %}

{% column %}

#### Sur la longue portée

Plusieurs leaders et véhicules partagent la fréquence : l'identification devient <mark style="color:$primary;">**primordiale**</mark>. On utilise les **callsigns** de chaque élément.

> **JTAC** : *« Spartan, ici Hadès, véhicule en mouvement à votre nord-ouest, 3 km. Je garde l'œil dessus. »*
>
> **Spartan** : *« Spartan, copy. »*

{% endcolumn %}
{% endcolumns %}

***

## Confirmer et répéter

Confirmer que tu as reçu et compris un ordre prend 2 secondes. Ne pas le faire oblige ton leader à perdre beaucoup plus de temps à vérifier ton statut.

* **Au minimum**, confirme la réception. Choisis un terme court et utilise-le systématiquement : <mark style="color:$primary;">**« Copy »**</mark> ou **« Reçu »**.
* **Si l'ordre est complexe** et que la situation le permet, **répète l'ordre**. Ton leader sait alors sans aucun doute que vous êtes sur la même longueur d'onde.

{% tabs %}
{% tab title="Leader → Joueur" %}
> **TL** : *« Beaulieu, couvre l'est. »*

* Réponse minimale : *« Copy. »*
* Réponse complète : *« Beaulieu, copy est. »*

Si les comms sont très chargées, *« Copy »* suffit.
{% endtab %}

{% tab title="Leader → Binôme" %}
> **TL** : *« Jaune, vous voyez d'autres cibles? »*
>
> **Jaune** : *« Ici Jaune, négatif, le bâtiment semble clear. »*

**Une seule réponse** par binôme. Si c'est confus, désignez un responsable des comms dans le binôme.
{% endtab %}

{% tab title="Leader → Fireteam" %}
> **TL** : *« Spartan-1, à mon signal on lance l'attaque. »*

**Tous les membres** répondent, idéalement dans l'ordre affiché en bas de l'écran :

* Minimal : *« Copy »*, *« Copy »*, *« Copy »*
* Complet : *« Beaulieu, copy »*, *« Tremblay, copy »*…
  {% endtab %}
  {% endtabs %}

{% hint style="info" %}
Une mission devrait être une longue conversation presque constante sur la 343 : des ordres, des confirmations, et des calls selon la situation. Si tu ne réponds rien, ton leader ne sait jamais si tu as entendu, si tu es mort, ou si ta radio est mal réglée.
{% endhint %}

***

## Tests radio

### MicCheck

**N'importe qui** peut faire un MicCheck en tout temps pour vérifier qu'il est sur la bonne fréquence et que son micro fonctionne. Si tu entends un MicCheck, réponds. Répète le canal qu'il a mentionné, et avertis-le s'il est sur le mauvais.

> **Cloutier** : *« Ici Cloutier, MicCheck 343, canal 1. »*
>
> **Autre soldat** : *« Good check, 343 canal 1. »*

### RadioCheck

Le RadioCheck est lancé **uniquement par le leader** de la fréquence, pour confirmer que tout le monde est bien réglé.

{% stepper %}
{% step %}

### Le leader lance le check

*« Spartan-1, 343 canal 1, RadioCheck. »*
{% endstep %}

{% step %}

### Chacun répond, dans l'ordre d'affichage

*« Ici Beaulieu, check. »* — *« Ici Tremblay, check. »*

Si quelqu'un ne répond pas après quelques secondes, le suivant continue. On vérifiera ensuite pourquoi.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Quand le HQ fait un RadioCheck sur la longue portée, <mark style="color:$danger;">**tout le monde**</mark> sur ce canal doit répondre. Ça confirme que tu entends le HQ, et qu'il t'entend aussi.
{% endhint %}

***

## La radio longue portée

Aussi appelée **LR** ou **152**, du modèle le plus commun. Les radios de sac à dos et les racks des véhicules sont aussi des longues portées, sur les mêmes fréquences.

Elle sert à la coordination entre les leaders, entre les sections, et entre le commandement et les éléments de soutien. Comme Caporal, tu ne l'utiliseras pas souvent, mais il faut comprendre qu'elle est réservée aux **communications entre leaders**, avec des callsigns et des procédures plus strictes.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Radios longue portée disponibles dans le kit Moderne (`cgqc_radio` / RHS), leur portée réelle sur nos maps, et comment changer de fréquence/canal dans Reforger. La doc A3 décrivait l'interface ACRE (boutons de volume/canal), qui ne s'applique plus.

{% hint style="danger" %}
📸 **SCREENSHOT REQUIS** — Interface de la radio longue portée (152 ou équivalent) dans Reforger, avec le canal et la fréquence visibles.
{% endhint %}

### Fréquences typiques

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Plan de fréquences repris de la doc A3. Valider qu'il est toujours utilisé avec notre setup Reforger.

{% columns %}
{% column %}

#### Courte portée — 343

| Canal | Élément   |
| ----- | --------- |
| 1     | Spartan-1 |
| 2     | Spartan-2 |
| 3     | Spartan-3 |
| 4     | Spartan-4 |

{% endcolumn %}

{% column %}

#### Longue portée — 152 / racks

| Canal | Usage                |
| ----- | -------------------- |
| 1     | Spartan / HQ         |
| 2     | Griffon / HQ         |
| 3     | Centaure / HQ        |
| 4     | Inter / Spartan      |
| 5     | Inter / Griffon      |
| 6     | Inter / Centaure     |
| 7     | Inter / Recon        |
| 8     | Urgence — Standby    |
| 9     | Zeus (hors RP)       |

{% endcolumn %}
{% endcolumns %}

***

## Le plan PACE

Au début de chaque mission, chaque équipe devrait connaître son plan **PACE** : l'ordre des moyens de communication à utiliser si le précédent ne fonctionne plus.

| | Moyen | Exemple |
| --- | --- | --- |
| **P** — Primaire | Vive-voix | Le moyen normal au sein du fireteam |
| **A** — Alternatif | Radio 343 / longue portée | Hors de portée de voix |
| **C** — Contingence | Messager | Un soldat va porter le message |
| **E** — Urgence | Signal visuel | Fumée, lumière, signal à la main |

On passe au moyen suivant **seulement** quand le précédent ne fonctionne plus. Le leader peut changer l'ordre selon la mission.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Ajouté d'après le manuel de communication du 1st RRF (ordre voix → radio → messager → signal visuel). Valider l'ordre standard du CGQC.

***

## Termes communs

| Terme                         | Signification                                                                                              |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Affirmatif**                | Oui. Plus clair que « oui ».                                                                               |
| **Négatif**                   | Non. Plus clair que « non ».                                                                               |
| **Copy / Reçu**               | Message reçu.                                                                                              |
| **Attendez / Standby**        | Message reçu, mais tu ne peux pas répondre tout de suite.                                                  |
| **Envoyez / À l'écoute**      | Tu es prêt à recevoir le message.                                                                          |
| **Break / Break-Break-Break** | Libérer les ondes pour un message prioritaire. Attends que la fréquence se libère avant de reparler.       |
| **À vous**                    | Fin du message, une réponse est attendue.                                                                  |
| **Terminé**                   | Fin de la communication, pas de réponse attendue.                                                          |
| **En route**                  | Ordre compris, tu es en action.                                                                            |
| **En position**               | Ordre exécuté, tu es prêt pour la suite. *« Bleu, en position. »*                                          |
| **Cessez le feu**             | Pause dans les tirs. Face à un ennemi actif, continue : celui qui donne l'ordre n'a peut-être pas vu ta cible. |
| **Silence**                   | Transmission interdite sauf pour les urgences.                                                             |
| **SITREP**                    | Le leader demande un résumé rapide de ta situation.                                                        |
| **UP**                        | Apte au combat. *« Bleu, SITREP? »* — *« Bleu, UP. »*                                                     |

### Discipline sonore

* **Silencieux / Infiltration** — Tout le monde baisse la voix et utilise la 343 pour les communications.
* **Combat / Action** — Tout le monde parle fort pour être entendu par-dessus les tirs.

<mark style="color:$danger;">**⚠️ À CONFIRMER**</mark> — Est-ce qu'on peut ajuster la portée de la voix dans Reforger avec notre setup (la doc A3 utilisait Tab + molette avec ACRE)? Sinon, adapter cette section : la seule option serait de couper le vive-voix (T) et de passer à la 343.

***

## Plus d'information

* [Rapports - Contact et ACE](rapports-contact-et-ace.md)
* [Comms I - Direct et Radio de base](../cadet/comms-i-direct-et-radio-de-base.md)
