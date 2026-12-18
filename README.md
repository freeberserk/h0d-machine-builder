## v0.14.1 — Dent de Scie mi-blanche

Nouveau profil M4 renforcée : `sawtooth-mi-blanche`, 82 PV (32 corps + 50 composants), DEF 13 (10 + 3 protections), ATQ +6, initiative +5, PER +5 à 30 m, piratage DD19, token 2×2. La Dent de Scie sauvage demeure inchangée. Les dix pièces et six actions sont générables ; la surcadence modifie seulement la portée du bond, une fois par scène (arbitrage MJ). Le visuel est référencé dans H0D Visuels par la même clé.

## v0.14.0 — Menace 6 canonique du 19 novembre 2026

Remplacement intégral du lot M6 synthétique par le dossier validé `Bestiaire_Machines_Menace_6_Fiches_Foundry(2).pdf` (13 pages). Les **cinq Actors** sont maintenant assemblables, avec **45 composants destructibles** et **25 attaques ou capacités**.

| Machine | PV corps | PV pièces | PV max | DEF | ATQ | Initiative | Token | Piratage |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Shell-Walker blindé | 42 | 98 | 140 | 13 | +8 | +2 | 2×2 | DD21 |
| Bellowback de Feu sauvage | 54 | 96 | 150 | 12 | +8 | +2 | 3×3 | DD21 |
| Bellowback de Glace sauvage | 54 | 96 | 150 | 12 | +8 | +2 | 3×3 | DD21 |
| Ravageur blanc ELYSIUM | 45 | 90 | 135 | 13 | +8 | +5 | 2×2 | DD22 |
| Corrupteur Faro | 54 | 76 | 130 | 11 | +8 | +5 | 2×2 | Non piratable |

**Conventions importantes :**
- `actor.defense` reste la DEF **du corps = 10**. Les composants fournissent les bonus cumulés validés : Shell-Walker +2 bouclier/+1 châssis, Bellowback +1 plaques/+1 châssis, Ravageur +2 plaques/+1 châssis, Corrupteur +1 châssis. La DEF intacte suit automatiquement les composants.
- « Grande / 3×3 » du dossier Bellowback est enregistrée comme catégorie canonique dans `sourceCategory` et correspond à la valeur technique **`Lourde`** du menu Custom System Builder (qui ne comporte pas « Grande ») ; `tokenSize:3` fixe bien le gabarit **3×3** sans changer le Template Manager.
- **PER/Focus** : Shell-Walker +7/45 m, Bellowback +6/45 m, Ravageur blanc +7/45 m, Corrupteur Faro +7/45 m. Les capteurs -4 deviennent des bonus de capteur actif +4, pris en compte sans doubler la PER.
- **Shell-Walker** : interception +1 DEF une fois par round, contre un seul tir le visant (réaction, bouclier fonctionnel), distincte de la DEF permanente ; la deuxième pince n'ajoute pas d'attaque gratuite.
- **Bellowback sauvages** : charge, souffles, nappes et statuts détaillés ; explosion 5d6/6 m/DD17 des réservoirs **seulement sous destruction élémentaire adaptée**, volontairement laissée en texte à arbitrer par le MJ, sans déclenchement automatique inconditionnel.
- **Ravageur blanc** : 135 PV, lacération en trois paliers selon les griffes, -3 m par griffe arrière détruite, bond interrompu selon châssis/griffes, piratage DD22. Le canon blanc reste récupérable **entier si démonté proprement**, sans conversion automatique en plaques ni objet rare inventé.
- **Corrupteur Faro** : `hackable:false`, `hackDC:null`, noyau central unique 18 PV avec surcharge 3d6 au corps, contrôle jusqu'à trois machines totalisant six niveaux de menace, tableau DD M1=17 à M6=12 ; Frénésie et asservissement non cumulables, lance-grenades indépendant et Frénésie active persistante après destruction du noyau.
- Les automatismes non pris en charge par le moteur (réaction Interception, éléments conditionnels, effets Faro, contrôle de pièces) sont conservés **dans les descriptions des Items** et restent à appliquer par le MJ.

**Anciennes clés M6** : `shell-walker`, `bellowback-feu`, `bellowback-gel`, `ravageur-blanc`, `corrupteur-faro` deviennent des alias des nouvelles clés suffixées `-m6`. Cela évite les doubles Actors au prochain **import explicite** et réutilise les entrées de bibliothèque portant encore leurs noms historiques. En mode **Mettre à jour** ou **Remplacer** la bibliothèque, seules les anciennes entrées **marquées générées par H0D** et devenues obsolètes / dupliquées sont retirées ; les entrées personnalisées non générées sont conservées.

**Aucune migration automatique à l'installation** : les Actors existants, les inventaires et les tokens déjà placés en scène ne sont pas modifiés. Le bouton « Assembler » en mode « Mettre à jour » reste une action **explicite et réinitialise les Items générés** de l'Actor visé. Faire une copie de sauvegarde ou tester dans BAC avant toute mise à jour d'un Actor personnalisé. Pour les M6, seules les dimensions du **prototype du token** sont appliquées lors d'un assemblage, jamais celles de tokens déjà placés.

Les Menaces 1 à 5, l'Intégrité v2 et le système de récupération validé restent inchangés.

## v0.13.0 — Menace 6 : cinq profils structurés depuis le PDF fourni

Source : `Bestiaire_Machines_Menace_6_Fiches_Foundry(1).pdf`, pages 1 à 6.
Le statut de la source est conservé : **quatre profils validés pour le lot M6** et **Corrupteur Faro finalisé dans ce PDF**.

| Profil | PV corps | PV des pièces | PV total | DEF intacte | ATQ source |
|---|---:|---:|---:|---:|---|
| Shell-Walker | 42 | 98 | 140 | 15 | +8 |
| Bellowback Feu | 80 | 70 | 150 | 15 | +8 |
| Bellowback Gel | 80 | 70 | 150 | 15 | +8 |
| Ravageur blanc | 71 | 74 | 145 | 15 | +8 |
| Corrupteur Faro | 58 | 72 | 130 | 11 | **Non indiqué** |

**28 composants destructibles et 17 attaques/capacités** sont enregistrés dans `scripts/h0d-threat6.js`. La ligne `Corps` du PDF est traduite en **PV du corps** de l'Actor, elle n'est pas dupliquée comme Item destructible. Le Shell-Walker a DEF corps 11 + bouclier +4 = DEF intacte 15. Pour les autres, aucun bonus de pièce n'est déduit sans source. Les explosions sans rayon ni DD connus sont des textes MJ, non des effets automatisés. Le Corrupteur conserve l'asservissement (jusqu'à 3 machines pour 6 niveaux de Menace), la Frénésie Faro et ses règles de noyau central.

### Statut Foundry : bibliothèque de travail, pas Actors prêts au combat

Les profils M6 n'apportent **pas tous les champs obligatoires** du template Machine : taille/catégorie du token, DEF de chaque pièce, PER et portée, DD Scan/Piratage, sauvegardes, initiative/vitesse (sauf Corrupteur), DD capacités (sauf Corrupteur) et **ATQ du Corrupteur**. Les portées exactes de plusieurs attaques à distance manquent aussi. Ces absences restent **`null` ou des champs vides**, jamais des valeurs supposées.

- Le menu affiche désormais **Menace 6 — fiches synthétiques** et l'option **Toutes les Menace 6**.
- L'action **Générer / mettre à jour la bibliothèque** est autorisée pour les 5 profils : les pièces et attaques ont leurs valeurs connues, et les valeurs inconnues restent vides.
- Les autres actions qui modifieraient un Actor (Assembler, Synchroniser champs manquants, Synchroniser PER/DET) sont **bloquées** tant qu'un profil M6 a `importReady:false`. Les générations groupées habituelles `Toutes les machines validées` ne les incluent donc pas.
- Pour les récupérations : le canon dorsal du Ravageur blanc est explicitement récupérable selon le PDF ; sa conversion automatique en PM n'est pas autorisée tant que la pièce intacte n'est pas référencée dans le Catalogue.
- Aucun Item/Actor/stock préexistant n'est modifié automatiquement, et les Menaces 1–5, l'Intégrité v2 et les règles de récupération déjà établies restent inchangées.

Cette distinction permet de **conserver l'intégralité des données du PDF** dans GitHub sans créer de fiches jouables contenant des statistiques inventées. Pour rendre les M6 assemblables, il faudra renseigner les champs manquants et retirer leur verrou `importReady:false` après validation MJ.

## v0.12.1 — Validation définitive du Moissonneur ELYS-9

Le dossier `Bestiaire_Machines_Menace_5_Fiches_Foundry(2).pdf` (9 novembre 2026) confirme **les cinq profils**, et valide définitivement les chiffres du Moissonneur ELYS-9.

- **Moissonneur ELYS-9, Menace 5** : 110 PV (44 corps + 66 pièces), DEF 12, ATQ +7, PER +6/45 m, vitesse 9 m ou 6 m chargé, 9 composants et 10 capacités. Identité source `validation:"valide"`, `provisional:false`.
- Suppression de la mention V1 dans la fiche et le menu. Le Moissonneur entre dans les générations groupées **Toutes les Menace 5** / **Toutes les machines validées**.
- **Clawstrider** : toujours **Menace 2 individuel** ; les trois exemplaires coordonnés forment une rencontre Menace 5, sans Actor collectif. L'empreinte 2×2 reste une proposition technique.
- Règles Intégrité v2 et récupération v0.12.0 inchangées. Effets de capture, arrimage, repli, etc. conservés en texte pour arbitrage MJ.
- Une alerte générique demeure pour de futurs profils réellement provisoires.

**Aucune migration automatique** des Actors/Items existants. Pour une fiche Moissonneur déjà créée en V1, mettre à jour explicitement la bibliothèque puis l'Actor en mode « Mettre à jour » dans un monde de test ; ce mode peut réappliquer les champs CSB et ne doit pas être utilisé sans sauvegarde sur une machine personnalisée.

## v0.12.0 — Récupération par composant

Le **H0D Machine Builder** prépare les quatre champs de récupération dans les nouvelles pièces générées :
`H0D_Composant_Rendement`, `H0D_Composant_Charge_Entiere`, `H0D_Composant_Rare_Pourcent` et `H0D_Composant_Rare_Catalogue_Key`.

- **Griffes / cornes** : 1 plaque ; chance rare 10 %, uniquement si une référence rare explicite existe.
- **Capteurs** : 1 lentille ; chance rare 10 % (œil optique intact, radar Scrapper documenté).
- **Modules électroniques** : 1–3 circuits ; chance rare 5 %, uniquement si un objet rare documenté est disponible (ex. générateur furtif de Stalker).
- **Plaques / blindages** : rendement 2 / 4 / 6 selon le gabarit décrit dans la fiche ; 0 % rare, même si une autre valeur était fournie.
- **Réservoirs et faisceaux** : rendement 1 à 3 selon leur taille ; pas de taux rare inventé.
- Les noyaux, trophées nommés et pièces spéciales déjà prévus ne disparaissent pas. Une corne sans objet rare canonique conserve 10 % comme paramètre éditable, mais aucun objet n'est tiré sans référence valide.
- Les champs explicites `salvageYield`, `rareChance`, `rareKey`, `wholeCharge` de la définition de machine priment sur l'inférence (sauf l'interdiction absolue d'une plaque rare).

Le rendement dépend du **type et du gabarit de la pièce**, pas de ses PV de combat. Le demi-rendement d'une pièce endommagée et la vérification du Catalogue sont appliqués par H0D Loot. Aucune fiche de machine déjà créée dans les mondes Foundry n'est modifiée automatiquement ; seuls les nouveaux imports et les mises à jour manuelles utilisent les nouveaux champs.

## v0.11.0 — Bestiaire machines Menace 5 (dossier du 9 novembre 2026)

Les fiches du PDF *Bestiaire_Machines_Menace_5_Fiches_Foundry(1).pdf* sont disponibles dans `scripts/h0d-threat5.js` et dans le menu du Machine Builder, sans modifier les Menaces 1–4 existantes.

| Profil | Menace individuelle | PV corps / pièces = total | DEF intacte | ATQ | Statut source |
| --- | ---: | --- | ---: | ---: | --- |
| Ravageur sauvage | 5 | 40 + 55 = **95** | 13 | +7 | Validé |
| Stalker sauvage | 5 | 38 + 49 = **87** | 11 | +7 | Validé |
| Clawstrider sauvage | **2** | 10 + 18 = **28** | 11 | +4 | Validé (empreinte 2×2 proposée, non confirmée) |
| Fanghorn sauvage | 5 | 42 + 62 = **104** | 13 | +7 | Validé |
| Moissonneur ELYS-9 | 5 | 44 + 66 = **110** | 12 | +7 | **V1 numérique non validée** |

- La sélection **« Toutes les Menace 5 validées »** prépare les trois profils individuels confirmés, sans inclure le Moissonneur provisoire ni le Clawstrider Menace 2.
- Les sélections groupées **« Toutes les machines »** excluent la V1 provisoire. Le Moissonneur peut être choisi individuellement après une confirmation explicite de ses statistiques non validées.
- Le Clawstrider reste un **Actor individuel Menace 2**. Trois Clawstriders coordonnés constituent une **rencontre Menace 5** ; aucune fiche de meute ni PV collectifs ne sont créés. Sa taille **Moyenne 2×2** est uniquement le paramétrage technique proposé par le PDF.
- Les capteurs donnent **PER +6 / 45 m** (Ravageur, Stalker, Fanghorn, Moissonneur) et **+5 / 30 m** (Clawstrider), avec bonus de capteur actif +4 ou +3.
- Les deux mines du Stalker sont des **utilisations par scène**, pas une recharge de deux rounds. Les explosions élémentaires, la furtivité, les réactions, les recharges, la capture, le transport et les tactiques sont documentés dans les Items, mais leurs effets conditionnels restent à arbitrer par le MJ.
- Le Fanghorn M5 est **distinct** du Lancehorn M3 existant ; l'ancienne entrée composite n'est pas reprise.
- Le moteur d'**Intégrité v2**, ses protections du corps et ses règles de report restent inchangés. Les PV des attaques ne s'ajoutent pas aux PV globaux.
- La source recommande une illustration **« Moissonneur ELYSIUM.png »** qui n'est pas embarquée par ce dépôt : choisir l'illustration manuellement dans Foundry si elle est disponible.
- La synchronisation des machines existantes reste conservatrice ; aucune mise à jour destructive n'est lancée automatiquement. Tester l'assemblage et les états en BAC Foundry.

---
## 0.10.3 — Macros personnalisées protégées

Au chargement, le module identifie son lanceur grâce au flag de propriété `flags.h0d-machine-builder.launcher`. Une ancienne macro portant exactement le nom ET la commande officiels est marquée sans changement. Une macro personnalisée portant le même nom n'est jamais réécrite : le module crée au besoin une macro séparée « (module officiel) ». Une modification manuelle d'une macro déjà marquée est conservée au prochain démarrage ; le module n'en modifie plus la commande. Aucun nom seul ne donne le droit d'écraser une macro.

## Menace 4 — v0.10.1

## v0.10.1 — Création de machines en série

Fenêtre persistante après génération ou assemblage : Exécuter plusieurs fois, sélectionner une autre machine et fermer uniquement sur demande. Valeur prudente par défaut : conserver les entrées existantes. Les mises à jour et recréations exigent confirmation.

**Mode d'emploi :** lancer la macro habituelle, choisir les données et cliquer sur **Générer / Exécuter**. La fenêtre demeure ouverte. Modifier la sélection et recommencer, puis cliquer sur **Fermer**. La création d'un Actor/item existant respecte le mode conservateur par défaut. Pour les actions modifiant des entrées existantes, une confirmation supplémentaire protège les personnalisations.


Six profils intégrés depuis *Bestiaire_Machines_Menace_4_Fiches_Foundry(1).pdf* (pages 2 à 8) : Dent de Scie sauvage (74 PV), Charger (74 PV), Bellowback de Feu (86 PV), Bellowback de Glace (86 PV), Ravageur jeune / affaibli (82 PV), Glouton ELYS (78 PV). Tous ont 10 DEF corps, 12 DEF intacte, +6 ATQ, DD capacité 15, DD scan 13. Le DD de piratage est 19 pour Ravageur et Glouton, 18 pour les autres.

La bibliothèque et l'assemblage proposent désormais « Toutes les Menace 4 » et chaque profil individuel. Les machines sont classées automatiquement dans Acteurs > H0D — Machines assemblées > Menace 4. La catégorie d'empreinte choisie est Moyenne (2×2) pour Dent de Scie, Charger, Ravageur et Glouton, Lourde (3×3) pour Bellowbacks ; les fiches sources ne fixaient pas de taille Foundry explicite, ce sont donc des choix d'intégration révisables.

**Fidélité / limites :** pièces, PV, zones, bonus DEF, attaques, dégâts, portées, recharges et effets sont conservés. Les capacités qui nécessitent une logique conditionnelle (Berserk instable, conditions d'explosion, désactivation des attaques, état En feu/Ralenti, 1/scène, malus de mobilité) sont documentées mais **ne sont pas annoncées comme automatisées**. Le Health Manager gère séparément les PV et l'Intégrité ; contrôler l'interaction en BAC Foundry avant production. Les attaques de zone mentionnent leurs jets de sauvegarde dans leurs effets. Les notes du Glouton reprennent le contrecoup cumulatif et la destruction du module.

---

# H0D Machine Builder

Module personnel pour **JDR Zero Dawn**, prévu pour **Foundry VTT v14** avec **Custom System Builder 6.x**.

## Version 0.4.0 — Menaces 1 à 3

La v0.7.1 conserve les cinq machines Menace 1 de la v0.3.1 et ajoute les quatre fiches Menace 2 validées :

- Redeye Watcher
- Broadhead
- Scrapper blessé
- Scrapper standard / intact

La règle commune reste : **PV max = PV corps + PV des pièces comptées**. Le bonus de DEF globale provient du châssis. Pour la Menace 2, la DEF intacte est normalement 11 ; le Scrapper standard/intact monte à 12 grâce à son châssis compact +2.

## Deux fonctions

### 1. Bibliothèque de composants

Le module alimente le compendium monde :

**H0D — Composants Machines**

Chaque machine reçoit deux sous-dossiers : **Pièces** et **Armes**.

Le mode **Mettre à jour** conserve les images personnalisées déjà attribuées aux pièces et attaques. Les anciens Items générés devenus obsolètes peuvent rester dans le compendium comme historique, mais ils ne sont plus embarqués dans les nouvelles machines assemblées.

### 2. Machine complète

L'action **Assembler machine complète** crée ou met à jour les Actors dans :

```text
Acteurs
└── H0D — Machines assemblées
    ├── Menace 1
    └── Menace 2
```

L'Actor reçoit automatiquement ses valeurs, ses pièces et ses attaques.

## Intégration H0D Template Manager

Si **H0D Template Manager v0.3.0+** est actif, Machine Builder utilise en priorité son API comme source canonique :

- `actor-machine`
- `item-piece-machine`
- `item-arme-machine`

Si Template Manager est absent, le Builder conserve sa détection structurelle de secours.

## Menace 1

| Machine | Corps | Pièces | PV max | DEF intacte | ATQ |
|---|---:|---:|---:|---:|---:|
| Grazer de rite | 7 | 12 | 19 | 10 | +3 |
| Watcher standard | 7 | 9 | 16 | 10 | +3 |
| Strider standard | 8 | 10 | 18 | 10 | +3 |
| Burrower simple | 5 | 11 | 16 | 10 | +3 |
| Grazer sauvage | 8 | 13 | 21 | 10 | +3 |

## Menace 2

| Machine | Corps | Pièces | PV max | DEF intacte | ATQ | Init |
|---|---:|---:|---:|---:|---:|---:|
| Redeye Watcher | 10 | 14 | 24 | 11 | +4 | +3 |
| Broadhead | 10 | 16 | 26 | 11 | +4 | +1 |
| Scrapper blessé | 9 | 15 | 24 | 11 | +3 | +1 |
| Scrapper standard / intact | 11 | 18 | 29 | 12 | +4 | +2 |

### Particularités Menace 2

- Redeye Watcher : œil rouge servant de capteur et d'arme à distance ; Rayon rouge, Cri d'alerte renforcé et Marquage optique.
- Broadhead : ruade lourde sur 15 m et Charge de troupeau à Réflexes DD 13.
- Scrapper blessé : batterie instable Choc, châssis abîmé, signal ELYSIUM perturbé et Cri parasite.
- Scrapper standard / intact : Menace 2 haute, châssis compact +2 DEF, 29 PV max.

Quand la fiche source emploie une valeur non représentable directement par le template (par exemple une recharge « Scène »), le Builder conserve l'information dans les notes au lieu de l'inventer.

## Sécurités

- sélection stricte du template Machine ;
- rejet des templates PJ ;
- priorité au H0D Template Manager ;
- application CSB en deux phases ;
- réinjection des `system.props` après le template ;
- attaques spéciales réellement cochées ;
- armes/attaques exclues du calcul des PV globaux ;
- vérification des valeurs essentielles après assemblage ;
- conservation des images personnalisées en mode **Mettre à jour** ;
- classement automatique des Actors par niveau de Menace.

## Utilisation

La macro MJ **H0D — Générateur composants** ouvre le panneau du module.

Choisir :

- l'action ;
- **Toutes les machines**, **Toutes les Menace 1**, **Toutes les Menace 2**, ou une machine précise ;
- la gestion des doublons : Mettre à jour / Ignorer / Recréer.

## Installation The Forge / GitHub

Manifeste de la dernière release :

```text
https://github.com/freeberserk/h0d-machine-builder/releases/latest/download/module.json
```


## Menace 3 — v0.7.1
Machines ajoutées :
- Dent de Scie d'Aloy — spéciale / monture improvisée
- Lancehorn
- Longleg
- Scrounger
- Récolteur ELYS
- Tisseur ELYS-9

Les règles de la fiche Menace 3 sont conservées :
PV max = corps + pièces ; dégâts aux pièces sans transfert automatique au corps ;
bonus DEF issus des châssis / plaques ; batteries et réservoirs ne déclenchent leur
surcharge que dans les conditions prévues par la fiche source.

## Correctif v0.7.1 — Items embarqués
Foundry / Custom System Builder peut réordonner les Items pendant leur création,
notamment lorsqu'ils sont distribués entre plusieurs `itemContainer`.

La v0.5.0 réappliquait les templates par position dans le tableau, ce qui pouvait
mettre un template d'arme sur une pièce et inversement.

La v0.7.1 associe chaque Item par `kind + nom`, puis contrôle après génération
que toutes les pièces et attaques utilisent leur famille de template correcte.


## v0.7.1 — Tailles de tokens canoniques

Le Machine Builder applique maintenant automatiquement l'empreinte Foundry :

| Catégorie H0D | Token |
| --- | --- |
| Petite | 1 × 1 |
| Moyenne | 2 × 2 |
| Lourde | 3 × 3 |
| Titan / très lourde | 4 × 4 |
| Prototype / boss | taille explicite dans la fiche |

`Prototype / boss` n'est volontairement pas converti en taille fixe : une future
machine prototype doit fournir `actor.tokenSize`. Cette valeur peut être un nombre
pour un token carré ou `{width, height}` pour une empreinte particulière.

Lors d'une mise à jour d'une machine déjà générée, le prototype token est corrigé.
Les tokens déjà placés dans les scènes et liés à cet Actor sont également
synchronisés à la taille canonique.


## v0.7.1 — Intégrité v2
- chaque pièce générée reçoit une `H0D_Composant_Zone` ;
- les châssis, blindages, plaques et pièces apportant de la DEF sont marqués `H0D_Composant_Protection_Corps=true` ;
- le Builder exige les templates Machine v4.0 / Pièce v3.0 du Template Manager v0.4.0 ;
- les PV totaux historiques du bestiaire ne changent pas.


## Intégrité v2 / Template Manager 1.3

Le Builder renseigne automatiquement :
- `H0D_Composant_Zone`
- `H0D_Composant_Protection_Corps`

Les châssis, blindages/plaques/carapaces et les pièces apportant un bonus de DEF sont considérés
comme protections du corps. Les PV globaux historiques des machines ne sont pas modifiés.


## v0.8.0 — Chaîne canonique des pièces

Le Builder initialise maintenant la partie **récupération** de chaque pièce au moment de sa création.

Chaîne attendue :

```text
Machine Builder
  → PV max / PV actuels + État Intact
  → Machine Health Manager fait évoluer PV + État
  → H0D Loot lit l'état réel final et le rendement de récupération
```

Pour une pièce détachable/récupérable, `H0D_Composant_Loot` reçoit la ressource secondaire canonique lorsque celle-ci peut être déterminée. Les champs déjà présents du template Pièce v2.6 sont utilisés : aucun nouveau template n'est nécessaire.

Le Builder n'invente pas l'élément d'un réservoir ambigu : la validation le signale afin qu'il puisse être précisé plus tard avec un `loot` explicite dans sa définition.


## v0.9.0 — Nettoyage de l'audit sans réassemblage

L'action **Synchroniser champs manquants (non destructif)** remet à niveau les machines déjà assemblées sans réinitialiser leur état de jeu.

Elle met à jour la bibliothèque **H0D — Composants Machines**, retrouve les Items embarqués générés par `machineKey + kind + nom`, puis ajoute uniquement les propriétés absentes. Les PV actuels, états de pièces, marquages et compteurs déjà présents sont conservés.

Les nouvelles générations écrivent aussi explicitement les champs optionnels qui créaient les warnings de l'audit 1.5.3 : explosion, effets de détachement/destruction et tirs.

