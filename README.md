                       Plateforme de Rendez-vous Médicaux

 **Description des Exigences du Système**

 L'application à concevoir est une plateforme web permettant la mise en relation entre des patients et des professionnels de santé. Le système interagit principalement avec deux types d'utilisateurs : le Patient et le Médecin.

 Du côté du **Médecin**, l'application lui permet de gérer son emploi du temps en définissant ses jours et heures de disponibilité (création de créneaux de consultation). Au quotidien, le médecin se connecte pour consulter son agenda journalier affichant tous ses rendez-vous validés. Le système lui donne également la possibilité d'annuler un rendez-vous de manière exceptionnelle en cas d'urgence, ce qui doit automatiquement prévenir le patient.

 Du côté du **Patient**, l'utilisateur utilise la plateforme pour rechercher un médecin selon sa spécialité (ex: Dentiste, Généraliste) ou sa localisation. Une fois le médecin trouvé, le patient peut consulter ses créneaux horaires disponibles et prendre un rendez-vous. En cas d'empêchement, le patient a la possibilité d'annuler son rendez-vous depuis son espace personnel. Enfin, le patient peut consulter l'historique de toutes ses consultations passées et à venir.

 *Livrables Attendus (UML)*
   **1- Diagramme des Cas d'Utilisation (Use Case)** 
        * À partir du texte ci-dessus, identifier et représenter les acteurs (Patient, Médecin, Système de Notification SMS/Email).
        * Modéliser les cas d'utilisation extraits de la description avec les relations appropriées (include, extend, généralisation).
   
   **2- Diagramme de Classes d'Analyse**     
        * Identifier les entités métiers du domaine 
        * Définir les associations sémantiques entre ces entités, les multiplicités et les rôles, sans se préoccuper des méthodes ou de la typologie technique détaillée.
        
   **3- Diagrammes de Séquence**
        Modéliser le flux temporel des messages pour les 4 scénarios suivants :
        
        *Scénario 1 : "Définir ses disponibilités"*
            *RG1 : Le médecin accède à son interface de gestion d'agenda.*
            *RG2 : Le médecin sélectionne une date et renseigne ses heures de début, de fin, et la durée moyenne d'une consultation.*
            *RG3 : Le système génère automatiquement les créneaux horaires correspondants.*
            *RG4 : Le système enregistre ces créneaux avec le statut "Libre" et confirme l'opération au médecin.*
            
        *Scénario 2 : "Rechercher un médecin"*
            *RG1 : Le patient saisit une spécialité et lance la recherche.*
            *RG2 : Le système interroge la base de données pour trouver les médecins correspondants.*
            *RG3 : Le système affiche une liste de médecins avec leurs informations.*
            *RG4 : Le patient sélectionne un médecin, et le système affiche son agenda avec les créneaux "Libres".*
            
        *Scénario 3 : "Prendre un rendez-vous"*
            *RG1 : Le patient sélectionne un créneau "Libre" dans l'agenda du médecin.*
            *RG2 : Le patient confirme son intention de réserver ce créneau.*
            *RG3 : Le système vérifie que le créneau n'a pas été pris entre-temps.*
            *RG4 : Le système associe le patient au créneau, passe le statut du créneau à "Réservé", et envoie un email de confirmation au patient.*
            
        *Scénario 4 : "Annuler un rendez-vous (par le patient)"*
            *RG1 : Le patient accède à l'historique de ses rendez-vous à venir et sélectionne l'option d'annulation sur l'un d'eux.*
            *RG2 : Le système demande une confirmation au patient.*
            *RG3 : Une fois validé, le système remet le créneau correspondant au statut "Libre".*
            *RG4 : Le système transmet une instruction au Système de Notification pour informer le médecin de l'annulation.*
            
   

