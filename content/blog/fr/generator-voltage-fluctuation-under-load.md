---
title: "Groupe électrogène diesel : tension qui oscille ou chute en charge — un ordre de diagnostic pratique"
date: "2026-12-26"
excerpt: "Une tension instable sur un groupe électrogène diesel est presque toujours imputée au régulateur AVR, alors que l'AVR n'est qu'une des sept causes possibles. Ce guide fixe un ordre de mesure : les deux bons points de mesure, le « test de fréquence », la branche moteur, la branche excitation, la branche charge et la forme d'onde, avec les tolérances qui décident si le groupe est réellement en panne."
image: "/images/blog/generator-voltage-fluctuation.jpg"
---

![Groupe électrogène diesel de type ouvert avec moteur, alternateur et armoire de commande sur le châssis dans un atelier de montage](/images/blog/generator-voltage-fluctuation.jpg)

La plainte revient chaque semaine avec les mêmes mots, mais elle décrit deux défauts différents. Parfois c'est une dérive : les lampes de l'atelier montent et descendent au fil de la journée, l'aiguille du voltmètre ne se stabilise jamais et un enregistreur montre une lente oscillation entre 388 et 412 V sur un groupe nominal 400 V. Parfois c'est un creux : la tension reste exactement à 400 V jusqu'au démarrage d'un compresseur ou d'un poste de soudage, puis chute pendant une ou deux secondes avant de remonter. La première plainte est un problème de régulation. La seconde est le plus souvent un problème de charge ou de réserve d'excitation. On les confond parce que les deux se racontent comme « la tension n'est pas stable » et parce qu'on y répond souvent en changeant l'AVR.

Nous remplaçons moins d'AVR que les clients ne l'imaginent. Dans les rapports après-vente des groupes montés dans notre usine de Yangzhou, une tension instable se termine le plus souvent sur une borne de mesure desserrée, un balai usé, une ligne de carburant qui aspire de l'air, une phase surchargée ou une longueur de câble depuis toujours trop fine pour la distance. Un échange d'AVR masque le symptôme quelques jours lorsque le vrai défaut est une borne intermittente, et c'est pourquoi la même plainte revient après la saison des pluies suivante.

Ce qui suit est l'ordre que nous appliquons sur site, dans la séquence qui élimine le plus de causes avec le moins de travail. Il suppose un groupe triphasé 400/230 V, 50 Hz, mais la logique vaut pour des machines en 380 V, 415 V et 60 Hz.

## Ce que donne réellement un groupe en bon état

Avant de parler de panne, il faut s'accorder sur les chiffres d'un groupe sain. Avec un régulateur de vitesse électronique et un AVR en état de marche :

- **Régime établi, charge constante :** tension de ligne à environ ±1–2 % du nominal, et largement à l'intérieur des ±5 % que la plupart des contrats de fourniture acceptent.
- **Fréquence :** à ±0,5 % du nominal, soit 49,75–50,25 Hz pour un groupe 50 Hz. Un régulateur mécanique peut admettre un peu plus lors d'un échelon de charge, mais doit se stabiliser en quelques secondes.
- **Creux momentané au démarrage direct d'un moteur :** une chute d'environ 10–25 % de la tension nominale, récupérée en une à deux secondes. Un creux dans cette plage relève de la physique normale, pas d'un défaut.
- **Équilibre entre phases :** tensions de phase à environ 1–2 % les unes des autres pour des courants de phase voisins.

Si le site ne sait pas énoncer ces seuils, la discussion sur le point de savoir si le groupe est en panne ne se termine jamais. Un procès-verbal de mise en service avec ces quatre relevés sous une charge connue vaut mieux que n'importe quel avis ultérieur.

## Étape 1 — Mesurer en deux points, pas en un

L'après-midi le plus souvent perdu est celui passé à tester un générateur qui n'était pas le problème. Mesurez la tension aux bornes du générateur puis à la charge, au même instant et sous la même charge.

Si la tension aux bornes est stable et que celle de la charge s'affaisse, le générateur régule correctement et le défaut est dans l'acheminement : section de câble face à la longueur, cosses sous-dimensionnées, conducteurs aluminium sur barres cuivre sans interface bimétallique, ou longue liaison à fort courant où une chute de deux ou trois pour cent devient un papillotement visible. La chute dans la ligne d'alimentation doit rester sous environ 3 % à pleine charge, et sous 5 % même sur de longues distances. Mesurez la chute, ne l'estimez pas, et mesurez-la sous charge réelle plutôt qu'à vide.

Si les deux relevés bougent ensemble, le générateur ou son excitation est en cause, et les étapes suivantes s'appliquent.

## Étape 2 — La fréquence sépare le défaut en deux

Un appareil qui affiche tension et fréquence simultanément règle vite la question suivante, et c'est celle qui décide s'il faut appeler un mécanicien ou un électricien.

| Ce que montre l'appareil | Où se trouve presque toujours le défaut |
|---|---|
| Tension et fréquence bougent ensemble | Régime moteur : alimentation carburant, régulateur, actionneur |
| Fréquence stable, tension mobile | Excitation : AVR, balais, excitatrice, câblage de mesure |
| Tension qui chute seulement à l'instant de la mise en charge | Courant de démarrage, câble, réserve de l'alternateur |
| Une phase basse, les deux autres stables | Répartition de charge, bobinage ou connexion de phase |
| Tension haute à vide, correcte en charge | Réglage de mesure ou statisme, parfois un AVR fatigué |

La tension et la fréquence sont liées au régime du moteur : si les deux dérivent, l'alternateur ne fait que rapporter fidèlement un problème de vitesse. Si la fréquence est parfaitement stable alors que le voltmètre dérive, le moteur tient son régime et l'alternateur n'est simplement pas piloté.

## Étape 3 — La branche moteur : pompage, air et carburant

Un groupe qui pompe à faible charge et se stabilise en charge aspire en général de l'air dans le circuit de carburant. Remontez le côté aspiration : lignes de carburant, porte-filtres primaires, joints de la pompe d'amorçage manuelle et le joint torique de tête de filtre réutilisé une fois de trop. Un filtre partiellement colmaté se comporte de la même manière à faible débit et plus mal à fort débit : vérifiez les deux régimes.

Au-delà du carburant, examinez le régulateur. Un régulateur électronique dont le capteur de régime est sale, dont la tringlerie d'actionneur est desserrée ou dont le gain est trop élevé pompera à faible charge et s'adoucira à mesure que la charge monte. Sur les régulateurs mécaniques, contrôlez le jeu de la tringlerie et le niveau d'huile dans le carter du régulateur. Sur des groupes en parallèle, un statisme jamais accordé avec les autres machines se traduit par un lent échange de tension et de fréquence entre groupes qui ressemble exactement à un problème d'AVR tant qu'on n'a pas regardé le partage de charge.

## Étape 4 — La branche excitation, par ordre de probabilité

Quand la fréquence est stable et la tension ne l'est pas, la cause est dans la chaîne d'excitation : câblage de mesure, AVR, porte-balais, excitatrice, pont redresseur tournant et enfin les bobinages.

**Le câblage de mesure** est là où nous trouvons le plus de défauts. L'AVR mesure la sortie de l'alternateur sur deux conducteurs souvent passés dans la boîte à bornes, et une cosse mal sertie ou une vis qui chauffe depuis deux ans produit exactement le symptôme que le client décrit comme « l'AVR a lâché » : des heures stable, puis un échelon, puis stable de nouveau. Contrôlez les fils de mesure aux deux extrémités, vérifiez qu'ils sont sur les bornes correspondant à la tension pour laquelle le groupe est câblé, et contrôlez la chute de tension dans le circuit de mesure lui-même.

**L'AVR** vient ensuite. Ses potentiomètres de stabilité et de statisme tombent effectivement en panne, et un potentiomètre qui a dérivé rend la tension lente à se rétablir après un changement de charge. Le remplacer par une unité en état est un test légitime, mais seulement après contrôle du câblage de mesure et du porte-balais, sinon la nouvelle unité héritera du même défaut.

**Le porte-balais**, sur les alternateurs à balais, est une pièce d'usure qui se comporte comme un défaut de régulation. Des balais usés à la moitié de leur longueur d'origine, un ressort détendu, une bague collectrice au film irrégulier ou un balai qui n'appuie pas sur toute sa face donnent une tension juste à une charge et fausse à une autre. Observez les bagues à l'arrêt et les faces de balais pour y chercher des éclats ou un poli miroir sur un seul point.

**L'excitatrice et le redresseur tournant** arrivent ensuite. Une diode défaillante dans le redresseur tournant se traduit en général par une tension basse et de plus en plus instable à mesure que la charge monte ; on la trouve en testant les diodes, pas en changeant le régulateur.

**Les bobinages** sont en dernier parce qu'ils sont les moins probables et les plus coûteux à condamner. Un essai de résistance d'isolement à l'arrêt, comparé au procès-verbal de mise en service, indique si l'humidité est entrée dans la machine. Un bobinage qui a pris l'humidité après un long arrêt régule mal et peut perdre complètement son magnétisme rémanent.

## Étape 5 — Plus aucune tension après un arrêt prolongé

C'est un autre défaut portant le même nom. Un alternateur sans balais resté à l'arrêt pendant des mois peut perdre son magnétisme rémanent et ne plus rien produire au démarrage du moteur, quoi que fasse l'AVR. Vérifiez que le groupe est au régime nominal, que le disjoncteur de sortie est fermé et que l'AVR est alimenté ; puis amorcez le champ selon la procédure du constructeur de l'alternateur. L'amorçage rétablit le champ, mais s'il faut le refaire chaque saison, la vraie tâche est une procédure de séchage et un contrôle de l'isolement de la machine, pas un nouvel amorçage.

## Étape 6 — Une tension qui ne chute qu'à l'arrivée de la charge

Un groupe qui tient parfaitement la tension à vide, s'affaisse en charge puis récupère quand la charge est retirée parle de réserve et non de régulation.

Commencez par la charge. Un moteur en démarrage direct appelle cinq à sept fois son courant nominal pendant une fraction de seconde, et un groupe dimensionné seulement pour la charge en régime affichera cet appel comme un creux profond. Démarreurs progressifs, démarrage étoile-triangle et variateurs de fréquence réduisent l'appel et, avec lui, le creux, et coûtent en général moins cher qu'un alternateur plus grand.

Contrôlez ensuite la ligne, car un câble déjà limite en régime peut sortir largement de ses limites pendant un démarrage. Puis regardez la machine : un alternateur dont le gabarit a été ajusté au plus près des kW du moteur tiendra la tension en charge établie et peinera au démarrage de moteurs, simplement parce que sa puissance de court-circuit et sa réactance subtransitoire sont dimensionnées pour le régime de travail. Un groupe équipé d'un alternateur de gabarit supérieur à ce que le moteur exige strictement démarre plus souplement avec le même moteur : c'est pourquoi certains acheteurs spécifient le gabarit d'alternateur séparément de la puissance moteur.

Enfin, confirmez la charge face au régime nominal. Un groupe 400 V chargé au-delà de son régime principal s'affaisse parce qu'on lui demande plus qu'il n'a été vendu pour fournir. Pincez le courant sur les trois phases, totalisez les kW et comparez à la plaque, pas au chiffre du bon de commande.

## Étape 7 — Forme d'onde, harmoniques et neutre

Les charges modernes déforment la tension sans que le groupe soit en panne. Variateurs, redresseurs d'onduleurs, drivers LED et onduleurs de soudage appellent du courant par impulsions courtes, et l'aplatissement qui en résulte apparaît sur un appareil ordinaire comme une tension qui n'atteint jamais tout à fait sa crête. Travaillez avec un appareil à valeur efficace vraie et, si l'onde est visiblement déformée, traitez la lecture comme un symptôme de la charge et non de la machine.

Dans un système triphasé à quatre fils, des charges électroniques monophasées peuvent porter le courant de neutre au-delà de ce qu'un contrôle superficiel attend. Un neutre chaud, une borne décolorée ou une tension qui diffère entre phases uniquement quand le matériel de bureau fonctionne désignent la distribution et non la production. Rééquilibrez la charge monophasée entre phases avant de toucher à l'alternateur.

## Une fiche de relevés qui clôt le débat

Chacune de ces branches se tranche plus facilement avec des données prises au même moment. La fiche que nous demandons aux clients comporte huit lignes : date et heures de marche ; charge en kW et courant par phase ; tension par phase aux bornes ; tension en bout de charge ; fréquence ; si le relevé a été pris à vide, à charge partielle ou à pleine charge ; température ambiante ; et toute réparation récente. Deux jeux de relevés, l'un avant et l'autre après une modification, transforment une discussion de deux semaines en une seule visite.

## Réparer, régler ou spécifier autrement

Le diagnostic se termine par l'une de trois réponses. C'est un défaut, et l'on remplace une borne, un balai, un filtre ou une diode. C'est un réglage, et la stabilité de l'AVR, le gain du régulateur ou le statisme se règlent sur une charge de banc. Ou c'est une spécification inadaptée au service, et la réponse honnête est que le site a besoin d'un alternateur de gabarit supérieur, d'une ligne plus courte ou d'un démarrage plus doux plutôt que d'un autre régulateur.

Nous préférons donner la troisième réponse à un client plutôt que de lui vendre un quatrième AVR. Les groupes montés dans notre usine de Yangzhou sont livrés avec un relevé de tension, de fréquence et de charge pris sous une charge connue, et c'est ce relevé qui sert de référence à toute plainte ultérieure. Si votre groupe présente un problème de tension, envoyez-nous la charge à laquelle il apparaît, les deux relevés — bornes et bout de charge — et la fréquence au même instant ; nous pouvons en général dire sur quelle branche de la séquence travailler avant qu'un technicien ne se déplace. [Get a Quote](/contact)
