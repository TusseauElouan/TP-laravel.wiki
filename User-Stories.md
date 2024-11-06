# Users Stories

Nomenclature:

User Story "Module" "Numéro" : "Nom du US"

## User Story Calendrier 1 : Accéder à la Vue du Calendrier
Valeur métier : 3
En tant qu’utilisateur, je veux pouvoir accéder à la vue du calendrier pour visualiser les absences et présences de l’équipe.
Règle de gestion
L’utilisateur accède au calendrier depuis le menu en haut.
Critères d'acceptation
Un bouton "Calendrier" est disponible sur le menu.
En cliquant sur le bouton "Calendrier", l’utilisateur accède à la vue du calendrier.


## User Story Calendrier  2 : Visualiser les Absences et Présences
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir voir les absences et présences de chaque membre de l’équipe dans le calendrier pour mieux gérer les disponibilités.
Règle de gestion
Les absences et présences sont indiquées visuellement (couleur, icônes).
Chaque journée montre le statut de chaque membre (présent, absent).
Critères d'acceptation
Les jours d’absence apparaissent en rouge et les jours de présence en vert pour chaque membre.
Une icône d'absence ou de présence est visible pour chaque jour dans le calendrier.


## User Story Calendrier 3 : Ajouter un Événement au Calendrier
Valeur métier : 5
En tant qu’utilisateur, je veux pouvoir ajouter un événement (tâche, réunion, visioconférence) au calendrier pour organiser les activités de l’équipe.
Règle de gestion
L’utilisateur peut ajouter un événement en sélectionnant une date et un type d'événement.
Critères d'acceptation
Un bouton "Ajouter un événement" est disponible sur la vue du calendrier.
En cliquant sur "Ajouter un événement", un formulaire de création d'événement s’ouvre.


## User Story Calendrier  4 : Choisir le Type d’Événement
Valeur métier : 3
En tant qu’utilisateur, je veux pouvoir choisir le type d’événement (tâche, réunion, visioconférence) lors de la création pour adapter l’organisation de l’équipe.
Règle de gestion
Le formulaire de création d’événement propose plusieurs types : tâche, réunion, visioconférence.
Critères d'acceptation
Le formulaire de création d’événement affiche un menu déroulant pour sélectionner le type d'événement.
L’utilisateur peut choisir entre "Tâche", "Réunion", et "Visioconférence".


## User Story Calendrier 5 : Définir la Date et l’Heure de l’Événement
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir spécifier la date et l’heure d’un événement pour l’organiser dans le calendrier.
Règle de gestion
Le formulaire de création d’événement inclut des champs pour la date et l’heure.
Critères d'acceptation
Le formulaire affiche un champ "Date" pour sélectionner le jour de l’événement.
Le formulaire affiche un champ "Heure" pour indiquer l'heure de début de l’événement.


## User Story Calendrier 6 : Attribuer des Participants à un Événement
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir attribuer des membres de l’équipe à un événement pour organiser leur participation.
Règle de gestion
Le formulaire de création d’événement permet de sélectionner les participants parmi la liste des membres de l’équipe.
Critères d'acceptation
Le formulaire affiche une liste de membres de l’équipe avec cases à cocher pour sélectionner les participants.
L’utilisateur peut cocher un ou plusieurs membres pour les assigner à l’événement.


## User Story Calendrier  7 : Confirmer l’Ajout de l’Événement
Valeur métier : 3
En tant qu’utilisateur, je veux pouvoir confirmer la création d’un événement afin de l’ajouter au calendrier de manière définitive.
Règle de gestion
Un bouton de confirmation permet de valider la création de l’événement.
Critères d'acceptation
Le formulaire de création d’événement inclut un bouton "Confirmer" pour finaliser l’ajout.
En cliquant sur "Confirmer", l’événement est ajouté au calendrier et apparaît visuellement.


## User Story Calendrier 8 : Recevoir une Notification lors de l’Assignation d’un Événement
Valeur métier : 4
En tant que membre de l’équipe, je veux recevoir une notification lorsqu’un événement m’est assigné pour être informé de mes responsabilités.
Règle de gestion
Les membres assignés à un événement reçoivent une notification après sa création.
Critères d'acceptation
Après confirmation de l’événement, une notification est envoyée aux participants.
La notification indique le type d’événement, la date, l’heure et les détails nécessaires.


## User Story Calendrier 9 : Visualiser les Événements Assignés
Valeur métier : 4
En tant que membre de l’équipe, je veux pouvoir voir les événements auxquels je suis assigné dans le calendrier pour organiser mon emploi du temps.
Règle de gestion
Les événements auxquels un membre est assigné apparaissent dans sa vue du calendrier.
Critères d'acceptation
Les événements auxquels un membre est assigné sont visibles dans son calendrier personnel.
Les événements sont affichés avec le type (tâche, réunion, visioconférence) et les détails associés.


## User Story Calendrier 10 : Vérifier la Disponibilité d’un Membre Avant l’Assignation
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir vérifier la disponibilité des membres de l’équipe avant d’assigner un événement pour éviter les conflits d’emploi du temps.
Règle de gestion
La disponibilité de chaque membre est visible avant l’assignation d’un événement.
Critères d'acceptation
Lors de la création d’un événement, une option "Vérifier la disponibilité" est disponible pour chaque membre.
L’utilisateur peut voir la disponibilité de chaque membre avant de le sélectionner pour l’événement.

## User Story Calendrier  11 : Ouvrir le Formulaire de Création d’Événement
Valeur métier : 3
En tant qu’utilisateur, je veux pouvoir ouvrir le formulaire de création d’événement pour commencer le processus d’ajout d’un nouvel événement au calendrier.
Règle de gestion
Le formulaire de création d’événement s’ouvre dans une fenêtre modale ou un panneau latéral.
Critères d'acceptation
En cliquant sur le bouton "Ajouter un événement", une fenêtre modale ou un panneau latéral s’ouvre avec le formulaire de création d’événement.
Le formulaire contient des champs vides pour les informations nécessaires (type, date, heure, participants).


## User Story Calendrier 12 : Sélectionner un Participant Individuel
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir cocher un membre spécifique de l’équipe comme participant pour assigner précisément qui doit participer à un événement.
Règle de gestion
Chaque membre de l’équipe peut être coché individuellement dans le formulaire d’événement.
Critères d'acceptation
Chaque membre est affiché avec une case à cocher à côté de son nom.
En cochant un membre, celui-ci est ajouté comme participant pour l’événement en cours de création.


## User Story Calendrier 13 : Afficher une Confirmation Visuelle de l'Événement Créé
Valeur métier : 3
En tant qu’utilisateur, je veux voir une confirmation visuelle rapide dans le calendrier pour vérifier que l’événement a bien été créé.
Règle de gestion
Une notification visuelle ou un message temporaire s’affiche pour confirmer la création.
Critères d'acceptation
Un message "Événement créé avec succès" apparaît brièvement après la création d'un événement.
Le message disparaît automatiquement après quelques secondes.


## User Story Calendrier 14 : Voir les Détails de l’Événement dans le Calendrier
Valeur métier : 4
En tant que membre de l’équipe, je veux pouvoir cliquer sur un événement dans le calendrier pour afficher ses détails (type, heure, participants) sans avoir à quitter la vue du calendrier.
Règle de gestion
Un clic sur l’événement affiche ses détails dans une fenêtre ou un panneau.
Critères d'acceptation
En cliquant sur un événement, une fenêtre s'ouvre avec les détails de l’événement.
Les détails incluent le type d’événement, l’heure, et la liste des participants.


## User Story Calendrier 15 : Recevoir une Notification de Rappel d’Événement
Valeur métier : 4
En tant que membre de l’équipe, je veux recevoir une notification de rappel avant l’événement pour ne pas oublier d’y participer.
Règle de gestion
Une notification de rappel est envoyée automatiquement avant l’heure de l’événement.
Critères d'acceptation
Chaque participant reçoit une notification de rappel 15 minutes avant l’heure de début de l’événement.
La notification inclut le type d’événement, l’heure, et le lieu (si pertinent).


## User Story Calendrier 16 : Modifier un Événement Existant
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir modifier un événement déjà créé pour ajuster l’heure, le type ou les participants si nécessaire.
Règle de gestion
Un bouton de modification est disponible pour chaque événement.
Critères d'acceptation
Un bouton "Modifier" est visible sur chaque événement dans le calendrier.
En cliquant sur "Modifier", le formulaire d’événement s'ouvre avec les informations existantes.
L’utilisateur peut ajuster les informations et sauvegarder les modifications.


## User Story Calendrier 17 : Supprimer un Événement
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir supprimer un événement du calendrier pour gérer les modifications d'emploi du temps.
Règle de gestion
Un bouton de suppression est disponible pour chaque événement dans le calendrier.
Critères d'acceptation
Un bouton "Supprimer" est visible dans les détails de chaque événement.
En cliquant sur "Supprimer", une boîte de confirmation s'affiche pour confirmer la suppression.
Une fois confirmé, l’événement est retiré du calendrier.


## User Story Calendrier 18 : Filtrer les Événements par Type
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir filtrer les événements dans le calendrier pour ne voir que les tâches, réunions, ou visioconférences.
Règle de gestion
Le calendrier permet de filtrer l’affichage des événements par type.
Critères d'acceptation
Un bouton "Filtrer" permet de choisir les types d'événements à afficher (tâches, réunions, visioconférences).
En sélectionnant un type, le calendrier affiche uniquement les événements correspondants.


## User Story Calendrier 19 : Afficher un Indicateur de Disponibilité sur le Profil de chaque Membre
Valeur métier : 4
En tant qu’utilisateur, je veux voir l'indicateur de disponibilité pour chaque membre (disponible, en réunion, absent) afin de prendre des décisions éclairées sur les assignations.
Règle de gestion
Chaque membre a un statut de disponibilité visible dans le calendrier.
Critères d'acceptation
Un indicateur de couleur ou une icône est affiché à côté du nom de chaque membre, indiquant s’il est disponible, en réunion ou absent.
L’indicateur se met à jour automatiquement en fonction des événements du calendrier.


## User Story Calendrier 20 : Recevoir une Alerte en cas de Conflit de Planification
Valeur métier : 4
En tant qu’utilisateur, je veux être alerté si j’essaie de planifier un événement pour un membre déjà occupé pour éviter les conflits d’emploi du temps.
Règle de gestion
Le système vérifie les disponibilités des membres lors de la création d'un événement.
Critères d'acceptation
Si un membre est déjà assigné à un autre événement au même moment, une alerte s’affiche.
L’alerte propose de choisir une autre heure ou de retirer le membre du nouvel événement.


## User Story Calendrier 21 : Exporter l’Emploi du Temps Hebdomadaire
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir exporter l’emploi du temps de l’équipe pour une semaine donnée en PDF pour un suivi hors ligne.
Règle de gestion
Le calendrier offre une option d’export hebdomadaire en format PDF.
Critères d'acceptation
Un bouton "Exporter la semaine" est disponible dans le calendrier.
En cliquant, un fichier PDF est généré contenant l'emploi du temps de l'équipe pour la semaine sélectionnée.


## User Story Calendrier 22 : Activer/Désactiver les Notifications pour un Membre
Valeur métier : 3
En tant que membre de l’équipe, je veux pouvoir activer ou désactiver mes notifications de rappel d’événement pour gérer mes préférences de notification.
Règle de gestion
Les membres peuvent ajuster leurs préférences de notification pour les rappels.
Critères d'acceptation
Un bouton "Activer/Désactiver Notifications" est disponible dans les paramètres de chaque membre.
En désactivant, le membre ne reçoit plus de rappels pour ses événements.


## User Story Calendrier 23 : Visualiser les Emplois du Temps de l’Équipe
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir visualiser les emplois du temps des membres de mon équipe afin de connaître leurs disponibilités sans pouvoir apporter de modifications.
Règle de gestion
L’utilisateur peut accéder au calendrier, mais en mode lecture seule pour les événements des autres membres.
Critères d'acceptation
En accédant au calendrier, l’utilisateur peut voir les disponibilités (absences et présences) des membres de son équipe.
Les événements des autres membres apparaissent en lecture seule, sans possibilité de modification.


## User Story Calendrier 24 : Visualiser Mes Propres Événements dans le Calendrier
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir voir mes propres événements dans le calendrier pour gérer mon emploi du temps.
Règle de gestion
L’utilisateur peut voir tous les événements auxquels il est assigné dans le calendrier.
Critères d'acceptation
Le calendrier affiche les événements assignés à l’utilisateur avec des détails tels que le type d’événement, la date et l’heure.
Les événements de l’utilisateur sont différenciés visuellement des événements des autres membres.


## User Story Calendrier 25 : Modifier Uniquement Mes Événements
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir modifier uniquement mes propres événements dans le calendrier afin de gérer mes disponibilités.
Règle de gestion
L’utilisateur peut modifier les événements auxquels il est assigné, mais ne peut pas modifier les événements des autres membres.
Critères d'acceptation
En cliquant sur l’un de mes événements, une option "Modifier" est disponible pour ajuster les détails.
Les événements des autres membres sont en lecture seule sans option de modification.


## User Story Calendrier 26 : Filtrer pour Afficher Uniquement Mes Événements
Valeur métier : 4
En tant qu’utilisateur, je veux pouvoir filtrer le calendrier pour n'afficher que mes propres événements afin de simplifier la lecture de mon emploi du temps.
Règle de gestion
Un bouton de filtrage permet de masquer les événements des autres membres.
Critères d'acceptation
Un bouton "Afficher uniquement mes événements" est disponible dans le calendrier.
En activant ce filtre, seuls les événements auxquels l’utilisateur est assigné restent visibles dans le calendrier.


## User Story Calendrier 27 : Recevoir une Notification pour Mes Événements Uniquement
Valeur métier : 4
En tant qu’utilisateur, je veux recevoir une notification de rappel uniquement pour mes propres événements afin de rester informé sans être distrait par les événements des autres.
Règle de gestion
Les notifications de rappel ne concernent que les événements auxquels l’utilisateur est personnellement assigné.
Critères d'acceptation
Avant chaque événement de l’utilisateur, une notification de rappel est envoyée.
Aucune notification n’est envoyée pour les événements auxquels l’utilisateur n’est pas assigné.


## User Story Compteurs 28 : Consulter le solde actuel de congés
Valeur métier : 3 points

En tant que salarié,
je veux consulter mon solde actuel de congés,
afin de savoir combien de jours de congé il me reste.
Règles de gestion
Le solde de congés affiché correspond aux jours de congés disponibles pour l’année en cours, en tenant compte des congés déjà pris et validés.
Le calcul du solde se met à jour automatiquement après chaque validation de demande de congé.
Le solde est affiché en jours.
Navigation
Le salarié se connecte à son espace personnel et arrive sur la page d’accueil.
Il appuie sur le bouton « Tableau de bord » dans le menu latéral.
Dans le tableau de bord, une section « Solde de congés actuel » affiche le solde de congés restant en jours, par exemple « 12 jours restants ».
Tests d’acceptation
État initial : Le salarié se connecte à son espace personnel.
Action : Le salarié consulte la section « Solde de congés actuel ».
Résultat attendu : La section affiche le solde de congés en jours restants, par exemple « 12 jours restants ».
Mise à jour : Si une demande de congé est validée, le solde se met automatiquement à jour pour refléter la nouvelle valeur.

## User Story Compteurs 29 : Consulter le solde de congés à venir
Valeur métier : 3 points

En tant que salarié,
je veux consulter mon solde de congés à venir,
afin de connaître mon solde futur et planifier mes absences.
Règles de gestion
Le solde à venir est calculé en fonction des jours de congé restants jusqu'à la fin de l’année.
Les demandes de congés en attente ou déjà planifiées pour l’année en cours sont incluses dans le calcul du solde à venir.
Le solde est affiché en jours.
Navigation
Depuis la page d’accueil, le salarié appuie sur « Tableau de bord » dans le menu.
Dans le tableau de bord, une section « Solde de congés à venir » indique le nombre de jours de congés qui seront disponibles à la fin de l’année, prenant en compte les congés planifiés et en attente.
Tests d’acceptation
État initial : Le salarié ouvre son tableau de bord.
Action : Le salarié consulte la section « Solde de congés à venir ».
Résultat attendu : La section affiche le nombre de jours de congé disponibles à la fin de l’année.

## User Story Compteurs 30 : Afficher le compteur de congés en temps réel
Valeur métier : 5 points

En tant que salarié,
je veux voir un compteur en temps réel de mes congés restants et à venir,
afin de suivre facilement l’évolution de mon solde de congés.
Règles de gestion
Le compteur de congés se met à jour immédiatement après validation d’une demande de congé.
Il doit indiquer à la fois le solde actuel et le solde prévu à venir.
Le compteur est affiché de manière visible sur le tableau de bord.
Navigation
Depuis l’espace personnel, le salarié appuie sur « Tableau de bord ».
Le tableau de bord affiche le compteur en temps réel avec les jours restants actuels et prévisionnels.
Tests d’acceptation
État initial : Le salarié est sur la page d’accueil de son espace personnel.
Action : Le salarié consulte le compteur de congés en temps réel.
Résultat attendu : Le compteur affiche les jours de congés disponibles et le solde prévisionnel.
Validation : Lorsqu’un congé est validé, le compteur actualise automatiquement les jours restants.

## User Story Compteurs 31 : Consulter le solde de congés après validation d’une demande
Valeur métier : 4 points

En tant que salarié,
je veux vérifier mon solde de congés une fois un congé validé,
afin de m’assurer que mon solde est correctement mis à jour.
Règles de gestion
Lorsqu’une demande de congé est validée, le solde de congés est ajusté automatiquement.
Le solde après validation doit être actualisé sans intervention manuelle.
Une notification confirme la mise à jour.
Navigation
Le salarié reçoit une notification de validation de congé.
En accédant à son tableau de bord, le solde de congés mis à jour est affiché dans la section « Solde de congés actuel ».
Tests d’acceptation
État initial : Le salarié a une demande de congé en attente de validation.
Action : L’utilisateur valide la demande.
Résultat attendu : Le solde de congés est mis à jour et s’affiche dans le tableau de bord du salarié.
Notification : Le salarié reçoit un message confirmant la mise à jour.


















User Story Compteurs 32 : Recevoir une notification de mise à jour du solde
Valeur métier : 3 points

En tant que salarié,
je veux être notifié de chaque mise à jour de mon solde de congés,
afin de suivre les changements sans consulter constamment l’application.
Règles de gestion
Une notification est envoyée à chaque mise à jour de solde, avec le nouveau solde et la raison (par exemple, « Congé validé »).
Les notifications sont visibles dans une section « Notifications » et peuvent être consultées ultérieurement.
Navigation
Depuis le tableau de bord, le salarié accède à « Notifications ».
La section affiche toutes les notifications de mises à jour de congés avec un message explicatif.
Tests d’acceptation
État initial : Le salarié a des congés en attente de validation.
Action : Un congé est validé ou le solde de congés est modifié.
Résultat attendu : Le salarié reçoit une notification de mise à jour.
Confirmation : En consultant la section « Notifications », le salarié voit le message indiquant la raison du changement.











User Story Compteurs 33 : Afficher le solde de congés dans l’historique des demandes
Valeur métier : 4 points

En tant que salarié,
je veux voir mon solde de congés au moment de chaque demande passée,
afin de comprendre l’impact de chaque congé sur mon solde au fil du temps.
Règles de gestion
Chaque demande passée affiche le solde restant au moment de la demande.
L’historique reste inchangé même après des modifications ultérieures du solde.
Navigation
Depuis le tableau de bord, le salarié accède à « Historique des demandes ».
Chaque demande affiche le solde de congés au moment de sa validation ou de son refus.
Tests d’acceptation
État initial : Le salarié accède à l’« Historique des demandes ».
Action : Le salarié consulte chaque demande.
Résultat attendu : Chaque demande affiche le solde au moment de la décision.

















User Story Compteurs 34 : Calculer le solde de congés par période (mensuel, annuel)
Valeur métier : 4 points

En tant que salarié,
je veux voir mon solde de congés réparti par périodes (mensuel, annuel),
afin de mieux planifier mes congés en fonction de mes objectifs annuels ou mensuels.
Règles de gestion
Le solde est calculé pour chaque période (année, mois, etc.) avec des soldes distincts.
Les soldes passés ne peuvent pas être modifiés.
Navigation
Dans le tableau de bord, une section « Solde par période » affiche les soldes mensuels et annuels.
Tests d’acceptation
État initial : Le salarié accède à son tableau de bord.
Action : Le salarié consulte les soldes par période.
Résultat attendu : Chaque période indique les jours pris et restants.













User Story Compteurs 35 : Voir un avertissement en cas de solde insuffisant
Valeur métier : 5 points

En tant que salarié,
je veux recevoir un avertissement si mon solde de congés est insuffisant pour une demande,
afin d’éviter de soumettre des demandes de congé irréalisables.
Règles de gestion
Un avertissement apparaît lorsqu’une demande dépasse le solde disponible.
Le salarié ne peut pas soumettre la demande si le solde est insuffisant.
Navigation
Dans la page de demande de congé, le salarié entre un nombre de jours.
Si le nombre est supérieur au solde disponible, un message d’erreur apparaît et le bouton de soumission est désactivé.
Tests d’acceptation
État initial : Le salarié est sur la page de demande de congé.
Action : Le salarié entre un nombre de jours supérieur à son solde.
Résultat attendu : Un avertissement indique le solde insuffisant.



















User Story Compteurs 36 : Consulter l’aperçu du solde après une demande en attente
Valeur métier : 3 points

En tant que salarié,
je veux voir comment mon solde serait modifié si une demande en attente est validée,
afin d’anticiper mon solde futur.
Règles de gestion
Un aperçu du solde futur est affiché si toutes les demandes en attente sont validées.
Le solde est mis à jour en fonction des demandes validées.
Navigation
Dans la page de demande de congé, un aperçu affiche le solde futur si la demande est validée.
Tests d’acceptation
État initial : Le salarié a une demande en attente.
Action : Le salarié consulte l’aperçu du solde.
Résultat attendu : L’aperçu affiche le solde futur.













User Story Compteurs 37 : Consulter le solde de congés sur plusieurs années
Valeur métier : 4 points

En tant que salarié,
je veux pouvoir consulter mon solde de congés pour les années précédentes et futures,
afin d’avoir une vision d’ensemble de mes congés accumulés et prévus.
Règles de gestion
Le solde de congés pour chaque année est conservé et ne peut pas être modifié une fois l’année terminée.
Les soldes des années passées sont disponibles en lecture seule, tandis que les soldes des années futures sont affichés en fonction des prévisions de congés accumulés.
Navigation
Dans le tableau de bord, le salarié sélectionne la section « Historique des soldes annuels ».
Une liste déroulante ou un calendrier permet de choisir une année précise pour consulter le solde de congés associé.
Pour les années futures, une estimation du solde de congés est affichée, indiquant les jours prévus selon les paramètres définis par l’entreprise.
Tests d’acceptation
État initial : Le salarié accède à son tableau de bord et à la section « Historique des soldes annuels ».
Action : Le salarié sélectionne une année pour consulter le solde.
Résultat attendu : Le solde de congés de l’année sélectionnée est affiché avec une note pour les estimations futures. Pour les années passées, le solde est en lecture seule, tandis que les années futures montrent les projections de jours accumulés.




