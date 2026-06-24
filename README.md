# NeoTravel — Automatisation du cycle commercial

> Atelier MBA1 — Groupe : Anaïs Plantade · Juliette Kclicki · Mathis Micheau · Khalil Khamma

## Présentation

NeoTravel est une PME spécialisée dans le transport de groupe par autocar.
Ce projet automatise le cycle commercial : qualification des leads, calcul de
devis, génération PDF et relances automatiques, le tout piloté par un agent IA.

## Stack technique

| Couche | Outil |
|--------|-------|
| Frontend / Chatbot | Next.js + Vercel AI SDK |
| Base de données | Supabase (PostgreSQL) |
| Automatisation back-office | n8n |
| Moteur de tarification | calculer_devis() — TypeScript |
| Génération PDF + email | n8n + Resend |
| Relances | n8n Schedule Trigger (J+1 / J+3 / J+7) |

## Pages front

| Page | Description |
|------|-------------|
| `/` | Formulaire Quick Start (nom, email, téléphone) |
| `/chat` | Assistant IA — qualification du trajet |
| `/dashboard` | Dashboard direction — KPIs et statistiques |

## Lancer en local

```bash
npm install
cp .env.example .env.local
npm run dev
```

Ouvrir http://localhost:3000

## Variables d'environnement

| Variable | Obligatoire | Description |
|----------|:-----------:|-------------|
| `ANTHROPIC_API_KEY` | ✅ | Clé API Claude |
| `SUPABASE_URL` | ✅ | URL du projet Supabase |
| `SUPABASE_KEY` | ✅ | Clé anon Supabase |
| `N8N_WEBHOOK_URL` | ✅ | Webhook n8n |

## Répartition des rôles

| Membre | Rôle |
|--------|------|
| Juliette Kclicki | Frontend — Next.js, pages et composants |
| Mathis Micheau | Architecture & IA — agent, calculer_devis() |
| Khalil Khamma | Stratégie produit — roadmap, KPIs, database|
| Anaïs Plantade | Analyse métier — diagnostic, processus |