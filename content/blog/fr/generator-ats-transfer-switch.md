---
title: "Interrupteur automatique de transfert (ATS) pour groupes électrogènes de secours : pourquoi l'installation ne bascule pas sur le groupe en cas de coupure réseau et les contrôles à faire sur site"
date: "2026-12-16"
excerpt: "L'armoire ATS est le maillon qui fait passer la charge du site du réseau public au groupe électrogène de secours. Ce guide explique comment fonctionne la chaîne de transfert automatique, comment distinguer un défaut du circuit de mesure réseau d'un défaut de l'actionneur, quels réglages du contrôleur et temporisations vérifier, et pourquoi l'installation peut ne pas revenir sur le réseau après le rétablissement de l'alimentation."
image: "/images/blog/generator-ats-transfer-switch.jpg"
---

![Groupe électrogène diesel sur châssis ouvert installé dans un atelier : moteur, radiateur, alternateur et panneau de commande visibles](/images/blog/generator-ats-transfer-switch.jpg)

Lorsqu'un groupe électrogène de secours protège un bâtiment, une usine ou une clinique, le client ne remarque généralement que deux événements pendant une coupure : les lumières s'éteignent, puis elles reviennent. Derrière ce basculement se trouve l'armoire ATS, l'interrupteur automatique de transfert qui fait passer la charge protégée du réseau public au groupe électrogène, puis de nouveau lorsque le réseau est rétabli. Une question fréquente du service après-vente décrit une panne frustrante : le groupe démarre et tourne, mais les locaux restent sans alimentation, ou l'installation ne bascule pas sur le groupe alors qu'elle produit de l'électricité.

Ce guide présente les contrôles côté armoire ATS relevés dans nos fiches de questions SAV à l'export et notre pratique de mise en service dans notre usine de Yangzhou. Il porte sur l'armoire de transfert et sa chaîne de commande, distinctement des défauts de démarrage moteur et des défauts de sortie de l'alternateur. Les pannes de démarrage du moteur sont traitées dans le [guide de dépannage : pourquoi le groupe ne démarre pas](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/), et une installation qui tourne mais n'envoie aucune tension à la charge est revue dans le [guide : démarrage mais absence de transfert de puissance](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/).

## 1. La place de l'ATS dans la chaîne d'alimentation automatique

Dans une installation de secours automatique, le transfert suit une séquence fixe :

- **Mesure réseau :** le contrôleur ATS surveille la tension du réseau entrant et l'état des phases.
- **Détection de défaut réseau :** dès que la tension sort de la plage admise pendant la temporisation réglée, le contrôleur envoie l'ordre de démarrage au groupe.
- **Stabilisation du groupe :** le contrôleur attend que le régime moteur et la tension du groupe se stabilisent dans la plage autorisée.
- **Transfert :** les contacts ou le disjoncteur ATS ouvrent le chemin réseau et ferment le chemin groupe vers la charge.
- **Retour après rétablissement :** lorsque le réseau reste stable pendant la temporisation de retour, le contrôleur repasse la charge sur le réseau et laisse l'installation refroidir avant l'arrêt.

L'armoire remplit donc deux rôles : détecter si le réseau est sain, et réaliser la commutation physique sous verrouillage électrique et mécanique qui empêche les deux sources d'être connectées ensemble.

## 2. Première séparation : défaut de signal ou défaut d'actionneur ?

Avant de toucher aux réglages, la première étape utile consiste à décider de quel côté de l'ATS se situe la panne.

- **Confirmez que le réseau est réellement coupé :** vérifiez l'arrivée au niveau des bornes ATS avec un appareil de mesure ou un voyant séparé, sans vous fier uniquement à l'éclairage des locaux. Une coupure partielle, une phase manquante ou une tension fortement sous-cotée peuvent tromper un contrôleur qui attend un signal réseau propre.
- **Vérifiez le circuit de mesure réseau :** poursuivez le câblage de mesure pour repérer un conducteur rompu, une borne desserrée, un fusible grillé ou une phase ouverte qui empêche le contrôleur de lire l'état réel du réseau.
- **Observez le comportement du contrôleur :** notez si l'installation reçoit un ordre de démarrage. Si le moteur démarre mais que les contacts ne bougent pas, la chaîne de mesure et de démarrage peut être saine et le défaut se situe plus près de l'actionneur de commutation. Si l'installation ne reçoit jamais d'ordre de démarrage, suspectez d'abord le circuit de mesure réseau ou l'entrée du contrôleur.

Séparer ainsi le problème évite de passer au crible moteur, alternateur et armoire alors qu'un seul maillon est en panne.

## 3. Réglages du contrôleur et temporisations à vérifier

De nombreuses pannes apparentes d'ATS sont des questions de paramètres ou de mode, et non du matériel défaillant.

- **Mode automatique activé :** l'armoire doit être en mode automatique (à distance). Un contrôleur laissé en mode manuel ou un sélecteur local ne réagit pas à la coupure réseau même si l'installation est mécaniquement prête.
- **Temporisation de démarrage :** vérifiez que le délai de coupure réseau est réglé pour l'installation ; un délai trop court bascule sur une simple chute momentanée, tandis qu'un délai excessif retarde l'ordre de démarrage après une vraie coupure.
- **Délai de préparation du groupe :** contrôlez que le contrôleur attend la stabilité de la tension et de la fréquence avant d'ordonner le transfert. S'il tente de commuter alors que le groupe prend encore son régime, le transfert peut s'avorter ou la charge peut tomber.
- **Seuils de tension et de fréquence :** vérifiez que les limites admises réseau et groupe correspondent aux charges protégées ; des seuils décalés peuvent refuser un transfert valide ou accepter une alimentation faible.

Le manuel du contrôleur du modèle d'ATS installé définit les valeurs correctes des paramètres, qui doivent suivre le coffret de commande livré avec l'installation plutôt qu'un tableau générique.

## 4. Contrôles de l'actionneur et de l'alimentation de commande

Lorsque le contrôleur émet le bon ordre, le côté physique de la commutation est l'endroit suivant à examiner.

- **Actionneur de commutation :** inspectez le contacteur ou le moteur du disjoncteur et sa bobine pour traces de brûlure, enroulement ouvert ou coincement mécanique ; une bobine qui ne peut pas s'aspirer ne fermera pas le chemin groupe même sur ordre.
- **Alimentation du circuit de commande :** confirmez que le circuit de commande de l'armoire dispose d'une alimentation saine : transformateur de commande, fusible, alimentation continue ou batterie de secours selon l'équipement. Un circuit de commande qui perd l'alimentation peut laisser le dispositif de commutation dans sa dernière position.
- **Verrouillage et mécanisme :** contrôlez le verrouillage électrique et mécanique empêchant la fermeture simultanée réseau et groupe, ainsi que la tringlerie, les contacts et les auxiliaires pour usure, saleté ou obstruction.
- **Retour d'information des contacts auxiliaires :** vérifiez que le retour de position issu des auxiliaires du contrôleur correspond à la position réelle du contact ; une position mal indiquée peut faire refuser au contrôleur le mouvement suivant.

Si l'installation perd la charge ou disjoncte seulement après l'arrivée de la charge, les contrôles de capacité et de démarrage moteur sont revus séparément dans le [guide des disjonctements et pertes de puissance sous charge](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/). Une batterie de démarrage faible qui empêche un démarrage fiable est traitée dans le [guide : pourquoi la batterie du groupe se décharge en permanence](/blog/why-does-a-diesel-generator-battery-keep-going-flat-starter-battery-and-charging-system-checks/).

## 5. Pourquoi l'installation peut ne pas revenir sur le réseau après rétablissement

Un défaut de transfert agit dans les deux sens. Après le retour du réseau, la charge doit repasser sur le réseau et le groupe doit refroidir puis s'arrêter. Raisons fréquentes de cet échelon :

- **Défaut de mesure réseau :** le contrôleur ne reconnaît jamais que la tension du réseau est revenue dans sa plage admise.
- **Temporisation de retour mal réglée :** le réseau doit rester stable pendant le délai de retour avant la commutation inverse ; un délai trop long maintient l'installation en charge, tandis qu'un délai court peut faire cycler entre les deux sources.
- **Programme de retour :** la logique de retour du contrôleur peut exiger une condition non remplie, comme une tension stable, une fréquence stable ou une période de refroidissement minimale.
- **Dispositif de commutation du chemin réseau :** le contact ou le disjoncteur côté réseau peut ne pas se refermer après une longue période en secours.

Ces contrôles reprennent la séquence de transfert initial en ordre inverse.

## 6. Mise en service et vérification en usine

Notre usine de Yangzhou teste chaque installation exportée sous charge sur un banc de charge numérique de 2 MW, en contrôlant tension, fréquence, pression d'huile, température du liquide de refroidissement et fonctions de protection sur toute la plage de charge avant l'expédition. Les verrouillages ATS, seuils de mesure et temporisations de transfert sont réglés selon le schéma de commande convenu pendant l'essai en usine. Sur site, l'ingénieur de mise en service doit vérifier un transfert réel réseau-groupe-réseau sous charge lorsque les conditions le permettent, et confirmer que le contrôleur enregistre correctement la séquence et toute alarme.

Lors des visites mensuelles de routine, il convient de contrôler l'armoire ATS aux côtés des contrôles moteur de notre [liste de maintenance](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/) : gardez l'armoire propre et sèche, vérifiez l'alimentation de commande et les fusibles, prêtez l'oreille à un bruit anormal du contacteur et confirmez que le contrôleur affiche l'état réseau sain entre les coupures.

## Envoyez-nous vos observations sur l'interrupteur de transfert

Si votre groupe démarre mais que la charge ne transfère pas, l'installation ne revient pas sur le réseau après le retour du réseau, ou le contrôleur déclenche une alarme ATS ou défaut réseau, envoyez-nous le relevé du compteur d'heures, le modèle du contrôleur et son message affiché, la tension réseau mesurée aux bornes ATS, et si le dispositif de commutation bouge sur ordre. Notre équipe ingénierie peut aider à déterminer si le problème tient au circuit de mesure réseau, aux réglages du contrôleur, à l'actionneur de commutation ou au verrouillage, et confirmer la configuration et les pièces de rechange adaptées à votre installation.

[Demander un devis](/contact)
