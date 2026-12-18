---
title: "Pourquoi la vitesse ou la fréquence d'un groupe électrogène diesel fluctue (ralenti de chasse) : contrôles de l'alimentation carburant, du régulateur et de l'actionneur"
date: "2026-12-18"
excerpt: "Lorsque l'aiguille de fréquence monte et descend et que le moteur oscille ou chasse, le problème se situe généralement du côté du réglage de vitesse du moteur plutôt que de l'alternateur. Ce guide sépare les défauts d'alimentation carburant des défauts de régulateur et d'actionneur, liste les contrôles dans l'ordre de site et explique l'effet d'une vitesse instable sur la charge raccordée."
image: "/images/blog/generator-speed-frequency-hunting.jpg"
---

![Groupe électrogène diesel ouvert Cummins en cour d'usine : moteur, radiateur, alternateur et panneau de commande visibles](/images/blog/generator-speed-frequency-hunting.jpg)

Sur un groupe électrogène de secours en bon état, la fréquence reste stable à 50 Hz (1500 tr/min pour une machine à quatre pôles), et les aiguilles de tension et de courant évoluent calmement. Un autre tableau apparaît lorsque la fréquence oscille de haut en bas, que le moteur pulse et que le groupe se met à chasser ou cycler : l'aiguille va et vient, la couleur des fumées change avec la pulsation, et les contacteurs ou relais peuvent vibrer sous la fluctuation. Ce guide suit les questions de service après-vente et la pratique de banc de charge enregistrées dans notre usine de Yangzhou. Il se concentre sur le côté réglage de vitesse du moteur et sépare les défauts d'alimentation carburant des défauts de régulateur et d'actionneur, sans traiter l'ensemble comme une inconnue.

## 1. À quoi ressemble une vitesse ou une fréquence instable

L'instabilité de vitesse apparaît d'abord sur l'afficheur de fréquence du contrôleur, puis sur la charge raccordée.

- **Oscillation de fréquence :** l'aiguille de fréquence se place au-dessus et en dessous de la consigne de façon répétée, au lieu de tenir 50 Hz. La vitesse moteur correspondante oscile autour de 1500 tr/min. Pour une machine en 60 Hz, la vitesse de référence est 1800 tr/min.
- **Chasse et fumée :** le moteur pulse, la couleur des fumées évolue à chaque impulsion, et le groupe ne se stabilise pas sur un ralenti ou un régime de charge régulier.
- **Signes côté charge :** les lampes scintillent, les moteurs et contacteurs réagissent à la fluctuation, et la tension et la fréquence bougent ensemble lorsque le moteur manque de régulation de vitesse.

Il vaut mieux séparer les deux côtés tôt. Une tension qui s'affaisse ou s'effondre sous charge pointe vers l'alternateur ou l'AVR, examinés dans le [guide : démarre mais ne transfère pas la puissance](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/). Une fréquence qui oscille alors que la tension est à peu près présente pointe vers le côté réglage de vitesse du moteur traité ici. Si le moteur ne lance pas du tout, le contrôle séparé des défauts de démarrage figure dans le [guide : pourquoi il ne démarre pas](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/).

## 2. Premier contrôle : l'alimentation carburant

Une alimentation carburant irrégulière est un point de départ fréquent de la chasse, car le moteur ne peut tenir une vitesse régulière que si le carburant arrive aux cylindres à un débit constant.

- **Filtre à carburant ou décanteur colmaté :** un filtre restreint prive le moteur en carburant par intermittence, et un décanteur chargé d'eau fait arriver le carburant de façon inégale. Si le décanteur doit être vidé chaque jour ou si l'on voit de l'eau dans le carburant, les symptômes et étapes de nettoyage sont traités dans le [guide : eau dans le gasoil](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
- **Carburant de mauvaise qualité :** un carburant hors spécification, une contamination ou un mélange de grades provoquent une combustion irrégulière et une vitesse instable.
- **Air ou eau dans la conduite carburant :** une bulle d'air ou une humidité piégée rendent l'alimentation intermittente, si bien que la vitesse se relâche et se resserre à chaque pulsation.

Contrôles dans cet ordre : remplacer le filtre à carburant, vidanger et inspecter le décanteur, purger l'air de la conduite et tracer tout raccord ou joint desserré, et confirmer que le carburant utilisé correspond à la spécification moteur.

## 3. Contrôles du régulateur et du système de réglage de vitesse

Une fois le côté carburant écarté, le système de réglage de vitesse est l'endroit suivant à inspecter.

- **Tringlerie du régulateur mécanique :** sur une commande mécanique, une tige de commande desserrée, une biellette usée ou un jeu excessif empêchent le régulateur de suivre rapidement la charge du moteur.
- **Réglages du régulateur électronique :** un contrôleur électronique de vitesse mal réglé, déréglé ou qui perd le contrôle peut produire un signal de vitesse qui monte et descend.
- **Actionneur et biellette de liaison :** l'actionneur de commande peut coincer, et sa biellette être pliée ou usée, de sorte que la crémaillère carburant ne se déplace pas régulièrement sur toute sa course.

Inspectez la tige de commande et la biellette pour le serrage et le jeu, vérifiez les paramètres du régulateur électronique par rapport au schéma de commande fourni avec le groupe, et contrôlez que l'actionneur se déplace sans à-coup ni point dur dans sa course.

## 4. Influence de la charge sur la vitesse

La charge influe aussi sur la façon dont le régulateur doit travailler.

- **Variations brutales de charge :** de grands démarrages moteurs et des chocs de charge répétés font chuter la vitesse puis la remontent, forçant le régulateur à corriger sans cesse. Si le groupe disjoncte ou perd de la puissance seulement après mise sous charge, les contrôles de capacité et de démarrage moteur sont examinés dans le [guide : déclenchements et perte de puissance](/blog/why-a-diesel-generator-trips-or-drops-power-under-load-capacity-fuel-supply-and-motor-starting-checks/).
- **Fonctionnement prolongé à faible charge :** l'encrassement et l'empilement humide sur longue charge légère peuvent rendre la combustion instable, qui se traduit par un fonctionnement rugueux et une vitesse irrégulière. Les causes et la pratique de banc de charge sont traitées dans le [guide : sous-charge et empilement humide](/blog/why-a-diesel-generator-should-not-run-on-very-low-load-underloading-wet-stacking-and-load-bank-practice/).

## 5. Ordre recommandé des contrôles sur site

Des plus fréquents et accessibles vers la commande moteur :

1. **Relever l'observation :** noter la plage d'oscillation de fréquence et de vitesse, si le défaut apparaît sous charge ou au ralenti, et tout code d'alarme du contrôleur affiché.
2. **Alimentation carburant :** changer le filtre, vider le décanteur, purger la conduite et vérifier la qualité du carburant.
3. **Tringlerie mécanique :** serrer et vérifier la tige de commande et la biellette du régulateur pour l'usure et le jeu.
4. **Régulateur et actionneur :** vérifier les paramètres du régulateur électronique et inspecter l'actionneur pour point dur, biellette pliée ou course irrégulière.
5. **Charge et régime :** passer en revue le profil de charge et si le groupe tourne trop légèrement depuis longtemps.

## 6. Vérification côté usine

Notre usine de Yangzhou teste chaque groupe exporté sous charge sur un banc de charge numérique de 2 MW, en contrôlant tension, fréquence, pression d'huile, température du liquide de refroidissement et fonctions de protection sur toute la plage de charge avant expédition. Les paramètres du régulateur sont réglés selon le schéma de commande convenu lors de l'essai usine. Sur site, l'ingénieur de mise en service doit vérifier la fréquence en régime stable et le rétablissement après une marche de charge lorsque les conditions le permettent, plutôt que de juger le groupe au seul ralenti. Les contrôles moteur de routine pour chaque visite mensuelle figurent dans notre [liste de maintenance](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/).

## Envoyez-nous vos observations de vitesse et de fréquence

Si la fréquence de votre générateur oscille de haut en bas, que le moteur pulse ou chasse, ou que le contrôleur déclenche une alarme de vitesse ou de fréquence, envoyez-nous la lecture du compteur horaire, le modèle du contrôleur et le message affiché, la plage d'oscillation de fréquence et de vitesse, l'état du filtre à carburant et du décanteur, et si le défaut apparaît seulement sous charge. Notre équipe d'ingénieurs peut aider à déterminer si le problème vient de l'alimentation carburant, du régulateur ou de l'actionneur, et confirmer les réglages corrects et les pièces de rechange pour votre installation.

[Demander un devis](/contact)
