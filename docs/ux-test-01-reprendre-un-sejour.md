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
