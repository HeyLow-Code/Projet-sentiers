*Projet : Sentiers | Date : 8 Décembre 2026 | Rédacteur : Equipe LARJ Corp*

# Note de cadrage
## Contexte et commanditaire
**Commanditaire :** L’association de randonnée « Sentiers » (la cliente). L’association souhaite moderniser son image en ligne, attirer de nouveaux randonneurs et fidéliser ses adhérents. Son site actuel est ancien, peu adapté aux mobiles, et n’est plus accessible. Les informations sur les sorties sont dispersées et les inscriptions se font par téléphone. Le budget n’est pas encore fixé (à valider avec le trésorier). Le logo est conservé et une proposition de charte graphique est attendue.

## Objectifs du projet
- Faciliter la recherche de randonnées : un visiteur trouve un sentier adapté à son niveau en moins de 3 clics depuis l’accueil (filtres par difficulté, durée, secteur, plus recherche par nom).
- Permettre l’inscription en ligne aux sorties : 100 % des sorties de la V1 inscriptibles en ligne, formulaire en moins de 2 minutes, avec respect du quota de 12 participants par sortie.
- Offrir un site administrable, accessible et léger : actualités modifiables sans développeur, contraste et lisibilité conformes à WCAG AA, page d’accueil sous 300 kB

## Utilisateurs cibles
- **Jean Bob**, 68 ans, à la retraite. Il souhaite découvrir l’île er s’inscrire à des sorties. Il a des problèmes aux genoux et un peu réticent à s’inscrire en ligne
- **Pierre**, 35ans, autoentrepreneur. Il souhaite trouver un groupe pour le motiver afin de préparer le grand raid. Il a peu de temps et refuse de s’inscrire quand on lui demande trop d’informations.
- **Marjorie**, 50ans secrétaire. Elle souhaite bouger car ses conditions de travail font qu’elle reste assise toute la journée. Elle a des problèmes de vue et travaille souvent le samedi. 

## Périmètre
**Inclus :**
- Site vitrine avec CMS (actualités et agenda modifiables par l’association)
- Catalogue de quelques sentiers via un modèle de fiche (template), avec filtres, tri et recherche
- Fiche détaillée : description, étapes, équipement, accès, galerie, état du sentier (ouvert, fermé, déconseillé)
- Carte du point de départ et météo du jour
- Inscription en ligne aux sorties (nom, prénom, âge, condition physique pour proposer une difficulté adaptée)
- Contact et adhésion
- Favoris et consultation hors connexion d’une fiche déjà ouverte
- Charte graphique de l’association, site en français, responsive (ordinateur et mobile)

**Exclu :**
- Refonte du site déjà existant
- Paiement en ligne
- Téléchargement complet des cartes hors ligne
- Mise à jour des actualités

## Contraintes
- **Délais :** première présentation avant Noël ; remontées client toutes les 2 semaines, avec une série de tests à chaque fois.
- **Technique :** site et application web adaptés aux ordinateurs et aux mobiles, technologies choisies selon le besoin et justifiées par une fiche de décision technique.
- **Accessibilité :** priorité forte (adhérents âgés) : grandes cartes, grandes polices, couleurs bien distinctes, texte peu dense, parcours court.
- **RGPD :** données personnelles collectées (nom, prénom, âge) et condition physique, potentiellement sensible : collecte minimale, consentement clair, durée de conservation définie, accès limité aux responsables.
- **Ecoconception :** pages légères, images optimisées, pas de ressources inutiles (repères : reunion.fr 1,2 kB, Alberttrekking 301 kB, Randopitons 18,4 kB à l’accueil).


## Risques et parades
- Le budget n'étant pas fixé, nous allons relancer le trésorier via l'intermédiaire de la cliente.
- Le site n'étant plus accessible, le contenu est donc à produire, à rechercher dans les archives.
- Le nombre de rédacteur n'étant pas défini, dans un prmier temps, il y aura 2 compte (un admin et un rédacteur)
- Il est possible qu'il y ait un retard dans le projet, nous comptons donc suivre le planning défini au mieux, les priorités seront d'abord traités puis les fonctionnalités.
- Pour contrer les éventuels bugs et/ou pertes de données, nous allons procéder à des tests ainsi que des sauvegardes réguliers.
- Les données collectées seront minimales et contrôlées.

## Organisation de l’équipe et planning des jalons
Le projet est divisé en "lots" avec un responsable et le reste de l'équiê en relecteur.
- Le lot A (A) : En-tête, Pied de page et la navigation dont le responsable est Angelo
- Le lot B (B) : Listes des sentiers, filtres et recherche dont le responsable est Lucas
- Le lot C (C) : Fiche sentier, galerie, carte, météo dont le responsable est Romain
- Le lot D (D) : Sorties et inscription, favoris, contact dont le responsable est Jeremy.

**Nos règles d'équipe :**
- Nous faisons des petits points d'équipe sur les tâches à réaliser sont fait à 9h00 tous les jours.  Les points sur l'avancée globale seront faites toutes les semaines.
- Nous nous tenons informés les uns les autres par le biais d'un groupe WhatsApp et par mail avec la cliente.
- Le délai de relecture du travail réalisé est d'une semaine maximum.

**Planning estimé des jalons :**
- Cadrage [J1] : Du 30 Nov.  au 9 Déc.
- Revue de design [J2] : Du 10 Déc. au 21 Déc.
- Premier point : Du 22 Déc. au 6 Jan. Une première présentation prévue le 23 Décembre
- Création du site statique [J3] : Du 6 Jan.  au 18 Jan.
- Mise en ligne [J4] : Du 19 Jan. au 1er Fév.
- Interactivité [J5] : Du 2 Fév. au 8 Fév.
- Données [J6] : Du 9 Fév. au 16 Fév.
- Application [J7] : Du 17 Fév. au 28 Fév. La livraison prévue le 28 Février
- Recette [J8] : Le 1er Mars.

## Charges estimées
1. En premier, la liste des sentiers avec photo, difficulté, durée, dénivelé, secteur pour une difficulté estimée à 2/20 (A/B)
2. Puis la fiche d étaillée : description, étapes, équipement, accès, galerie pour une difficulté estimée à 2/20 (A/C)
3. L'inscription à une sortie via un formulaire contrôlé pour une difficulté estimée à 3/20 (D)
4. Mise en place des actualités et de l'agenda pour une difficulté estimée à 3/20 (A)
5. Mise en place d'une page de contact pour une difficulté estimée à 2/20 (D)
6. Création d'un formulaire d'adhésion (inscription) pour une difficulté estimée à 20/20 (D)
7. Mise en place de la recherche des sentiers par nom pour une difficulté estimée à 5/20 (A/B)
8. Les Filtres par difficulté, durée, secteur, et le tri pour une difficulté estimée à 2/20 (B)
9. Le fait de savoir si le sentier est ouvert ou non pour une difficulté estimée à 2/20 (A/B)
10. Affichage du point de départ sur une carte pour une difficulté estimée à 2/20 (C)
11. Affichage de la météo du jour (et j+3) au point de départ pour une difficulté estimée à 2/20 (C)
12. Enregistrement des sentiers favoris sur son appareil pour une difficulté estimée à 20/20 (A/D)
13. Et pour terminer, la consultation du site hors connexion pour une fiche déjà ouverte pour une difficulté  estimée à 20/20. (D)
**La difficulté estimée du projet est de 83/240.**