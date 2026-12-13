# Combine Administrator Simulator — Bible du jeu de gestion

Révision de conception du 13 décembre 2026. Dépôt : `darknigthmare/combine-administrator-simulator`. Cette bible couvre le mandat d'administrateur d'une City occupée et complète les documents existants du mode de combat.

## 1. Intention et provenance

Le joueur dirige une cité sous occupation du Combine : sa survie politique dépend des exigences de la Citadelle, de l'état de sa population, de sa production et des crises qui traversent les secteurs. Une décision doit laisser une trace dans la ville et dans le dossier du mandat.

Les échanges des 8 et 9 juillet 2026 demandent une carte stratégique connectée, la propagation des crises, des événements, des rapports administratifs falsifiables, Nova Prospekt comme lieu distinct, BreenCast, des fins et une interface moins dense. Ils imposent une progression cohérente : Xen, Nova Prospekt et les ressources majeures du Combine se débloquent par les autorisations du jeu. La création et la réinitialisation d'une campagne restent hors de l'interface de session.

Le [README](../README.md) décrit le périmètre actuel. Cette synthèse reprend ses fonctionnalités annoncées et classe les ambitions historiques comme objectifs de conception ; elle ne constitue pas un nouveau test intégral du jeu.

## 2. Promesse et piliers

**Administrer une occupation dont chaque gain immédiat peut préparer la crise suivante.** La tension vient des arbitrages, de la circulation des informations et de la capacité à tenir un mandat jusqu'à son verdict.

- **Territoire vivant :** secteurs, routes, résistance et risques Xen doivent former une ville compréhensible.
- **Pouvoir limité :** un quota quotidien d'ordres, les ressources et les autorisations empêchent de tout résoudre immédiatement.
- **Progression institutionnelle :** les outils avancés répondent au mandat et à la chronologie.
- **Conséquences durables :** événements, rapports et choix nourrissent la chronique finale.
- **Lecture claire :** le centre de commandement montre les urgences avant les détails.

Le jeu reste un fangame de gestion non officiel de l'univers Half-Life. Les paramètres économiques et les scénarios sont des adaptations de simulation, pas des faits canoniques supplémentaires.

## 3. Déroulement d'une campagne

La préparation réunit portrait, doctrine, scénario, chronologie, profil et difficulté. Le prologue explique le mandat, puis le tutoriel jouable introduit la première journée. Le README annonce sept campagnes, six doctrines et six profils de difficulté, avec des campagnes de dix-huit à cinquante jours. Ces volumes sont des données de documentation, à réviser avec le catalogue réel lors d'un changement.

Une journée suit une boucle lisible : consulter directives et alertes ; examiner la carte et les ressources ; affecter les ordres ; prendre les décisions événementielles ; contrôler les conséquences ; terminer la journée. Le bilan explique ce qui vient des décisions, de l'entretien, des crises et des événements.

La fin de mandat produit une chronique et un verdict. Les douze verdicts annoncés par le README doivent être liés à des trajectoires distinctes, compréhensibles rétrospectivement, sans se limiter à un score opaque.

## 4. Systèmes de gestion

| Domaine | Choix du joueur | Conséquence attendue dans la conception |
| --- | --- | --- |
| Rations et production | Répartir les moyens limités | Modifier stabilité, rendement et capacité à répondre aux quotas |
| Ordres quotidiens | Choisir les interventions prioritaires | Accepter que certains dossiers attendent le lendemain |
| Sécurité et Lambda | Surveiller, intervenir, suivre les réseaux | Faire évoluer la pression rebelle et la situation des secteurs |
| Xen | Encadrer une menace après autorisation | Introduire risques, recherches et moyens spécialisés |
| Directives Citadelle | Satisfaire, différer ou arbitrer | Influencer conformité et avenir du mandat |
| Réquisitions | Acheter ou obtenir une autorisation | Ouvrir graduellement lieux, unités et capacités |
| Rapports | Lire et, dans l'ambition historique, manipuler l'information | Distinguer état réel, état rapporté et risque de découverte |
| Chronique | Conserver décisions et événements | Rendre la trajectoire de campagne consultable |

La falsification des rapports, la propagation par voisins et les développements détaillés de BreenCast sont des attentes retrouvées dans les échanges. Leur complétude doit être établie par le code et un parcours de jeu, pas déduite de leur présence dans cette bible.

## 5. Territoire, lieux et progression

La carte doit servir à décider : connexions, routes, points sensibles et incidents y ont une fonction. Les extensions historiques citent canaux, égouts, périphérie Xen, Razor Train et Citadelle. Une propagation doit avoir une origine et un chemin lisibles afin que le joueur puisse l'anticiper.

Nova Prospekt mérite un dossier ou écran spécifique lors de son déblocage. Les capacités OTA, Advisor, Razor Train et Synths ne sont pas un catalogue entièrement ouvert au départ : le README confirme leur accès progressif. Chaque verrou doit expliquer sa condition, son coût et son intérêt, sans dévoiler inutilement les conséquences narratives.

Une doctrine change la manière d'exercer le mandat. Une campagne change le contexte et les objectifs. La difficulté règle la pression et les marges d'erreur ; elle ne doit pas rendre les règles invisibles.

## 6. Événements et narration

Les événements illustrés forment des dossiers : situation, acteurs, choix, coût connu et conséquence observée. La sélection des événements tient compte du jour, des autorisations, des secteurs et des décisions antérieures. Les ambitions de grands catalogues restent des objectifs tant que leurs entrées et embranchements ne sont pas inventoriés.

La narration institutionnelle repose sur les directives, messages et rapports. La chronique préserve les décisions importantes, les crises, les déblocages et le verdict. Une fin doit reconnaître la façon dont la ville a été administrée, y compris les compromis et les objectifs abandonnés.

## 7. Interface, art et son

L'accueil contient nouvelle campagne, reprise, sauvegardes, Codex et paramètres. Le centre de commandement en session privilégie date, ordres restants, alertes et situation stratégique. Les dossiers détaillés sont accessibles à la demande ; un panneau ne doit pas afficher simultanément toutes les fonctions du jeu.

La direction artistique reprend les codes industriels et administratifs de l'occupation. Les illustrations doivent identifier secteur, fonction et état. La fidélité visuelle demandée reste à valider élément par élément ; cette bible ne certifie pas les assets existants.

Le README annonce une musique originale adaptative et des effets synthétiques. Les ambiances accompagnent la pression, les alertes et les transitions sans masquer l'information. Les réglages de son, le contraste et les commandes accessibles sont disponibles avant la première campagne.

## 8. Sauvegarde et continuité

La sauvegarde locale doit conserver configuration du mandat, journée, ordres, ressources, autorisations, événements et chronique. L'export et l'import servent à reprendre une campagne identifiable. Une réinitialisation passe par l'espace de préparation et ne se confond pas avec une action quotidienne.

Le tutoriel, la fin de journée, la reprise et le verdict doivent utiliser les mêmes règles de progression que la campagne normale. Les outils de développement ne constituent pas une progression jouée.

## 9. Mode annexe Half-Life Resonance

La [bible Resonance](resonance/BIBLE.md) et la [bible Boss Battle](resonance/BOSS_BATTLE.md) restent les références de combat. Le README distingue le prototype mécanique jouable de quatre rencontres et le catalogue plus large documenté. Le manager et le combat ont leurs propres objectifs et états ; un volume de rencontres écrit ne prouve pas sa disponibilité en jeu.

Le présent document n'écrase ni les movesets, ni la production de sprites, ni les modes et archives de ces bibles. Il rend visible le concept du jeu principal qui n'avait pas de synthèse autonome.

## 10. Priorités et critères d'acceptation

1. Vérifier un mandat complet : création, prologue, tutoriel, plusieurs journées, sauvegarde et verdict cohérent.
2. Vérifier les autorisations : aucun lieu avancé accessible trop tôt ; condition et coût compréhensibles.
3. Raccorder les conséquences territoriales : origine, propagation et réponse visibles sur la carte.
4. Documenter les événements et les rapports : distinguer choix disponibles, développements écrits et fonctionnalités jouables.
5. Préserver la lisibilité : une urgence et sa décision sont accessibles sans parcourir tous les onglets.

Les références de production sont le README, les fichiers de règles et les documents d'étapes présents dans le dépôt. La mise à jour du 13 décembre est documentaire ; aucune nouvelle campagne jouée, certification de fidélité ou validation graphique n'est revendiquée.
