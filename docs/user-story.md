# Backlog priorisé
| N° priorité | Fonctionalité | Catégorie |
| - | - | - |
| 1 | Consulter la liste des sentiers avec photo, difficulté, durée, dénivelé, secteur | Must |
| 2 | Voir la fiche détaillée : description, étapes, équipement, accès, galerie | Must |
| 3 | S'inscrire à une sortie par un formulaire contrôlé | Must |
| 4 | Lire les actualités et l'agenda (site vitrine) | Must |
| 5 | Contacter l'association, adhérer | Must |
| 6 | Rechercher un sentier par nom | Must |
| 7 | Filtrer par difficulté, durée, secteur, et trier | Must |
| 8 | Savoir si le sentier est ouvert, fermé ou déconseillé | Should |
| 9 | Voir le point de départ sur une carte | Should |
| 10 | Voir la météo du jour au point de départ | Should |
| 11 | Enregistrer ses sentiers favoris sur son appareil | Should |
| 12 | Consulter le site hors connexion pour une fiche déjà ouverte | Could |

___

# Lot A - Accueil et navigation
### Ticket A1
Consulter les actualités (B10)

**User story :**
En tant que randonneur, je veux consulter les actualités de l'association afin de préparer mes sorties.

**Critères d'acceptation :**
- Étant donné que des actualités sont publiées, quand je consulte la page des actualités, alors les actualités s'affichent.
- Étant donné que je clique sur une actualité, quand je consulte son détail, alors son contenu s'affiche.
- Étant donné qu'aucune actualité n'est publiée, quand je consulte la page, alors le message « Aucune actualité pour le moment » s'affiche.

**Estimation :** 3 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** /

---

### Ticket A2
Consulter l'agenda (B10)

**User story :**

En tant que randonneur, je veux consulter l'agenda de l'association afin de connaître les prochaines sorties.

**Critères d'acceptation :**

- Étant donné que des événements sont programmés, quand je consulte l'agenda, alors les événements s'affichent.
- Étant donné que des événements sont programmés, quand je consulte l'agenda, alors les prochaines sorties s'affichent par ordre chronologique à partir de la date du jour avec leur titre, date, lieu de départ et niveau de difficulté.
- Étant donné qu'aucun événement n'est programmé, quand je consulte l'agenda, alors un message indiquant qu'aucun événement n'est disponible s'affiche.

**Estimation :** 3 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** /

---

### Ticket A3 – 
Vérifier l'affichage du site sur différents appareils

**User story :**
En tant que référent qualité, je veux tester l'affichage du site sur ordinateur et téléphone afin de garantir une bonne expérience utilisateur.

**Critères d'acceptation :**
- Étant donné que j'ouvre le site sur un téléphone, quand je consulte les pages, alors le contenu s'adapte correctement à la taille de l'écran.
- Étant donné que j'ouvre le site sur un ordinateur, quand je navigue sur le site, alors les éléments s'affichent correctement.
- Étant donné que la page est ouverte sur un smartphone en mode portrait, quand je bascule l'écran en mode paysage, alors la mise en page s'adapte immédiatement sans couper le formulaire en cours.

**Estimation :** 2 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** Maquette de la page d'accueil du site Sentiers.

___

# Lot B - Listes des sentiers, filtres et recherche
### Ticket B1
Consulter la liste des sentiers avec photo, difficulté, durée, dénivelé, secteur (B1)

**User story :**
En tant que randonneur débutant, je voir consulter tous les sentiers avec leur photo afin de choisir un parcours adapté à mon niveau.  
En tant que randonneur, je veux pouvoir filtrer par difficulté, durée, devivelé, secteur les sentiers afin choisir le meilleur sentier pour moi

**Critères d'acceptation :**
- Étant donné qu'il cherche un sentier, quand il consulte la page "sentiers", alors les sentiers s'affichent.
- Étant donné qu'aucun sentier n'est publié, quand la page "sentiers" s'affiche alors un message "Aucun sentier" s'affiche



**Estimation :** 2 points  
**Priorité :** Must  
**Attibué à :**  
**Maquette liée :** /

---

### Ticket B2
Filtrer par difficulté, durée, secteur, et trier (B2)

**User story :**
En tant que randonneur, je veux filtrer les sentier, afin de choisir un parcours adapté à mon niveau.

**Critères d'acceptation :**
- Étant donné que la liste est longue, quand il choisit "difficile", alors les sentiers difficiles s'affichent.
- Étant donné qu'il ajoute le filtre, quand il le retire, alors tous les sentiers s'affichent.
- Étant donné qu'aucun sentier n'est difficile, quand le filtre est appliqué, alors un message "Aucun sentier trouvé" s'affiche.

**Estimation :** 2 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** /

---

### Ticket B3
Rechercher un sentier par nom (B3)

**User story :**
En tant que randonneur, je veux chercher un sentier, afin de choisir un parcours adapté.

**Critères d'acceptation :**
- Étant donné que la liste est longue, quand il tape le nom du sentier ou de l'endroit, alors les sentiers correspondants s'affichent.
- Étant donné qu'il tape le nom du sentier, quand il le retire, alors tous les sentiers s'affichent.
- Étant donné qu'aucun sentier ne correspond à la recherche, quand il recherche le sentier, alors un message "Aucun sentier trouvé" s'affiche.

**Estimation :** 5 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** /

---

### Ticket B4
Savoir si le sentier est ouvert, fermé ou déconseillé (B7)

**User story :**
En tant que randonneur, je veux savoir si le sentier est praticable, afin d'en choisir un qui est disponible.

**Critères d'acceptation :**
- Étant donné qu'il cherche un sentier, quand il consulte la page "sentiers", alors les sentiers s'affichent.
- Étant donné qu'il clique sur un sentier, quand il consulte la page des sentiers, alors le contenu s'affiche.
- Étant donné qu'il manque des informations sur le sentier, quand il consulte la page du sentier, alors un message "Aucune information disponible le moment" s'affiche.

**Estimation :** 0 points  
**Priorité :** Should  
**Attribué à :**  
**Maquette liée :** /

___

# Lot C - Fiche sentier, galerie, carte, météo
### Ticket C1
Voir la fiche détaillée : description, étapes, équipement, accès, galerie (B4)

**User story :**
En tant que randonneur, je veux consulter les informations sur un sentier, afin de choisir un parcours adapté.

**Critères d'acceptation :**
- Étant donné qu'il cherche un sentier, quand il consulte la page "sentiers", alors les sentiers s'affichent.
- Étant donné qu'il clique sur un sentier, quand il consulte la page des sentiers, alors le contenu s'affiche.
- Étant donné qu'il manque des informations sur le sentier, quand il consulte la page du sentier, alors un message "Aucune information disponible le moment" s'affiche.

**Estimation :** 1 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** /

---

### Ticket C2
Voir le point de départ sur une carte (B5)

**User story :**
En tant que randonneur, je veux connaître le point de départ d'un sentier, afin de savoir où commencer

**Critères d'acceptation :**
- Étant donné qu'il consulte la page d'un sentier, quand le point de départ est renseigné, alors le site affiche un point sur la carte  
- Étant donné qu'il consulte la carte, quand il clique sur le point, alors les coordonnées s'affichent

**Estimation :** 2 points  
**Priorité :** Should  
**Attribué à :**  
**Maquette liée :** /

---

### Ticket C3
Voir la météo du jour au point de départ (B6)

**User story :**
En tant que randonneur, je veux connaître la météo au point de départ, afin de savoir comment m'équiper

**Critères d'acceptation :**
- Étant donné qu'il consulte la page d'un sentier, quand le point de départ est renseigné, alors le site affiche un point sur la carte  
- Étant donné qu'il consulte la carte, quand il clique sur le point, alors les coordonnées s'affichent
- Étant donné qu'il consulte la page d'un sentier, quand les informations de la météo sont disponibles alors le site affiche la météo

**Estimation :** 8 points  
**Priorité :** Should  
**Attribué à :**  
**Maquette liée :** /

---


# Lot D - Sorties et inscription, favoris, contact
### Ticket D1
Enregistrer ses sentiers favoris sur son appareil (B8)

**User story :**
En tant que randonneur, je veux ajouter un sentier en favoris, afin de pouvoir le retrouver facilement

**Critères d'acceptation :**
- Étant donné qu'il souhaite mettre un sentier en favoris, quand je clique sur ajouter en favoris, alors il apparaît dans sa liste de favoris.
- Étant donné qu'un sentier est ajouté à la liste de favoris, quand le randonneur n'a aucune connexion, alors il peut ouvrir la liste des favoris et consulter le sentier.    
- Étant donné que il regarde ses favoris, quand aucun sentier n'est ajouté, alors un message "Aucun sentier n'est trouve" s'affiche 

**Estimation :** 20 points  
**Priorité :** Should  
**Attribué à :**  
**Maquette liée :** /

---

### Ticket D2
S'inscrire à une sortie par un formulaire contrôlé (B9)

**User story :**
En tant que visiteur, je veux remplir un formulaire, afin de réserver ma place à une sortie.

**Critères d'acceptation :**
- Étant donné que la sortie accepte encore des participants, quand le visiteur remplit le formulaire, alors son inscription est enregistrée  
- Étant donné qu'un champ obligatoire n'est pas rempli, quand le visiteur valide le formulaire, alors un message indiquant que le formulaire n'a pas été bien rempli s'affiche.

**Estimation :** 5 points  
**Priorité :** Must  
**Attribué à :**   
**Maquette liée :** /

---

### Ticket D3
Lire les actualités et l'agenda (site vitrine) (B10)

**User story :**
En tant que randonneur, je veux consulter l'agenda de l'association afin de connaître les prochaines sorties.

**Critères d'acceptation :**
- Étant donné que des événements sont programmés, quand je consulte l'agenda, alors les événements s'affichent.
- Étant donné que des événements sont programmés, quand je consulte l'agenda, alors les prochaines sorties s'affichent par ordre chronologique à partir de la date du jour avec leur titre, date, lieu de départ et niveau de difficulté.
- Étant donné qu'aucun événement n'est programmé, quand je consulte l'agenda, alors un message indiquant qu'aucun événement n'est disponible s'affiche.

**Estimation :** 3 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** /

---

**User story :**
En tant que randonneur, je veux consulter les actualités de l'association afin de préparer mes sorties.

**Critères d'acceptation :**
- Étant donné que des actualités sont publiées, quand je consulte la page des actualités, alors les actualités s'affichent.
- Étant donné que je clique sur une actualité, quand je consulte son détail, alors son contenu s'affiche.
- Étant donné qu'aucune actualité n'est publiée, quand je consulte la page, alors le message « Aucune actualité pour le moment » s'affiche.

**Estimation :** 3 points  
**attribué à :**  
**Priorité :** Must  
**Maquette liée :** /

---

### Ticket D4
Contacter l'association, adhérer (B11)

**User story :**
En tant que randonneur, je veux contacter l'association afin d'avoir plus d'informations

**Critères d'acceptation :**
- Étant donné que le visiteur souhaite plus d'informations sur l'association, quand le visiteur remplit le formulaire, alors sa demande de contact est enregistrée
- Étant donné qu'un champ obligatoire n'est pas rempli, quand le visiteur valide le formulaire, alors un message indiquant que le formulaire n'a pas été bien rempli s'affiche.

**Estimation :** 0 points  
**Priorité :** Must  
**Attibué à :**   
**Maquette liée :** /

---

**User story :**
En tant que randonneur, je veux m'inscrire dans l'association afin de profiter des sorties proposées par l'association

**Critères d'acceptation :**
- Étant donné que le visiteur est intéressé à s'inscrire dans l'association, quand le visiteur remplit le formulaire, alors son inscription est enregistrée
- Étant donné qu'un champ obligatoire n'est pas rempli, quand le visiteur valide le formulaire, alors un message indiquant que le formulaire n'a pas été bien rempli s'affiche.

**Estimation :** 20 points  
**Priorité :** Must  
**Attibué à :**   
**Maquette liée :** /

---

### Ticket D5
Consulter le site hors connexion pour une fiche déjà ouverte (B12)

**User story :**
En tant que randonneur, je veux pouvoir acceder aux sentiers en hors connexion, afin de pouvoir le consulter, même sans connexion.

**Critères d'acceptation :**
- Étant donné qu'il souhaite telecharger la fiche d'un sentier, quand je clique sur telecharger lea fiche, alors la fiche se telecharge.
- Étant donné qu'un sentier est téléchargé, quand le randonneur n'a aucune connexion, alors il peut ouvrir la fiche du sentier. 


**Estimation :** 1 points  
**Priorité :** Could  
**Attibué à :**  
**Maquette liée :** /

___

# User stories
### - B1
Consulter la liste des sentiers avec photo, difficulté, durée, dénivelé, secteur (B1)

**User story :**
En tant que randonneur débutant, je voir consulter tous les sentiers avec leur photo afin de choisir un parcours adapté à mon niveau.  
En tant que randonneur, je veux pouvoir filtrer par difficulté, durée, devivelé, secteur les sentiers afin choisir le meilleur sentier pour moi

**Critères d'acceptation :**
- Étant donné qu'il cherche un sentier, quand il consulte la page "sentiers", alors les sentiers s'affichent.
- Étant donné qu'aucun sentier n'est publié, quand la page "sentiers" s'affiche alors un message "Aucun sentier" s'affiche



**Estimation :** 2 points  
**Priorité :** Must  
**Attibué à :**  
**Maquette liée :** /

---

### - B2
Filtrer par difficulté, durée, secteur, et trier (B2)

**User story :**
En tant que randonneur, je veux filtrer les sentier, afin de choisir un parcours adapté à mon niveau.

**Critères d'acceptation :**
- Étant donné que la liste est longue, quand il choisit "difficile", alors les sentiers difficiles s'affichent.
- Étant donné qu'il ajoute le filtre, quand il le retire, alors tous les sentiers s'affichent.
- Étant donné qu'aucun sentier n'est difficile, quand le filtre est appliqué, alors un message "Aucun sentier trouvé" s'affiche.

**Estimation :** 2 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** /

---

### - B3
Rechercher un sentier par nom (B3)

**User story :**
En tant que randonneur, je veux chercher un sentier, afin de choisir un parcours adapté.

**Critères d'acceptation :**
- Étant donné que la liste est longue, quand il tape le nom du sentier ou de l'endroit, alors les sentiers correspondants s'affichent.
- Étant donné qu'il tape le nom du sentier, quand il le retire, alors tous les sentiers s'affichent.
- Étant donné qu'aucun sentier ne correspond à la recherche, quand il recherche le sentier, alors un message "Aucun sentier trouvé" s'affiche.

**Estimation :** 5 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** /

---

### - B4
Voir la fiche détaillée : description, étapes, équipement, accès, galerie (B4)

**User story :**
En tant que randonneur, je veux consulter les informations sur un sentier, afin de choisir un parcours adapté.

**Critères d'acceptation :**
- Étant donné qu'il cherche un sentier, quand il consulte la page "sentiers", alors les sentiers s'affichent.
- Étant donné qu'il clique sur un sentier, quand il consulte la page des sentiers, alors le contenu s'affiche.
- Étant donné qu'il manque des informations sur le sentier, quand il consulte la page du sentier, alors un message "Aucune information disponible le moment" s'affiche.

**Estimation :** 1 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** /

---

### - B5
Voir le point de départ sur une carte (B5)

**User story :**
En tant que randonneur, je veux connaître le point de départ d'un sentier, afin de savoir où commencer

**Critères d'acceptation :**
- Étant donné qu'il consulte la page d'un sentier, quand le point de départ est renseigné, alors le site affiche un point sur la carte  
- Étant donné qu'il consulte la carte, quand il clique sur le point, alors les coordonnées s'affichent

**Estimation :** 2 points  
**Priorité :** Should  
**Attribué à :**  
**Maquette liée :** /

---

### - B6
Voir la météo du jour au point de départ (B6)

**User story :**
En tant que randonneur, je veux connaître la météo au point de départ, afin de savoir comment m'équiper

**Critères d'acceptation :**
- Étant donné qu'il consulte la page d'un sentier, quand le point de départ est renseigné, alors le site affiche un point sur la carte  
- Étant donné qu'il consulte la carte, quand il clique sur le point, alors les coordonnées s'affichent
- Étant donné qu'il consulte la page d'un sentier, quand les informations de la météo sont disponibles alors le site affiche la météo

**Estimation :** 8 points  
**Priorité :** Should  
**Attribué à :**  
**Maquette liée :** /

---

### - B7
Savoir si le sentier est ouvert, fermé ou déconseillé (B7)

**User story :**
En tant que randonneur, je veux savoir si le sentier est praticable, afin d'en choisir un qui est disponible.

**Critères d'acceptation :**
- Étant donné qu'il cherche un sentier, quand il consulte la page "sentiers", alors les sentiers s'affichent.
- Étant donné qu'il clique sur un sentier, quand il consulte la page des sentiers, alors le contenu s'affiche.
- Étant donné qu'il manque des informations sur le sentier, quand il consulte la page du sentier, alors un message "Aucune information disponible le moment" s'affiche.

**Estimation :** 0 points  
**Priorité :** Should  
**Attribué à :**  
**Maquette liée :** /

---

### - B8
Enregistrer ses sentiers favoris sur son appareil (B8)

**User story :**
En tant que randonneur, je veux ajouter un sentier en favoris, afin de pouvoir le retrouver facilement

**Critères d'acceptation :**
- Étant donné qu'il souhaite mettre un sentier en favoris, quand je clique sur ajouter en favoris, alors il apparaît dans sa liste de favoris.
- Étant donné qu'un sentier est ajouté à la liste de favoris, quand le randonneur n'a aucune connexion, alors il peut ouvrir la liste des favoris et consulter le sentier.    
- Étant donné que je regarde mes favoris, quand aucun sentier n'est ajouté, alors un message "Aucun sentier n'est trouve" s'affiche 

**Estimation :** 20 points  
**Priorité :** Should  
**Attribué à :**  
**Maquette liée :** /

---

### - B9
S'inscrire à une sortie par un formulaire contrôlé (B9)

**User story :**
En tant que visiteur, je veux remplir un formulaire, afin de m'inscrire à une sortie.

**Critères d'acceptation :**
- Étant donné que la sortie accepte encore des participants, quand le visiteur remplit le formulaire, alors son inscription est enregistrée  
- Étant donné qu'un champ obligatoire n'est pas rempli, quand le visiteur valide le formulaire, alors un message indiquant que le formulaire n'a pas été bien rempli s'affiche.

**Estimation :** 5 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** /

---

### - B10
Lire les actualités et l'agenda (site vitrine)

**User story :**
En tant que randonneur, je veux consulter l'agenda de l'association afin de connaître les prochaines sorties.

**Critères d'acceptation :**
- Étant donné que des événements sont programmés, quand je consulte l'agenda, alors les événements s'affichent.
- Étant donné que des événements sont programmés, quand je consulte l'agenda, alors les prochaines sorties s'affichent par ordre chronologique à partir de la date du jour avec leur titre, date, lieu de départ et niveau de difficulté.
- Étant donné qu'aucun événement n'est programmé, quand je consulte l'agenda, alors un message indiquant qu'aucun événement n'est disponible s'affiche.

**Estimation :** 3 points  
**Priorité :** Must  
**Attribué à :**  
**Maquette liée :** /

---

**User story :**
En tant que randonneur, je veux consulter les actualités de l'association afin de préparer mes sorties.

**Critères d'acceptation :**
- Étant donné que des actualités sont publiées, quand je consulte la page des actualités, alors les actualités s'affichent.
- Étant donné que je clique sur une actualité, quand je consulte son détail, alors son contenu s'affiche.
- Étant donné qu'aucune actualité n'est publiée, quand je consulte la page, alors le message « Aucune actualité pour le moment » s'affiche.

**Estimation :** 3 points  
**Priorité :** Must  
**Maquette liée :** /

---

### - B11
Contacter l'association, adhérer (B11)

**User story :**
En tant que randonneur, je veux contacter l'association afin d'avoir plus d'informations

**Critères d'acceptation :**
- Étant donné que le visiteur souhaite plus d'informations sur l'association, quand le visiteur remplit le formulaire, alors sa demande de contact est enregistrée
- Étant donné qu'un champ obligatoire n'est pas rempli, quand le visiteur valide le formulaire, alors un message indiquant que le formulaire n'a pas été bien rempli s'affiche.

**Estimation :** 0 points  
**Priorité :** Must  
**Attibué à :**   
**Maquette liée :** /

---

**User story :**
En tant que randonneur, je veux m'inscrire dans l'association afin de profiter des sorties proposées par l'association

**Critères d'acceptation :**
- Étant donné que le visiteur est intéressé à s'inscrire dans l'association, quand le visiteur remplit le formulaire, alors son inscription est enregistrée
- Étant donné qu'un champ obligatoire n'est pas rempli, quand le visiteur valide le formulaire, alors un message indiquant que le formulaire n'a pas été bien rempli s'affiche.

**Estimation :** 20 points  
**Priorité :** Must  
**Attibué à :**   
**Maquette liée :** /

---

### - B12 (optionnel)
Consulter le site hors connexion pour une fiche déjà ouverte (B12)

**User story :**
En tant que randonneur, je veux pouvoir acceder aux sentiers en hors connexion, afin de pouvoir le consulter, même sans connexion.

**Critères d'acceptation :**
- Étant donné qu'il souhaite telecharger la fiche d'un sentier, quand je clique sur telecharger lea fiche, alors la fiche se telecharge.
- Étant donné qu'un sentier est téléchargé, quand le randonneur n'a aucune connexion, alors il peut ouvrir la fiche du sentier. 

**Estimation :** 1 points  
**Priorité :** Could  
**Attibué à :**  
**Maquette liée :** /

___