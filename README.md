# Line follower : robot suiveur de ligne sur SoC FPGA

Projet académique individuel de robotique embarquée (Polytech Paris-Saclay, 5e année, 2025-2026), réalisé autour d’une carte **Terasic DE0-Nano (Cyclone IV E, EP4CE22F17C6)** qui pilote le robot A-Cute Car. Le robot suit une ligne grâce à une chaîne de traitement combinant logique programmable et logiciel embarqué.

## Architecture

- **SoC construit avec Qsys / Platform Designer** : processeur Nios II, SDRAM et interconnexions Avalon-MM.
- **Matériel personnalisé en VHDL** : interfaces de capteurs de sol, conversion/seuillage ADC, registres Avalon et génération PWM pour les deux moteurs. Les quatre composants recensés dans les itérations sont CapteurSol, ADC_Core, reg_16 et PWM.
- **Capteurs** : les 7 capteurs infrarouges sont lus par l’ADC LTC2308 en SPI, puis seuillés en matériel ; le seuil est un registre Avalon écrit par le processeur.
- **PWM** : 16 kHz à partir de l’horloge de 50 MHz (3125 pas par période), une commande par moteur avec marche et sens.
- **Commande embarquée en C bare-metal** : acquisition des 7 capteurs et régulation PID, avec une boucle cadencée toutes les 5 ms (environ 200 Hz, plus le temps de calcul).

## Programme final

Le programme de la dernière itération est `version5_1/SoC/Finaleversion/hello_world.c` :

- le seuil des capteurs est fixé à 110 ;
- la position de la ligne est calculée à partir du premier et du dernier capteur actif ; si aucun capteur ne voit la ligne, l’erreur précédente est gardée ;
- PID avec Kp = 40, Ki = 0,2 et Kd = 1200 ; l’intégrale est bornée à ±500 et remise à zéro quand l’erreur change de signe ;
- dès le premier virage serré (écart d’au moins 3), Kp passe à 120, et dès la première ligne bien centrée (écart d’au plus 1), la vitesse de base passe de 300 à 500 ; ces deux réglages restent ensuite acquis jusqu’au redémarrage ;
- la zone morte des moteurs (1950 sur 3125) est ajoutée aux consignes, et la commande du moteur droit est multipliée par 1,18 pour compenser la dissymétrie entre les deux moteurs.

## Calibration

- `seuil.c` : lecture brute des 7 capteurs, pour régler le seuil matériel ; relevés sur fond noir et sur fond blanc dans `noir.txt` et `blanc.txt`, synthèse dans `seuillage.xlsx`.
- `calibration.c` : banc de test des moteurs piloté au clavier, sur toute l’échelle PWM (0 à 3125), qui a servi à fixer la zone morte et le coefficient de dissymétrie.
- `Recapitulatif_appreciation_mesure.pdf` : protocole de mesure des moteurs (zone morte, inertie statique avec et sans batteries).

## Organisation du dépôt

- `version1/` à `version5_1/` : différentes itérations du projet ; chaque dossier n’est pas nécessairement une version autonome ou complète.
- `version*/SoC/` : projets Quartus, fichiers Qsys, top-level VHDL et composants matériels (dont `IP_Cores/` dans les versions concernées).
- `version*/SoC/software/` et dossiers de programmes associés : logiciels et fichiers de support Nios II.
- `TP/` : documents et ressources de travaux pratiques conservés dans le dépôt.

## Outils et reprise du projet

Les fichiers Quartus/Qsys du dépôt ont été générés avec l’écosystème Intel/Altera. Pour examiner une itération, ouvrir son fichier `.qpf` dans le dossier `version*/SoC/` avec une version compatible de Quartus, puis ouvrir le système Qsys correspondant. Le logiciel Nios II se construit séparément avec l’environnement Nios II EDS/BSP associé à cette configuration.

Les versions historiques contiennent aussi des fichiers `.bak`, des rapports et des binaires générés. Les sources du projet sont à privilégier ; la compilation complète n’a pas été vérifiée dans un environnement Quartus reproductible.

## Technologies

VHDL · C bare-metal · Intel Quartus · Qsys / Platform Designer · Nios II · Avalon-MM · SDRAM · ADC SPI · PWM · PID
