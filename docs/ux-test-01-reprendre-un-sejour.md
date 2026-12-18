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
