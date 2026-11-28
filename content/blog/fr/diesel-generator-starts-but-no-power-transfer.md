---
title: "Le groupe électrogène démarre mais ne transfère pas la charge : vérifications ATS, disjoncteur et AVR"
date: "2026-11-28"
excerpt: "Quand le moteur tourne mais que le bâtiment reste sans alimentation, la cause se situe souvent au disjoncteur de sortie, à la logique ATS, au système d’excitation/AVR ou au câblage de la charge. Ce guide explique où mesurer en premier et quoi transmettre au technicien."
image: "/images/blog/blog-cummins-200kw-standard.jpg"
---

![Groupe électrogène diesel ouvert préparé pour un contrôle électrique](/images/blog/blog-cummins-200kw-standard.jpg)

Un groupe électrogène qui démarre mais ne prend pas la charge est un défaut différent d’un groupe qui ne démarre pas du tout. Le moteur a déjà prouvé qu’il pouvait lancer, s’allumer et tourner, mais l’éclairage, les moteurs ou les équipements process restent sur le réseau, ou restent hors tension alors que l’ATS aurait dû transférer le tableau. À ce stade, vérifier seulement la batterie ou le carburant ne suffira pas.

Ce guide suit la séquence utilisée par notre équipe de service sur site : d’abord vérifier si l’alternateur produit de la tension, puis contrôler le disjoncteur de sortie et la protection, ensuite le commutateur de transfert automatique, et enfin le câblage et l’équilibrage de la charge. Les mesures électriques doivent être réalisées par un électricien qualifié, avec consignage, sondes adaptées et schéma unifilaire du site.

## 1. Distinguer « le moteur tourne » et « l’alimentation atteint la charge »

Un système de secours peut échouer indépendamment à quatre étapes :

1. Le contrôleur reçoit la perte réseau et lance le moteur.
2. L’alternateur construit la tension après que le moteur atteint la vitesse nominale.
3. Le disjoncteur de sortie se ferme et la protection autorise l’alimentation de la charge.
4. L’ATS transfère le tableau du réseau vers le générateur.

Si le moteur tourne mais que le tableau du bâtiment ne change pas, le défaut peut se situer à toute étape après le démarrage. Ne considérez pas le générateur comme défectueux avant d’avoir mesuré la tension aux bornes de l’alternateur, au disjoncteur côté générateur, à l’entrée ATS et aux bornes de charge.

Il est utile de noter ce qu’affiche le contrôleur : alarme, temporisation de transfert, disjoncteur ouvert, sous-tension, surintensité ou phase manquante. Ces messages réduisent la recherche avant d’ouvrir un coffret.

## 2. Contrôler la sortie alternateur : tension, fréquence et vitesse

Avant de vérifier l’ATS, confirmez que le générateur produit bien de l’électricité.

Pour un groupe 50 Hz, la vitesse nominale est généralement 1500 tr/min ; pour un 60 Hz, 1800 tr/min. Mesurez la fréquence au contrôleur ou aux bornes de l’alternateur. Si la fréquence est basse ou instable, le moteur peut ne pas atteindre la vitesse nominale à cause d’une restriction carburant, d’un régulateur, d’air dans le circuit ou d’une surcharge. Si la fréquence est stable mais la tension absente ou fluctuante, le défaut vient plutôt de l’excitation, de l’AVR, des balais, de l’enroulement de champ ou de l’aimantation résiduelle.

Sur un alternateur sans balais resté longtemps à l’arrêt, l’aimantation résiduelle peut disparaître. Le moteur tourne normalement, mais l’alternateur ne peut pas créer la tension initiale nécessaire à l’excitation. On le diagnostique quand vitesse et alimentation carburant sont normales et que la tension de sortie reste proche de zéro.

| Point de contrôle | Quoi mesurer | Cause typique d’absence d’alimentation |
|---|---|---|
| Écran contrôleur | Fréquence, tension, code d’alarme | Vitesse normale mais tension nulle : excitation ou AVR |
| Bornes alternateur | Tension phase-phase et phase-neutre | Pas de tension ici : défaut avant le disjoncteur |
| Vitesse moteur | 1500 tr/min à 50 Hz ou 1800 tr/min à 60 Hz | Vitesse basse ou instable : carburant/régulateur |
| Batterie et alimentation contrôle | Tension 12 V ou 24 V | Alimentation de contrôle faible peut bloquer la fermeture du disjoncteur ou le transfert ATS |

## 3. Inspecter le disjoncteur de sortie et le verrouillage protection

Si l’alternateur produit la bonne tension mais que la charge reste sans alimentation, le point suivant est le disjoncteur côté générateur.

Vérifiez si le disjoncteur est tombé en position ouverte. Une surintensité, un court-circuit, un défaut terre ou un verrouillage protection peut laisser le moteur tourner mais empêcher le disjoncteur d’alimenter le tableau. Notez l’indication de déclenchement avant tout réarmement. Réarmer sans trouver la cause peut reproduire le déclenchement pendant une coupure.

Contrôlez aussi :

- Bornes du disjonctier desserrées, brûlées ou décolorées.
- Alimentation du circuit de fermeture du disjoncteur.
- Réglages sous-tension, surintensité et défaut terre.
- Section et raccordements du câble de sortie pour une chute de tension excessive.
- Équilibrage des trois phases une la charge restaurée.

Le démarrage d’un moteur crée un fort courant d’appel. Si le disjoncteur déclenche seulement au démarrage des moteurs, vérifiez le mode de démarrage, la section du câble, le réglage contrôleur et la capacité du générateur par rapport au kVA de démarrage.

## 4. Tester la logique de transfert ATS et la détection réseau

L’ATS décide quand déconnecter le réseau, fermer le contacteur générateur et retransférer le tableau une fois le réseau stabilisé. Un générateur peut fonctionner parfaitement sans que l’ATS transfère, à cause d’un défaut de détection, d’alimentation de contrôle ou de contacteur.

Vérifiez dans l’ordre :

1. **Mode automatique:** confirmez que le contrôleur et l’ATS sont en mode automatique, et non manuel ou test.
2. **Détection réseau:** vérifiez que le circuit de mesure réseau détecte une vraie perte d’alimentation. Un câble de mesure cassé, une phase manquante ou un signal de transformateur erroné peut faire croire à l’ATS que le réseau est encore sain.
3. **Alimentation contrôle:** le circuit auxiliaire ATS nécessite une alimentation stable. Une batterie faible, un fusible desserré ou une alimentation contrôle morte peut empêcher le contacteur de se fermer.
4. **Bobine contacteur ou disjoncteur:** écoutez si le contacteur de transfert s’excite. Si la bobine n’aspire pas, elle peut nécessiter remplacement ; si elle aspire mais le tableau ne change pas, cherchez contacts, verrouillage ou liaison mécanique.
5. **Temporisation transfert et retour:** certains contrôleurs attendent la chauffe moteur, la stabilité réseau et un retard fixe avant de transférer ou de revenir. Confirmez que les réglages correspondent au projet.
6. **Verrouillage mécanique:** les contacteurs réseau et générateur ne doivent jamais fermer ensemble. Un verrouillage endommagé ou mal réglé peut bloquer le transfert générateur par sécurité.

Si le réseau revient mais que le générateur ne s’arrête pas, contrôlez séparément le circuit de détection ATS et le paramètre de temporisation de retour.

## 5. Tracer le côté charge après l’ATS

Quand l’ATS affiche transféré mais que l’équipement ne fonctionne pas, descendez vers le tableau de charge.

Vérifiez si le disjoncteur côté charge est fermé, si les bornes sont serrées et si une phase n’a pas été perdue. Un déséquilibre triphasé important, une connexion neutre desserrée ou un déclenchement fuite terre peut laisser certains appareils sous tension et d’autres arrêtés. Pour les prises monophasées, confirmez phase et neutre ; pour les moteurs triphasés, confirmez le séquencement des phases et les réglages protection moteur.

Si la tension est présente en sortie ATS mais absente dans un tableau de distribution, le point ouvert se trouve généralement dans un câble, une borne, un disjoncteur ou une connexion entre ces points. Mesurez la tension à chaque étape accessible plutôt que de supposer le câble bon.

## 6. Distinguer défauts tension et défauts moteur

Le symptôme aide à identifier le côté système :

- **Fréquence et tension fluctuantes ensemble:** contrôlez carburant, filtre, restriction air, régulateur, actionneur et variations de charge.
- **Fréquence stable, tension fluctue ou chute sous charge:** contrôlez AVR, enroulement champ, balais sur alternateurs à balais, connexions excitation desserrées et équilibre triphasé.
- **Tension normale à l’alternateur, absente à l’ATS:** concentrez-vous sur disjoncteur, verrouillage protection, câblage contrôle et contacts ATS.
- **ATS transféré mais tableau charge hors tension:** contrôlez disjoncteurs en aval, bornes, continuité de phase et protection neutre/terre.

## 7. Préparer avant d’appeler un technicien

Un dossier de diagnostic clair réduit le temps de réparation. Rassemblez :

- Code d’alarme et historique du contrôleur.
- Tension aux bornes alternateur, entrée/sortie ATS et tableau affecté.
- Fréquence, vitesse moteur et heures de fonctionnement.
- Tension batterie ou alimentation contrôle.
- Schéma unifilaire, modèle ATS et réglages disjoncteur.
- Photos de l’écran contrôleur, armoire ATS et raccordements câbles.
- Si le défaut apparaît au premier démarrage, après longue immobilisation ou seulement au démarrage des moteurs.

Notre usine de Yangzhou teste chaque groupe exporté sous charge sur un banc de charge numérique de 2 MW avant expédition, en contrôlant tension, fréquence, pression d’huile, température du liquide de refroidissement et fonctions de protection sur toute la plage de charge. La garantie usine standard couvre un an ou 1000 heures de fonctionnement, selon la première échéance ; les conditions du moteur, de l’alternateur et du contrôleur sont précisées dans le contrat d’achat et le document de garantie. Sur site, le câblage, les réglages ATS, la section des câbles et l’équilibrage de charge doivent encore correspondre au projet.

## Contrôles liés et prochaine étape

Si votre générateur ne démarre pas du tout, consultez les causes courantes dans notre [guide de dépannage de générateur diesel](/blog/why-your-diesel-generator-won-t-start-7-common-causes-and-fixes/). Pour la prévention courante, suivez la [checklist mensuelle de maintenance générateur](/blog/generator-maintenance-checklist-12-tasks-every-site-should-do-monthly/). Les groupes ouverts comme le [générateur diesel ouvert Cummins 200–290 kW](/products/cummins-200-290kw-open-diesel-generator/) sont souvent utilisés quand le local du projet fournit son propre capot, sa ventilation et son tableau ATS.

Envoyez votre liste de charges, schéma unifilaire, code d’alarme contrôleur et lectures de tension mesurées. Notre équipe ingénierie peut aider à identifier s’il s’agit d’un défaut d’excitation alternateur, d’un problème de transfert ATS, d’un déclenchement protection ou d’un défaut de câblage côté charge avant d’organiser l’intervention sur site.
