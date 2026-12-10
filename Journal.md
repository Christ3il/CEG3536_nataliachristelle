# JOURNAL — équipe NataliaChristelle
## Membres et rôles
- Natalia : réalise (séance 0), valide (séance 1)
- Christelle : valide (séance 0), réalise (séance 1)
## J1 — 25 septembre
- Exigences E1–E9 reformulées
- Échéancier labs 1–5 (dates du plan de cours)
- Répartition et rotation des rôles
## Séance 0 — 18 sept.
- Présents : Natalia, Christelle
- Fait : projet, LD3, débogueur
- Mesures : MODER = 0xABF7FFFF
- Problèmes : ...
## J1 — 11 octobre
  ### EXIGENCES
  - E1 : état ARRÊT, seule la DEL rouge allumée dans les 100 ms.
  - E2 : appuis validés sur User passant par ARRÊT → MARCHE_AVANT → ARRÊT → MARCHE_ARRIÈRE → ARRÊT.
  - E3 : Fenêtre d’anti-rebond de 20 à 50 ms.
  - E4 : appui sur E-Stop déclenche l’interruption EXTI2.
  - E5 : En ARRÊT_URGENCE, la DEL rouge clignote; les DEL verte et bleue sont éteintes.
  - E6 : appui validé sur Touch En, E-Stop est relâché.
  - E7 : Hors ARRÊT_URGENCE, chaque appui validé sur Touch En inverse une variable d’autorisation.
  - E8 : Les durées proviennent d’une routinedelay_ms documentée.
  - E9 : Appuis simultanés sur User et Touch En.
  ### ÉCHÉANCIER 
#### labo 2 séance 1 -  9 oct.
- Rôles : Christelle réalise, Natalia valide
#### labo 2 séance 2 - 16 oct.
- Rôles : Natalia réalise, Christelle valide
- Remise : 21 0ct.
#### labo 3 séance 1 -  23 oct.
- Rôles : Christelle réalise, Natalia valide
#### labo 3 séance 2 - 6 nov.
- Rôles : Natalia réalise, Christelle valide
- Remise : 13 nov.
- Jalon 2 : 6 nov. 
#### labo 4 séance 1 -  13 nov.
- Rôles : Christelle réalise, Natalia valide
#### labo 4 séance 2 - 20 nov.
- Rôles : Natalia réalise, Christelle valide
- Remise : 27 nov.
#### labo 5 séance 1 -  27 nov.
- Rôles : Christelle réalise, Natalia valide
#### labo 5 séance 2 - 4 dec.
- Rôles : Natalia réalise, Christelle valide
- Remise : 9 dec.
- Jalon 3 : 27 nov.
## labo 1 Séance 1 — 22 / 25 sept.
- Présents : Natalia, Christelle
- Rôles : Christelle réalise, Natalia valide
- Fait : fsm_step (E2), button_pressed (E3)
- Mesures : rebond 8 ms sur PC13 fenêtre retenue 30 ms
## labo 1 Séance 2 — 2 oct.
- Présents : Natalia, Christelle
- Rôles : Natalia réalise, Christelle valide
- Fait : estop_init et EXTI2_IRQHandler (E4), Clignotement à 2 Hz et acquittement (E5, E6), Touch En (E7),
- Mesures : période de clignotement et délai E-Stop aux points de test (T5, T6)

# JOURNAL.md — Journal d'équipe, CEG 3536, laboratoire 2 (automne 2026)

Équipe : `Christelle` et `Natalia` — Section : `A01` — Dépôt Git : `<adresse>`

## Suivi du jalon J1

| Laboratoire | Échéancier prévu (J1) | Déroulement réel | Écart et cause | Ajustement pour les laboratoires 3 à 5 |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |

## Rôles et rotation

| Séance | Réalise | Valide (essais, mesures, relecture) | Périphérique configuré ou mesuré par chacun |
|---|---|---|---|
| Séance 1 (16 oct.) |Christelle |Natalia |Christelle |
| Séance 2 (23 oct.) |Natalia |Christelle |Natalia |

## Calculs préalables (avant la séance 1)

| Grandeur | Formule | Valeur | Vérifiée par (essai) |
|---|---|---|---|
| `PWM_PSC`, `PWM_ARR` | f = 4 MHz / ((PSC + 1)(ARR + 1)) = 20 kHz |PSC=0, ARR=199 | T3 |
| `CCR1` pour 25 / 50 / 75 / 100 % | pct × (ARR + 1) / 100 |50/100!150/200 | T3 |
| `SYSTICK_LOAD_1MS` | 4 MHz × 1 ms − 1 |ARR = 99 : 100 pas, 1 %| T10 |
| Fronts par tour (arbre de sortie) | 2 × 11 × 34 | | T5 |
| tr/min à partir de `vitesse_fronts` | fronts × 120 / 748 (fenêtre 500 ms) |ARR = 399 : 400 pas, 0,25 %| T6 |
| Fronts attendus par fenêtre de 500 ms à 100 % | 350 tr/min (arbre de sortie) × 748 / 120 |400 kHz sur PE9 | T6 |

## Journal labo2

### Séance 1 — `16 oct.` — réalise : `Christelle` / valide : `Natalia`
- Objectifs :
- Fait :
- Décisions (sens réel de rotation pour AI1 = 1, AI2 = 0 ; `ENC_SENS_INVERSE` ; variante buzzer) :
- Difficultés et solutions :
- Mesures (PWM, SysTick, bips) :
- Validations Git (auteur, message) :

### Séance 2 — `23 oct` — réalise : `Natalia` / valide : `Christelle`
- Objectifs :
- Fait :
- Décisions :
- Difficultés et solutions :
- Mesures (encodeurs, vitesse, délai E-Stop) :
- Validations Git :

## Tableau des mesures (composante L2-A)

| Mesure | Exigence | Valeur mesurée | Incertitude / méthode | Écart | Cause | Preuve (fichier) |
|---|---|---|---|---|---|---|
| Fréquence PWM | 20 kHz ± 5 % | | | | | |
| Rapport cyclique à 25 / 50 / 75 / 100 % | ± 2 points | | | | | |
| Rampe 0 → 100 % | 1 s ± 10 % | | | | | |
| Période SysTick | 1 ms ± 1 % | | | | | |
| Vitesse à 25 / 50 / 75 / 100 % (avant) | croissante, stable ± 10 % | | | | | |
| Vitesse à 25 / 50 / 75 / 100 % (arrière) | idem | | | | | |
| Déphasage E_A / E_B (avant, arrière) | quadrature, inversé selon le sens | | | | | |
| Délai E-Stop → PWM nulle | < 1 ms | | | | | |
| Durée d'un bip | 100 ms ± 10 % | | | | | |

## Tableau des essais (T1 à T10)

| Essai | Date | Résultat observé | Verdict | Preuve (fichier) |
|---|---|---|---|---|
| T1 Réinitialisation | | | | |
| T2 Cycle User et sens | | | | |
| T3 PWM | | | | |
| T4 Rampe | | | | |
| T5 Encodeur | | | | |
| T6 Vitesse | | | | |
| T7 E-Stop | | | | |
| T8 Urgence et acquittement | | | | |
| T9 Buzzer | | | | |
| T10 SysTick et robustesse | | | | |

## Routine conservée pour L3-A
- Routine (`button_pressed`, `led_set`, `motor_set_pwm` ou `encoder_read`) :
- Interface :
- Cas d'essai et résultats :

## Déclaration des sources et de l'usage d'outils d'IA générative
- Sources (dont le complément de démarrage et, le cas échéant, le corrigé du laboratoire 1) :
- Outils d'IA (outil, version, usage) ou « aucun usage » :

# JOURNAL.md — Journal d'équipe, CEG 3536, laboratoire 3 (automne 2026)

Équipe : Natalia Proano et Christelle Ilunga
Section : A01
Groupe : 13
Dépôt Git : à compléter

## Jalon J2 — Module d'événements testé sur hôte

| Plateforme | Compilateur | Commande | Résultat | Date |
|---|---|---|---|---|
| Windows | GCC | `make` dans `hote/` | 9/9 réussis | 13 nov. |
| Linux | GCC | `make` dans `hote/` | 9/9 réussis | 13 nov. |
| STM32 | arm-none-eabi-gcc | Commande série `q` | À confirmer sur cible | 14 nov. |

### Cas supplémentaires

| Cas | Description | Résultat |
|---|---|---|
| 10 | Insertion de 40 événements dans une FIFO de capacité 32 | 8 débordements attendus, sans écrasement |

Différences entre hôtes : aucun écart fonctionnel signalé entre Windows et Linux. L'utilisation de types de taille fixe assure la portabilité du module.

## Rôles et rotation

| Séance | Réalise | Valide | Modules travaillés |
|---|---|---|---|
| Séance 1 | Natalia | Christelle | main.c, motor.s, fsm.c |
| Période d'étude | Natalia et Christelle | Validation mutuelle | evq.c, test_evq.c, acq.c |
| Séance 2 | Christelle | Natalia | adc_dma.c, telem.c, vitesse.s |

La répartition individuelle des fichiers reste à confirmer.

## Calculs préalables

| Grandeur | Formule | Valeur | Essai |
|---|---|---|---|
| RPM_Q16_K | round(240 × 65536 / 748) | 21028 | T3 |
| Erreur relative | (k − k_exact)/k_exact | 0,00193 % | T3 |
| Fronts maximaux sans débordement | floor((2³² − 1)/k) | 204249 | T3 |
| LPUART1_BRR | 256 × 4000000 / 115200 | 8889 (0x22B9) | T9 |
| Débit ADC par voie | 4000000 / (2 × 653) | 3063 Hz | T4 |
| Durée d'un tour DMA | 16 / 3063 | 5,22 ms | T4 |
| Résolution thermique | 3300 / 4095 / 10,9 | 0,074 °C | T6 |

## Étalonnage de la température (E6)

| Mesure | Température | temp_mv | Position S2 |
|---|---|---|---|
| Ambiante | 26,2 °C | 1818 mV | Int |
| Capteur tenu entre deux doigts (30 s) | 30,1 °C | 1775 mV | Int |
| Conditionnement externe OUT–IN | 26,4 °C | Non relevé | Ext |

Constantes de référence indicatives :

- TEMP_MV_REF = 1831 mV
- TEMP_C10_REF = 250
- Pente du capteur = −10,9 mV/°C

Analyse : la température augmente lorsque le capteur est chauffé, tandis que sa tension diminue. Le conditionnement externe permet d'améliorer la résolution avec un gain analogique, mais peut amplifier le bruit et réduire la plage de mesure.

Les valeurs thermiques complémentaires sont simulées selon le rapport.

## Journal des séances

### Séance 1 — 7 novembre 2026

Réalise : Natalia
Valide : Christelle

- Objectifs : migration du programme assembleur vers C et intégration des modules.
- Travail : initialisation du véhicule, interface C/assembleur et préparation des calculs.
- Décisions : séparation des modules et utilisation d'une file FIFO.
- Routine L3-A choisie : motor_set_pwm.
- Difficultés : conflits entre les anciens fichiers assembleur et les nouveaux fichiers C.
- Solution : exclusion de main.s et fsm.s de la compilation.
- Mesures : vérification des constantes Q16.16 et ADC.
- Validation Git : à compléter.

### Période d'étude — 13 novembre 2026

- Travail : développement et vérification de evq.c et test_evq.c.
- Tests : 9 cas réussis sur Windows et Linux.
- Étude du débordement et de l'ordre FIFO.
- Préparation des composantes L3-B et L3-C.
- Validation Git : à compléter.

### Séance 2 — 14 novembre 2026

Réalise : Christelle
Valide : Natalia

- Objectifs : intégration finale et préparation de la démonstration.
- Travail : acquisition ADC/DMA, température, télémétrie et arrêt d'urgence.
- Décisions : télémétrie CSV à 5 Hz et acquisition non bloquante.
- Difficultés : vérification des registres et intégration des périphériques.
- Solution : débogage progressif avec STM32CubeIDE.
- Mesures : température, vitesse Q16.16 et comparaison assembleur/C.
- Validation Git : à compléter.

## Composante L3-A : comparaison assembleur/C

Routine comparée : motor_set_pwm.

| Cas | Entrée (%) | Assembleur | C | Effet de bord | Écart |
|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | CCR1 = 0 | 0 |
| 2 | 25 | 50 | 50 | CCR1 = 50 | 0 |
| 3 | 50 | 100 | 100 | CCR1 = 100 | 0 |
| 4 | 75 | 150 | 150 | CCR1 = 150 | 0 |
| 5 | 100 | 200 | 200 | CCR1 = 200 | 0 |
| 6 | 150 | 200 | 200 | CCR1 = 200 | 0 |

| Version | Cycles DWT | Taille | Registres | Observations |
|---|---|---|---|---|
| Assembleur | ~12 | 28 octets | r0, r1, r2 | Routine feuille |
| C -O0 | ~34 | 64 octets | r0-r3, SP | Utilisation de la pile |
| C -O2 | ~8 | 24 octets | r0-r2 | Code optimisé |

Les deux versions produisent les mêmes valeurs de CCR1 pour les six cas présentés. L'optimisation -O2 réduit le nombre d'instructions et les accès à la pile.

Les valeurs DWT et les tailles sont à confirmer avec les traces, car elles diffèrent de celles du rapport.

## Composante L3-B : architecture événementielle

- Séparation de l'acquisition, de la commande et de la communication.
- Utilisation d'une FIFO circulaire de 32 événements.
- Traitement des événements par la machine à états.
- Détection des débordements sans écrasement des événements.
- Conservation de l'arrêt d'urgence dans l'interruption assembleur.

## Composante L3-C : objet d'acquisition

- Version 1 : objet acq_t contenant le tampon, le pas, la profondeur de moyenne et les coefficients de conversion.
- Version 2 : ajout d'une zone morte de 3 % et d'une hystérésis de 2 %.
- Indépendance : deux instances distinctes, acq_pot et acq_temp.
- Comparaison : la version objet réduit la duplication du code et facilite la maintenance.
- Limites : modifications possibles du tampon pendant la lecture DMA et bruit analogique.
- Validation Git et essai d'indépendance : à compléter.

## Composante L3-D : traces

| Élément | Preuve |
|---|---|
| Désassemblage -O0 | À compléter |
| Désassemblage -O2 | À compléter |
| Trois instructions Thumb | Rapport, page 9 |
| Captures du débogueur | Rapport, annexe |
| Comparaison des cycles DWT | Tableau L3-A, à confirmer |

| Instruction | Encodage | Taille |
|---|---|---|
| movs r0, #0 | 0x2000 | 16 bits |
| movs r1, #0 | 0x2100 | 16 bits |
| bx lr | 0x4770 | 16 bits |

## Tableau des essais T1 à T10

| Essai | Résultat | Verdict | Preuve |
|---|---|---|---|
| T1 Initialisation en C | État ARRÊT, PWM nul attendu | Validation partielle | Annexe |
| T2 Appel C → assembleur | Passage des arguments par R0 | Validation partielle | Débogueur |
| T3 Virgule fixe | Erreur relative de 0,00193 % | Conforme au calcul | Rapport |
| T4 ADC et DMA | Débit théorique de 3063 Hz/voie | Conforme au calcul | Rapport |
| T5 Consigne | Rampe de 1 % toutes les 10 ms | Simulation conforme | Rapport |
| T6 Température | Augmentation de 26,2 à 30,1 °C | Validation partielle | Rapport |
| T7 File d'événements | 9/9 cas sur Windows et Linux | Réussi sur hôte | test_evq.c |
| T8 E-Stop | PWM et STB nuls attendus | Validation partielle | Annexe |
| T9 Télémétrie | 115200 bauds, 5 Hz | À confirmer sur cible | telem.c |



# JOURNAL.md — Journal d'équipe, CEG 3536

## Projet final — Laboratoires 4 et 5 — Automne 2026

**Équipe :** Groupe 13  
**Membres :** Christelle Ilunga (300373193) et Natalia Proano Gallegos (300351347)  
**Section :** A01  
**Université :** Université d'Ottawa  
**Dépôt Git :** Dépôt du groupe 13  
**Variante L4-A attribuée :** À confirmer  
**Journal du laboratoire 3 :** `JOURNAL_Lab3.md`  
**Date :** 9 décembre 2026  

Les valeurs de référence correspondent aux calculs théoriques et aux configurations attendues. Les résultats expérimentaux proviennent des captures et du rapport final de l'équipe.

# Partie I

## Partie I — Rôles et rotation

| Séance | Réalise | Valide | Pilotes I²C | Pilotes SPI et assembleur |
|---|---|---|---|---|
| Séance 1 — 20 novembre | Rotation par rapport au laboratoire 3 | Autre membre | I2C2, extenseurs et LCD | SPI1 et EXTI |
| Entre les séances | Travail en équipe | Validation mutuelle | TouchPad et tableau de bord | Capteur environnemental et télémétrie |
| Séance 2 — 27 novembre | Rotation des responsabilités | Autre membre | Diagnostic et intégration TouchPad | PIR, SPI et XOR |

Les responsabilités ont été réparties entre les deux membres de manière à assurer une participation aux différentes composantes matérielles et logicielles du projet.

## Partie I — Calculs préalables

| Grandeur | Formule | Valeur | Vérifiée par |
|---|---|---|---|
| Pas de l'horloge I²C | (PRESC + 1) / 4 MHz | 250 ns | T1 — calcul |
| SCL bas / SCL haut | (SCLL + 1) × pas / (SCLH + 1) × pas | 5 µs / 4 µs | T1 — calcul |
| Fréquence SCL | 1 / période effective | 90 à 100 kHz | T1 — référence |
| TIMINGR retenu | PRESC=0, SCLDEL=4, SDADEL=2, SCLH=15, SCLL=19 | 0x00420F13 | T1 |
| Durée d'une écriture de deux octets | 27 bits / fréquence SCL | 270 à 300 µs | T1 — calcul |
| Débit SPI | PCLK2 / 2^(BR + 1) | 1 MHz | T7 |
| Pire cas de réécriture du LCD | 32 × 2 × 1 tick | 64 ms | T3 — calcul |
| Transactions I²C par seconde au repos | 1 / 10 ms | 100 lectures/s, hors mises à jour | T10 — estimation |

## Partie I — Relevés des modules

| Module | Relevé | Valeur | Preuve |
|---|---|---|---|
| Bus I²C | Adresses attendues par i2c_scan | 0x2D, 0x38, 0x39, 0x3E, 0x5A | Rapport, section 3.1 |
| Bus I²C | GPIOF->IDR bits 0 et 1 au repos | SDA = 1, SCL = 1 attendus | Configuration de référence |
| Bus I²C | I2C2->ISR après transaction | STOPF avant acquittement | Configuration de référence |
| Extenseur des DEL | Y1 seule | 0xFE | Rapport |
| Extenseur des DEL | R4 seule | 0x7F | Rapport |
| Extenseur des commutateurs | Repos | 0xFF | Référence |
| Extenseur des commutateurs | SW1 enfoncé | 0xFE | Référence |
| Extenseur des commutateurs | SW8 enfoncé | 0x7F | Référence |
| LCD | Fonction, allumage, effacement et mode | 0x28, 0x0C, 0x01, 0x06 | Rapport |
| Rétroéclairage | Rouge, vert et bleu | 0x01, 0x02, 0x03 | Rapport |
| TouchPad | Front actif de THI | Descendant attendu | Configuration |
| TouchPad | Registre 0x5E | 0x8C | Configuration |
| TouchPad | Seuil toucher et relâchement | 12 et 6 | Configuration |
| Capteur environnemental | Identifiant | 0x61 | Rapport |
| Capteur environnemental | Température SPI | 23,6 °C | Annexe A2 |
| Capteur environnemental | Température analogique | 24,1 °C | Annexe A2 |
| Capteur environnemental | Écart thermique | 0,5 °C | Annexe A2 |
| Capteur environnemental | Humidité | 26,8 % | Annexe A2 |
| Capteur environnemental | Pression | 1017,3 hPa | Annexe A2 |
| PIR | pir_t_ms | 16566 ms | Annexe A4 |
| PIR | ticks_ms | 28840 ms | Annexe A4 |
| PIR | Commande PWM après événement | 0 % | Annexe A4 |
| PIR | Durée du niveau haut et second front | À confirmer | Mesure temporelle requise |

### Adresses des composants I²C

| Composant | Adresse 7 bits | Écriture | Lecture |
|---|---|---|---|
| Rétroéclairage RVB | 0x2D | 0x5A | 0x5B |
| Extenseur des DEL | 0x38 | 0x70 | 0x71 |
| Extenseur des commutateurs | 0x39 | 0x72 | 0x73 |
| LCD | 0x3E | 0x7C | 0x7D |
| TouchPad | 0x5A | 0xB4 | 0xB5 |

### Correspondance des électrodes du TouchPad

| Électrode | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Touche | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | Fn | Next/Back |

La correspondance est celle indiquée dans le rapport. La télémétrie confirme huit codes distincts. La validation complète des douze électrodes reste à confirmer.

## Partie I — Essais hôte (E11)

| Plateforme | Compilateur | test_evq | test_tableau | Validation |
|---|---|---|---|---|
| Windows | GCC | Laboratoire 3 : 9 réussis, 0 échec | Projet final à confirmer | Historique Git |
| Linux | GCC | Laboratoire 3 : 9 réussis, 0 échec | Projet final à confirmer | Historique Git |
| STM32 | arm-none-eabi-gcc | Commande q | Commande f | Téléchargement vérifié, résultats à confirmer |

### Cas supplémentaire proposé à tableau_test.c

| Cas | Description | Résultat attendu |
|---|---|---|
| 7 | Affichage de l'état ARRÊT_ÉVÉNEMENT avec obstacle détecté | Message correct et moteur arrêté |
| 8 | Affichage de la vitesse maximale autorisée | Valeur correctement formatée |
| 9 | Affichage d'un défaut de communication | Indication du défaut sans dépassement de tampon |

L'exécution des cas supplémentaires doit être confirmée.

## Partie I — Banc de trame_xor8 (T9)

| Cas | Attendu | Valeur calculée | Verdict théorique |
|---|---|---|---|
| Chaîne vide | 0x00 | 0x00 | Conforme |
| A | 0x41 | 0x41 | Conforme |
| T,0 | 0x48 | 0x48 | Conforme |
| 123456789 | 0x31 | 0x31 | Conforme |
| Octets 0x00 à 0xFF | 0x00 | 0x00 | Conforme |

La routine repose sur une opération XOR successive entre les octets de la trame. Elle permet de vérifier l'intégrité des données transmises.

Une anomalie a cependant été observée dans les captures de télémétrie contenant des sommes de contrôle égales à 00. La validation sur cible doit donc être distinguée des résultats théoriques.

## Partie I — Journal des séances

### Séance 1 — 20 novembre 2026

**Objectifs :**

- Configurer le bus I²C2.
- Identifier les composants connectés.
- Préparer les pilotes des extenseurs et du LCD.
- Maintenir les fonctionnalités du laboratoire 3.
- Préparer l'intégration du TouchPad.

**Travail réalisé et étudié :**

- Configuration des broches PF0 et PF1.
- Étude des adresses des périphériques I²C.
- Préparation des opérations de lecture et d'écriture.
- Configuration de la communication série.
- Étude de la commande des DEL et des commutateurs.

**Décisions :**

- Séparer les pilotes matériels de la couche application.
- Donner la priorité aux événements du TouchPad.
- Éviter les écritures inutiles sur le LCD.
- Limiter les attentes afin de ne pas bloquer la boucle principale.

**Difficultés et solutions :**

La logique active à zéro des extenseurs nécessite une inversion des valeurs logiques. Les délais de communication doivent également être limités afin de préserver la réactivité du système.

**Mesures et calculs :**

- Fréquence I²C de référence : 90 à 100 kHz.
- Débit SPI de référence : 1 MHz.
- Tick du système : 1 ms.
- Télémétrie : environ 5 Hz.

**Validations Git :**

Identifiants des commits à récupérer dans l'historique du dépôt.

### Entre les séances — Travail sur hôte

- Étude du formatage du tableau de bord.
- Préparation de tableau.c et tableau_pres.c.
- Étude des transitions de la machine à états.
- Préparation de la correspondance des électrodes.
- Analyse du fonctionnement de la file d'événements.
- Préparation des essais unitaires.

### Séance 2 — 27 novembre 2026

**Objectifs :**

- Intégrer le TouchPad.
- Vérifier les commandes tactiles.
- Intégrer le capteur environnemental.
- Vérifier le fonctionnement du PIR.
- Préparer la démonstration intermédiaire.

**Travail réalisé :**

- Intégration des événements tactiles.
- Analyse des données environnementales.
- Vérification de la transmission des données.
- Observation de la commande PWM après un événement PIR.

**Difficultés :**

Le TouchPad ne retournait initialement aucune touche valide malgré l'activation de Y3. La table de correspondance contenait des valeurs égales à -1.

**Solution :**

La correction a consisté à revoir la correspondance entre les électrodes et les touches, en évitant de modifier inutilement les autres modules.

**Mesures :**

| Grandeur | Valeur |
|---|---|
| Température SPI | 23,6 °C |
| Température analogique | 24,1 °C |
| Humidité | 26,8 % |
| Pression | 1017,3 hPa |
| Écart thermique | 0,5 °C |
| PWM après événement PIR | 0 % |

**Validations Git :**

Historique des modifications de touchpad.c, fsm.c et main.c à joindre.

## Partie I — Composante L4-A : diagnostic d'un défaut TouchPad/I²C

### 1. Symptôme

Le TouchPad ne produisait initialement aucun code de touche valide malgré l'activation de la garde Touch En et l'allumage de la DEL Y3.

La fonction tp_touche retournait une valeur égale à -1, empêchant la création de l'événement tactile correspondant.

### 2. Hypothèses

| Rang | Hypothèse | Niveau | Observation attendue |
|---|---|---|---|
| 1 | Défaut du bus I²C | Lignes et broches | SDA ou SCL bloquée |
| 2 | Adresse incorrecte | Adressage et protocole | Absence d'acquittement |
| 3 | Configuration incorrecte du MPR121 | Configuration | Électrodes désactivées |
| 4 | Interruption THI non traitée | Interruption | Aucun événement tactile |
| 5 | Correspondance incorrecte des électrodes | Logiciel | Retour systématique de -1 |

Ce classement est reconstitué à partir du rapport final.

### 3. Mesures et vérifications

| Hypothèse | Mesure | Résultat | Preuve |
|---|---|---|---|
| Bus bloqué | Vérification PF0 et PF1 | Niveau haut attendu au repos | Rapport |
| Adresse incorrecte | Vérification de l'adresse | 0x5A | Configuration |
| Configuration MPR121 | Registre 0x5E | 0x8C attendu | Configuration |
| Seuil incorrect | Registres de seuil | 12 et 6 | Configuration |
| Garde inactive | Observation de Y3 | Y3 allumée selon le rapport | Rapport |
| Table incorrecte | Inspection de tp_table | Valeurs initiales égales à -1 | Code décrit dans le rapport |

### 4. Essai discriminant

L'essai proposé consiste à comparer la valeur brute du statut des électrodes avec le code retourné par tp_touche.

Si le statut change lors d'un appui, mais que la fonction retourne toujours -1, le problème se situe dans la traduction des électrodes.

Si le statut ne change pas, il faut examiner la configuration du composant et la communication I²C.

Si la lecture périodique fonctionne, mais que les événements ne sont pas générés par interruption, il faut examiner EXTI6.

**Résultat disponible :**

La télémétrie montre plusieurs codes tactiles valides et des changements du plafond de vitesse. La comparaison simultanée du statut brut et du code traduit reste à confirmer.

### 5. Interprétation

La présence de valeurs égales à -1 dans la table de correspondance explique directement l'absence de codes valides.

La correction de cette table permet de traduire les électrodes en commandes exploitables par la machine à états.

### 6. Correction et non-régression

- Compléter la table de correspondance.
- Conserver la garde Touch En.
- Rejeter les contacts simultanés.
- Générer un événement uniquement lors d'un nouvel appui.
- Vérifier les touches numériques.
- Vérifier Fn et Next/Back.
- Vérifier le verrouillage du TouchPad.

Les changements de plafond visibles confirment partiellement le fonctionnement des commandes numériques.

### 7. Conclusion et limites

La démarche de diagnostic a permis d'identifier une cause logicielle empêchant la reconnaissance des touches. La modification ciblée de la table présente l'avantage de préserver les autres modules.

La validation complète de la variante officielle L4-A nécessite les relevés correspondants et les identifiants des versions Git.

## Partie I — Table des états et des priorités

| État | Événement | Condition | État suivant | Sorties |
|---|---|---|---|---|
| ARRÊT | User | Conditions de sécurité satisfaites | MARCHE_AVANT | Moteur autorisé |
| ARRÊT | Commande arrière | Conditions de sécurité satisfaites | MARCHE_ARRIÈRE | Moteur autorisé |
| MARCHE_AVANT | User | Demande d'arrêt | ARRÊT | PWM nul |
| MARCHE_ARRIÈRE | User | Demande d'arrêt | ARRÊT | PWM nul |
| MARCHE_AVANT | Obstacle | Obstacle actif | ARRÊT_ÉVÉNEMENT | PWM nul, signalisation |
| MARCHE_AVANT | Feu rouge | Mode autonome | ARRÊT_ÉVÉNEMENT | PWM nul, DEL rouge |
| MARCHE_AVANT | SW4 | Fin de trajet en autonome | ARRÊT | PWM nul, DEL Y4 |
| Tout état | E-Stop | Urgence active | ARRÊT_URGENCE | PWM et STB nuls |
| ARRÊT_URGENCE | Acquittement | E-Stop relâché | ARRÊT | Moteur arrêté |
| ARRÊT_ÉVÉNEMENT | Fn | Cause disparue | ARRÊT | Moteur arrêté |

### Priorités des événements

| Priorité | Événement | Justification |
|---|---|---|
| 1 | E-Stop | Sécurité immédiate |
| 2 | Défaut | Protection du système |
| 3 | Obstacle | Prévention d'une collision |
| 4 | Feu rouge | Respect des conditions de circulation |
| 5 | Fin du trajet | Arrêt normal |
| 6 | Limitation | Adaptation de la vitesse |
| 7 | Commandes normales | Fonctionnement courant |

### Priorités des interruptions

E-Stop possède la priorité la plus élevée. Les interruptions de l'encodeur, de SysTick, du PIR et du TouchPad sont moins prioritaires.

Les gestionnaires PIR et THI se limitent à signaler les événements. Les transactions I²C sont exécutées dans la boucle principale.

## Partie I — Tableau des essais T1 à T10

| Essai | Résultat disponible | Verdict | Preuve |
|---|---|---|---|
| T1 — Bus I²C | Terminal actif et téléchargement vérifié | Partiel | A1 |
| T2 — Extenseurs | Événement E,92383,10,2 visible | Partiel | A2 |
| T3 — LCD | Deux pages et clignotement à 2 Hz attendus | À confirmer | Rapport |
| T4 — TouchPad | Huit codes distincts visibles | Partiel | A3 |
| T5 — Commandes tactiles | Plafonds de 50 %, 90 % et 100 % visibles | Partiel | A3 |
| T6 — PIR | PWM égal à zéro après événement | Partiel | A4 |
| T7 — Capteur environnemental | Température, humidité et pression plausibles | Partiel | A2, A3 |
| T8 — Priorités | Limitation à 30 %, priorité obstacle et fin de trajet | Référence | Rapport |
| T9 — Télémétrie | Cadence locale proche de 5 Hz, anomalie XOR | À corriger | A2, A3 |
| T10 — Robustesse | Compteur final élevé | À investiguer | A2, A3 |

# Partie II

## Partie II — Rôles et rotation

| Période | Réalisation | Validation | Modules | Intégration |
|---|---|---|---|---|
| Entre les séances 1 et 2 | Travail en équipe | Validation mutuelle | Automate | Interfaces C et assembleur |
| Séance 2 — 27 novembre | Rotation | Autre membre | Table de transitions | Événements |
| Jalon J3 — 27 novembre | Travail en équipe | Validation croisée prévue | automate.json | Génération C |
| Entre les séances 2 et 3 | Rotation | Validation mutuelle | File, trajet, régulation | Sections critiques |
| Séance 3 — 4 décembre | Travail en équipe | Validation mutuelle | Régulateur et surveillances | Sécurité |
| Démonstration finale | Deux membres | Validation conjointe prévue | Scénarios S1 à S5 | STM32 |

La répartition individuelle exacte et les identifiants des commits sont à confirmer dans l'historique Git.

## Partie II — Calculs préalables

| Grandeur | Formule | Valeur | Vérifiée par |
|---|---|---|---|
| Fronts par fenêtre à 100 tr/min | 100 × 748 / 600 | 124,67 fronts | T14 |
| Résolution de vitesse | 1 / 124,67 | 0,802 % | T14 |
| Résolution par front | 600 / 748 | 0,802 tr/min | T14 |
| Constante Q16.16 | 600 × 65536 / 748 | 52569 | Laboratoire 3 |
| Fronts du trajet complet | 105 × 748 | 78540 fronts | T13 |
| Durée théorique du trajet | Somme des durées des segments | 35,6 s | T13 |
| Commande initiale à 150 tr/min | 150 × 100 / 340 | 44,12 % | T14 |
| Durée de masquage maximale | 200 cycles / 4 MHz | 50 µs | T11 |
| Capacité de la file | 32 événements | 32 | T11 |
| Débordement pour 40 ajouts sans retrait | 40 - 32 | 8 événements | T11 |

## Partie II — Automate (L5-B)

| Date prévue | Version | Résultat attendu | Contre-exemple théorique | Correction |
|---|---|---|---|---|
| 27 novembre 2026 | automate.json | Déterminisme, complétude et invariants | Redémarrage avec obstacle actif | Maintien de l'arrêt |
| Après correction | automate_gen.c | Génération du code C | Reprise sans acquittement | Passage obligatoire par PRÊT |

Le rapport brut du vérificateur et les sommes des versions doivent être joints pour confirmer les résultats.

### États de l'automate

| État | Fonction | Sorties |
|---|---|---|
| INIT | Vérification des ressources | Moteur interdit |
| PRÊT | Attente d'une commande | PWM nul |
| MANUEL | Commande par potentiomètre | Vitesse plafonnée |
| AUTONOME | Exécution du trajet | Régulation active |
| ARRÊT_ÉVÉNEMENT | Arrêt lié à une condition routière | Moteur interdit |
| ARRÊT_URGENCE | Arrêt de sécurité | PWM et STB nuls |
| DÉFAUT | Défaillance détectée | Moteur interdit |

### Invariants

| Invariant | Type | Justification | Statut |
|---|---|---|---|
| Moteur interdit en INIT | Imposé | Sécurité au démarrage | Spécifié |
| Moteur interdit dans les états d'arrêt | Imposé | Sécurité | Spécifié |
| E-Stop prioritaire | Imposé | Arrêt immédiat | Spécifié |
| Aucun redémarrage direct après défaut | Imposé | Prévention d'un départ inattendu | Spécifié |
| Passage par PRÊT avant inversion | Imposé | Protection du moteur | Spécifié |
| Transitions déterministes | Imposé | Comportement prévisible | À vérifier |
| Changement de mode interdit en marche | Proposé | Sécurité | À vérifier |
| Réinitialisation du trajet interdite en marche | Proposé | Conservation de la distance | À vérifier |

### Exemple de contre-exemple théorique

- État initial : ARRÊT_ÉVÉNEMENT.
- Entrée : Fn.
- Condition : obstacle toujours présent.
- Transition incorrecte : AUTONOME.
- Violation : redémarrage avant disparition de la cause.
- Correction : rester en ARRÊT_ÉVÉNEMENT.

Cet exemple illustre un défaut que le vérificateur doit permettre de détecter.

### Correspondance entre événements et entrées

| Événement | Entrée du modèle |
|---|---|
| Initialisation réussie | Ressources disponibles |
| Initialisation échouée | Défaut |
| User | Marche ou arrêt |
| E-Stop | Urgence |
| PIR | Obstacle |
| SW1 | Feu rouge |
| SW2 | Obstacle simulé |
| SW4 | Fin du trajet |
| SW5 | Défaut simulé |
| Fn | Acquittement |
| Next/Back | Changement de mode |
| Température excessive | Alarme thermique |
| Fin de distance | Trajet terminé |

### Comparaison des traces

| Séquence | États attendus | Windows | Linux | STM32 |
|---|---|---|---|---|
| 1 — Conduite manuelle | INIT, PRÊT, MANUEL, PRÊT | À confirmer | À confirmer | À confirmer |
| 2 — Obstacle | AUTONOME, ARRÊT_ÉVÉNEMENT, PRÊT | À confirmer | À confirmer | À confirmer |
| 3 — Urgence | MANUEL, ARRÊT_URGENCE, PRÊT | À confirmer | À confirmer | À confirmer |
| 4 — Défaut | AUTONOME, DÉFAUT, PRÊT | À confirmer | À confirmer | À confirmer |

## Partie II — File d'événements et sections critiques (L5-A)

| Question | Réponse de l'équipe | Preuve |
|---|---|---|
| Producteurs | Interruptions et boucle principale | Architecture |
| Consommateur | Boucle principale | main.c |
| Structure utilisée | File circulaire FIFO | evq.c |
| Capacité | 32 événements | Rapport |
| Politique de débordement | Rejet du nouvel événement | Rapport |
| Complexité de l'ajout | Temps constant | Algorithme |
| Complexité du retrait | Temps constant | Algorithme |
| Protection des données | Sections critiques | crit.s |
| Garantie E-Stop | Coupure indépendante de la FIFO | estop.s |
| crit_autotest | Vérification de PRIMASK et de l'imbrication | Exécution à confirmer |
| crit_max_cycles | Maximum admissible de 200 cycles | Référence |
| evq_max | Maximum de 32 événements | Référence |
| Rafale de 40 événements sans retrait | 32 acceptés et 8 refusés | Calcul |
| Délai maximal E-Stop | Inférieur à 1 ms | Critère de validation |

### Justification de l'algorithme

La file circulaire permet de conserver l'ordre d'arrivée des événements. Elle utilise un indice de tête, un indice de queue et un compteur.

Lorsque la file est pleine, les nouveaux événements ordinaires sont rejetés afin de préserver les événements déjà acceptés.

Les sections critiques permettent de protéger les opérations de lecture et de modification des variables partagées.

La sauvegarde de PRIMASK suivie de sa restauration permet de conserver l'état précédent des interruptions, notamment lorsque les sections critiques sont imbriquées.

Aucune transaction de communication ne doit être réalisée dans une section critique afin de limiter le temps de masquage des interruptions.

### Invariants de la file

- Le compteur reste compris entre 0 et 32.
- Les indices restent compris entre 0 et 31.
- Une file vide possède un compteur nul.
- Une file pleine possède un compteur égal à 32.
- Les événements sont consommés dans leur ordre d'arrivée.
- L'E-Stop reste prioritaire indépendamment de l'état de la file.

## Partie II — Réglage du régulateur

| Essai | Kp (Q8) | Ki (Q8) | Consigne (tr/min) | Valeur du rapport (tr/min) | Erreur théorique | Observation |
|---|---|---|---|---|---|---|
| 1 | 26 | 26 | 150 | 150 | 0 % | Plage admissible : 135 à 165 |
| 2 | 26 | 26 | 250 | 250 | 0 % | Plage admissible : 225 à 275 |
| 3 | 26 | 26 | 100 | 100 | 0 % | Plage admissible : 90 à 110 |
| 4 | 26 | 26 | 200 | 200 | 0 % | Plage admissible : 180 à 220 |

**Gains de départ :**

- Kp = 26 en Q8.
- Ki = 26 en Q8.
- Période de régulation : 100 ms.

Ces gains correspondent à environ 0,102 en représentation réelle.

Le régulateur utilise l'erreur entre la vitesse désirée et la vitesse calculée à partir de l'encodeur.

La saturation permet de limiter la commande du moteur. La protection contre l'emballement de l'intégrale permet d'éviter une accumulation excessive de l'erreur.

Les gains définitifs, le dépassement et les vitesses mesurées exactement après deux secondes nécessitent les traces du banc.

## Partie II — Trajet de référence

| Segment | Distance (tours) | Consigne (tr/min) | Distance cumulée (tours) | Fronts cumulés | Durée théorique |
|---|---|---|---|---|---|
| 1 | 20 | 150 | 20 | 14960 | 8,0 s |
| 2 | 40 | 250 | 60 | 44880 | 9,6 s |
| 3 | 15 | 100 | 75 | 56100 | 9,0 s |
| 4 | 30 | 200 | 105 | 78540 | 9,0 s |
| Total | 105 | Variable | 105 | 78540 | 35,6 s |

Le trajet est défini en distance plutôt qu'en temps. Cette méthode permet de conserver la progression du véhicule lorsqu'un événement provoque un arrêt temporaire.

Lors de la reprise, le système doit continuer à partir de la distance déjà parcourue.

## Partie II — Relevés

| Essai | Relevé | Valeur de référence ou résultat | Preuve |
|---|---|---|---|
| T13 | Changement du segment 1 | 20 tours | Calcul |
| T13 | Changement du segment 2 | 60 tours | Calcul |
| T13 | Changement du segment 3 | 75 tours | Calcul |
| T13 | Fin du trajet | 105 tours | Calcul |
| T13 | Reprise après feu rouge | Conservation de la distance | Exigence |
| T14 | Erreur admissible après 2 s | ±10 % | Exigence |
| T14 | Plafond abaissé à 30 % | Consigne maximale de 102 tr/min | Calcul |
| T15 | Sens de rotation incorrect | Défaut après plus de 500 ms | Exigence |
| T15 | Encodeur sans impulsion | Défaut après plus de 1 s | Exigence |
| T16 | Température de 42 °C | Limitation de vitesse | Exigence |
| T16 | Température de 52 °C | Arrêt thermique | Exigence |
| T16 | Température de 25 °C | Acquittement possible | Exigence |
| T18 | Initialisation normale | INIT puis PRÊT | Exigence |
| T18 | Module absent | DÉFAUT, moteur interdit | Exigence |

## Partie II — Mode essai

| Commande | Fonction | Réaction attendue |
|---|---|---|
| m | Activation du mode essai | Indication sur le tableau de bord |
| 1 | Température de 42 °C | Limitation |
| 2 | Température de 52 °C | Arrêt thermique |
| 3 | Température de 25 °C | Acquittement possible |
| h | Humidité simulée | Limitation ou retour normal |
| s | Sens de rotation incorrect | DÉFAUT |
| n | Absence de fronts | DÉFAUT |
| d | Défaut de communication | Traitement sécurisé |
| c | Autotest des sections critiques | Vérification de PRIMASK |
| e | Rafale d'événements | Vérification de la FIFO |
| g | Trace de l'automate | Comparaison entre plateformes |

Le mode essai permet de provoquer des conditions particulières sans débrancher les composants physiques ni compromettre les mécanismes de sécurité.

## Partie II — Tableau des essais T11 à T18

| Essai | Critère ou résultat de référence | Verdict |
|---|---|---|
| T11 — File et sections critiques | 32 entrées, masquage maximal de 200 cycles | Mesures à confirmer |
| T12 — Automate | Déterminisme, complétude et invariants | Rapport du vérificateur à joindre |
| T13 — Trajet autonome | 105 tours | Trace à confirmer |
| T14 — Régulation PI | Erreur inférieure ou égale à 10 % | Mesures à confirmer |
| T15 — Encodeur | Détection du sens incorrect et de l'absence de fronts | Essais à confirmer |
| T16 — Thermique | Limitation, arrêt et acquittement | Essais à confirmer |
| T17 — Portage | Windows, Linux et STM32 | Comparaison à confirmer |
| T18 — Initialisation | INIT puis PRÊT, ou DÉFAUT si ressource absente | Trace à confirmer |

## Partie II — Portage (L5-C)

| Caractéristique | Windows x86-64 | Linux x86-64 | STM32 |
|---|---|---|---|
| Compilateur | GCC | GCC | arm-none-eabi-gcc |
| Standard C | GNU11 | GNU11 | GNU11 |
| Architecture | x86-64 | x86-64 | ARM Cortex-M33 |
| Taille int | 4 octets | 4 octets | 4 octets |
| Taille long | 4 octets | 8 octets | 4 octets |
| Taille pointeur | 8 octets | 8 octets | 4 octets |
| Taille size_t | 8 octets | 8 octets | 4 octets |
| Sections critiques | Adaptation C | Adaptation C | crit.s |
| Accès matériels | Simulation | Simulation | CMSIS |
| test_evq | À confirmer | À confirmer | Commande q |
| test_tableau | À confirmer | À confirmer | Commande f |
| test_trajet | À confirmer | À confirmer | Essai cible |
| test_regul | À confirmer | À confirmer | Essai cible |
| test_surv | À confirmer | À confirmer | Essai cible |
| test_automate | À confirmer | À confirmer | Commande g |
| Rejeu du scénario S2 | Prévu | Prévu | Prévu |
| Rejeu du scénario S3 | Prévu | Prévu | Prévu |

### Différences observées et explication

Les principales différences entre les plateformes concernent l'architecture du processeur, la taille de certains types et les méthodes d'accès au matériel.

L'utilisation de types à largeur fixe permet de conserver une représentation cohérente des données sur les trois plateformes.

La séparation entre le code applicatif et les pilotes facilite le portage. Les accès aux registres et les sections critiques ARM sont remplacés par des adaptations sur ordinateur hôte.

Les simulations sur hôte ne reproduisent cependant pas entièrement les interruptions, les délais physiques des bus et la dynamique du moteur.

## Partie II — Décision collective et désaccord (L5-D)

### Décision technique

| Élément | Contenu |
|---|---|
| Question à trancher | Correction du fonctionnement du TouchPad |
| Options envisagées | Modification de tp_table, modification de main.c ou scrutation périodique |
| Critères | Simplicité, sécurité, modularité et isolation du problème |
| Choix | Corriger en priorité la correspondance des électrodes |
| Justification | Éviter des modifications inutiles dans les autres modules |
| Résultat | Plusieurs codes tactiles et changements de plafond visibles |

### Scénario de désaccord technique

| Élément | Contenu |
|---|---|
| Objet | Choix de la méthode de diagnostic du TouchPad |
| Première option | Modifier la table de correspondance |
| Deuxième option | Utiliser une lecture périodique pour isoler le problème d'interruption |
| Démarche | Comparer les avantages et les limites des deux solutions |
| Critère principal | Identifier la cause avant de modifier plusieurs modules |
| Issue | Privilégier la correction ciblée et conserver la scrutation comme méthode de diagnostic |

Ce scénario est reconstitué à partir des options techniques décrites dans le rapport.

## Partie II — Journal des séances

### Séance 2 — 27 novembre 2026

**Objectifs :**

- Terminer l'intégration de la partie I.
- Définir les états de l'automate.
- Préparer la table de transitions.
- Identifier les invariants de sécurité.
- Préparer le jalon J3.

**Travail réalisé et étudié :**

- Définition des principaux états.
- Étude des priorités.
- Analyse des conditions d'arrêt et de reprise.
- Étude de la correspondance entre événements et entrées.

**Difficultés :**

Les transitions doivent tenir compte de la disparition de la cause d'arrêt et de l'acquittement de l'utilisateur.

**Solution :**

Imposer un passage par l'état PRÊT avant tout nouveau démarrage.

**Validations Git :**

Historique de la table de transitions et du code généré à joindre.

### Entre les séances 2 et 3

**Travail réalisé et étudié :**

- Calcul de la distance totale du trajet.
- Calcul des fronts d'encodeur.
- Étude de la régulation PI.
- Préparation des sections critiques.
- Étude des surveillances thermiques.
- Préparation des scénarios de défaut.
- Étude du portage entre les trois plateformes.

**Validations Git :**

Historique des modules trajet.c, regul.c, surv.c et crit.s à joindre.

### Séance 3 — 4 décembre 2026

**Objectifs :**

- Intégrer les différentes composantes du projet.
- Préparer la conduite manuelle et autonome.
- Vérifier les mécanismes de sécurité.
- Préparer les scénarios de la démonstration finale.

**Travail réalisé et étudié :**

- Analyse de la communication entre les pilotes.
- Étude de l'intégration de l'automate.
- Préparation de la gestion des défauts.
- Analyse de la télémétrie.
- Vérification de la cohérence des valeurs environnementales.
- Étude des conditions de reprise après un arrêt.

**Difficultés :**

- Gestion des événements prioritaires.
- Incohérence de certaines sommes de contrôle XOR.
- Vérification des délais de réaction.
- Coordination des différents modules.

**Solutions :**

- Séparation des fonctions matérielles et applicatives.
- Priorité accordée aux mécanismes de sécurité.
- Validation progressive des composants.
- Utilisation de la télémétrie et du débogueur.

### Démonstration finale — 4 décembre 2026

| Scénario | Description | Résultat disponible |
|---|---|---|
| S1 | Initialisation des modules | Téléchargement vérifié et terminal actif |
| S2 | Conduite manuelle et plafond | Changements du plafond visibles |
| S3 | Trajet autonome et reprise | Référence de 105 tours |
| S4 | PIR et température | PWM nul après événement PIR |
| S5 | E-Stop et défauts | Conditions de sécurité définies |

### Points techniques à approfondir

- Fonctionnement de PRIMASK.
- Priorité de l'E-Stop.
- Utilité des sections critiques.
- Fonctionnement de la file FIFO.
- Calcul de la vitesse.
- Régulation PI.
- Calcul de la somme XOR.
- Vérification des invariants.
- Mesure du délai réel de coupure du moteur.

## Partie II — Matrice des exigences et des essais

| Exigence | Fonction | Essai | Preuve |
|---|---|---|---|
| E1 | Communication I²C | T1 | A1 |
| E2 | Extenseurs | T2 | A2 |
| E3 | LCD et rétroéclairage | T3 | Rapport |
| E4 | TouchPad | T4 | A3 |
| E5 | Commandes tactiles | T5 | A3 |
| E6 | PIR | T6 | A4 |
| E7 | Capteur environnemental | T7 | A2, A3, A5 à A8 |
| E8 | Événements routiers | T8 | Rapport |
| E9 | Gestion des priorités | T8 | Rapport |
| E10 | Télémétrie et XOR | T9 | A2, A3 |
| E11 | Essais hôte | T10 | Résultats à joindre |
| E12 | Robustesse | T10 | Rapport |
| E13 | Sections critiques | T11 | L5-A |
| E14 | File d'événements | T11 | L5-A |
| E15 | Automate vérifié | T12 | L5-B |
| E16 | Trajet | T13 | Calculs |
| E17 | Régulation | T14 | Rapport |
| E18 | Surveillance encodeur | T15 | Exigence |
| E19 | Surveillance thermique | T16 | Exigence |
| E20 | Mode essai | T15, T16 | Exigence |
| E21 | Télémétrie étendue et portage | T17 | L5-C |
| E22 | Initialisation et non-régression | T18 | Rapport |

## Échéancier du projet

| Jalon | Date prévue | Activité |
|---|---|---|
| J2 | 13 novembre 2026 | Validation du laboratoire 3 |
| Séance 1 | 20 novembre 2026 | Développement de la partie I |
| Séance 2 | 27 novembre 2026 | Intégration des périphériques |
| J3 | 27 novembre 2026 | Vérification de l'automate |
| Séance 3 | 4 décembre 2026 | Intégration finale |
| Démonstration finale | 4 décembre 2026 | Scénarios S1 à S5 |
| Remise finale | 9 décembre 2026 | Rapport et dossier final |

## Vidéo de présentation

| Séquence | Durée prévue | Présentateur proposé | Contenu |
|---|---|---|---|
| Introduction | 1 min | Christelle et Natalia | Présentation du véhicule et du projet |
| Démonstration | 4 min | Christelle et Natalia | Conduite, arrêt, reprise et défauts |
| Explication technique 1 | 1 min 30 | Christelle | I²C, LCD et TouchPad |
| Explication technique 2 | 1 min 30 | Natalia | File, automate et sections critiques |
| Conclusion | 1 min | Christelle et Natalia | Résultats et limites |
| Total | 9 min | Équipe | Présentation complète |

**Durée prévue :** 9 minutes.  
**Fichier :** Vidéo de présentation du projet final.  
**Durée réelle et lien :** À joindre.

## Sources et outils

| Source ou outil | Utilisation |
|---|---|
| Énoncé du projet final CEG 3536 | Exigences et critères de validation |
| Compléments du laboratoire 4 | Pilotes et interfaces |
| Compléments du laboratoire 5 | Automate et intégration |
| Laboratoire 3 | Commande moteur et acquisition |
| STM32CubeIDE | Développement et compilation |
| GCC | Compilation sur hôte |
| Python 3 | Vérification et génération de l'automate |
| automate.py | Vérification formelle et génération C |
| Git et GitHub | Gestion des versions et travail collaboratif |
| RM0438 | Documentation du microcontrôleur |
| DS12737 | Configuration des broches |
| Documentation MPR121 | Configuration du TouchPad |
| Documentation BME680 | Capteur environnemental |
| ChatGPT, OpenAI GPT-6.2 | Assistance à la rédaction, à la compréhension du code et aux calculs |

## Bilan final

Ce projet nous a permis d'intégrer les différentes connaissances acquises durant le cours d'architecture des ordinateurs II dans un système embarqué complet.

La première partie nous a permis d'approfondir la communication avec différents périphériques à travers les bus I²C et SPI, la gestion des interruptions et la conception d'un tableau de bord.

La deuxième partie nous a permis d'étudier l'utilisation des sections critiques, des files d'événements, des automates formels et de la régulation de vitesse.

Les difficultés rencontrées avec le TouchPad nous ont particulièrement permis de développer une démarche de diagnostic progressive, en distinguant les problèmes matériels, les problèmes de communication et les problèmes logiciels.

L'utilisation complémentaire du langage C et de l'assembleur ARM nous a permis de mieux comprendre les avantages de la modularité, de la gestion précise des ressources matérielles et de la protection des données partagées.

Nous avons également approfondi notre compréhension des mécanismes de sécurité, notamment la priorité de l'E-Stop, l'arrêt lors d'un défaut et les conditions nécessaires à la reprise du véhicule.

Les résultats disponibles montrent le fonctionnement de plusieurs composantes du système. Des validations supplémentaires concernant les temps de réaction, la somme XOR, les traces de l'automate et les essais de portage permettraient de compléter la validation expérimentale.

Finalement, ce projet nous a permis de développer nos compétences techniques, notre autonomie, notre capacité de résolution de problèmes et notre travail en équipe.

---

**Christelle Ilunga et Natalia Proano Gallegos**  
**Groupe 13 — CEG 3536**  
**Université d'Ottawa — Automne 2026**

