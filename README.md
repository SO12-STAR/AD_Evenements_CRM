# AD_Evenements_CRM
# AD Évènements® — CRM Système de Gestion Intégré

<div align="center">

![AD Évènements](https://img.shields.io/badge/AD%20Év%C3%A8nements%C2%AE-CRM%20v1.0-E91E8C?style=for-the-badge&labelColor=1B2A6B)
![Status](https://img.shields.io/badge/Statut-Prototype%20Validé-success?style=for-the-badge&labelColor=1B2A6B)
![License](https://img.shields.io/badge/Licence-Propriétaire-E91E8C?style=for-the-badge&labelColor=1B2A6B)

**Entretien Ménager Commercial & Résidentiel — Sherbrooke, Québec**

*Un CRM sur mesure pour gérer les interventions, les clients, les préposé(e)s, les paiements et les notifications SMS automatiques.*

</div>

---

## 📋 Table des matières

- [À propos du projet](#-à-propos-du-projet)
- [Fonctionnalités](#-fonctionnalités)
- [Stack technologique](#-stack-technologique)
- [Structure du projet](#-structure-du-projet)
- [Installation](#-installation)
- [Variables d'environnement](#-variables-denvironnement)
- [Base de données](#-base-de-données)
- [Modules du CRM](#-modules-du-crm)
- [API & Intégrations](#-api--intégrations)
- [Design System](#-design-system)
- [Déploiement](#-déploiement)
- [Tests](#-tests)
- [Feuille de route](#-feuille-de-route)
- [Contribuer](#-contribuer)
- [Licence](#-licence)

---

## 🏢 À propos du projet

Le **CRM AD Évènements®** est un système de gestion intégré développé sur mesure pour l'entreprise AD Évènements® de Sherbrooke (Québec), spécialisée en entretien ménager commercial et résidentiel.

### Problèmes résolus

| Avant | Après |
|-------|-------|
| Courriels manuels à chaque intervention | ✅ SMS automatiques à chaque étape |
| Aucun suivi en temps réel | ✅ Timeline de statut en direct |
| Gestion des candidats sur papier | ✅ Liste d'attente avec paiement en ligne |
| Pas de centralisation des données | ✅ CRM tout-en-un |
| Cartes d'identité absentes | ✅ Génération automatique PDF |

---

## ✨ Fonctionnalités

### 📊 Tableau de bord
- Statistiques en temps réel (interventions, préposé(e)s, revenus, liste d'attente)
- Suivi des interventions actives avec timeline à 5 étapes
- Paiements récents

### 🗓️ Interventions
- Création, assignation et suivi complet de chaque service
- Heure d'arrivée, heure de départ, durée du service
- 4 types : Ménage régulier, Grand ménage, Post-construction, Commercial
- Statuts : Assignée → En route → En cours → Terminée
- Envoi SMS automatique à chaque changement de statut

### 🏠 Clients
- Répertoire complet avec historique des interventions
- Préposé(e) habituel(le) par client
- Types : Résidentiel / Commercial

### 👥 Préposé(e)s
- Fiches détaillées avec statut en temps réel
- Notes clients, certifications, zones géographiques
- Vue en cartes avec indicateurs visuels

### ⏳ Liste d'attente (Inscription payante)
- Formulaire d'inscription public avec paiement Stripe
- Deux forfaits : Standard (75 $) et Priorité (150 $)
- Sélection par l'administrateur avec notification automatique
- Frais d'inscription non remboursables

### 🪪 Cartes d'identité
- Génération automatique aux couleurs AD Évènements®
- Photo ou initiales, numéro unique `ADE-AAAA-NNN`
- QR code unique par employé(e)
- Export PDF format carte bancaire (85,6 × 54 mm)

### 💳 Paiements
- Journal complet des transactions (services + inscriptions)
- Intégration Stripe avec webhooks
- Export CSV
- Statuts : Payé / En attente / Remboursé / Annulé

### 📱 Centre SMS
- Modèles automatiques pour chaque statut d'intervention
- Journal de tous les envois
- Envoi manuel depuis n'importe quel module
- Intégration Twilio avec numéro canadien dédié

---

## 🛠 Stack technologique

```
Frontend        →  React.js 18 + Next.js 14 (App Router)
Styles          →  Tailwind CSS + CSS Variables (Design System AD Évènements)
Base de données →  PostgreSQL via Supabase
Authentification→  Supabase Auth / NextAuth.js
SMS             →  Twilio API REST
Paiements       →  Stripe (webhooks + Stripe Elements)
Hébergement     →  Vercel (frontend) + Supabase (BDD)
PDF             →  html2canvas + jsPDF
Courriels       →  Resend
Icônes          →  Lucide React
```

---

## 📁 Structure du projet

```
ad-evenements-crm/
├── app/                          # Next.js App Router
│   ├── (auth)/
│   │   ├── login/                # Page de connexion
│   │   └── layout.tsx
│   ├── (dashboard)/
│   │   ├── layout.tsx            # Layout avec sidebar
│   │   ├── page.tsx              # Tableau de bord
│   │   ├── interventions/        # Module interventions
│   │   ├── clients/              # Module clients
│   │   ├── preposes/             # Module préposé(e)s
│   │   ├── liste-attente/        # Module liste d'attente
│   │   ├── cartes-id/            # Module cartes d'identité
│   │   ├── paiements/            # Module paiements
│   │   └── notifications/        # Centre SMS
│   ├── inscription/              # Formulaire public (sans auth)
│   └── api/
│       ├── interventions/        # CRUD interventions
│       ├── clients/              # CRUD clients
│       ├── preposes/             # CRUD préposé(e)s
│       ├── candidats/            # CRUD candidats
│       ├── paiements/            # Transactions
│       ├── sms/                  # Envoi Twilio
│       │   └── send/
│       └── webhooks/
│           └── stripe/           # Webhook confirmation paiement
│
├── components/
│   ├── ui/                       # Composants réutilisables
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Table.tsx
│   │   ├── Pill.tsx
│   │   ├── Modal.tsx
│   │   ├── Toast.tsx
│   │   └── StatCard.tsx
│   ├── layout/
│   │   ├── Sidebar.tsx           # Navigation latérale
│   │   └── Topbar.tsx            # Barre supérieure
│   ├── interventions/
│   │   ├── InterventionCard.tsx  # Carte avec timeline
│   │   ├── InterventionForm.tsx  # Formulaire création
│   │   └── StatusTimeline.tsx    # Timeline 5 étapes
│   ├── preposes/
│   │   ├── EmployeeCard.tsx      # Carte préposé(e)
│   │   └── IdCard.tsx            # Carte d'identité
│   ├── sms/
│   │   └── SmsModal.tsx          # Modale envoi SMS
│   └── inscription/
│       └── InscriptionForm.tsx   # Formulaire public
│
├── lib/
│   ├── supabase/
│   │   ├── client.ts             # Client Supabase browser
│   │   ├── server.ts             # Client Supabase serveur
│   │   └── types.ts              # Types générés
│   ├── twilio.ts                 # Fonctions SMS
│   ├── stripe.ts                 # Fonctions paiement
│   ├── pdf.ts                    # Génération cartes ID PDF
│   └── utils.ts                  # Fonctions utilitaires
│
├── hooks/
│   ├── useInterventions.ts
│   ├── useClients.ts
│   ├── usePreposes.ts
│   └── useRealtime.ts            # Abonnements Supabase realtime
│
├── types/
│   └── index.ts                  # Types TypeScript globaux
│
├── styles/
│   └── globals.css               # Variables CSS + Tailwind
│
├── supabase/
│   ├── migrations/               # Migrations SQL
│   │   ├── 001_clients.sql
│   │   ├── 002_preposes.sql
│   │   ├── 003_interventions.sql
│   │   ├── 004_candidats.sql
│   │   ├── 005_paiements.sql
│   │   └── 006_sms_log.sql
│   └── seed.sql                  # Données de démonstration
│
├── public/
│   ├── logo-ad-evenements.png    # Logo officiel
│   └── favicon.ico
│
├── .env.local                    # Variables d'environnement (non versionné)
├── .env.example                  # Modèle des variables
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

---

## 🚀 Installation

### Prérequis

- Node.js `>= 18.x`
- npm `>= 9.x` ou yarn `>= 1.22.x`
- Compte [Supabase](https://supabase.com) (gratuit)
- Compte [Twilio](https://twilio.com) (numéro canadien)
- Compte [Stripe](https://stripe.com)

### Étapes

```bash
# 1. Cloner le dépôt
git clone https://github.com/votre-org/ad-evenements-crm.git
cd ad-evenements-crm

# 2. Installer les dépendances
npm install

# 3. Copier le fichier de variables d'environnement
cp .env.example .env.local
# → Remplir toutes les variables (voir section ci-dessous)

# 4. Initialiser la base de données
npx supabase db push
# ou appliquer les migrations manuellement :
# psql -f supabase/migrations/001_clients.sql ...

# 5. Charger les données de démonstration
npx supabase db seed

# 6. Lancer le serveur de développement
npm run dev
```

L'application sera disponible sur `http://localhost:3000`

---

## 🔐 Variables d'environnement

Créez un fichier `.env.local` à la racine du projet :

```env
# ── Supabase ──────────────────────────────────────────
NEXT_PUBLIC_SUPABASE_URL=https://xxxxxxxxxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGci...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGci...          # Jamais exposé côté client

# ── Twilio (SMS) ──────────────────────────────────────
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_PHONE_NUMBER=+18195550100               # Numéro canadien AD Évènements

# ── Stripe (Paiements) ────────────────────────────────
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...               # Secret du webhook Stripe

# ── App ───────────────────────────────────────────────
NEXTAUTH_SECRET=votre_secret_aleatoire_32_caracteres
NEXTAUTH_URL=https://crm.ad-evenements.ca
NEXT_PUBLIC_APP_URL=https://crm.ad-evenements.ca

# ── Resend (Courriels) ────────────────────────────────
RESEND_API_KEY=re_xxxxxxxxxxxx
EMAIL_FROM=noreply@ad-evenements.ca
```

> ⚠️ **Ne jamais committer `.env.local`** — il est déjà inclus dans `.gitignore`

---

## 🗄 Base de données

### Schéma — Tables principales

```sql
-- Clients
CREATE TABLE clients (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  prenom          VARCHAR(100) NOT NULL,
  nom             VARCHAR(100) NOT NULL,
  telephone       VARCHAR(20)  NOT NULL,
  courriel        VARCHAR(255),
  adresse         TEXT         NOT NULL,
  type_client     VARCHAR(20)  NOT NULL CHECK (type_client IN ('residentiel','commercial')),
  statut          VARCHAR(20)  NOT NULL DEFAULT 'actif',
  prepossee_id    UUID REFERENCES preposes(id),
  created_at      TIMESTAMPTZ  DEFAULT NOW()
);

-- Préposé(e)s
CREATE TABLE preposes (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  prenom          VARCHAR(100) NOT NULL,
  nom             VARCHAR(100) NOT NULL,
  telephone       VARCHAR(20)  NOT NULL,
  courriel        VARCHAR(255) NOT NULL,
  titre           VARCHAR(100) NOT NULL,
  zone            VARCHAR(100) NOT NULL,
  experience_ans  INTEGER      DEFAULT 0,
  certifications  TEXT,
  photo_url       VARCHAR(500),
  numero_id_carte VARCHAR(20)  UNIQUE,      -- Format: ADE-AAAA-NNN
  note_moyenne    DECIMAL(3,2) DEFAULT 0,
  statut          VARCHAR(30)  NOT NULL DEFAULT 'disponible',
  date_embauche   DATE         NOT NULL,
  created_at      TIMESTAMPTZ  DEFAULT NOW()
);

-- Interventions
CREATE TABLE interventions (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  client_id           UUID REFERENCES clients(id)  NOT NULL,
  prepossee_id        UUID REFERENCES preposes(id) NOT NULL,
  date_intervention   DATE       NOT NULL,
  heure_arrivee       TIME       NOT NULL,
  heure_depart        TIME,
  duree_minutes       INTEGER    NOT NULL,
  type_service        VARCHAR(30) NOT NULL,
  statut              VARCHAR(20) NOT NULL DEFAULT 'assignee',
  notes               TEXT,
  created_at          TIMESTAMPTZ DEFAULT NOW()
);

-- Candidats (liste d'attente)
CREATE TABLE candidats (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  prenom          VARCHAR(100) NOT NULL,
  nom             VARCHAR(100) NOT NULL,
  telephone       VARCHAR(20)  NOT NULL,
  courriel        VARCHAR(255) NOT NULL,
  zone_preferee   VARCHAR(100) NOT NULL,
  experience      VARCHAR(20)  NOT NULL,
  certifications  TEXT,
  forfait         VARCHAR(20)  NOT NULL DEFAULT 'standard',
  paiement_statut VARCHAR(20)  NOT NULL DEFAULT 'en_attente',
  paiement_date   TIMESTAMPTZ,
  stripe_id       VARCHAR(255),
  priorite        VARCHAR(20)  DEFAULT 'normale',
  selectionne_le  TIMESTAMPTZ,
  created_at      TIMESTAMPTZ  DEFAULT NOW()
);

-- Paiements
CREATE TABLE paiements (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  numero          VARCHAR(20)  UNIQUE NOT NULL,   -- Format: #ADE-NNN
  payeur_nom      VARCHAR(200) NOT NULL,
  type_paiement   VARCHAR(30)  NOT NULL,
  methode         VARCHAR(20)  NOT NULL,
  montant         DECIMAL(10,2) NOT NULL,
  statut          VARCHAR(20)  NOT NULL DEFAULT 'en_attente',
  stripe_id       VARCHAR(255),
  client_id       UUID REFERENCES clients(id),
  candidat_id     UUID REFERENCES candidats(id),
  created_at      TIMESTAMPTZ  DEFAULT NOW()
);

-- Journal SMS
CREATE TABLE sms_log (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  destinataire_nom  VARCHAR(200) NOT NULL,
  telephone         VARCHAR(20)  NOT NULL,
  type_message      VARCHAR(30)  NOT NULL,
  contenu           TEXT         NOT NULL,
  statut            VARCHAR(20)  NOT NULL DEFAULT 'en_attente',
  twilio_sid        VARCHAR(100),
  intervention_id   UUID REFERENCES interventions(id),
  created_at        TIMESTAMPTZ  DEFAULT NOW()
);
```

### Appliquer les migrations

```bash
# Via Supabase CLI
npx supabase db reset        # Reset + migrations + seed
npx supabase db push         # Appliquer les nouvelles migrations

# Vérifier l'état des migrations
npx supabase db status
```

---

## 📦 Modules du CRM

| Route | Module | Auth requise |
|-------|--------|:---:|
| `/` | Tableau de bord | ✅ |
| `/interventions` | Gestion des interventions | ✅ |
| `/clients` | Répertoire clients | ✅ |
| `/preposes` | Équipe préposé(e)s | ✅ |
| `/liste-attente` | Liste d'attente | ✅ |
| `/cartes-id` | Cartes d'identité | ✅ |
| `/paiements` | Transactions | ✅ |
| `/notifications` | Centre SMS | ✅ |
| `/inscription` | Formulaire public | ❌ |

---

## 🔌 API & Intégrations

### Twilio — Envoi SMS

```typescript
// lib/twilio.ts
import twilio from 'twilio';

const client = twilio(
  process.env.TWILIO_ACCOUNT_SID,
  process.env.TWILIO_AUTH_TOKEN
);

export async function sendSms(to: string, body: string) {
  return client.messages.create({
    from: process.env.TWILIO_PHONE_NUMBER,
    to,
    body,
  });
}

// Modèles de messages
export const SMS_TEMPLATES = {
  assignation: (client: string, nom: string, heure: string) =>
    `Bonjour ${client} ! 👋 Votre préposé(e) ${nom} est assigné(e) pour aujourd'hui à ${heure}. — AD Évènements`,
  en_route: (client: string, nom: string) =>
    `Bonjour ${client} ! 🚗 ${nom} est en route. Arrivée estimée dans 15 minutes. — AD Évènements`,
  arrivee: (client: string, nom: string) =>
    `Bonjour ${client} ! ✅ ${nom} est arrivé(e) et commence l'intervention. — AD Évènements`,
  terminee: (client: string, nom: string) =>
    `Bonjour ${client} ! 🌟 Intervention de ${nom} terminée. Merci — AD Évènements ✨`,
};
```

### Stripe — Webhook de confirmation

```typescript
// app/api/webhooks/stripe/route.ts
import Stripe from 'stripe';
import { createClient } from '@/lib/supabase/server';

export async function POST(req: Request) {
  const sig  = req.headers.get('stripe-signature')!;
  const body = await req.text();

  const event = stripe.webhooks.constructEvent(
    body, sig, process.env.STRIPE_WEBHOOK_SECRET!
  );

  if (event.type === 'payment_intent.succeeded') {
    const paymentIntent = event.data.object as Stripe.PaymentIntent;
    const candidatId = paymentIntent.metadata.candidat_id;

    // Confirmer le paiement en base
    const supabase = createClient();
    await supabase
      .from('candidats')
      .update({ paiement_statut: 'confirme', paiement_date: new Date() })
      .eq('id', candidatId);

    // Envoyer SMS de confirmation au candidat
    // ...
  }

  return new Response('OK', { status: 200 });
}
```

### Supabase Realtime — Statuts en direct

```typescript
// hooks/useRealtime.ts
import { useEffect } from 'react';
import { supabase } from '@/lib/supabase/client';

export function useInterventionRealtime(onUpdate: (payload: any) => void) {
  useEffect(() => {
    const channel = supabase
      .channel('interventions-changes')
      .on('postgres_changes', {
        event: 'UPDATE',
        schema: 'public',
        table: 'interventions',
      }, onUpdate)
      .subscribe();

    return () => supabase.removeChannel(channel);
  }, [onUpdate]);
}
```

---

## 🎨 Design System

### Couleurs de marque

```css
/* styles/globals.css */
:root {
  --navy:     #1B2A6B;   /* Couleur principale */
  --navy-2:   #162056;   /* Dégradés */
  --navy-3:   #0F1840;   /* Fonds sombres */
  --magenta:  #E91E8C;   /* Accent / CTA */
  --magenta-2:#C4177A;   /* Hover */
  --magenta-3:#F050A8;   /* Texte accent sur fond sombre */
  --white:    #FFFFFF;
  --fog:      #E8EBF5;   /* Séparateurs */
  --slate:    #5A6490;   /* Textes secondaires */
  --cream:    #F7F8FC;   /* Fond de page */
}
```

### Composants principaux

```tsx
// Bouton Primaire
<button className="bg-[#E91E8C] hover:bg-[#C4177A] text-white
                   px-4 py-2 rounded-lg font-semibold
                   shadow-[0_4px_14px_rgba(233,30,140,0.3)]
                   hover:-translate-y-px transition-all">
  Confirmer
</button>

// Pill de statut
<span className="inline-flex items-center gap-1 text-xs font-bold
                 px-2.5 py-0.5 rounded-full
                 bg-[rgba(233,30,140,0.12)] text-[#C4177A]">
  <span className="w-1.5 h-1.5 rounded-full bg-current" />
  En cours
</span>
```

---

## 🚢 Déploiement

### Vercel (Recommandé)

```bash
# Installer Vercel CLI
npm i -g vercel

# Déployer
vercel --prod

# Configurer les variables d'environnement sur Vercel
vercel env add TWILIO_AUTH_TOKEN
vercel env add STRIPE_SECRET_KEY
# ... etc.
```

### Configuration Stripe Webhook en production

```bash
# Écouter les webhooks en local (développement)
stripe listen --forward-to localhost:3000/api/webhooks/stripe

# En production : ajouter l'URL dans le Dashboard Stripe
# https://dashboard.stripe.com/webhooks
# URL : https://crm.ad-evenements.ca/api/webhooks/stripe
# Événements : payment_intent.succeeded, payment_intent.payment_failed
```

### Checklist avant mise en production

- [ ] Toutes les variables d'environnement configurées sur Vercel
- [ ] Stripe en mode production (clés `pk_live_` et `sk_live_`)
- [ ] Webhook Stripe configuré avec l'URL de production
- [ ] Numéro Twilio canadien actif et vérifié
- [ ] Base de données Supabase en mode production (plan Pro)
- [ ] Domaine personnalisé configuré (`crm.ad-evenements.ca`)
- [ ] Certificat SSL actif (automatique via Vercel)
- [ ] Migrations SQL appliquées sur la base de production
- [ ] Données de démonstration supprimées (ou conservées selon le client)

---

## 🧪 Tests

```bash
# Tests unitaires
npm run test

# Tests en mode watch
npm run test:watch

# Couverture de code
npm run test:coverage

# Tests end-to-end (Playwright)
npm run test:e2e
```

### Cas de tests prioritaires

```
✅ Envoi SMS → réception sur le numéro test Twilio
✅ Paiement test → traitement sandbox Stripe → confirmation en BDD
✅ Changement de statut d'intervention → SMS déclenché automatiquement
✅ Inscription candidat Standard → apparition dans liste d'attente après paiement
✅ Inscription candidat Priorité → positionnement en tête de liste
✅ Génération carte ID → PDF téléchargeable sans erreur
✅ Sécurité → route /dashboard inaccessible sans connexion
```

---

## 🗺 Feuille de route

### v1.0 — MVP (en cours)
- [x] Tableau de bord avec statistiques
- [x] Module Interventions (CRUD + timeline)
- [x] Module Clients
- [x] Module Préposé(e)s + Cartes ID
- [x] Liste d'attente + Inscription payante (Stripe)
- [x] Centre SMS (Twilio)
- [x] Module Paiements

### v1.1 — Améliorations
- [ ] Application mobile PWA pour les préposé(e)s (changement de statut)
- [ ] Portail client web (suivi temps réel via lien SMS)
- [ ] Système d'évaluation client post-intervention
- [ ] Génération automatique de factures PDF

### v2.0 — Fonctionnalités avancées
- [ ] Calendrier / Vue agenda avec glisser-déposer
- [ ] Module RH (congés, disponibilités, horaires)
- [ ] Tableau analytique avancé (graphiques, KPIs)
- [ ] Interventions récurrentes (hebdomadaire, mensuelle)
- [ ] Tracking GPS en temps réel (Google Maps)
- [ ] Interface bilingue (FR / EN)

---

## 🤝 Contribuer

Ce projet est propriétaire. Pour contribuer :

1. Obtenir les droits d'accès auprès d'AD Évènements®
2. Créer une branche depuis `develop` : `git checkout -b feature/nom-de-la-fonctionnalite`
3. Commiter avec des messages clairs en français : `git commit -m "feat: ajout du module de calendrier"`
4. Ouvrir une Pull Request vers `develop`
5. Attendre la revue de code avant le merge

### Conventions de commits

```
feat:     Nouvelle fonctionnalité
fix:      Correction de bug
docs:     Documentation
style:    Mise en forme (sans changement logique)
refactor: Refactorisation
test:     Ajout ou modification de tests
chore:    Maintenance (deps, config, etc.)
```

---

## 📄 Licence

Ce projet est la propriété exclusive d'**AD Évènements®**.
Tous droits réservés © 2026 AD Évènements® — Sherbrooke, Québec.

Toute reproduction, distribution ou utilisation non autorisée est strictement interdite.

---

## 📞 Contact

**AD Évènements® — Entretien Ménager Commercial & Résidentiel**
Sherbrooke, Québec, Canada

---

<div align="center">

Développé avec ❤️ pour **AD Évènements®**

![Navy](https://img.shields.io/badge/-%231B2A6B-1B2A6B?style=flat-square)
![Magenta](https://img.shields.io/badge/-%23E91E8C-E91E8C?style=flat-square)

</div>
