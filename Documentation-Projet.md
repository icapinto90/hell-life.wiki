Documentation Projet 👍 

Page 1 sur 2
Table des matières
1 Cahier des Charges ....................................................................................................... 1
1.1 Objectif du Projet ................................................................................................... 1
1.2 Public cible ............................................................................................................. 1
1.3 Fonctionnalités Principales .................................................................................... 1
1.4 Contraintes Techniques .......................................................................................... 1
1.5 Diagramme UML .................................................................................................... 2
1.6 Présentation du jeu ................................................................................................ 3
2 Utilisation méthodologie SCRUM ................................................................................... 5
2.1 Outil de gestion de projet ....................................................................................... 5
2.2 Définition des équipes et des rôles......................................................................... 5
2.3 Durée des Sprints .................................................................................................. 5
2.4 Avatars de l’équipe................................................................................................. 6
2.5 Product Backlog ..................................................................................................... 6
3 Sprint 1..........................................................................................................................10
3.1 Planning ................................................................................................................10
3.1.1 Début de sprint ..................................................................................................10
3.1.2 Fin de sprint ......................................................................................................14
3.2 Rétrospective ........................................................................................................17
3.2.1 Points discutés ..................................................................................................17
3.2.2 Solutions et améliorations proposées ................................................................17
3.2.3 Plan d'action pour le prochain sprint ..................................................................17
3.3 Livrables ...............................................................................................................18
4 Sprint 2..........................................................................................................................20
4.1 Planning ................................................................................................................20
4.1.1 Début de sprint ..................................................................................................20
4.1.2 Fin de sprint ......................................................................................................23
4.2 Rétrospective ........................................................................................................26
4.2.1 Points discutés ..................................................................................................26
4.2.2 Solutions et améliorations proposées ................................................................26
4.3 Livrables ...............................................................................................................27
5 Sprint 3..........................................................................................................................29
5.1 Planning ................................................................................................................29
5.1.1 Début de sprint ..................................................................................................29
5.1.2 Fin de sprint ......................................................................................................32
5.2 Rétrospective ........................................................................................................33
Page 2 sur 2
5.2.1 Points discutés ..................................................................................................33
5.2.2 Difficultés rencontrées : .....................................................................................33
5.2.3 Solutions et améliorations proposées ................................................................33
5.3 Livrable .................................................................................................................34
6 Listing............................................................................................................................35
6.1 GameApplication...................................................................................................35
6.2 Scene ...................................................................................................................35
6.3 Enemy (abstract)...................................................................................................40
6.4 Enemy basic .........................................................................................................47
6.5 EnemyFast............................................................................................................48
6.6 EnemyTank ...........................................................................................................50
6.7 Player ...................................................................................................................51
6.8 Score ....................................................................................................................59
6.9 loadFrames ...........................................................................................................61
6.10 getGroundPhysics.................................................................................................62
6.11 getGroundYAtX .....................................................................................................63
6.12 Package.json ........................................................................................................64
6.13 ReadME ................................................................................................................65
6.14 Lien GitHub ...........................................................................................................65
7 Conclusion ....................................................................................................................66
Page 1 sur 66
1 Cahier des Charges
1.1 Objectif du Projet
Créer un jeu 2D immersif et dynamique où les joueurs contrôlent un personnage armé d'une
épée. L'objectif est d'affronter des vagues d'ennemis, d'esquiver leurs attaques et de survivre
tout en atteignant des scores élevés. Le projet est réalisé avec HTML, CSS et PixiJS.
1.2 Public cible
• Joueurs âgés de 8 à 35 ans
• Amateurs de jeux rétro ou arcade
• Utilisateurs de PC et navigateurs modernes
1.3 Fonctionnalités Principales
• Mouvement fluide et intuitif du joueur (clavier)
• Attaque à l’épée (animation pour les coups portés)
• Génération dynamique des ennemis.
• Animation des personnages et décors.
• Interface utilisateur (score, barre de vie).
• Système de progression : niveaux croissants en difficulté.
• Effets sonores et visuels.
1.4 Contraintes Techniques
• Doit être optimisé pour fonctionner sur les principaux navigateurs (Chrome, Firefox,
Edge)
• Temps de chargement maximal de 5 secondes
• Code structuré et modulaire
Page 2 sur 66
1.5 Diagramme UML
Page 3 sur 66
1.6 Présentation du jeu
Hell Life
Le jeu repose sur une combinaison de stratégie et d'action rapide. Le joueur incarne
un héros qui doit survivre face à des vagues successives d'ennemis. À chaque vague,
davantage d’ennemis apparaissent, ce qui demande au joueur de s'adapter
constamment. Le joueur attaque avec son épée pour éliminer les ennemis, tout en
devant esquiver leurs attaques
Liste des personnages
Zombie basic :
- Vitesse : 1.5 (moyen)
- Vie :100
Zombie fast :
- Vitesse : 2 (rapide)
- Vie : 50
Zombie tank :
- Vitesse : 1 (lent)
- Vie 200
Le héros :
- Vitesse : 5
- Vie : 300
Page 4 sur 66
L’environnement :
Système de score et de temps
Le score total est calculé en fonction du nombre d'ennemis tués et du temps écoulé.
Pour chaque ennemi tué, le score augmente de 100 points, et des points
supplémentaires sont ajoutés en fonction du temps passé dans le jeu, avec 10 points
par seconde écoulée.
Page 5 sur 66
2 Utilisation méthodologie SCRUM
2.1 Outil de gestion de projet
Pour assurer la mise en œuvre efficace de la méthodologie Scrum, nous avons opté pour
l’outil de gestion de projet Taiga.
Pourquoi Taiga ?
• Support natif des méthodologies Scrum : Taiga inclut toutes les fonctionnalités
nécessaires, telles que la gestion du backlog, la planification des sprints, les tableaux
Kanban, et les burndown charts pour suivre l’avancement du projet.
• Gratuit et open source : Accessible à notre petite équipe étudiante.
• Interface intuitive et compréhensible : Une prise en main facile, idéale pour des
débutants dans la méthodologie Agile.
• Adoption par des grandes entreprises : HP, Red Hat et Decathlon, entre autres, font
confiance à Taiga, renforçant sa crédibilité.
Grâce à Taiga, nous avons pu centraliser toutes les informations liées au projet, organiser les
tâches, et visualiser notre progression de manière claire et structurée.
2.2 Définition des équipes et des rôles
Dans notre équipe de deux membres, les rôles Scrum ont été répartis de manière flexible afin
de couvrir l’ensemble des besoins du projet :
• Product Owner (PO) : Responsable de la définition et de la priorisation des fonction-
nalités. Ce rôle a été partagé entre Arthur et Ricardo.
• Scrum Master : Garant de l’application de la méthodologie Scrum et de la résolution
des obstacles. Ce rôle est également partagé entre Arthur et Ricardo.
• Développeurs Frontend : En charge de l’implémentation technique du projet en
HTML, CSS et JavaScript. Les responsabilités de développement ont été divisées
entre Arthur et Ricardo.
2.3 Durée des Sprints
La méthodologie Scrum repose sur des cycles de travail courts et répétitifs, appelés
sprints.
Dans notre projet, la durée de chaque sprint a été fixée à deux semaines, conformément
aux directives de l’enseignant.
Ce rythme nous permet :
• De livrer régulièrement des incréments fonctionnels pour valider les avancements.
• De recevoir du feedback et d’ajuster les priorités pour maximiser l’efficacité du déve-
loppement.
Page 6 sur 66
2.4 Avatars de l’équipe
L’outil Taiga permet de personnaliser les profils des différentes parties prenantes avec des
avatars, rendant la gestion des rôles plus visuelle et engageante. Voici les avatars associés à
chaque membre de l’équipe :
• Ricardo Marques Pinto :
• Arthur Jaquier :
2.5 Product Backlog
Le Product Backlog représente la liste priorisée de toutes les fonctionnalités, tâches et
améliorations nécessaires à la réalisation du projet. Il s’agit d’un élément central dans la
méthodologie Scrum, permettant de maintenir une vision claire des objectifs à atteindre.
Contenu du Backlog
Voici les éléments actuellement présents dans notre Product Backlog :
Page 7 sur 66
Page 8 sur 66
Page 9 sur 66
Page 10 sur 66
3 Sprint 1
3.1 Planning
3.1.1 Début de sprint
Introduction au sprint
Dans ce sprint, nous allons développer les fonctionnalités fondamentales du jeu pour poser
les bases de l’expérience utilisateur. Nous mettrons l’accent sur :
• L’apparition dynamique et imprévisible des ennemis pour stimuler le joueur.
• La diversité des comportements et des vitesses des ennemis afin de proposer des défis
variés.
• La gestion visuelle des dégâts avec une barre de vie dynamique.
• Un déplacement fluide du personnage, essentiel pour garantir une bonne jouabilité.
Ces fonctionnalités clés nous permettront de structurer le gameplay et de préparer les
prochaines itérations. Voici les points que nous avons attribuer (selon suite de Fibonacci) :
• Apparition dynamique des ennemis – 8 points.
• Diversité des comportements et vitesses des ennemis – 10 points.
• Création de la barre de vie – 8 points.
• Déplacement fluide du personnage – 2 points.
Page 11 sur 66
Page 12 sur 66
Page 13 sur 66
Page 14 sur 66
3.1.2 Fin de sprint
Page 15 sur 66
La tâche #70 a mal été
positionnée, elle doit être dans
l’user story #21 (qui concerne
les mouvements)
Page 16 sur 66
Page 17 sur 66
3.2 Rétrospective
Sprint Rétrospective - Compte-rendu
Date : 20.12.24
Participants : Marques Pinto Ricardo, Jaquier Arthur
Sprint : Sprint 1
3.2.1 Points discutés
Difficultés rencontrées
1. Surcharge de travail :
o La charge de travail prévue pour ce sprint était trop élevée, ce qui nous a
empêchés d'atteindre les objectifs définis.
o Conséquence : certaines tâches prioritaires n'ont pas pu être finalisées dans le
délai imparti.
2. Manque d'analyse technologique préalable :
o Les tâches d’analyse concernant la prise en main de la technologie PixiJS n’ont
pas été anticipées.
o Cela a entraîné une perte de temps lors de la phase d’exécution, car l'équipe a
dû se familiariser avec cet outil en cours de sprint.
3. Mauvaise évaluation des poids des user-story
o Certaines user-story ont été sous-évaluées en termes de difficulté et de temps
nécessaires. Notamment concernant les mouvements du player et l’apparition
dynamique des ennemies.
3.2.2 Solutions et améliorations proposées
1. Révision de la planification de la charge de travail :
o Réduire le volume de tâches prévues pour chaque sprint afin de mieux
respecter les objectifs fixés.
o Réserver du temps pour gérer les imprévus ou éventuels dépassements.
2. Intégration des tâches d'analyse en amont :
o Ajouter des tâches spécifiques pour l’analyse et la prise en main des
technologies nouvelles dans la phase de préparation des sprints.
3.2.3 Plan d'action pour le prochain sprint
• Limiter la charge de travail globale.
• Mettre en place un suivi plus régulier pour s’assurer que la charge de travail reste
équilibrée.
• Réviser les estimations des poids des user story pour avoir un timing plus réaliste.
Page 18 sur 66
3.3 Livrables
Vague 1
Vague 2 :
Vague 3 :
Exemple combinaison de touche :
- Saut + attaque
- Saut + flèche droite/gauche
Liste des personnages
Zombie basic :
- Vitesse : 1.5 (moyen)
- Vie :100
Page 19 sur 66
Zombie fast :
- Vitesse : 2 (rapide)
- Vie : 50
Zombie tank :
- Vitesse : 1 (lent)
- Vie 200
Le héros :
- Vitesse : 5
- Vie : 300
Page 20 sur 66
4 Sprint 2
4.1 Planning
4.1.1 Début de sprint
Introduction au sprint
Dans ce sprint, nous allons renforcer les bases du gameplay en mettant en place des
fonctionnalités essentielles qui amélioreront l’expérience utilisateur. Nous mettrons l’accent
sur :
• L’interaction physique des personnages avec le sol pour assurer une cohérence
et un réalisme dans la physique du jeu.
• La variation des comportements et des vitesses des ennemis afin de proposer
des défis variés et stimulants.
• La mise à jour de la barre de vie pour permettre au joueur d’évaluer sa survie
en temps réel.
Voici les points que nous avons attribués (selon la suite de Fibonacci) :
• Interaction physique des personnages avec le sol – 5 points.
• Variation des comportements et vitesses des ennemis – 10 points.
• Mise à jour immédiate de la barre de vie – 8 points.
Page 21 sur 66
Page 22 sur 66
Page 23 sur 66
4.1.2 Fin de sprint
Page 24 sur 66
Page 25 sur 66
Page 26 sur 66
4.2 Rétrospective
Sprint Rétrospective - Compte-rendu
Date : 17.01.2025
Participants : Marques Pinto Ricardo, Jaquier Arthur
Sprint : Sprint 2
4.2.1 Points discutés
Améliorations par rapport au Sprint 1 :
2. Diminution des story points :
o La réduction de la charge de travail a permis à l'équipe de terminer toutes les
tâches dans les délais.
o Cela a aussi favorisé un meilleur équilibre entre les objectifs du sprint et les
capacités/temps que l’on avait.
3. Gestion des imprévus et compréhension de la technologie :
o Plus de temps a été alloué pour gérer les imprévus, notamment pour
approfondir la compréhension et l’utilisation de PixiJS.
o Résultat : une meilleure maîtrise de l’outil et une efficacité accrue dans son
utilisation.
Difficultés rencontrées :
1. Freins à la communication :
o Les vacances ont perturbé la régularité des échanges et la tenue des daily
scrum.
o Cela a ralenti la coordination entre les membres de l’équipe sur certaines
tâches.
4.2.2 Solutions et améliorations proposées
1. Maintien des bonnes pratiques :
o Continuer de limiter les story points afin de conserver un rythme de travail
réaliste et atteignable.
o Maintenir du temps dédié à l’analyse et à la maîtrise des outils nécessaires.
2. Amélioration de la communication :
o Mettre en place un système de communication asynchrone pour pallier
l’absence de certains membres (ex. : document partagé pour les mises à jour
des daily scrum).
o Réorganiser le planning des sprints pour anticiper les périodes où l’équipe
pourrait être partiellement disponible (ex. : vacances, congés).
Page 27 sur 66
Barre de vie dynamique
(player + ennemis)
Nous avons pu bien mettre en place le gameplay de base : Variation des ennemis, génération
de vague, collisions entre le player et les ennemis, la barre de vie. Pour le 3ème sprint nous
allons pouvoir nous concentrer d’avantage sur « l’interface »
4.3 Livrables
Page 28 sur 66
Système de score et de temps
Page 29 sur 66
5 Sprint 3
5.1 Planning
5.1.1 Début de sprint
Introduction au sprint
Dans ce sprint, nous allons enrichir l’expérience utilisateur en introduisant des fonctionnalités
qui renforcent l’immersion et permettent au joueur de mieux apprécier ses performances. Nous
mettrons l’accent sur :
• L’ajout d’effets sonores immersifs pour accompagner les actions du joueur, augmentant
ainsi la satisfaction et l’engagement.
• La création d’un récapitulatif de fin de partie incluant le score, le temps joué et le niveau
atteint, afin que le joueur puisse évaluer sa performance de manière détaillée.
Ces fonctionnalités permettront de renforcer l’attrait et la qualité globale du gameplay. Voici les
points que nous avons attribués (selon la suite de Fibonacci) :
• Effets sonores immersifs – 10 points.
• Récapitulatif de fin de partie – 10 points.
Page 30 sur 66
Page 31 sur 66
Page 32 sur 66
5.1.2 Fin de sprint
Page 33 sur 66
5.2 Rétrospective
Sprint Rétrospective - Compte-rendu
Date : 31.01.2025
Participants : Marques Pinto Ricardo, Jaquier Arthur
Sprint : Sprint 3
5.2.1 Points discutés
Améliorations par rapport au Sprint 2 :
Bonne évolution dans l'utilisation de Scrum :
1. L'équipe a amélioré sa gestion des story points, ce qui a permis de mieux respecter les
délais et de maintenir un rythme de travail réaliste.
2. Les daily scrum sont désormais plus efficaces et mieux structurés, ce qui facilite la
communication et la coordination.
3. La formulation des rétrospectives est devenue plus rapide et plus fluide, témoignant
d'une meilleure maîtrise du processus Scrum.
5.2.2 Difficultés rencontrées :
Moins de temps consacré au développement :
1. Une partie significative du temps a été dédiée à la rédaction du rapport, ce qui a
légèrement retardé les tâches de développement.
2. Cependant, ce retard n'a pas eu d'impact majeur sur l'avancement global du projet,
notamment grâce à une bonne gestion des priorités.
5.2.3 Solutions et améliorations proposées
Optimisation du temps :
1. Planifier des créneaux spécifiques pour la rédaction du rapport en parallèle des tâches
de développement pour éviter de trop impacter le temps dédié au code.
2. Continuer à affiner l'estimation des story points pour mieux anticiper les tâches
nécessitant plus de temps.
Page 34 sur 66
5.3 Livrable
Système de son fonctionnel lors des actions suivantes :
• Dégâts subits
• Dégâts infligés
• Saut
• Son d’ambiance
• Coup d’épée
Page 35 sur 66
6 Listing
6.1 GameApplication
import { Application } from 'pixi.js';
import { Scene } from './scene';
/**
* @fileoverview Classe principale du jeu.
* Cette classe gère l'initialisation de l'application Pixi.js,
* l'ajout des scènes et la gestion de l'interactivité.
* @author Ricardo Marques Pinto & Arthur Jaquier
* @date 31.01.2025
*/
class GameApplication {
constructor() {
this.app = new Application();
this.scenes = new Scene();
this.initApp();
}
/** Initialise l'application Pixi.js. */
async initApp() {
await this.app.init({ resizeTo: window });
document.body.appendChild(this.app.canvas);
this.app.stage.interactive = true;
this.app.stage.addChild(this.scenes.container);
}
}
export const App = new GameApplication();
6.2 Scene
import * as PIXI from 'pixi.js';
import { App } from './app.js';
import { EnemyBasic } from './enemyBasic.js';
import { EnemyFast } from './enemyFast.js';
import { EnemyTank } from './enemyTank.js';
import { getGroundPhysic } from './utils/getGroundPhysic.js';
import { Player } from './player.js';
import { ScoreSystem } from './score.js';
/**
* @fileoverview Ce fichier définit la classe Scene pour gérer la scène du
jeu.
Page 36 sur 66
* Il inclut la gestion du joueur, des ennemis, des vagues d'ennemis et du
score.
* @authors
* - Ricardo Marques Pinto : Gestion des ennemis, du système de vagues & du
score
* - Arthur Jaquier : Intégration du joueur et affichage de la scène
* @date 31.01.2025
*/
export class Scene {
constructor() {
(async () => {
this.container = new PIXI.Container();
this.player = null;
this.score = new ScoreSystem();
this.container.interactive = true;
this.scene = null;
this.enemies = [];
this.wave = 1;
this.enemiesSpawned = 0;
this.maxEnemiesInWave = 5;
this.waveText = null;
this.generatingWave = false; // Indicateur si une vague est en cours de
génération
await this.showScene();
this.initPlayer();
this.initScore();
this.initWaveText(); // Initialisation du texte de vague
this.startWave();
App.app.stage.addChild(this.container);
App.app.ticker.add((delta) => this.update(delta));
})();
}
initPlayer() {
this.player = new Player();
this.container.addChild(this.player.container);
}
initScore() {
this.score = new ScoreSystem();
this.container.addChild(this.score.container);
}
initWaveText() {
this.waveText = new PIXI.Text({
text: '',
style: {
fontFamily: 'Arial',
Page 37 sur 66
fontSize: 48,
fill: 0xffffff,
align: 'center',
},
});
this.waveText.anchor = new PIXI.Point(0.5, 0.5);
this.waveText.x = App.app.renderer.width / 2;
this.waveText.y = App.app.renderer.height / 2;
this.waveText.visible = false;
this.container.addChild(this.waveText);
}
startWave() {
this.enemiesSpawned = 0;
this.totalEnemiesInWave = this.maxEnemiesInWave + (this.wave - 1) * 3;
this.spawnNextEnemy(); // Commence à faire apparaître les ennemis
}
displayWaveText(waveNumber) {
this.waveText.text = `Vague ${waveNumber}`;
this.waveText.visible = true;
this.generatingWave = true; // Indique que la vague est en cours de géné-
ration
// Masquer le texte après 2 secondes
setTimeout(() => {
this.waveText.visible = false;
this.startWave();
this.generatingWave = false; // Indique que la vague est terminée
}, 2000);
}
spawnNextEnemy() {
if (this.enemiesSpawned >= this.totalEnemiesInWave) return;
const randomType = Math.random();
if (randomType < 0.5) {
this.addEnemy('basic');
} else if (randomType < 0.8) {
this.addEnemy('fast');
} else {
this.addEnemy('tank');
}
this.enemiesSpawned++;
// Planifie l'apparition du prochain ennemi avec un petit délai
setTimeout(
() => this.spawnNextEnemy(),
1000 - Math.min(this.wave * 50, 500)
Page 38 sur 66
); // Les vagues avancées font apparaître plus rapidement
}
addEnemy(type = 'basic') {
let enemy;
const spawnX = Math.random() > 0.5 ? -50 : App.app.renderer.width + 50; //
Apparaît à gauche ou à droite
const spawnY = this.getRoadHeight() - 100; // Ajuste pour apparaître sur
la route
switch (type) {
case 'basic':
enemy = new EnemyBasic(spawnX, spawnY);
break;
case 'tank':
enemy = new EnemyTank(spawnX, spawnY);
break;
case 'fast':
enemy = new EnemyFast(spawnX, spawnY);
break;
default:
console.error("Type d'ennemi inconnu");
return;
}
this.container.addChild(enemy.container);
this.enemies.push(enemy);
}
async showScene() {
const background = await PIXI.Assets.load(
'src/Assets/Background/PNG/Postapocalypce1/Bright/clouds1.png'
);
const nuages = new PIXI.Sprite(background);
nuages.width = App.app.renderer.width;
nuages.height = App.app.renderer.height;
this.container.addChild(nuages);
const roadSprite = await PIXI.Assets.load(
'src/Assets/Background/PNG/Postapocalypce1/Bright/road.png'
);
const road = new PIXI.Sprite(roadSprite);
road.width = App.app.renderer.width;
road.height = App.app.renderer.height;
console.log(road.height);
console.log(road.width);
road.y = App.app.renderer.height - road.height;
this.pointMap = getGroundPhysic(road);
this.container.addChild(road);
Page 39 sur 66
this.road = road;
}
update(delta) {
let audio = document.getElementById('ambient-music');
audio.volume = 0.2;
audio.play();
if (!this.player.character) return;
if (this.player) {
this.player.update(this.pointMap, 10);
}
// Mettre à jour tous les ennemis
for (const enemy of this.enemies) {
if (!enemy) continue;
enemy.update(delta, this.pointMap, this.player);
this.checkPlayerAttacks(enemy);
}
this.player.checkCollisionsWithEnemies(this.enemies);
// Nettoyer les ennemis morts de la liste
this.enemies = this.enemies.filter((enemy) => !enemy.dead);
// Vérifie si tous les ennemis de la vague sont morts
if (
this.enemies.length === 0 &&
this.enemiesSpawned >= this.totalEnemiesInWave
) {
if (this.generatingWave) return; // Attendre la fin de la vague actuelle
this.wave++;
this.maxEnemiesInWave += 2;
this.displayWaveText(this.wave);
}
this.score.update();
}
checkPlayerAttacks(enemy) {
const player = this.player;
// Vérifier si l'ennemi est à portée d'attaque
const isEnemyOnLeft =
enemy.positionX + enemy.width >= player.character.x - 50; // À gauche du
joueur
const isEnemyOnRight =
enemy.positionX <= player.character.x + player.character.width + 50; //
À droite du joueur
Page 40 sur 66
// Calculer la distance horizontale
const distance = Math.abs(player.character.x - enemy.positionX);
// Si l'ennemi est à portée des deux côtés
if (distance < 50 && (isEnemyOnLeft || isEnemyOnRight)) {
console.log('Attaque');
this.handleAttack(player, enemy);
}
}
getRoadHeight() {
return this.road ? this.road.y + this.road.height : 0;
}
handleAttack(player, enemy) {
if (enemy.attacking || enemy.dead) return;
if (enemy.dead) {
this.score.enemyKilled();
}
enemy.attacking = true;
enemy.launchAnimation('attacking', 0.5);
player.takeDamage(10);
setTimeout(() => {
enemy.attacking = false;
}, 450);
}
}
6.3 Enemy (abstract)
import * as PIXI from 'pixi.js';
import { App } from './app';
import { getGroundYAtX } from './utils/getGroundYAtX';
const GRAVITY = 0.5;
const INITIAL_SPEED = 1.5;
const INITIAL_HEALTH = 100;
const HEALTH_BAR_WIDTH = 100;
const HEALTH_BAR_HEIGHT = 10;
/**
* @fileoverview Classe abstraite Enemy.
* Cette classe gère les déplacements, la gravité, les animations et les
points de vie des ennemis.
* Elle sert de base pour différents types d'ennemis, en permettant la gestion
des attaques et des interactions avec le sol.
* @abstract
* @author Ricardo Marques Pinto
Page 41 sur 66
* @date 31.01.2025
*/
export class Enemy {
/**
* Crée une instance d'Enemy.
* @param {number} [x=0] - Position initiale en X.
* @param {number} [y=0] - Position initiale en Y.
* @param {number} [speed=INITIAL_SPEED] - Vitesse de déplacement.
* @param {number} [health=INITIAL_HEALTH] - Points de vie de l'ennemi.
*/
constructor(x = 0, y = 0, speed = INITIAL_SPEED, health = INITIAL_HEALTH) {
/** @type {PIXI.Container} Conteneur principal de l'ennemi */
this.container = new PIXI.Container();
this.container.interactive = true;
/** @type {PIXI.AnimatedSprite|null} Sprite animé de l'ennemi */
this.enemy = null;
/** @type {number} Position X de l'ennemi */
this.positionX = x;
/** @type {number} Position Y de l'ennemi */
this.positionY = y;
/** @type {number} Vitesse de l'ennemi */
this.speed = speed;
/** @type {number} Points de vie actuels de l'ennemi */
this.health = health;
/** @type {number} Points de vie maximum */
this.maxHealth = health;
/** @type {number} Vitesse verticale de l'ennemi (pour la gravité) */
this.vy = 0;
/** @type {number} Force gravitationnelle appliquée à l'ennemi */
this.gravity = GRAVITY;
/** @type {boolean} Indique si l'ennemi est au sol */
this.grounded = false;
/** @type {boolean} Indique si l'ennemi est en train d'attaquer */
this.attacking = false;
/** @type {Object<string, PIXI.Texture[]>} Stocke les animations de l'en-
nemi */
this.animations = {};
Page 42 sur 66
/** @type {boolean} Indique si l'ennemi se déplace vers la gauche */
this.movingleft = false;
/** @type {boolean} Indique si l'ennemi est mort */
this.dead = false;
}
updateHealthBar() {
if (!this.healthBar) {
this.healthBar = new PIXI.Graphics();
this.container.addChild(this.healthBar);
}
this.healthBar.clear();
const healthRatio = this.health / this.maxHealth;
const healthColor =
healthRatio > 0.5 ? 0x00ff00 : healthRatio > 0.25 ? 0xffff00 : 0xff0000;
// Dessiner la barre de fond
this.healthBar.beginFill(0x444444);
this.healthBar.drawRect(
-HEALTH_BAR_WIDTH / 2,
-this.enemy.height / 2 - 20,
HEALTH_BAR_WIDTH,
HEALTH_BAR_HEIGHT
);
this.healthBar.endFill();
// Dessiner la barre de santé
this.healthBar.beginFill(healthColor);
this.healthBar.drawRect(
-HEALTH_BAR_WIDTH / 2,
-this.enemy.height / 2 - 20,
HEALTH_BAR_WIDTH * healthRatio,
HEALTH_BAR_HEIGHT
);
this.healthBar.endFill();
}
/**
* Charge le sprite animé de l'ennemi.
* @param {PIXI.Texture[]} texture - Textures pour l'animation.
*/
chargeEnemy(texture) {
this.enemy = new PIXI.AnimatedSprite(texture, 1);
this.enemy.anchor.set(0.5);
this.enemy.animationSpeed = 0.2;
this.enemy.play();
Page 43 sur 66
this.enemy.width = 150;
this.enemy.height = 150;
this.updateHealthBar();
this.container.addChild(this.enemy);
App.app.stage.addChild(this.container);
}
/**
* Lance une animation spécifique de l'ennemi.
* @param {string} animationType - Type d'animation (ex: "walking", "attack-
ing").
* @param {number} [speedAnimation=1] - Vitesse de l'animation
*/
launchAnimation(animationType, speedAnimation = 0.5) {
if (this.dead) return;
if (animationType === 'dying') this.dead = true;
const animation = this.animations[animationType];
if (
animation &&
animation.length > 0 &&
animation !== this.enemy.textures
) {
console.log(`Lancement de l'animation ${animationType}`);
this.enemy.textures = animation;
this.enemy.loop = animationType !== 'dying';
this.enemy.animationSpeed = speedAnimation;
this.enemy.play();
} else {
console.error(
`Erreur : l'animation ${animationType} est manquante ou indéfinie.`
);
}
}
/**
* Met à jour l'état de l'ennemi.
* @param {number} delta - Temps écoulé depuis la dernière mise à jour.
* @param {Array<number>} groundContour - Contour du sol.
* @param {Object} player - Joueur à suivre.
*/
async update(delta, groundContour, player) {
if (!this.enemy || this.attacking || !player || this.dead) return;
const groundY = getGroundYAtX(groundContour, this.positionX);
this.grounded = true;
this.positionY = groundY - this.enemy.height + 66;
this.vy = 0;
this.followObject(player.character);
Page 44 sur 66
}
/**
* Vérifie la collision de l'ennemi avec le sol.
* @param {number} ground - Position du sol en Y.
*/
checkCollisionWithGround(ground) {
const enemyBottom = this.positionY + this.enemy.height;
const groundTop = ground;
if (enemyBottom >= groundTop) {
this.positionY = groundTop - this.enemy.height;
this.grounded = true;
this.vy = 0;
} else {
this.grounded = false;
}
}
/**
* Fait suivre l'ennemi à un objet (ex: joueur).
* @param {Object} object - Objet à suivre (ex: le joueur).
*/
followObject(object) {
if (this.positionX < object.x) {
this.positionX += this.speed;
if (this.movingleft) {
this.enemy.scale.x *= -1;
}
this.movingleft = false;
this.launchAnimation('walking');
} else {
if (!this.movingleft) {
this.enemy.scale.x *= -1;
this.movingleft = true;
}
this.positionX -= this.speed;
this.launchAnimation('walking');
}
this.container.x = this.positionX;
this.container.y = this.positionY;
}
/**
* Inflige des dégâts à l'ennemi.
* @param {number} amount - Quantité de dégâts infligés.
*/
takeDamage(amount) {
this.health -= amount;
Page 45 sur 66
this.updateHealthBar();
this.positionX += this.movingleft ? 5 : -5;
if (this.health <= 0) {
console.log('Enemy died');
this.launchAnimation('dying');
setTimeout(() => this.destroy(), 2000);
const damageSound = document.getElementById('dead_enemy_sound');
damageSound.play();
damageSound.volume = 12.0;
}
}
/**
* Détruit l'ennemi et supprime son sprite.
*/
destroy() {
this.container.destroy();
}
}
import { Enemy } from './enemy.js';
import { loadFrames } from './utils/loadFrames.js';
const ANIMATION_PATHS = {
walking:
'src/Assets/Character/Enemy/Zombie1/Walking/0_Zombie_Villager_Walking_',
dying: 'src/Assets/Character/Enemy/Zombie1/Dying/0_Zombie_Villager_Dying_',
attacking:
'src/Assets/Character/Enemy/Zombie1/Slashing/0_Zombie_Villager_Slashing_',
idle: 'src/Assets/Character/Enemy/Zombie1/Idle/0_Zombie_Villager_Idle_',
};
/**
* @fileoverview Ce fichier définit la classe EnemyBasic, un ennemi de base du
jeu.
* Il gère le chargement des animations, les mouvements, les attaques avec le
joueur et l'environnement.
* @author Ricardo Marques Pinto
* @date 31.01.2025
*/
export class EnemyBasic extends Enemy {
/**
* Crée une instance d'EnemyBasic.
* @param {number} x - Position initiale en X.
* @param {number} y - Position initiale en Y.
*/
Page 46 sur 66
constructor(x, y) {
super(x, y, 1.5); // Vitesse de 1.5
this.loadAnimations();
}
/**
* Charge les animations de l'ennemi.
* @async
* @returns {Promise<void>} Une promesse qui se résout après le chargement
des animations.
*/
async loadAnimations() {
try {
// Charge toutes les animations en parallèle
const [walking, dying, attacking, idle] = await Promise.all([
loadFrames(ANIMATION_PATHS.walking),
loadFrames(ANIMATION_PATHS.dying),
loadFrames(ANIMATION_PATHS.attacking),
loadFrames(ANIMATION_PATHS.idle),
]);
this.animations = { walking, dying, attacking, idle };
this.chargeEnemy(this.animations.idle);
} catch (error) {
console.error('Erreur lors du chargement des animations :', error);
}
}
/**
* Met à jour l'ennemi.
* @param {number} delta - Temps écoulé depuis la dernière mise à jour.
* @param {Array<number>} bounds - Contour du terrain.
* @param {Object} player - Référence au joueur.
*/
update(delta, bounds, player) {
super.update(delta, bounds, player);
}
}
Page 47 sur 66
6.4 Enemy basic
import { Enemy } from './enemy.js';
import { loadFrames } from './utils/loadFrames.js';
const ANIMATION_PATHS = {
walking:
'src/Assets/Character/Enemy/Zombie1/Walking/0_Zombie_Villager_Walking_',
dying: 'src/Assets/Character/Enemy/Zombie1/Dying/0_Zombie_Villager_Dying_',
attacking:
'src/Assets/Character/Enemy/Zombie1/Slashing/0_Zombie_Villager_Slashing_',
idle: 'src/Assets/Character/Enemy/Zombie1/Idle/0_Zombie_Villager_Idle_',
};
/**
* @fileoverview Ce fichier définit la classe EnemyBasic, un ennemi de base du
jeu.
* Il gère le chargement des animations, les mouvements, les attaques avec le
joueur et l'environnement.
* @author Ricardo Marques Pinto
* @date 31.01.2025
*/
export class EnemyBasic extends Enemy {
/**
* Crée une instance d'EnemyBasic.
* @param {number} x - Position initiale en X.
* @param {number} y - Position initiale en Y.
*/
constructor(x, y) {
super(x, y, 1.5); // Vitesse de 1.5
this.loadAnimations();
}
/**
* Charge les animations de l'ennemi.
* @async
* @returns {Promise<void>} Une promesse qui se résout après le chargement
des animations.
*/
async loadAnimations() {
try {
// Charge toutes les animations en parallèle
const [walking, dying, attacking, idle] = await Promise.all([
loadFrames(ANIMATION_PATHS.walking),
loadFrames(ANIMATION_PATHS.dying),
loadFrames(ANIMATION_PATHS.attacking),
loadFrames(ANIMATION_PATHS.idle),
]);
Page 48 sur 66
this.animations = { walking, dying, attacking, idle };
this.chargeEnemy(this.animations.idle);
} catch (error) {
console.error('Erreur lors du chargement des animations :', error);
}
}
/**
* Met à jour l'ennemi.
* @param {number} delta - Temps écoulé depuis la dernière mise à jour.
* @param {Array<number>} bounds - Contour du terrain.
* @param {Object} player - Référence au joueur.
*/
update(delta, bounds, player) {
super.update(delta, bounds, player);
}
}
6.5 EnemyFast
import { Enemy } from './enemy.js';
import { loadFrames } from './utils/loadFrames.js';
const ANIMATION_PATHS = {
walking:
'src/Assets/Character/Enemy/Zombie2/Walking/0_Zombie_Villager_Walking_',
dying: 'src/Assets/Character/Enemy/Zombie2/Dying/0_Zombie_Villager_Dying_',
attacking:
'src/Assets/Character/Enemy/Zombie2/Slashing/0_Zombie_Villager_Slashing_',
idle: 'src/Assets/Character/Enemy/Zombie2/Idle/0_Zombie_Villager_Idle_',
};
/**
* @fileoverview Ce fichier définit la classe EnemyFast, un ennemi de base du
jeu.
* Il gère le chargement des animations, les mouvements, les attaques avec le
joueur et l'environnement.
* @author Ricardo Marques Pinto
* @date 31.01.2025
*/
export class EnemyFast extends Enemy {
/**
* Crée une instance d'EnemyFast.
Page 49 sur 66
* @param {number} x - Position initiale en X.
* @param {number} y - Position initiale en Y.
*/
constructor(x, y) {
super(x, y, 2, 50); // Vitesse de 2, santé de 50
this.loadAnimations();
}
/**
* Charge les animations de l'ennemi.
* @async
* @returns {Promise<void>} Une promesse qui se résout après le chargement
des animations.
*/
async loadAnimations() {
try {
const [walking, dying, attacking, idle] = await Promise.all([
loadFrames(ANIMATION_PATHS.walking),
loadFrames(ANIMATION_PATHS.dying),
loadFrames(ANIMATION_PATHS.attacking),
loadFrames(ANIMATION_PATHS.idle),
]);
this.animations = { walking, dying, attacking, idle };
this.chargeEnemy(this.animations.idle);
} catch (error) {
console.error('Erreur lors du chargement des animations :', error);
}
}
/**
* Met à jour l'ennemi.
* @param {number} delta - Temps écoulé depuis la dernière mise à jour.
* @param {Array<number>} bounds - Contour du terrain.
* @param {Object} player - Référence au joueur.
*/
update(delta, bounds, player) {
super.update(delta, bounds, player);
}
}
Page 50 sur 66
6.6 EnemyTank
import { Enemy } from './enemy.js';
import { loadFrames } from './utils/loadFrames.js';
const ANIMATION_PATHS = {
walking:
'src/Assets/Character/Enemy/Zombie3/Walking/0_Zombie_Villager_Walking_',
dying: 'src/Assets/Character/Enemy/Zombie3/Dying/0_Zombie_Villager_Dying_',
attacking:
'src/Assets/Character/Enemy/Zombie3/Slashing/0_Zombie_Villager_Slashing_',
idle: 'src/Assets/Character/Enemy/Zombie3/Idle/0_Zombie_Villager_Idle_',
};
/**
* @fileoverview Ce fichier définit la classe EnemyTank, un ennemi de base du
jeu.
* Il gère le chargement des animations, les mouvements, les attaques avec le
joueur et l'environnement.
* @author Ricardo Marques Pinto
* @date 31.01.2025
*/
export class EnemyTank extends Enemy {
/**
* Crée une instance d'EnemyTank.
* @param {number} x - Position initiale en X.
* @param {number} y - Position initiale en Y.
*/
constructor(x, y) {
super(x, y, 1, 200); // Vitesse de 1, santé de 200
this.loadAnimations();
}
/**
* Charge les animations de l'ennemi.
* @async
* @returns {Promise<void>} Une promesse qui se résout après le chargement
des animations.
*/
async loadAnimations() {
try {
// Charge toutes les animations en parallèle
const [walking, dying, attacking, idle] = await Promise.all([
loadFrames(ANIMATION_PATHS.walking),
loadFrames(ANIMATION_PATHS.dying),
loadFrames(ANIMATION_PATHS.attacking),
loadFrames(ANIMATION_PATHS.idle),
]);
Page 51 sur 66
this.animations = { walking, dying, attacking, idle };
this.chargeEnemy(this.animations.idle);
} catch (error) {
console.error('Erreur lors du chargement des animations :', error);
}
}
/**
* Met à jour l'ennemi.
* @param {number} delta - Temps écoulé depuis la dernière mise à jour.
* @param {Array<number>} bounds - Contour du terrain.
* @param {Object} player - Référence au joueur.
*/
update(delta, bounds, player) {
super.update(delta, bounds, player);
}
}
6.7 Player
import * as PIXI from 'pixi.js';
import { getGroundYAtX } from './utils/getGroundYAtX.js';
import { App } from './app.js';
/**
* @fileoverview Ce fichier définit la classe Player pour le jeu.
* Il gère les animations, le mouvement, les sauts, les attaques,
* la gestion de la vie et les collisions avec les ennemis.
* Le joueur peut se déplacer, sauter, attaquer et subir des dégâts.
* @author Arthur Jaquier
* @date 31.01.2025
*/
export class Player {
constructor() {
this.container = new PIXI.Container(); // Conteneur pour gérer le joueur
this.container.interactive = true;
this.speed = 5;
this.jumpSpeed = 10;
this.gravity = 0.5;
this.isJumping = false;
this.isFalling = false;
this.velocityY = 0;
this.groundY = 0;
Page 52 sur 66
this.keys = {}; // Stocke l'état des touches
this.animations = {}; // Contient les différentes animations du joueur
this.currentState = 'idle'; // État par défaut du joueur (inactif)
this.movingLeft = false;
this.movingRight = false;
this.health = 300;
this.maxHealth = 300;
this.character = null;
this.setUpControls();
(async () => {
await this.chargePlayer();
})();
}
// Chargement des animations
async chargePlayer() {
this.animations.idle = await this.loadFrame(
'src/Assets/Character/Hero/PNG/PNG Sequences/Idle/0_Fallen_An-
gels_Idle_',
18
);
this.animations.walking = await this.loadFrame(
'src/Assets/Character/Hero/PNG/PNG Sequences/Walking/0_Fallen_An-
gels_Walking_',
24
);
this.animations.running = await this.loadFrame(
'src/Assets/Character/Hero/PNG/PNG Sequences/Running/0_Fallen_An-
gels_Running_',
12
);
this.animations.jumping = await this.loadFrame(
'src/Assets/Character/Hero/PNG/PNG Sequences/Jump Start/0_Fallen_An-
gels_Jump Start_',
6
);
this.animations.fallingDown = await this.loadFrame(
'src/Assets/Character/Hero/PNG/PNG Sequences/Falling Down/0_Fallen_An-
gels_Falling Down_',
6
);
this.animations.attackingIdle = await this.loadFrame(
'src/Assets/Character/Hero/PNG/PNG Sequences/Slashing/0_Fallen_An-
gels_Slashing_',
12
);
this.animations.attackingRunning = await this.loadFrame(
'src/Assets/Character/Hero/PNG/PNG Sequences/Run Slashing/0_Fallen_An-
gels_Run Slashing_',
Page 53 sur 66
12
);
this.animations.attackingInTheAir = await this.loadFrame(
'src/Assets/Character/Hero/PNG/PNG Sequences/Slashing in The Air/0_Fal-
len_Angels_Slashing in The Air_',
12
);
// Charge le son pour l'attaque
let attackSound = new Audio('src/Sounds/SWSH_Whoosh 4 (ID 1796)_LS.mp3');
// Event listener pour détecter l'appui sur la barre d'espace
document.addEventListener('keydown', (event) => {
if (event.code === 'Space') {
attackSound.currentTime = 0; // Revenir au début du son
attackSound.play();
}
});
this.character = new PIXI.AnimatedSprite(this.animations.idle);
this.character.width = 150;
this.character.height = 150;
this.character.animationSpeed = 0.2;
this.character.play();
this.character.anchor.set(0.5, 0.5);
this.character.x = window.innerWidth / 2;
this.character.y = this.groundY;
// Initialisation de la barre de vie
this.healthBar = new PIXI.Graphics();
this.healthBar.position.x = this.character.x;
this.healthBar.position.y = this.character.y - 100;
this.container.addChild(this.character);
this.container.addChild(this.healthBar);
this.updateHealthBar();
this.container.addChild(this.character);
}
updateHealthBar() {
const barWidth = 250;
const barHeight = 10;
const healthPercentage = Math.max(0, this.health / this.maxHealth);
// Efface l'ancienne barre et redessine la nouvelle
this.healthBar.clear();
this.healthBar.position.set(barWidth + 250, 30);
// Fond de la barre de vie
Page 54 sur 66
this.healthBar.rect(-barWidth / 2, 0, barWidth, barHeight).fill(0x333333);
// Barre de santé (rouge ou vert selon le pourcentage)
const fillColor = healthPercentage > 0.5 ? 0x00ff00 : 0xff0000;
this.healthBar
.rect(-barWidth / 2, 0, barWidth * healthPercentage, barHeight) // Défi-
nir la taille en fonction du pourcentage
.fill(fillColor); // Appliquer le remplissage
}
// Charge les images d'une animation
async loadFrame(basePath, frameCount) {
const frames = [];
for (let i = 1; i <= frameCount; i++) {
const frame = `${basePath}${i}.png`;
try {
const texture = await PIXI.Assets.load(frame);
frames.push(texture);
} catch (error) {}
}
return frames;
}
setAnimationSpeed(speed) {
if (this.character) {
this.character.animationSpeed = speed;
}
}
//Gestion des touches
setUpControls() {
window.addEventListener('keydown', (event) => {
this.keys[event.key] = true;
if ((event.key === 'ArrowUp' || event.key === 'w') && !this.isJumping) {
this.isJumping = true;
this.velocityY = -this.jumpSpeed;
const jumpSound = document.getElementById('jumpSound');
jumpSound.currentTime = 0;
jumpSound.volume = 0.3;
jumpSound.play();
if (!this.isAttacking) {
this.setAnimation('jumping');
this.setAnimationSpeed(0.2); // Vitesse par défaut pour le saut
}
}
Page 55 sur 66
// Gestion de l'attaque
if (event.key === ' ' && !this.isAttacking) {
this.isAttacking = true;
this.setAnimationSpeed(0.3);
if (this.isJumping) {
this.setAnimation('attackingInTheAir');
} else if (this.movingLeft || this.movingRight) {
this.setAnimation('attackingRunning');
} else {
this.setAnimation('attackingIdle');
}
// Temporisation pour désactiver l'attaque
setTimeout(() => {
this.isAttacking = false;
this.setAnimationSpeed(0.2); // Réinitialisez à la vitesse normale
if (this .isJumping) {
this.setAnimation('jumping');
} else if (this.movingLeft || this.movingRight) {
this.setAnimation('running');
} else {
this.setAnimation('idle');
}
}, 500); // Durée de l'attaque
}
});
window.addEventListener('keyup', (event) => {
this.keys[event.key] = false;
});
}
setAnimation(state) {
if (this.currentState !== state) {
this.currentState = state;
this.character.textures = this.animations[state];
this.character.gotoAndPlay(0); // Redémarre l'animation
}
}
checkCollisionsWithEnemies(enemies) {
if (!this.character || this.health <= 0) return;
const playerBounds = this.character.getBounds();
const isAttacking = this.isAttacking; // État d'attaque du joueur
Page 56 sur 66
enemies.forEach((enemy) => {
// Vérifier que enemy existe et n'est pas mort
if (!enemy || enemy.dead) return;
// Vérifier que enemy.enemy existe avant d'appeler getBounds
if (!enemy.enemy) return;
try {
const enemyBounds = enemy.enemy.getBounds();
// Détection de collision
if (this.checkOverlap(playerBounds, enemyBounds)) {
if (isAttacking) {
enemy.takeDamage(2);
}
}
} catch (error) {
console.error('Erreur lors de la vérification des collisions :', er-
ror);
console.log('Enemy state:', enemy);
}
});
}
// Vérification de la collision entre les bords du joueur et de l'ennemi
checkOverlap(bounds1, bounds2) {
return (
bounds1.x < bounds2.x + bounds2.width &&
bounds1.x + bounds1.width > bounds2.x &&
bounds1.y < bounds2.y + bounds2.height &&
bounds1.y + bounds1.height > bounds2.y
);
}
makeInvulnerable() {
this.isInvulnerable = true;
const blinkInterval = setInterval(() => {
this.character.alpha = this.character.alpha === 1 ? 0.5 : 1;
}, 100);
// Fin de l'invulnérabilité après 1.5 secondes
setTimeout(() => {
this.isInvulnerable = false;
clearInterval(blinkInterval);
this.character.alpha = 1;
}, 1500);
}
applyKnockback(direction) {
Page 57 sur 66
const knockbackForce = 2;
const knockbackY = -2; // Petit saut lors du knockback
this.character.x += direction * knockbackForce;
if (this.isGrounded) {
this.velocityY = knockbackY;
this.isJumping = true;
}
}
takeDamage(amount) {
this.health -= amount;
console.log(
`Le joueur prend ${amount} de dégâts ! Santé restante : ${this.health}`
);
this.updateHealthBar();
// Jouer le son des dégâts
let damageSound = document.getElementById('damage-sound');
damageSound.currentTime = 0;
damageSound.volume = 0.5;
damageSound.play();
if (this.health <= 0) {
console.log('Le joueur est mort !');
App.app.destroy();
window.location.reload();
}
}
// Met à jour l'état du joueur à chaque frame : gestion des mouvements, du
saut et des animations.
update(backgroundGround) {
if (this.character) {
const screenWidth = window.innerWidth;
// Déplacement horizontal
if (this.keys['ArrowLeft'] || this.keys['a']) {
if (this.character.x - this.character.width / 2 > 0) {
this.character.x -= this.speed;
} else {
this.character.x = this.character.width / 2;
}
if (this.character.scale.x > 0) {
this.character.scale.x *= -1; // Inverser l'orientation
}
// Gestion des animations : mouvement ou attaque
this.movingLeft = true;
this.movingRight = false;
if (this.isAttacking) {
Page 58 sur 66
this.setAnimation('attackingRunning');
} else if (!this.isJumping) {
this.setAnimation('running');
}
} else if (this.keys['ArrowRight'] || this.keys['d']) {
if (this.character.x + this.character.width / 2 < screenWidth) {
this.character.x += this.speed;
} else {
this.character.x = screenWidth - this.character.width / 2;
}
if (this.character.scale.x < 0) {
this.character.scale.x *= -1; // Inverser l'orientation
}
this.movingRight = true;
this.movingLeft = false;
if (this.isAttacking) {
this.setAnimation('attackingRunning');
} else if (!this.isJumping) {
this.setAnimation('running');
}
} else {
// Pas de mouvement horizontal
this.movingLeft = false;
this.movingRight = false;
if (
!this.isJumping &&
!this.isAttacking &&
this.currentState !== 'idle'
) {
this.setAnimation('idle');
}
if (this.isAttacking) {
this.setAnimation('attackingRunning');
} else if (!this.isJumping) {
this.setAnimation('running');
}
}
// Gestion du saut
if (this.isJumping) {
this.character.y += this.velocityY; // Appliquer la gravité
this.velocityY += this.gravity;
if (this.velocityY > 0 && !this.isFalling) {
this.isFalling = true;
if (!this.isAttacking) this.setAnimation('fallingDown');
Page 59 sur 66
}
if (this.character.y >= this.groundY) {
this.character.y = this.groundY;
this.isJumping = false;
this.isFalling = false;
if (!this.isAttacking) {
this.setAnimation('idle');
}
}
this.updateHealthBar();
} else {
this.groundY =
getGroundYAtX(backgroundGround, this.character.x) -
this.character.height +
70;
this.character.y = this.groundY;
}
this.updateHealthBar();
}
}
}
6.8 Score
import * as PIXI from "pixi.js";
/**
* @fileoverview Système de gestion du score et du temps pour le jeu.
* Ce module gère le score du joueur en fonction du temps écoulé et du nombre
d'ennemis éliminés.
* Il met également à jour l'affichage du score et du temps à l'écran.
* @author Ricardo Marques Pinto
* @date 31.01.2025
*/
export class ScoreSystem {
constructor() {
this.container = new PIXI.Container();
this.container.interactive = true;
this.startTime = Date.now();
this.enemiesKilled = 0;
this.score = 0;
this.scoreText = new PIXI.Text({
Page 60 sur 66
text: "Score: 0",
style: {
fontFamily: "Arial",
fontSize: 24,
fill: 0xffffff,
align: "center",
},
});
this.timerText = new PIXI.Text({
text: "Time: 0",
style: {
fontFamily: "Arial",
fontSize: 24,
fill: 0xffffff,
align: "center",
},
});
this.scoreText.position.set(10, 10);
this.timerText.position.set(10, 40);
this.container.addChild(this.scoreText, this.timerText);
}
update() {
const currentTime = Date.now();
const elapsedTime = Math.floor((currentTime - this.startTime) / 1000);
this.timerText.text = `Time: ${elapsedTime}`;
this.score = this.calculateScore(elapsedTime, this.enemiesKilled);
this.scoreText.text = `Score: ${this.score}`;
}
calculateScore(time, kills) {
return kills * 100 + time * 10;
}
enemyKilled() {
this.enemiesKilled += 1;
}
}
Page 61 sur 66
6.9 loadFrames
import * as PIXI from "pixi.js";
/**
* @fileoverview Ce système permet de charger une séquence d'images pour créer
une animation.
* @param {string} basePath - Le chemin de base des images à charger.
* @returns {Promise<PIXI.Texture[]>} - Un tableau de textures chargées.
* @author Ricardo Marques Pinto
* @date 31.01.2025
*/
export async function loadFrames(basePath) {
const frames = [];
let i = 0;
while (true) {
// Formater le numéro avec trois chiffres (001, 002, 003, ...)
const frameNumber = String(i).padStart(3, "0");
const frame = `${basePath}${frameNumber}.png`;
try {
const texture = await PIXI.Assets.load(frame);
frames.push(texture)
i++;
} catch (error) {
console.warn(`No more frames found at ${frame}. Stopping.`);
break; // Arrêter si une frame n'est pas trouvée
}
}
return frames;
}
Page 62 sur 66
6.10 getGroundPhysics
/**
* @fileoverview Ce module permet de récupérer les données physiques d'un
sprite.
* Il extrait les contours du sprite pour déterminer la forme de son sol.
* @param {PIXI.Sprite} sprite - Le sprite à analyser.
* @returns {Object[]} - Un tableau d'objets contenant les coordonnées des
points du contour.
* @author Ricardo Marques Pinto
* @date 31.01.2025
*/
export function getGroundPhysic(sprite) {
const canvas = document.createElement("canvas");
canvas.width = sprite.texture.width;
canvas.height = sprite.texture.height;
const ctx = canvas.getContext("2d");
// Dessiner l'image sur un canvas temporaire
ctx.drawImage(sprite.texture.source.resource, 0, 0);
const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height).data;
const contour = [];
for (let x = 0; x < canvas.width; x++) {
for (let y = 0; y < canvas.height; y++) {
const alpha = imageData[(y * canvas.width + x) * 4 + 3]; // Canal alpha
if (alpha > 0) {
const height = canvas.height - window.innerHeight - 50; // Hauteur re-
lative
// Trouver le premier pixel opaque
contour.push({ x: x, y: y - height });
break;
}
}
}
return contour;
}
Page 63 sur 66
6.11 getGroundYAtX
/**
* @fileoverview Ce module permet de récupérer la hauteur du sol à une posi-
tion x donnée.
* Il prend en compte les contours du sprite pour déterminer la hauteur du
sol.
* @param {Object[]} contour - Un tableau d'objets contenant les coordonnées
des points du contour.
* @param {number} x - La position x à
* @returns {number} - La hauteur du sol à la position x donnée.
* @author Ricardo Marques Pinto
* @date 31.01.2025
*/
export function getGroundYAtX(contour, x) {
const roundedX = Math.round(x);
// Chercher des points autour de x si le point exact n'est pas trouvé
const point = contour.find((p) => p.x === roundedX);
if (point) {
return point.y;
}
// Si pas de point exact, trouver les points les plus proches
const closestPoints = contour
.filter((p) => Math.abs(p.x - roundedX) <= 1)
.sort((a, b) => Math.abs(a.x - roundedX) - Math.abs(b.x - roundedX));
if (closestPoints.length > 0) {
return closestPoints[0].y;
}
return null;
}
Page 64 sur 66
6.12 Package.json
{
"name": "hell-life",
"version": "1.0.0",
"description": "",
"main": "index.js",
"scripts": {
"dev": "vite",
"build": "vite build",
"preview": "vite preview"
},
"keywords": [],
"author": "",
"license": "ISC",
"dependencies": {
"pixi.js": "^8.6.3",
"vite": "^6.0.3"
}
}
Page 65 sur 66
6.13 ReadME
6.14 Lien GitHub
https://github.com/icapinto90/hell-life
Page 66 sur 66
7 Conclusion
Ce projet de développement d’un jeu 2D, Hell Life, nous a offert une opportunité enrichissante
d’explorer le monde du développement web interactif grâce à PixiJS. Bien que le résultat final
réponde aux attentes initiales, ce travail a surtout été marqué par des apprentissages
techniques et méthodologiques précieux.
Réussites et points forts :
• Découverte de PixiJS : Ce moteur graphique s’est révélé extrêmement performant
pour l’affichage d’éléments visuels complexes (animations, sprites, gestion des
textures) et a facilité la création d’un univers cohérent et dynamique.
• Mise en pratique de Scrum : L’utilisation de la méthodologie Agile, via l’outil Taiga,
nous a permis de structurer notre travail en sprints, d’adapter nos priorités face aux
imprévus, et d’améliorer notre coordination d’équipe. Les rétrospectives régulières ont
été cruciales pour optimiser notre productivité.
Défis et limites :
• Limitations de PixiJS pour la physique : La gestion manuelle des collisions et des
interactions physiques (gravité, déplacements) a entraîné des complexités imprévues.
Contrairement à des moteurs spécialisés (ex. Phaser, Matter.js), PixiJS ne propose pas
de solutions natives pour ces aspects, ce qui a allongé le temps de développement.
• Optimisation des ressources : Les contraintes de temps et la courbe d’apprentissage
ont parfois limité la finesse des mécaniques de jeu (ex. variété des attaques,
intelligence artificielle des ennemis).
Perspectives d’amélioration :
• Intégration d’un moteur physique : Pour un projet futur, l’ajout d’une bibliothèque
comme Matter.js permettrait de simplifier la gestion des collisions et des mouvements
réalistes.
• Enrichissement du contenu : Ajouter des niveaux thématiques, des boss finaux, ou
des compétences spéciales augmenterait la profondeur stratégique.
En conclusion, ce projet a renforcé nos compétences en développement web et en gestion de
projet Agile. Si PixiJS reste un outil idéal pour des prototypes visuels, nous retenons
l’importance de bien évaluer les outils techniques en amont, surtout pour des jeux nécessitant
une physique avancée. Cette expérience nous motive à explorer davantage le domaine du
game design, en combinant créativité et rigueur technique.