# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Statut

Projet de départ : aucune fonctionnalité n'est implémentée (page d'accueil vide, aucun test, aucune base). `INTENT.md` est la source de vérité du produit et de l'architecture visée ; le lire avant tout développement.

## Workflow

- Travailler uniquement sur la branche `dev`. `main` ne reçoit rien directement.
- Repo GitHub public : ne jamais commiter de secret. Les variables (ex. accès Turso) vont dans `.env.local` (ignoré) et dans les variables d'environnement Vercel.

## Commandes

Gestionnaire de paquets : pnpm (Node >= 22).

- `pnpm dev` : serveur de développement
- `pnpm build` : build de production (inclut la vérification TypeScript)
- `pnpm lint` : ESLint
- `pnpm test` : Vitest, une seule passe ; passe même sans fichier de test
- Un seul fichier : `pnpm vitest run chemin/fichier.test.ts` ; un seul test : ajouter `-t "nom du test"`

## Architecture visée (INTENT.md)

Trois couches : présentation, service, données. Seule la couche données accède à la base ; passer de SQLite (local) à Turso (production, car le disque de Vercel est éphémère) ne doit modifier que cette couche. Les règles métier (étapes fixes Nouveau → Contacté → Échange en cours → Gagné/Perdu, contacts à relancer selon la date de relance saisie) sont testées unitairement. Un seul utilisateur, pas d'authentification.

## Points de configuration non évidents

- Next.js 16 / React 19 : cette version diffère de ce que connaissent les modèles. `AGENTS.md` demande de lire la documentation dans `node_modules/next/dist/docs/` avant d'écrire du code.
- shadcn (`components.json`, style `base-nova`, basé sur `@base-ui/react`) : composants dans `components/ui`, alias `@/components`, `@/lib/utils`. `cn` est défini localement dans `lib/utils.ts` avec `clsx` et `tailwind-merge` ; ne pas utiliser le paquet npm `cn`.
- `shadcn` et `tw-animate-css` sont en `devDependencies` en version exacte : ils ne servent qu'au build (importés par `app/globals.css`).
- Vitest (`vitest.config.ts`) : environnement `node`, ne collecte que `**/*.test.ts`, alias `@/` résolu via `vite-tsconfig-paths`.
- pnpm 10 bloque les scripts de build des dépendances ; un client SQLite natif futur demandera de l'ajouter à `onlyBuiltDependencies` dans `pnpm-workspace.yaml`.
