# Test UX 01 — Reprendre un séjour sur SuperVPA

Version V0.3. Test formatif du parcours mobile, hors conduite.

## Consigne participant

Vous venez de rentrer chez vous après un trajet durant lequel vous avez préparé un week-end à Rome avec le VPA. Vous souhaitez maintenant finaliser votre séjour depuis votre téléphone.

1. Retrouvez votre séjour et identifiez ce qu'il reste à faire.
2. Retrouvez le jour et l'heure de la visite guidée.
3. Imaginez que vous avez réservé cette visite sur un site externe. Mettez votre séjour à jour dans SuperVPA.
4. Retournez à l'accueil et vérifiez ce qu'il vous reste à faire.

Données fictives. Aucun paiement, aucune réservation réelle.

## Préparation expérimentateur

Ouvrir https://lison-balsa.github.io/prism-ux/?reset=1 sur le téléphone. Aucun compte requis. La réinitialisation efface uniquement les statuts de réservation fictifs conservés dans le navigateur pour cette version.

## Critères observables

- Accès au séjour sans assistance.
- Identification des deux actions initiales.
- Restitution du samedi 20 mars à 14 h 30.
- Mise à jour correcte de la visite sans modifier l'hébergement.
- Confirmation du statut restant depuis l'accueil.
- Observer les hésitations, les retours arrière, les erreurs, les demandes d'aide et le chemin réellement emprunté. Demander ensuite si le participant a trouvé le parcours facile et ce qui lui a manqué.

Ne pas indiquer les onglets et boutons avant le test. Aide graduelle si nécessaire : reformuler l'objectif, suggérer de rechercher l'activité du séjour, indiquer l'entrée précise seulement en dernier recours. Noter le niveau d'aide.

## Portée

Les changements d'état sont simulés et conservés localement. Les réservations externes, la synchronisation véhicule-téléphone, les réponses du VPA et les autres missions ne sont pas encore implémentées. Ce test UX ne constitue pas un test de charge cognitive en conduite.

Direction visuelle : [DENSO – Perceptibility](https://ux.system.denso.info/en/principle/perceptibility/), avec surfaces claires, espacements, hiérarchie et accent violet discret. Architecture de navigation conservée.

## Retour formatif et évolution V0.4

Premier essai informel sur téléphone : parcours déclaré réussi sans difficulté, y compris le changement de statut de réservation. Le rendu était jugé trop uniforme. Les onglets Favoris, Budget et À faire, le compteur Activités et la section Le projet n'apportaient pas de valeur apparente à ce parcours.

V0.4 : deux vues Récap et Planning, budget estimé (420 € fictifs pour deux personnes) et budget souhaité (500 € modifiable) dans l'en-tête du séjour. L'écart est explicite et sa couleur distingue un dépassement du respect du budget. Les réservations restent dans le récap. Renforcement du contraste avec le graphite, des accents colorés et des surfaces claires. Conservation des statuts simulés de la version précédente. Aucun calcul de coût réel ni synchronisation externe.

### Retest V0.4

Reprendre le séjour existant sans réinitialisation. Vérifier la lisibilité du récap et l'identification du budget estimé et souhaité. Modifier le budget souhaité à 350 € et observer la compréhension de l'écart, puis le remettre à 500 €. Retrouver la visite dans le planning. Vérifier que le statut de réservation est conservé.

## Retour V0.4 et évolution V0.5

Le changement de budget a fonctionné sur téléphone. Le budget était encore jugé trop encombrant et explicatif. La palette de présentation ne correspondait pas à la référence DENSO. Le planning ne représentait que le samedi et devait être plus proche d'un calendrier.

V0.5 : récap compact avec estimation et objectif cliquables en haut à droite, sans libellé visible supplémentaire. Le panneau de budget explicite les deux montants. Palette argent, blanc et graphite, sans reprendre la palette des présentations. Calendrier avec les trois dates du vendredi 19 au dimanche 21 mars, deux nuits d'hébergement sur une carte couvrant la durée du séjour, moments flexibles par périodes et heure exacte pour la visite guidée. Les jours sans autre activité restent vides. Les réservations sont reliées au récap et les données locales sont conservées. Les montants restent fictifs.

### Retest V0.5

Ouvrir le séjour, retrouver et modifier le budget souhaité en touchant les montants. Ouvrir le planning et retrouver la visite du samedi et les deux nuits d'hébergement. Vérifier les statuts depuis le calendrier. Recueillir le ressenti sur la lisibilité et la direction visuelle.

## Retour V0.5 et évolution V0.6

La lecture des informations du séjour et le calendrier sont jugés plus clairs. Retour visuel : palette trop désaturée sur téléphone et formes trop arrondies. Les notifications noires après validation et remise à faire sont jugées redondantes avec le changement de statut.

V0.6 conserve les interactions et les données locales. L'identité mobile utilise un accent pétrole plus affirmé, un fond clair et des surfaces blanches, des angles courts, une grille de calendrier avec séparateurs fins, des onglets soulignés et des statuts colorés. Les confirmations visuelles temporaires sont supprimées ; les statuts restent visibles directement dans les listes et le calendrier, avec une annonce discrète pour les lecteurs d'écran. Contrastes des principales associations texte/fond vérifiés. Les tests fonctionnels du parcours et de la persistance passent.

## Retour V0.6 et évolution V0.7

Les onglets soulignés et la direction visuelle sont préférés. La tuile principale est jugée trop imposante. La grille du planning occupe trop d'espace vertical du fait de hauteurs minimales fixes ; la couleur devrait se limiter aux événements. Les cadres des réservations paraissent encombrants.

V0.7 conserve l'accent pétrole, le budget compact et les deux onglets. La tuile d'accueil regroupe icône, titre et dates dans une ligne et réduit la hauteur du statut. Le récap présente les réservations en lignes cliquables sans cartes encadrées, avec un séparateur entre les éléments et une icône de statut. Le calendrier conserve les trois dates, les créneaux flexibles et l'heure de la réservation ; les lignes s'ajustent au contenu et la couleur est limitée aux événements. Les statuts, le budget et la persistance ont passé les tests fonctionnels automatisés ; le rendu mobile reste à vérifier par retest.

## Retour V0.7 et évolution V0.8

La direction V0.7 ne présente pas d'objection majeure. Le traitement graphique du prix reste à affiner. Besoin identifié : situer les lieux retenus, prévus ou réservés sur une carte.

V0.8 supprime le cadre interne du budget et conserve l'estimation colorée, l'objectif et l'accès à la modification. Une troisième vue Carte complète Récap et Planning. Elle utilise Leaflet 1.9.4 (https://leafletjs.com/examples-v1/quick-start/) et les tuiles OpenStreetMap avec attribution (https://operations.osmfoundation.org/policies/tiles/), chargées seulement à l'ouverture de cette vue. Trois lieux illustrent le séjour fictif : secteur Trevi indicatif pour l'hébergement, Colisée pour la visite guidée, Piazza Navona pour la balade. Aucun lieu n'est attribué au dîner libre. Les coordonnées des monuments sont indicatives (https://en.wikipedia.org/wiki/Colosseum ; https://en.wikipedia.org/wiki/Piazza_Navona ; https://www.latlong.net/place/trevi-fountain-rome-italy-23398.html). Le site n'effectue aucune réservation réelle ni recherche de lieux. Les pins et les lignes de lieux reflètent les mêmes statuts que Récap et Planning. Les détails de réservation sont accessibles depuis les pins ; en cas d'indisponibilité du fond de carte, la liste reste utilisable.

Les tests automatisés du parcours existant et du cycle de vie de la carte avec Leaflet simulé passent. L'affichage réel des tuiles et le rendu sur iPhone restent à vérifier.

## Retour V0.8 et évolution V0.9

La carte fonctionne sur téléphone. Le fond cartographique est jugé trop chargé et les informations de statut sont redondantes avec le récap. Un besoin d'exploration apparaît : visualiser les suggestions du VPA sur la carte, sélectionner une idée et consulter ses détails.

V0.9 réintègre la carte sous les réservations du récap et conserve seulement les onglets Récap et Planning. La liste de lieux et la légende dupliquées sont supprimées. Le fond de carte privilégié est Positron (OpenFreeMap, données OpenStreetMap), via MapLibre GL JS 5.6.1 ; un fond OpenStreetMap raster atténué avec Leaflet sert de secours. Sources : https://openfreemap.org/quick_start/ ; https://openfreemap.org/tos/ ; https://app.unpkg.com/maplibre-gl@5.6.1/files/README.md. Les deux suggestions de démonstration sont la terrasse du Pincio et le quartier de Trastevere (coordonnées : https://www.turismoroma.it/en/places/pincio-terrace-and-promenade ; https://www.turismoroma.it/en/node/1509). Les durées sont des estimations fictives pour la maquette. La liste de suggestions et les pins numérotés sont reliés : une sélection active le pin violet et déplie le détail. La prévisualisation n'ajoute pas encore le lieu au planning et ne change ni les statuts ni le budget. Les suggestions sont prédéfinies, pas générées par un LLM.

Tests automatisés : maintien du parcours existant, sélection depuis la liste et depuis les pins, persistance des statuts de réservation, invariance du planning à la prévisualisation et fonctionnement de la liste sans carte. Les moteurs de carte sont simulés dans les tests ; le rendu réel de Positron et des pins sur téléphone reste à vérifier.

## Retour V0.9 et évolution V0.10

Le récap avec carte et suggestions est jugé utilisable. Besoin : intégrer une suggestion au planning et pouvoir la positionner librement dans un créneau.

V0.10 ajoute l'action Ajouter dans les détails de la suggestion (liste et popup de carte), ouvre le planning en mode placement et propose le glisser-déposer ou le toucher d'un créneau. Les neuf créneaux (trois jours × trois périodes) sont accessibles, y compris les créneaux occupés ; les activités existantes ne sont pas remplacées. Une suggestion placée devient un événement flexible et un lieu prévu sur la carte, et disparaît de la liste de suggestions. Elle peut être déplacée directement par glisser-déposer ou via son détail, puis retirée du planning. Le choix reste local et réversible, sans réservation réelle ni modification automatique du budget. Les placements sont sauvegardés et réinitialisables avec le scénario.

Tests automatisés : non-régression budget/réservations/carte, placement dans un créneau libre, coexistence avec une réservation à heure fixe, déplacement, annulation, retrait, statut du pin, persistance et réinitialisation. Les événements de glisser-déposer ont été simulés dans les tests ; le comportement tactile réel sur iPhone reste à valider.

## Retour V0.10 et évolution V0.11

Le placement fonctionne sur iPhone. Retours : la numérotation des suggestions doit suivre la liste restante, toutes les activités du planning doivent pouvoir être réorganisées, y compris au sein d'un créneau (par exemple avant une visite à 14 h 30). La zone de placement et les informations dupliquées dans les popups de suggestions encombrent l'écran.

V0.11 utilise un ordre persistant commun pour la balade, la visite, le dîner et les suggestions retenues ; les placements V0.10 sont repris. L'appui long (300 ms sur écran tactile) permet de glisser une activité entre créneaux et avant/après les autres événements. Le mode placement n'affiche qu'une tuile compacte avec le nom et l'annulation, et des boutons + aux positions disponibles. Le déplacement de la visite non réservée préserve son heure de 14 h 30 et est limité aux après-midi ; lorsqu'elle est confirmée, sa date et son heure restent fixes. L'hébergement conserve sa représentation de séjour sur deux nuits. Les libellés de date du récap et de la carte suivent le placement. Les suggestions restantes sont renumérotées ensemble sur la carte et la liste ; leur popup contient seulement le bouton +, les détails restent dans la liste.

Tests locaux : non-régression du parcours, reprise des placements V0.10, numérotation dynamique, popup compacte, insertion avant une réservation, réorganisation et déplacement de toutes les activités ordinaires, contraintes de réservation, persistance et annulation. L'appui long tactile a été simulé ; validation sur iPhone à effectuer.
