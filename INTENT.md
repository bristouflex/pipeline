# Intention · Pipeline

## Produit
Un mini CRM de prospection pour une seule personne.
Je note mes contacts (nom, email, entreprise, notes), je les fais avancer d'étape en étape, je sais qui relancer aujourd'hui.
Les étapes sont fixes : Nouveau, Contacté, Échange en cours, Gagné, Perdu.
Chaque contact a une date de relance que je saisis. Sont à relancer ceux dont la date est aujourd'hui ou dépassée.

## Architecture
Une architecture en 3 couches : présentation, service, données.
Seule la couche données parle à la base.
Une base légère, facilement migrable vers un service managé.
Les règles métier ont des tests unitaires.

## Contraintes
Next.js, composants shadcn, déploiement sur Vercel.
Base de données : SQLite en local, Turso en production.
Un seul utilisateur.

## Hors périmètre
Pas d'authentification, pas de gestion de droits, pas de multi-utilisateur.

## Critères d'acceptation
- J'ajoute un contact, il apparaît dans la liste, triée par date de relance croissante.
- Après relance du serveur, en local comme en production, mes contacts sont toujours là.
- Passer à une base managée ne modifie que la couche données.
