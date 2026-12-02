---
title: "Pourquoi un groupe électrogène diesel disjoncte ou perd de la puissance sous charge : capacité, alimentation en carburant et démarrage des moteurs"
date: "2026-12-02"
excerpt: "Un groupe qui tourne bien à vide mais disjoncte, chute en tension ou cale dès que la charge arrive pointe généralement vers l'un des quatre domaines : capacité insuffisante, restriction en carburant ou en air, courant de démarrage des moteurs ou défaut d'excitation. Ce guide les distingue pas à pas."
image: "/images/blog/blog-cummins-450kw-silent.jpg"
---

![Un groupe électrogène diesel fermé et insonorisé de couleur orange dans l'atelier de montage](/images/blog/blog-cummins-450kw-silent.jpg)

Un groupe électrogène qui démarre sans difficulté mais ne tient pas la charge est l'un des retours les plus fréquents que notre équipe SAV entend après la mise en service. Le groupe fonctionne seul sans problème, le contrôleur affiche la bonne vitesse et la bonne tension, mais dès qu'une pompe, un compresseur, un ascenseur ou une ligne de production se met en marche, le disjoncteur se déclenche, la tension chute ou le moteur ralentit et cale.

Ce problème diffère de celui d'un groupe qui ne démarre pas du tout, et il diffère aussi de celui d'un groupe qui tourne mais ne transfère pas l'énergie vers le tableau. La distinction importe car le chemin de réparation ne se recoupe pas : une panne de démarrage pointe vers la batterie, l'alimentation en carburant ou le circuit de démarrage, un défaut de transfert pointe vers l'inverseur automatique (ATS) et le câblage de commande, tandis qu'un défaut côté charge pointe vers la capacité, l'alimentation en carburant, le courant de démarrage des moteurs ou le système d'excitation de l'alternateur.

Ce guide suit la façon dont nos ingénieurs séparent les causes sur site : d'abord déterminer si le défaut n'apparaît que sous charge, puis distinguer la capacité des restrictions carburant/air et de l'excitation électrique, et enfin lister les mesures à relever avant qu'un technicien n'ouvre le moteur ou l'alternateur. Les travaux sur le circuit carburant, le circuit d'excitation et le disjoncteur de sortie principal doivent être réalisés par un technicien qualifié, dans le respect des procédures de consignation.

## 1. Lire le symptôme avant de incriminer le moteur

La première distinction utile est ce qui se passe réellement quand la charge arrive :

1. **Tension et fréquence normales à vide, qui chutent ensemble sous charge :** la vitesse moteur et la tension évoluent de concert, ce qui pointe généralement vers une restriction carburant/air, la réponse du régulateur de vitesse ou un groupe sorti de sa plage de sortie stable.
2. **Fréquence stable mais tension qui s'effondre :** la vitesse moteur tient et seule la sortie électrique faiblit, ce qui pointe vers l'alternateur, le régulateur de tension (AVR), les balais ou l'enroulement.
3. **Le disjoncteur saute à l'instant où un gros moteur démarre :** le groupe est peut-être correctement dimensionné pour la charge continue, mais il ne supporte pas le courant d'appel de ce moteur, ou le réglage de protection du disjoncteur est trop serré.
4. **Le moteur ralentit, fume ou cale sous charge :** la combustion et l'alimentation en carburant ne suivent pas la puissance demandée.

Relever lequel de ces cas est observé réduit déjà la recherche à un ou deux systèmes, au lieu de retirer filtres, injecteurs et alternateur les uns après les autres.

## 2. Comparer la charge réellement connectée à la capacité nominale

Nombre de défauts côté charge ne sont pas une panne machine : la charge dépasse réellement ce que le groupe choisi peut porter.

Lors du contrôle de capacité, compter deux valeurs et non une :

- **Charge continue de fonctionnement :** le total en kW continu consommé par l'éclairage, les chauffages, les ordinateurs et les moteurs en marche, comparé à la puissance prime ou standby du groupe.
- **kVA de démarrage des moteurs :** les moteurs tirent plusieurs fois leur courant de fonctionnement pendant la première fraction de seconde, le temps que le rotor accélère. Un groupe dimensionné seulement sur les kW continus peut être pris en défaut par cet appel de courant.

Quelques points de dimensionnement qui importent sur site :

- **Régime de puissance :** un groupe standby est dimensionné pour les coupures brèves, tandis qu'un groupe prime est censé porter une charge variable sur de longues heures de fonctionnement. Mélanger les deux régimes crée des attentes que le nominal ne peut pas tenir. La différence entre les deux est expliquée dans notre guide sur la [puissance standby et prime à 550 kW](/blog/standby-vs-prime-at-550kw-choosing-the-duty-that-matches/).
- **Démarrage simultané :** plusieurs gros moteurs démarrant en même temps additionnent leurs courants d'appel, même si leur charge continue semble modeste.
- **Diversité des charges :** tous les appareils ne tournent pas à leur nominal en permanence, mais le plus gros moteur ajouté à la charge continue doit encore entrer confortablement dans le nominal du groupe.
- **Niveau de charge prolongé :** tourner longtemps près de 100 % de la sortie accélère l'usure et la température, tandis qu'un groupe maintenu sous environ 30 % de charge pendant longtemps peut accumuler du calamine, entraîner de l'huile et produire un encrassement de l'échappement. La plage de fonctionnement stable de la plupart des groupes industriels se situe dans la partie mi-haute de leur nominal.

Si la liste des charges connectées n'a jamais été réconciliée après l'ajout d'équipements sur le site, cette liste doit être reconstruite à partir des moteurs, transformateurs et chauffages réels avant de juger le groupe défectueux.

## 3. Carburant et air qui limitent la sortie sous charge

Même un groupe bien dimensionné perd de la puissance quand le carburant ou l'air ne suivent pas la demande. Ces restrictions se voient peu à vide mais deviennent évidentes quand la charge monte.

Causes courantes contrôlées sur site :

- **Filtre à carburant encrassé :** un filtre au-delà de son intervalle limite l'arrivée de carburant ; le moteur respire sans charge mais manque de carburant dès que la puissance est demandée.
- **Air dans le circuit carburant :** l'air introduit après un changement de filtre ou par un raccord desserré forme des bulles qui coupent l'alimentation sous charge.
- **Eau dans le carburant :** l'eau dans le gazole perturbe l'injection et la combustion, donne un fonctionnement irrégulier, une perte de puissance et une fumée instable. Le séparateur d'eau doit être contrôlé et purgé à l'intervalle prévu.
- **Admission d'air restreinte :** un filtre à air colmaté bloque l'oxygène, le moteur tourne en mélange riche et ne délivre pas sa pleine puissance, souvent avec une fumée noire sous charge.
- **Injecteurs usés ou mauvaise pulvérisation :** des injecteurs qui pulvérisent mal laissent une partie du carburant non brûlé, ce qui limite la sortie.
- **Défaut de turbocompresseur :** sur les gros moteurs, un turbo usé ou bloqué réduit la pression de suralimentation et plafonne la puissance disponible.
- **Qualité du carburant :** un carburant de mauvaise qualité ou contaminé brûle de façon irrégulière et tire la sortie vers le bas, surtout en charge continue.

| Point de contrôle | Quoi inspecter | Signe typique de la cause |
|---|---|---|
| Filtre et canalisations carburant | Âge du filtre, étanchéité des raccords, air dans le circuit | Fonctionnement irrégulier ou perte de puissance avec la montée en charge pointe vers une restriction carburant |
| Séparateur d'eau | Intervalle de purge, niveau d'eau, état de stockage | Accumulation répétée d'eau pointe vers le carburant ou l'étanchéité du réservoir |
| Filtre à air et admission | État du filtre, conduit et durite | Fumée noire et puissance faible sous charge pointent vers une restriction d'air |
| Injecteurs et turbo | Pulvérisation, calamine, pression de suralimentation | Perte de puissance persistante après renouvellement des filtres pointe vers une usure injecteurs ou turbo |
| Source du carburant | Fournisseur, ancienneté du stockage, contamination | Mauvais fonctionnement sur tous les régimes ramène à la qualité du carburant |

La première étape sûre est de réduire la charge et de relever si la vitesse et la tension se rétablissent. Le changement des filtres et la purge du séparateur sont des tâches courantes qui ne nécessitent pas d'ouvrir le moteur ; le contrôle des injecteurs, l'inspection du turbo et le réglage du régulateur doivent être traités en atelier ou par un technicien SAV sur site.

## 4. Contrôles de sortie électrique et d'excitation

Quand le moteur tient sa vitesse mais que la tension chute ou que l'alternateur délivre peu de sortie, le défaut est côté électrique plutôt que côté carburant.

Points qu'un technicien vérifiera :

- **Régulateur de tension (AVR) :** le régulateur automatique pilote l'excitation ; un AVR défectueux ou mal calibré laisse la tension osciller ou chuter sous charge.
- **Circuit et enroulement d'excitation :** des connexions lâches ou un enroulement d'excitation affaibli réduisent le champ magnétique dont l'alternateur a besoin pour bâtir la tension.
- **Balais et anneaux collecteurs :** sur les alternateurs à balais, des balais usés ou des anneaux encrassés interrompent le courant de champ. Les alternateurs sans balais restés longtemps à l'arrêt peuvent aussi perdre leur magnétisme résiduel et nécessiter une ré-amorçage avant de retrouver la tension.
- **Disjoncteur de sortie et bornes :** un disjoncteur ouvert ou à moitié fermé, une borne de sortie desserrée ou une phase mal connectée peuvent couper ou affaiblir la livraison même quand l'alternateur est sain.
- **Équilibre des phases :** une charge triphasée très déséquilibrée sollicite une phase et peut déclencher la protection ou faire chuter la tension sur cette phase.
- **Section et longueur du câble :** un câble de sortie trop fin ou trop long crée sa propre chute de tension entre les bornes de l'alternateur et la charge, si bien que le groupe paraît faible à l'extrémité distante alors que ses bornes affichent correct.

Ce volet électrique recoupe les contrôles du guide du [groupe qui démarre mais ne transfère pas l'énergie](/blog/diesel-generator-starts-but-does-not-transfer-power-ats-breaker-and-avr-checks/), où l'AVR, le disjoncteur et le chemin d'excitation sont examinés dans le contexte de l'ATS.

## 5. Courant de démarrage des moteurs et options de démarrage progressif

Un gros moteur est souvent le déclencheur qui fait disjoncter un groupe par ailleurs sain. Quand un moteur démarre direct en ligne, il tire un courant d'appel élevé jusqu'à ce que le rotor atteigne sa vitesse, et ce courant de démarrage peut exiger plus de kVA dans les premiers instants que la charge de fonctionnement elle-même.

Moyens de réduire ce choc de démarrage :

- **Démarreur progressif :** il fait monter la tension moteur de façon graduelle pour limiter le palier initial de courant.
- **Démarrage étoile-triangle :** les enroulements du moteur sont couplés en étoile au démarrage, puis passent en triangle en marche, ce qui réduit le courant d'appel.
- **Séquence de démarrage :** démarrer les plus gros moteurs en premier ou échelonner les démarrages, plutôt que de tout mettre en route d'un coup.
- **Charge du moteur au démarrage :** décharger pompes et compresseurs avant le démarrage réduit le couple que le moteur doit vaincre pendant l'accélération.

Si le groupe ne disjoncte que lors du démarrage d'un moteur particulier, comparer le kVA de démarrage de ce moteur à la capacité de démarrage courte du groupe avant de conclure que l'alternateur ou le moteur est défectueux.

## 6. Réglages de protection et câblage du site

Parfois la machine est saine mais la protection ou le câblage sont réglés pour une condition erronée :

- **Réglage du disjoncteur :** le déclenchement par surintensité ou surcharge peut être fixé sous la charge continue réelle, surtout après un changement de tableau ou l'ajout d'une nouvelle charge.
- **Transformateurs de courant et paramètres de protection :** des ratios de TC désaccordés ou des seuils de protection inadéquats peuvent déclencher sur un courant encore dans le nominal du groupe.
- **Section du câble :** des câbles trop fins pour la distance supportent une chute résistive et chauffent sous charge, ce qui se lit comme une puissance faible en bout de charge.
- **Mises à la terre et neutre :** des prises de terre lâches ou mal réalisées peuvent déclencher la protection de défaut à la terre ou créer des tensions de phase instables.

Ce sont des points d'installation sur site et non des défauts moteur ; on les oublie souvent quand un défaut côté charge est attribué au générateur lui-même.

## 7. Quoi relever avant d'appeler un technicien

Un relevé clair raccourcit la visite de réparation et évite de remplacer des pièces qui n'étaient jamais la cause réelle. Notez :

- Si le défaut apparaît à vide ou seulement sous charge, et quel équipement se mettait en marche à ce moment-là.
- Les mesures du contrôleur : tension, fréquence/vitesse moteur, pourcentage de charge, pression d'huile, température de liquide de refroidissement et heures de fonctionnement.
- Si la tension et la fréquence chutent ensemble, ou si la fréquence tient et que seule la tension chute.
- La liste des moteurs avec leurs kW et tout démarrage progressif ou schéma étoile-triangle connu.
- L'origine du carburant, la dernière révision filtres et huile, et la fréquence de purge du séparateur d'eau.
- Tout code ou message d'alarme du contrôleur, ainsi que l'indicateur de déclenchement du disjoncteur.
- Des photos de l'afficheur du contrôleur et du tableau de sortie, prises depuis une position sûre, loin des surfaces chaudes et des pièces en mouvement.

Pour rappel, un groupe qui surchauffe sous charge a sa propre série de causes traitée dans le [guide de diagnostic de surchauffe](/blog/diesel-generator-overheating-8-causes-and-how-to-fix-them/), et l'entretien courant qui maintient sains les circuits carburant, air et huile figure dans la [liste mensuelle de vérification](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). La consommation de carburant et le coût d'exploitation par puissance sont expliqués séparément dans le guide sur [combien de carburant consomme un générateur diesel](/blog/how-much-fuel-does-a-diesel-generator-use-running-cost-explained-for-buyers/).

## 8. Dimensionner le groupe à la charge réelle

Quand le contrôle de capacité montre que le groupe existant ne peut porter ni la charge continue ni le courant de démarrage des moteurs, la solution habituelle est de monter en puissance ou d'ajouter un second groupe, plutôt que de chercher des pannes sur une machine qui dépasse simplement sa limite. Les groupes fermés insonorisés tels que le [groupe diesel silencieux Cummins 500 kW](/products/cummins-500kw-silent-diesel-generator/) sont souvent choisis pour les sites où le contrôle du bruit et une capacité standby stable comptent tous deux ; notre équipe d'ingénieurs peut aider à réconcilier la liste des charges connectées, le kVA de démarrage des moteurs et le régime de puissance avant la proposition commerciale.

Notre usine de Yangzhou teste sous charge chaque groupe exporté avant expédition sur un banc de charge numérique de 2 MW, en contrôlant tension, fréquence, pression d'huile, température de liquide de refroidissement et fonctions de protection sur toute la plage de charge. La garantie usine standard couvre un an ou 1000 heures de fonctionnement, la première échéance retenue ; le moteur, l'alternateur et le contrôleur sont traités selon le contrat d'achat et le document de garantie.

## Envoyez-nous votre liste de charges et vos mesures

Si votre générateur disjoncte, chute ou cale quand la charge arrive, envoyez-nous les mesures du contrôleur, la liste des charges moteurs et équipements, les heures de fonctionnement, l'historique d'entretien carburant et huile, ainsi que tout code d'alarme. Notre équipe d'ingénieurs peut aider à distinguer si le problème pointe vers le dimensionnement de capacité, une restriction carburant ou air, le courant de démarrage des moteurs, ou un défaut d'excitation et de protection, avant que vous n'organisiez l'intervention sur site.
