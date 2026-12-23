# Line follower : robot suiveur de ligne sur SoC FPGA

Projet académique individuel du module SoC (Polytech Paris-Saclay, 5e année ET5, 2025-2026). Une carte **Terasic DE0-Nano (Cyclone IV E, EP4CE22F17C6)** pilote le robot **A-Cute Car** : un système Nios II construit sous Qsys, avec trois IP cores Avalon écrits pour ce projet (un registre 16 bits, la commande PWM des moteurs, puis la lecture des capteurs par l’ADC avec sa PLL), lit 7 capteurs infrarouges et commande les deux moteurs, et un programme C bare-metal fait suivre la ligne au robot avec une régulation PID.

Le sujet du TP (`TP/TP_ROBOT_ET5_SOC_2025-2026.pdf`) visait, au-delà du suivi de ligne, la détection des intersections, une instruction spécialisée Nios II et l’exploration d’un labyrinthe. Ce dépôt s’arrête au suivi de ligne, réalisé par un PID plutôt que par les automates prévus.

## Architecture du SoC (version finale, `version5_1/`)

| Composant | Adresse | Rôle |
|---|---|---|
| Nios II (cœur « Tiny ») | debug 0x2800 | processeur |
| `onchip_memory` (4 Ko) | 0x1000 | mémoire interne |
| `SD_RAM` (32 Mo) | 0x0400_0000 | programme et données ; vecteurs de reset et d’exception |
| `jtag_uart` | 0x3020 | console, seule interruption (IRQ 5) |
| `LEDS`, `SWs` (PIO) | 0x3000, 0x3010 | LED et interrupteurs de la carte |
| `reg16_component_0` | 0x0000 | registre 16 bits de démonstration |
| `pwm_component_0` | 0x0100 | commande des deux moteurs |
| `ADC_Core_0` | 0x0300 | capteurs de sol |

Le top level `TPSoC.vhd` relie le système aux broches de la carte : moteurs (`MTRL_N`, `MTRL_P`, `MTRR_N`, `MTRR_P`, `MTR_Sleep_n` à 1), ADC (`LTC_ADC_*`), éclairage des capteurs (`IR_LED_ON` à 1), alimentation (`VCC3P3_PWRON_n` à 0), SDRAM, LED (bit 0 : `data_ready`, bits 7 à 1 : capteurs seuillés).

## Les IP cores

### `pwm_component` : les moteurs (versions 4 à 5_1)

- **Interface Avalon (`IP_Cores/PWM/pwm_avalon_interface.vhd`)** : un seul registre de 32 bits, relu tel qu’écrit, remis à 0 au reset. Bits 13 à 0 : moteur droit ; bits 27 à 14 : moteur gauche. Pour chaque moteur : bit 13 marche, bit 12 marche arrière, bits 11 à 0 durée haute en cycles.
- **Générateur PWM (`IP_Cores/PWM/PWM_generation.vhd`)** : 16 kHz à partir de l’horloge de 50 MHz, soit 3125 cycles par période.
- La version 4 passait par un registre `reg32` sur le modèle du tutoriel, qui ignorait le reset ; la version 4_1 le remplace par un registre avec reset asynchrone.

### `ADC_Core` : les capteurs de sol (versions 5 et 5_1)

- **Interface Avalon (`IP_Cores/CapteurSol/interface_capteurs.vhd`)** : un seul registre.
  - En écriture : une valeur de 0 à 6 choisit un capteur dont on relit la mesure brute ; une valeur plus grande devient le seuil (8 bits, 128 au reset).
  - En lecture : la mesure brute du capteur choisi (8 bits, `data_ready` en bit 31), ou les 7 bits seuillés quand c’est le seuil qui a été écrit en dernier.
  - Elle instancie la PLL et transforme sa sortie à 2 kHz en une impulsion de capture : les 7 capteurs sont mesurés 2000 fois par seconde.
- **Pilote de l’ADC LTC2308 en SPI avec seuillage (`capteurs_sol_seuil.vhd`)** : 8 conversions de 12 bits par balayage, gardées sur 8 bits ; un capteur vaut 1 quand sa mesure dépasse le seuil (ligne noire).
- **PLL (`pll_2freqs.vhd`, générée avec l’assistant ALTPLL de Quartus)** : 40 MHz et 2 kHz à partir de 50 MHz.
- `TPSoC.vhd` du même dossier est un banc d’essai matériel sans processeur : le seuil vient des interrupteurs et les capteurs seuillés s’affichent sur les LED.

### `reg16_component` : registre de démonstration (versions 3 à 5_1)

Premier composant Avalon du projet, fait en suivant le tutoriel « Making Qsys Components » : un registre de 16 bits écrit par le processeur et affiché sur les LED.

## Évolution du projet

| Version | Ce qu’elle ajoute |
|---|---|
| `version1` | Nios II, mémoire interne, JTAG UART, LED et interrupteurs ; `SoCHAL/` : premier programme « hello world » sur la console |
| `version2` | SDRAM, qui porte désormais le programme |
| `version3` | registre `reg16` |
| `version4` | commande des moteurs en PWM |
| `version4_1` | nouvelle interface PWM avec reset, PWM en 0x100, lignes moteurs recopiées sur les LED pour la mise au point |
| `version5` | capteurs de sol (`ADC_Core`), programmes de lecture des capteurs, première commande en tout-ou-rien (`IP_Cores/CapteurSol/pwm.txt`) |
| `version5_1` | capteurs en 0x300 et programme final en PID |

`Test_Robot_Hardcoded.vhd` (versions 4_1 à 5_1) fait tourner les moteurs avec une commande fixe, sans processeur ; il ne fait pas partie du projet Quartus.

## Logiciel

Le programme final est `version5_1/SoC/Finaleversion/hello_world.c` (identique à `version5_1/SoC/software/MonitoringP/v5/hello_world.c`) :

- le seuil des capteurs est fixé à 110 ;
- la position de la ligne est calculée à partir du premier et du dernier capteur actif (de -6 à +6) ; si aucun capteur ne voit la ligne, l’erreur précédente est gardée ;
- PID avec Kp = 40, Ki = 0,2 et Kd = 1200 ; l’intégrale est bornée à ±500 et remise à zéro quand l’erreur change de signe ; la boucle attend 5 ms entre deux tours (environ 200 Hz) ;
- dès le premier virage serré (écart d’au moins 3), Kp passe à 120, et dès la première ligne bien centrée (écart d’au plus 1), la vitesse de base passe de 300 à 500 ; ces deux réglages restent ensuite acquis jusqu’au redémarrage ;
- la zone morte des moteurs (1950 sur 3125) est ajoutée aux consignes, et la commande du moteur droit est multipliée par 1,18 pour compenser la dissymétrie entre les deux moteurs.

Autres programmes :

- `TP/pid_1.c` puis `TP/pid.c` : étapes vers le programme final (`pid_1.c` n’est qu’un extrait de boucle ; `pid.c` utilise d’autres gains et une trace console).
- `IP_Cores/CapteurSol/pwm.txt` (code C) : commande en tout-ou-rien selon les capteurs du milieu et des côtés, avant le PID.
- `version5/SoC/software/MonitoringP/main.c` : affichage des 7 capteurs seuillés, sans les moteurs.
- Les `main.c` des versions 1 à 5_1 dans `MonitoroProgram/` et `MonitoringP/v1PIO/` sont des squelettes vides : les essais de ces étapes passaient par l’Altera Monitor Program.

## Calibration

- **Seuil des capteurs** : `seuil.c` lit les 7 mesures brutes. Les relevés sont dans `noir.txt` et `version5_1/SoC/couleur_noire.txt` (fond noir, environ 195 à 222) et `version5_1/SoC/blanc.txt` (fond blanc, environ 12 à 63). Dans `seuillage.xlsx`, la moyenne sur fond noir (213,3) et la moyenne sur fond blanc (7,6) donnent un seuil de 110,4 : c’est le 110 du programme final.
- **Moteurs** : `calibration.c` est un banc de test piloté au clavier sur toute l’échelle PWM (0 à 3125), qui a servi à fixer la zone morte (1950) et le coefficient de dissymétrie (1,18). `Recapitulatif_appreciation_mesure.pdf` est la fiche de mesure du cours (zone morte, inertie avec et sans piles, ligne droite).

## Points connus

- L’interface des capteurs donne au pilote de l’ADC l’horloge de 50 MHz, alors que la PLL fournit 40 MHz pour lui : l’horloge SPI dépasse donc les 40 MHz maximum du LTC2308. Le montage fonctionne, mais hors de la spécification du composant.
- Dans le générateur PWM, les lignes du moteur gauche sont commandées à l’inverse de celles du droit, et à l’arrêt ses deux lignes suivent le même signal ; une variante réécrite, `version4_1/SoC/PWM_generation.vhd`, n’est utilisée que par `Test_Robot_Hardcoded.vhd`.
- `reg16` et `reg32` ne tiennent pas compte du reset.
- Les fichiers `.qsf` des versions 4 et 5 désignent une entité principale autre que `TPSoC`, et `DRAM_CLK` n’est pas relié en version 4_1.

## Reprendre le projet

Le dépôt ne garde que les sources : les fichiers générés par Qsys (`nios_system/`), les BSP Nios II, les objets et les binaires sont exclus par `.gitignore` et se régénèrent.

1. Ouvrir `version5_1/SoC/TPSoC.qpf` dans Quartus (le projet a été fait avec Quartus II 13.0sp1).
2. Ouvrir `nios_sys.qsys` dans Qsys et lancer « Generate HDL », puis compiler le projet.
3. Dans Nios II EDS, créer un BSP à partir du `.sopcinfo` généré, puis une application avec `Finaleversion/hello_world.c`.

La compilation complète n’a pas été vérifiée dans un environnement reproductible.

## Documents

`TP/` contient le sujet, les supports des séances 2 et 3 (avec une copie des fichiers VHDL des séances), la présentation du robot, le questionnaire `controle_franck_ESSOME.txt` et les manuels de la DE0-Nano, du robot et des outils Altera.

## Technologies

VHDL · C bare-metal · Intel Quartus · Qsys / Platform Designer · Nios II · Avalon-MM · SDRAM · ADC SPI · PWM · PID
