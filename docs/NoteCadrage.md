# Note de cadrage – Projet Sentiers
*Projet : Sentiers | Date : décembre 2026 | Rédacteur : LARJ Corp. | Version : 1.0*

## Contexte et commanditaire
**Commanditaire :** l’association de randonnée « Sentiers » (la cliente). L’association souhaite moderniser son image en ligne, attirer de nouveaux randonneurs et fidéliser ses adhérents. Son site actuel est ancien, peu adapté aux mobiles, et n’est plus accessible. Les informations sur les sorties sont dispersées et les inscriptions se font par téléphone. Le budget n’est pas encore fixé (à valider avec le trésorier). Le logo est conservé et une proposition de charte graphique est attendue.

## Objectifs du projet
- Faciliter la recherche de randonnées : un visiteur trouve un sentier adapté à son niveau en moins de 3 clics depuis l’accueil (filtres par difficulté, durée, secteur, plus recherche par nom).
- Permettre l’inscription en ligne aux sorties : 100 % des sorties de la V1 inscriptibles en ligne, formulaire en moins de 2 minutes, avec respect du quota de 12 participants par sortie.
- Offrir un site administrable, accessible et léger : actualités modifiables sans développeur, contraste et lisibilité conformes à WCAG AA, page d’accueil sous 300 kB.

## Utilisateurs cibles
- Jean Bob 68ans, à la retraite. Il souhaite découvrir l’île er s’inscrire à des sorties. Il a des problèmes aux genoux et un peu réticent à s’inscrire en ligne
- Pierre 35ans, autoentrepreneur. Il souhaite trouver un groupe pour le motiver afin de préparer le grand raid. Il a peu de temps et refuse de s’inscrire quand on lui demande trop d’informations.
- Marjorie 50ans secrétaire. Elle souhaite bouger car ses conditions de travail font qu’elle reste assise toute la journée. Elle a des problèmes de vue et travaille souvent le samedi.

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
- Délais : première présentation avant Noël ; remontées client toutes les 2 semaines, avec une série de tests à chaque fois.
- Technique : site et application web adaptés aux ordinateurs et aux mobiles, technologies choisies selon le besoin et justifiées par une fiche de décision technique.
- Accessibilité : priorité forte (adhérents âgés) : grandes cartes, grandes polices, couleurs bien distinctes, texte peu dense, parcours court.
- RGPD : données personnelles collectées (nom, prénom, âge) et condition physique, potentiellement sensible : collecte minimale, consentement clair, durée de conservation définie, accès limité aux responsables.
- Ecoconception : pages légères, images optimisées, pas de ressources inutiles (repères : reunion.fr 1,2 kB, Alberttrekking 301 kB, Randopitons 18,4 kB à l’accueil).


## Risques et parades
| Risque | Parade |
| - | - |
| Budget non fixé | Relancer le trésorier via l’intermédiaire de la cliente |
| Ancien site inaccessible, contenus à retrouver | Récupérer les informations dans les archives de l’association |
| Nombre de rédacteurs d'actualité inconnu | Prévoir au moins deux rôles (administrateur, rédacteur), à confirmer avec la cliente |
| Retard du projet | Suivre le planning, livrer d’abord le Must, reporter les Could |
| Bugs et problèmes d’affichage | Faire des tests réguliers sur plusieurs écrans |
| Perte de données | Sauvegardes régulières |
| Les onnées personnelles recueillies | Collecte minimale, hébergement et accès contrôlés |

## Organisation de l’équipe et planning des jalons
**Equipe :**
| Lot | Responsable | Relecteurs |
| - | - | - |
| A | Angelo | Romain, Lucas, Jeremy |
| B | Lucas | Romain, Angelo, Jeremy |
| C | Romain | Lucas, Angelo, Jeremy |
| D | Jeremy | Romain, Lucas, Angelo |

Les points d'avancements se feront toutes les 2 semaines

**Nos règles :**
- Horaires du Daily : 9h00
- Canal de discussion : WhatsApp
- Délai de relecture d'une pull request : Maximum 1 semaine

**Planning des jalons :**
| Jalon | Date estimée |
| - | - |
| J1 - Cadrage | 30/11 > 9/12 |
| J2 - Revue de design | 10/12 > 21/12 |
| Point d'avancement |  22/12 > 06/01 **Première présentation avant Noël** |
| J3 - Site statique V0.1 | 06/01 > 18/01 |
| J4 - Mise en ligne | 19/01 > 01/02 |
| J5 - V0.2 interactive | 02/02 > 08/02 |
| J6 - V0.3 données | 09/02 > 16/02 |
| J7 - V0.4 application | 17/02 > 28/02 |
| J8 - Recette | 01/03 |

## Charges estimées
**Backlog priorisé :**
| N° priorité | Fonctionalité | Catégorie | Score backlog |
| - | - | - | - 
| 1 | Consulter la liste des sentiers avec photo, difficulté, durée, dénivelé, secteur | Must | 2pts |
| 2 | Voir la fiche détaillée : description, étapes, équipement, accès, galerie | Must | 2pts |
| 3 | S'inscrire à une sortie par un formulaire contrôlé | Must | 3pts |
| 4 | Lire les actualités et l'agenda (site vitrine) | Must | 3pts |
| 5 | Contacter l'association, adhérer | Must | 20pts |
| 6 | Rechercher un sentier par nom | Must | 5pts |
| 7 | Filtrer par difficulté, durée, secteur, et trier | Must | 2pts |
| 8 | Savoir si le sentier est ouvert, fermé ou déconseillé | Should | 2pts |
| 9 | Voir le point de départ sur une carte | Should | 2pts |
| 10 | Voir la météo du jour au point de départ | Should | 2pts |
| 11 | Enregistrer ses sentiers favoris sur son appareil | Should | 20pts |
| 12 | Consulter le site hors connexion pour une fiche déjà ouverte | Could | 20pts |

**Total score backlog :** 63 points