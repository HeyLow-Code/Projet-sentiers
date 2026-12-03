# Lot A
- Lire les actualités et l'agenda (B10)

En tant que randonneur, je veux consulter l'actualité de l'association afin de préparer mes sorties.   

--

Critères d'acceptation :
- Étant donné qu'il cherche une information, quand il consulte la page des actualités, alors les actualités s'affichent.
- Étant donné qu'il clique sur une actualité, quand il consulte la page des actualités, alors le contenu s'affiche.
- Étant donné qu'aucune actialité n'est publiée, quand il consulte la page des actualités, alors un message "Aucune actiualité pour le moment" s'affiche.

--

- Estimation : / points
- Priorité : Must

Maquette liée : /

__  
- Vérifier l'affichage du site sur différents appareils.

En tant que référent qualité, je veux tester l'affichage du site sur ordinateur et téléphone afin de garantir une bonne expérience utilisateur.

- Étant donné que j'ouvre le site sur un téléphone, quand je consulte les pages, alors le contenu s'adapte correctement à la taille de l'écran.
- Étant donné que j'ouvre le site sur un ordinateur, quand je navigue sur le site, alors les éléments s'affichent correctement.

--

- **Estimation :** 2 points
- **Priorité :** Must
 
Maquette de la page d'accueil du site Sentiers.

# Lot B
- Consulter la liste des sentiers avec photo, difficulté, durée, dénivelé, secteur (B1)

En tant que randonneur débutant, je voir tous les sentiers et connaître leur difficulté afin de choisir un parcours adapté à mon niveau.

--

Critères d'acceptation :
- Étant donné qu'il cherche un sentier, quand il consulte la page "sentiers", alors les sentiers s'affichent.
- Étant donné qu'aucun sentier n'est publié, quand la page "sentiers" s'affiche alors un message "Aucun sentier" s'affiche

--

- Estimation : / points
- Priorité : Must

Maquette liée : /

__  
- Filtrer par difficulté, durée, secteur, et trier (B2)
- Rechercher un sentier par nom (B3)

En tant que randonneur, je veux chercher un sentier, afin de choisir un parcours adapté.

--

Critères d'acceptation B2 :
- Étant donné que la liste est longue, quand il choisit "difficile", alors les sentiers difficiles s'affichent.
- Étant donné qu'il ajoute le filtre, quand il le retire, alors tous les sentiers s'affichent.
- Étant donné qu'aucun sentier n'est difficile, quand le filtre est appliqué, alors un message "Aucun sentier trouvé" s'affiche.

Critères d'acceptation B3 :
- Étant donné que la liste est longue, quand il tape le nom du sentier ou de l'endroit, alors les sentiers correspondants s'affichent.
- Étant donné qu'il tape le nom du sentier, quand il le retire, alors tous les sentiers s'affichent.
- Étant donné qu'aucun sentier ne correspond à la recherche, quand il recherche le sentier, alors un message "Aucun sentier trouvé" s'affiche.

--

- Estimation : / points
- Priorité : B2 - Must / B3 - Should

Maquette liée : /

# Lot C

- Voir la fiche détaillée : description, étapes, équipement, accès, galerie (B4)
- Savoir si le sentier est ouvert, fermé ou déconseillé (B7)

En tant que randonneur, je veux consulter les informations sur un sentier, afin de choisir un parcours adapté.
En tant que randonneur, je veux savoir si le sentier est praticable, afin de choisir disponible.

--

Critères d'acceptation :
- Étant donné qu'il cherche un sentier, quand il consulte la page "sentiers", alors les sentiers s'affichent.
- Étant donné qu'il clique sur un sentier, quand il consulte la page des sentiers, alors le contenu s'affiche.
- Étant donné qu'il manque des informations sur le sentier, quand il consulte la page du sentier, alors un message "Aucune information disponible le moment" s'affiche.

--

- Estimation : / points
- Priorité : Must

Maquette liée : /

__  
- Voir le point de départ sur une carte (B5)
- Voir la météo du jour au point de départ (B6)

En tant que randonneur, je veux connaître le point de départ d'un sentier ainsi que sa météo, afin de savoir où commencer et comment m'équiper

--

Critères d'acceptation :
- Étant donné qu'il consulte la page d'un sentier, quand le point de départ est renseigné, alors le site affiche un point sur la carte  
- Étant donné qu'il consulte la carte, quand il clique sur le point, alors les coordonnées s'affichent
- Étant donné qu'il consulte la page d'un sentier, quand les informations de la météo sont disponibles alors le site affiche la météo

--

- Estimation : / points
- Priorité : Must

Maquette liée : /

# Lot D
- Enregistrer ses sentiers favoris sur son appareil (B8)
- Consulter le site hors connexion pour une fiche déjà ouverte (B12)

En tant que randonneur, je veux pouvoir acceder aux sentiers en hors connexion, afin de pouvoir le consulter, même sans connexion.

--

Critères d'acceptation :
- Étant donné qu'il souhaite mettre un sentier en favoris, quand je clique sur ajouter en favoris, alors il apparaît dans sa liste de favoris.
- Étant donné qu'un sentier est ajouté à la liste de favoris, quand le randonneur n'a aucune connexion, alors il peut ouvrir la liste des favoris et consulter le sentier.    
- Étant donné que je regarde mes favoris, quand aucun sentier n'est ajouté, alors un message "Aucun sentier n'est trouve" s'affiche  

--

- Estimation : / points
- Priorité : Could

Maquette liée : /

__  
- S'inscrire à une sortie par un formulaire contrôlé (B9)

En tant que visiteur, je veux remplir un formulaire, afin de m'inscrire à une sortie.

--

Critères d'acceptation :
- Étant donné que la sortie accepte encore des participants, quand le visiteur remplit le formulaire, alors son inscription est enregistrée  
- Étant donné qu'un champ obligatoire n'est pas rempli, quand le visiteur valide le formulaire, alors un message indiquant que le formulaire n'a pas été bien rempli s'affiche.

--

- Estimation : / points
- Priorité : Could

Maquette liée : /

__
- Contacter l'association, adhérer (B11)

En tant que randonneur, je veux contacter l'association afin d'avoir plus d'informations

--

Critères d'acceptation :
- Étant donné que le visiteur est intéressé à s'inscrire dans l'association, quand le visiteur remplit le formulaire, alors son inscription est enregistrée  
- Étant donné qu'un champ obligatoire n'est pas rempli, quand le visiteur valide le formulaire, alors un message indiquant que le formulaire n'a pas été bien rempli s'affiche.

--

- Estimation : / points
- Priorité : Could

Maquette liée : /
