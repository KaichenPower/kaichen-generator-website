---
title: "Groupe électrogène diesel qui consomme plus qu'avant : partir des litres par heure"
date: "2026-12-28"
excerpt: "Une facture de carburant qui grimpe de 15 ou 20 pour cent signifie rarement que le moteur est usé. Ce guide part des litres par heure que le groupe devrait brûler à sa charge réelle, puis examine la charge, la marche à vide, la restriction d'admission, les fuites de suralimentation, le débit de retour des injecteurs, la température du liquide de refroidissement, la densité du gazole et les fuites, avec les mesures qui distinguent une variation normale d'une vraie panne."
image: "/images/blog/diesel-generator-fuel-consumption-rising.jpg"
---

![Groupe électrogène diesel insonorisé avec armoire de commande sur la face avant, posé sur le sol peint d'un atelier](/images/blog/diesel-generator-fuel-consumption-rising.jpg)

La réclamation arrive presque identique de tous les sites : le réservoir est rempli plus souvent que l'an dernier, le relevé de carburant montre un bond de 15, 20, parfois 30 pour cent, et pour le reste le groupe démarre et tient la charge comme toujours. À partir de là, la discussion prend l'une de deux directions : soit le moteur est déclaré « fatigué » et une révision générale est chiffrée, soit quelqu'un « augmente » la pompe d'injection « pour que ça tourne mieux », le seul réglage qui aggrave à coup sûr la consommation.

Nous voyons ces deux excès sur des groupes assemblés dans notre usine de Yangzhou, et la majorité des plaintes de surconsommation se termine par quelque chose de bien moins coûteux : une charge qui a réellement augmenté, un horamètre qui a discrètement compté des heures à vide, un filtre à air colmaté, une durite de suralimentation fendue, un injecteur qui renvoie trois fois son fuite normale, ou un thermostat resté ouvert depuis le dernier changement d'antigel. La consommation de carburant est l'un des rares symptômes d'un groupe que l'arithmétique peut clore avant qu'on touche à une clé.

## Commencez par la valeur que le groupe devrait donner

Chaque moteur diesel a une consommation spécifique, généralement exprimée en grammes par kilowattheure à charge nominale. Pour les moteurs de groupes industriels de la classe utilisée de 50 à 1000 kW, une plage réaliste est d'environ 200–215 g/kWh à pleine charge, montant à 230–260 g/kWh au quart de charge, car les pertes fixes — ventilateur, pompe à huile, pompe à eau, excitation — ne diminuent pas avec la charge.

Convertissez en litres avec une densité d'environ 0,84 kg/L, courante pour le gazole d'hiver sur la plupart des marchés :

| Charge (% de la puissance nominale) | Consommation spécifique (g/kWh) | Litres par heure, groupe 200 kW | Litres par heure, groupe 500 kW |
|---|---|---|---|
| 100 % | ~205 | ~49 | ~122 |
| 75 % | ~210 | ~38 | ~94 |
| 50 % | ~220 | ~26 | ~66 |
| 25 % | ~245 | ~15 | ~37 |
| À vide | — | ~6–9 | ~12–18 |

Deux lignes de ce tableau expliquent la plupart des hausses « soudaines ». D'abord, un groupe qui tournait à 80 % de charge et tourne désormais à 40 % consomme nettement plus par kilowattheure, même si les litres par heure baissent ; beaucoup de sites comparent des litres par heure d'une année sur l'autre alors que la charge a changé, et concluent que le moteur est devenu gourmand. Ensuite, la marche à vide n'est pas gratuite : un groupe de 500 kW laissé au ralenti une heure brûle encore 12 à 18 litres, et un groupe de secours essayé chaque semaine à vide ajoute des centaines de litres par an sans produire de travail utile.

Si le compteur indique 42 000 kWh le mois dernier et que le réservoir a absorbé 9 800 litres, cela fait 233 g/kWh à une charge moyenne bien inférieure à la nominale : parfaitement normal pour un groupe peu chargé. Si ce même groupe affiche 260 g/kWh à une charge moyenne de 70 %, quelque chose ne va pas et le reste de cet article s'applique.

## Mesurez le carburant, pas la jauge

La jauge de la plupart des réservoirs de base est un flotteur dans un réservoir peu profond, pas un instrument de mesure. Deux méthodes donnent des chiffres fiables :

- **Plein entre deux repères.** Remplissez jusqu'au même repère, travaillez une période définie — au moins 30 à 50 heures de marche, ou une semaine complète en puissance continue — puis remplissez à nouveau jusqu'au même repère à la même pompe, en lisant les litres sur la pompe et non sur le réservoir. Notez l'horamètre et le compteur kWh au début et à la fin.
- **Un petit réservoir journalier ou un récipient étalonné.** Là où le réservoir principal est partagé avec d'autres engins, un réservoir journalier de 200 litres avec jauge à tige est plus fiable que n'importe quel totalisateur.

Corrigez les litres en température si l'écart compte. Le gazole se dilate d'environ 0,07–0,08 pour cent par degré Celsius : 20 °C entre une livraison nocturne et un plein de midi représentent environ 1,5 % du volume, assez pour masquer une panne réelle de 5 %, pas assez pour expliquer 25 %.

## Vérifiez ensuite ce qui a changé autour du moteur

Avant de toucher au circuit de carburant, confirmez quatre faits extérieurs. Chacun peut déplacer le relevé de 10 à 20 % avec un moteur parfaitement sain.

### La charge elle-même

Comparez la lecture du compteur kWh au carburant utilisé, et la charge actuelle du site à celle de l'an dernier. Une nouvelle climatisation, une ligne de production ajoutée, une deuxième chambre froide, un compresseur plus gros ou une chaudière électrique passée du gaz à l'électricité augmentent la charge moyenne — et à charge partielle la consommation spécifique monte avec elle. Une pince ampèremétrique sur chaque phase, à la même heure de la journée, relevée sur une semaine, vaut mieux que toute opinion sur l'activité « ressentie » du site.

Séparez aussi les kW des kVA. Un groupe de 500 kVA à facteur de puissance 0,8 délivre 400 kW. Si le facteur de puissance du site a baissé — plus de charges électroniques, moteurs à l'arrêt, transformateurs surdimensionnés — le courant monte pour le même travail utile, les pertes de câble et d'alternateur croissent comme le carré du courant, et le moteur peine davantage pour les mêmes kW. Un compensateur d'énergie réactive est souvent rentabilisé par le seul carburant sur des sites sous 0,85.

### Heures de marche et temps à vide

Confrontez l'horamètre au compteur kWh. Si les heures ont augmenté de 30 % alors que les kWh n'ont pris que 5 %, le groupe a passé ce temps supplémentaire à charge légère ou à vide, et la consommation par kWh doit monter. Les essais hebdomadaires, les périodes de refroidissement après chute de charge et l'habitude de démarrer « par précaution » une heure avant l'arrivée de la charge entrent tous dans ce cas.

### Température ambiante et saison

L'air d'admission froid est plus dense et la combustion légèrement meilleure, mais le carburant froid est plus visqueux, l'huile froide coûte plus cher à pomper et les mélanges d'hiver contiennent moins de chaleur par litre que les gazoles d'été. Une variation saisonnière de 5 % est normale. Une hausse de 20 % qui commence la première semaine froide et ne redescend jamais n'est pas saisonnière.

### Ce que fait réellement le groupe

Le régime compte. Un groupe de secours qui tourne 200 heures par an à 60 % de charge et un groupe de puissance continue qui tourne 6 000 heures à 75 % ont des profils de consommation totalement différents, et un groupe passé discrètement du secours à la puissance continue parce que le réseau est devenu peu fiable affichera une forte hausse annuelle sans aucune panne.

## Les cinq causes côté moteur à tester

Quand l'arithmétique désigne le moteur et non le site, l'ordre ci-dessous élimine d'abord le moins cher et le plus fréquent.

### 1. Restriction à l'admission

Un filtre encrassé augmente la dépression d'admission, enrichit le mélange, élève la température d'échappement et coûte du carburant. La plupart des moteurs admettent une restriction maximale d'environ 6 kPa, et l'indicateur de colmatage existe précisément pour cela. Remplacez l'élément papier plutôt que de le souffler à répétition : après deux ou trois nettoyages, le média laisse passer la poussière et la lecture de l'indicateur devient trompeuse. Sur les groupes suralimentés, vérifiez la tuyauterie entre filtre et compresseur pour une durite écrasée ou un chiffon oublié lors d'une intervention — les deux se rencontrent plus souvent qu'on ne le pense.

### 2. Fuites de suralimentation et contre-pression d'échappement

Une durite d'air de suralimentation fendue, un collier desserré, un échangeur qui fuit ou un joint de collecteur fissuré laissent échapper la suralimentation, et le moteur tourne riche en charge : fumée noire, échappement plus chaud, plus de carburant pour les mêmes kW. Une contre-pression d'échappement supérieure à la limite du constructeur — généralement environ 6,7 kPa — produit le même effet par l'autre bout, souvent à cause d'un silencieux dimensionné pour un groupe plus petit, d'un long tronçon horizontal ou d'un chapeau de cheminée resté fermé.

### 3. État des injecteurs et débit de retour

Des nez usés pulvérisent mal, et un carburant mal atomisé brûle tard. Deux mesures tranchent :

- **Essai de retour.** Raccordez des tuyaux transparents aux ports de retour des injecteurs et faites tourner un temps fixe au ralenti puis à charge nominale. Un injecteur usé renvoie plusieurs fois le volume d'un injecteur sain, et cet excédent est du carburant payé et non brûlé.
- **Équilibrage des cylindres.** Mesurez la température des lumières d'échappement ou utilisez la fonction de coupure de cylindre du contrôleur : un cylindre faible montre une température d'échappement plus basse et un réglage de pompe plus élevé.

Le symptôme associé est la dilution de l'huile par le gazole : si le niveau d'huile monte entre deux vidanges et que l'huile sent le diesel, les injecteurs ou la pompe de gavage font passer du carburant dans le carter. C'est à la fois une surconsommation et une usure, à corriger avant la prochaine vidange.

### 4. Calage de l'injection et réglages du régulateur

Un calage retardé élève la température d'échappement, noircit la fumée et coûte du carburant ; un calage avancé augmente la pression dans le cylindre et le bruit. Ni l'un ni l'autre ne se règle au feeling. Si la pompe a été ouverte pour changer des joints ou si l'accouplement d'entraînement a été touché, le calage doit être vérifié selon la procédure du constructeur. De même, un régulateur réglé pour tenir la fréquence au prix d'un mélange riche, ou une statisme modifié « pour qu'il prenne la charge plus vite », coûtent du carburant en permanence.

### 5. Température de refroidissement

Un moteur qui travaille sous sa plage normale de liquide — en général 75–90 °C — consomme plus, s'use plus vite et forme des dépôts. Un thermostat bloqué ouvert, un thermostat retiré « pour les tropiques », un radiateur surdimensionné ou une sonde défaillante gardent le moteur froid. Vérifiez la température réelle au thermomètre infrarouge sur la durite supérieure et comparez à l'indicateur : un écart de 15 °C est fréquent et indique auquel se fier.

## Qualité et densité du carburant, et la fuite invisible

Le carburant se vend au volume mais travaille à la masse. Un mélange d'hiver, un gazole fortement additivé ou un lot contenant plus d'eau que le séparateur ne peut en retirer changent les litres nécessaires aux mêmes kWh. L'eau corrode aussi l'intérieur des injecteurs et réduit l'énergie délivrée ; un site qui vient de changer de fournisseur et voit la consommation monter devrait prélever un échantillon et faire contrôler densité, teneur en eau et soufre avant tout travail mécanique.

Les fuites méritent une note à part. Un suintement à un raccord, un purgeur de filtre qui fuit, une durite de retour poreuse ou une soudure de réservoir non étanche perdent des litres qui n'atteignent jamais le cylindre et, au pire, constituent un risque d'incendie près d'un collecteur chaud. Parcourez le circuit avec une lampe après une marche en charge, cherchez les zones humides et l'odeur de gazole, et contrôlez le bac de rétention. Une fuite qui se traduit par une consommation croissante sans flaque se trouve souvent sur la ligne de retour, où le carburant repart au réservoir et où le niveau semble correct.

## Tableau de diagnostic rapide

| Ce que l'on observe | Ce qu'il faut mesurer | Cause la plus probable |
|---|---|---|
| Litres par heure et kWh montent proportionnellement | Compteur kWh, relevé de charge | La charge a réellement augmenté — pas de panne |
| Litres par heure montent, kWh stables, beaucoup d'heures | Horamètre face aux kWh | Marche à vide ou à faible charge |
| Fumée noire en charge, échappement chaud | Pression de suralimentation, restriction d'admission | Fuite de suralimentation, filtre sale, contre-pression |
| Ralenti irrégulier, un cylindre froid, niveau d'huile qui monte | Essai de retour, températures d'échappement | Usure des injecteurs ou joint de pompe de gavage |
| Consommation haute après réparation de pompe ou d'accouplement | Calage selon le constructeur | Calage non rétabli |
| Le liquide ne dépasse jamais 80 °C | Thermomètre infrarouge sur la durite supérieure | Thermostat ouvert ou sonde défaillante |
| Consommation haute après changement de fournisseur | Échantillon : densité, eau, soufre | Qualité du carburant ou mélange d'hiver |
| Odeur de gazole, raccords humides, aucune flaque | Ligne de retour et soudures du réservoir | Fuite sur le retour |

## Réglez la sécurité avant de courir après les pourcentages

Deux constats arrêtent le diagnostic immédiatement. Une fuite de carburant sur ou près d'un élément d'échappement chaud, et un réservoir humide sur une soudure, sont un risque d'incendie à traiter avant tout travail d'efficacité. Un moteur dont le niveau d'huile monte avec une dilution au gazole ne doit pas enchaîner de longs cycles avant le contrôle des injecteurs, car l'huile diluée accélère l'usure des paliers bien plus vite que ne coûte le carburant.

Tout le reste se traite dans l'ordre ci-dessus, et la plupart des sites constatent que deux points — une charge qui a augmenté et un filtre à air jamais remplacé selon le plan — expliquent toute la hausse. Un relevé d'une page avec litres de remplissage, horamètre, kWh et charge moyenne transforme la plainte de l'an prochain en un contrôle de cinq minutes. La partie préventive de cette routine figure dans notre [liste mensuelle d'entretien](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/), et les défaillances côté carburant qui commencent le plus souvent par de l'eau ou de l'air dans la ligne sont traitées dans [eau dans le gazole](/blog/water-in-diesel-generator-fuel-symptoms-sources-and-how-to-keep-the-fuel-system-clean/).
