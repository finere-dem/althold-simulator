# TASK_ALTHOLD in Heptagon: interactive flight bench

**Live demo: https://finere-dem.github.io/althold-simulator/** (FR / EN)

[English](#english) | [Français](#français)

![Flight bench screenshot](docs/screenshot.png)

---

## English

### What it is

[Betaflight](https://github.com/betaflight/betaflight) is the open source firmware for FPV drones. Its `TASK_ALTHOLD` task holds altitude: it takes the altitude estimated by `TASK_POSITION`, computes a command with a PID controller and sends it to the mixer, which spreads it over the 4 motors.

As a course project, our team ported this task from C to **Heptagon**, a synchronous dataflow language from the Lustre family. The hard part is scheduling, because the estimator does not deliver a sample on every tick. The Heptagon node states:

- **when to compute**: `run_step` is true on a new estimator sample, or after a 20 ms fallback when the sensor goes silent;
- **what to hold between two computations**: the CONDACT pattern, `merge` + `fby`, keeps the last command while the sub-node is frozen (`when` on its inputs);
- **what the pilot stick does**: in manual mode the throttle stick is read on every tick, outside the `merge`, so the drone never lags behind the pilot.

The generated C code passes the comparison tests against the reference C implementation.

This page is a browser simulation of that behaviour, built to explain it during the project defense.

### The four demos

| Demo | What you see |
|---|---|
| **Our code** | The sensor drops out for 3 s. The 20 ms fallback keeps computing every other tick and `held_pid` holds the command in between. The drone holds its altitude. |
| **No fallback** | `run_step = estimator_new_data` only. No computation during the dropout, the command freezes and the drone falls. |
| **No merge + fby** | Nothing holds the output between two computations: the motors drop to 1000 every other tick. |
| **Stick through the merge** | Manual mode with one computation every 100 ms. The motor command moves in steps behind the stick. |

Each demo shows the drone, the Betaflight chain at the current tick (`TASK_POSITION`, `TASK_ALTHOLD`, mixer, motors), a live CONDACT table cycle by cycle, and the motor command chart. A synthesized motor sound follows the throttle.

### Team

EIDD engineering school (Université Paris Cité), Advanced Systems course, December 2026. Team of 4, each owning one part of the Heptagon node:

- **Saviola**: mode activation and transitions
- **Rama**: altitude target
- **Lina**: control loop (PID) and saturations
- **Ismail Finéré Dembélé**: scheduling (`run_step`, fallback, CONDACT, pilot stick) and this flight bench

### Notes

- The simulation is a JavaScript model: vertical axis physics only and a simplified PID. It is not the exact Heptagon code, but the scheduling follows the real node (`run_step`, `held_pid`, `held_active`, stick read on every tick).
- The Heptagon source is not published here (course assignment).
- Single self-contained `index.html`, no build step, no dependencies besides Google Fonts.

---

## Français

### De quoi il s'agit

[Betaflight](https://github.com/betaflight/betaflight) est le firmware open source des drones FPV. Sa tâche `TASK_ALTHOLD` tient l'altitude : elle reçoit l'altitude estimée par `TASK_POSITION`, calcule une commande avec un PID et l'envoie au mixer, qui la répartit sur les 4 moteurs.

Dans le cadre d'un projet de cours, notre équipe a porté cette tâche du C vers **Heptagon**, un langage synchrone flot de données de la famille de Lustre. Le point délicat est l'ordonnancement, car l'estimateur ne donne pas une mesure à chaque tick. Le node Heptagon exprime :

- **quand calculer** : `run_step` est vrai sur une nouvelle donnée de l'estimateur, ou après un repli de 20 ms quand le capteur se tait ;
- **quoi garder entre deux calculs** : le motif CONDACT, `merge` + `fby`, garde la dernière commande pendant que le sous-node est gelé (`when` sur ses entrées) ;
- **ce que fait la manette** : en mode manuel la manette des gaz est lue à chaque tick, hors du `merge`, donc le drone ne prend jamais de retard sur le pilote.

Le code C généré passe les tests de comparaison avec l'implémentation C de référence.

Cette page simule ce comportement dans le navigateur. Elle a servi à l'expliquer pendant la soutenance.

### Les quatre démos

| Démo | Ce qu'on voit |
|---|---|
| **Notre code** | Le capteur se coupe 3 s. Le repli à 20 ms calcule un tick sur deux et `held_pid` garde la commande entre deux. Le drone tient son altitude. |
| **Sans repli** | `run_step = estimator_new_data` seulement. Aucun calcul pendant la coupure, la commande se fige et le drone tombe. |
| **Sans merge + fby** | Rien ne garde la sortie entre deux calculs : les moteurs retombent à 1000 un tick sur deux. |
| **Manette via le merge** | Mode manuel avec un calcul toutes les 100 ms. La commande moteurs avance en escalier derrière la manette. |

Chaque démo montre le drone, la chaîne Betaflight au tick actuel (`TASK_POSITION`, `TASK_ALTHOLD`, mixer, moteurs), un tableau CONDACT cycle par cycle en direct et la courbe de commande moteurs. Un son de moteur synthétisé suit les gaz.

### Équipe

EIDD (Université Paris Cité), cours Système Avancé, décembre 2026. Équipe de 4, chacun une partie du node Heptagon :

- **Saviola** : activation du mode et transitions
- **Rama** : consigne d'altitude
- **Lina** : régulation (PID) et saturations
- **Ismail Finéré Dembélé** : ordonnancement (`run_step`, repli, CONDACT, manette) et ce banc de vol

### Remarques

- La simulation est un modèle en JavaScript : physique sur l'axe vertical seulement et PID simplifié. Ce n'est pas le code Heptagon exact, mais l'ordonnancement suit le vrai node (`run_step`, `held_pid`, `held_active`, manette lue à chaque tick).
- Le code Heptagon n'est pas publié ici (sujet de cours).
- Un seul `index.html` autonome, sans build, sans dépendance à part Google Fonts.
