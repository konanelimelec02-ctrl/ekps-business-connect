EKPS BUSINESS CONNECT — Version PWA avec authentification Supabase

FICHIERS
- index.html : interface et connexion Supabase Auth
- manifest.webmanifest : paramètres d'installation PWA Android
- sw.js : cache hors ligne de base

CONFIGURATION SUPABASE DÉJÀ RENSEIGNÉE
- Project URL : https://wqnexjemgfyulfurryjo.supabase.co
- Publishable key : clé publique sb_publishable_…
La clé publishable peut être présente dans le navigateur. Ne jamais intégrer une Secret key ou service_role key.

FONCTIONS ACTUELLES
- Interface marketplace, annuaire, opportunités et publication de démonstration.
- Création de compte, connexion, déconnexion et réinitialisation du mot de passe via Supabase Auth.
- Lecture du rôle depuis public.profiles pour afficher le rôle si les politiques RLS l'autorisent.

LIMITES IMPORTANTES
- Les annonces restent enregistrées dans le navigateur (localStorage) et ne sont PAS encore partagées entre utilisateurs.
- Le compte Super Administrateur doit être créé/confirmé dans Supabase Auth et son profil doit porter le rôle super_admin. Ne jamais laisser un utilisateur choisir lui-même son rôle.
- Les règles RLS, les politiques de chaque table, le schéma exact des tables, les fonctions de gestion des rôles, la modération, les paiements et le stockage documentaire doivent être audités/configurés avant toute mise en production.
- Le formulaire d'inscription dépend des réglages de confirmation e-mail de Supabase.
- Configurer les URL de redirection autorisées dans Supabase Auth pour le domaine de déploiement.

TEST
Publier le dossier complet sur un hébergement HTTPS (Netlify ou GitHub Pages), puis ouvrir le site. Les modules ES et Supabase Auth ne fonctionnent pas correctement en ouvrant le fichier directement via file://.
