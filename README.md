# Mimi Élégance | Boutique de mode en ligne

Boutique en ligne de sacs et accessoires de mode à Abidjan, avec un espace administrateur. Les clients parcourent les produits, passent commande et peuvent finaliser par WhatsApp ou payer à la livraison. L'administrateur gère les produits, les catégories, les clients, les commandes et les finances.

Démo : https://maison-elegance-pied.vercel.app/

## Technologies

React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Supabase (connexion et base de données), React Query, Zod, React Hook Form, Vitest, Vercel.

## Lancer le projet

Il faut Node.js.

```bash
npm install
```

Créez un fichier `.env` à la racine avec vos propres valeurs Supabase :

```
VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
```

Puis :

```bash
npm run dev      # lancer en local
npm run build    # construire pour la production
npm run lint     # vérifier le code
npm test         # lancer les tests
```

## Origine du projet

Projet démarré avec Lovable (un générateur d'applications par IA), puis modifié avec des agents de programmation. Je suis développeur junior : je relis les changements, je lance le build et je décide de ce qui est gardé.

## Limites connues

- TypeScript n'est pas en mode strict, et il reste quelques `any`.
- La connexion par numéro de téléphone et code PIN à 4 chiffres convient à une démonstration, pas à une mise en production.
- Les règles de sécurité Supabase (RLS) ne sont pas encore documentées dans ce dépôt.
- Vitest est installé, mais le seul test actuel est un exemple vide. Les vrais tests (par exemple pour le calcul des frais de livraison dans `src/lib/shipping.ts`) restent à écrire.
