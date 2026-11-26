# CrewFlo — Guide Claude Code

## Projet
PWA de gestion de chantiers pour **Habitations PBL** (triplex/multiplex au Québec).  
Propriétaires : Benoit et Pierre. Développeur : Simon (débutant — Claude écrit tout le code).

- **URL production** : https://crewflo-pro.vercel.app
- **Repo GitHub** : https://github.com/SimonPBL/crewflo-app (branche `main`)
- **Supabase project ref** : `sfmdlovlpwelehoughgv`
- **Company ID** : PBL

---

## Stack technique

- **Frontend** : React + TypeScript + Tailwind CSS + Vite
- **Backend** : Supabase (Auth + PostgreSQL + Realtime + Edge Functions)
- **Déploiement** : Vercel (auto-deploy sur push)
- **PWA** : vite-plugin-pwa
- **IA** : Google Gemini (@google/genai)
- **PDF** : jsPDF

---

## Workflow autonome (Claude Cowork)

Depuis mai 2026, Simon utilise **Claude Cowork** (app desktop) qui peut écrire les fichiers et pusher vers GitHub directement. Plus de copier-coller manuel.

### Environnement de travail Claude
- Claude clone le repo dans `/tmp/crewflo-work` (sandbox Linux, full permissions git)
- Le dossier Windows monté (`C:\Users\simon\Desktop\CrewFlow Code\crewflo-pro\crewflo-pro`) ne permet pas les `rm` → git plante si on travaille directement dedans
- Toutes les opérations git (commit, push, branch) se font dans `/tmp/crewflo-work`
- Le user pull les changements sur son Windows pour les voir localement

### Cycle de développement standard

```
1. git checkout main && git pull              ← partir d'un main à jour
2. git checkout -b <type>/<nom-court>         ← nouvelle feature branch
3. [Claude code les modifications]
4. npm run build                              ← VÉRIF OBLIGATOIRE avant push
5. git add <fichiers> && git commit -m "..."
6. git push origin <branche>
7. [Simon teste sur Vercel preview ou local]
8. Simon valide → Claude merge dans main
9. git checkout main && git merge <branche> && git push
10. git branch -d <branche> && git push origin --delete <branche>   ← fermer la branche
```

### Convention nommage des branches
- `feature/<nom>` — nouvelle fonctionnalité (ex: `feature/notifications-horaire`)
- `fix/<nom>` — correction de bug (ex: `fix/conflit-horaire-passe`)
- `refactor/<nom>` — refactorisation (ex: `refactor/syncstore-cleanup`)
- `chore/<nom>` — maintenance, config, deps (ex: `chore/update-deps`)

### Convention messages de commit (conventional commits)
- `feat:` nouvelle fonctionnalité
- `fix:` correction de bug
- `refactor:` refactorisation sans changement de comportement
- `chore:` config, build, deps
- `docs:` documentation seulement
- `style:` formatting (pas de logic change)

Exemple : `feat: notifications fournisseurs sur changement horaire`

### Vérifications obligatoires AVANT chaque push

1. **Build local** : `npm run build` doit passer sans erreur
2. **Code-review mentale** des changements — checker pour chaque chose qu'on a modifié :
   - [ ] Tous les imports nécessaires sont présents (lucide-react, hooks, types, services)
   - [ ] Tout `useEffect` / `useMemo` / `useRef` / `useCallback` est placé **APRÈS** toute variable (`const`, `let`, `useMemo`, autre `useRef`) qu'il référence dans son corps ou ses dependencies. Sinon → ReferenceError (TDZ) au runtime → page blanche.
   - [ ] Pas de hook dans une condition, une boucle, ou après un early return. L'ordre des hooks doit être identique à chaque render.
   - [ ] Pas de stale closure : les `deps` des hooks contiennent TOUTES les variables externes utilisées dans leur corps
   - [ ] Si on renomme un symbole (variable, fonction, type), le renommer **partout** où il est utilisé
   - [ ] Pas de conflit de nom avec un global de l'environnement browser (ex: `Notification` vs notre interface — utiliser `AppNotification`)
   - [ ] Si on ajoute un import depuis `../types` qui est uniquement un type (interface/type), utiliser `import type { ... }` à cause de `isolatedModules: true`
3. **Diff inspection** : relire le diff complet (`git diff`) ligne par ligne avant le push
4. Pas de `console.log` de debug oublié
5. Imports respectent la règle critique (voir section "Chemins d'import")
6. Si modif Supabase : tester avec un compte admin ET un compte supplier

### Pourquoi cette checklist existe

Le 17 juin 2026, un fix calendrier a été pushé directement en prod et a causé une **page blanche** pour tous les utilisateurs pendant ~5 min (jusqu'au revert). Cause : `useEffect` placé avant la déclaration de la variable qu'il référence → ReferenceError au runtime. Le build local a passé parce que TypeScript ne détecte pas les TDZ pour les hooks. Cette checklist (point 2 surtout) doit empêcher ce genre d'erreur.

### Côté Simon (Windows) — pour récupérer les changements

> **RÈGLE (Simon, 2026-10-07) : après CHAQUE push sur GitHub, toujours faire un `git pull` dans son dossier local** `C:\Users\simon\Desktop\CLAUDE COWORK\CrewFlow Code\crewflo-pro\crewflo-pro` (Desktop Commander, `git pull --ff-only origin main`) pour qu'il soit toujours à jour avec GitHub.


Après chaque push de Claude :
```bash
cd ~/Desktop/CrewFlow\ Code/crewflo-pro/crewflo-pro
git pull
```

Si erreurs de lock files (résidus d'anciennes sessions Claude Cowork) :
```bash
find .git -name "*.lock" -delete
git fetch --prune
git pull
```

---

## Branches actives

- `main` — production stable (déploiement auto Vercel)
- Branches feature/fix/refactor/chore créées et supprimées au besoin

---

## Structure des fichiers (chemins réels)

```
crewflo-pro/               ← racine du projet
├── src/                   ← SEULEMENT App.tsx, main.tsx, index.css
│   ├── App.tsx            ← Layout principal, routing, sidebar, auth, rôles
│   ├── main.tsx
│   └── index.css
├── components/            ← TOUS les composants React (PAS dans src/)
│   ├── CalendarView.tsx        ← Calendrier principal (FICHIER PRINCIPAL)
│   ├── ProjectSchedule.tsx     ← Modale cédule de chantier
│   ├── ScheduleTemplate.ts     ← Template des tâches de la cédule
│   ├── SupplierList.tsx        ← Gestion fournisseurs (CRUD + Auth sync)
│   ├── ProjectList.tsx         ← Liste chantiers
│   ├── ProjectFinishingsPanel.tsx
│   ├── FinishingsPDFExport.ts
│   ├── finishingTemplate.ts
│   ├── ConflictAlert.tsx       ← Alerte conflits d'horaire
│   ├── MyTasksView.tsx         ← Vue tâches du fournisseur connecté
│   ├── AIAssistant.tsx
│   ├── AuthScreen.tsx
│   ├── CloudSetup.tsx
│   └── SwipeToConfirmButton.tsx
├── hooks/                 ← Hooks custom (PAS dans src/)
│   └── useSyncStore.ts    ← Synchronisation Supabase (debounce, safety timer)
├── services/              ← Services externes (PAS dans src/)
│   ├── supabase.ts        ← Client Supabase + guardedRefreshSession
│   └── geminiService.ts
├── supabase/
│   └── functions/
│       ├── update-supplier-email/   ← Edge Function sync email Auth
│       └── delete-supplier-auth/    ← Edge Function suppression Auth user
├── types.ts               ← Interfaces TypeScript — À LA RACINE (pas dans src/)
├── index.html
├── index.tsx
├── vite.config.ts
├── tsconfig.json
└── package.json
```

---

## ⚠️ RÈGLE CRITIQUE — Chemins d'import

`components/`, `hooks/`, `services/` et `types.ts` sont à la **racine**, **pas dans `src/`**.  
`src/` contient **uniquement** `App.tsx`, `main.tsx` et `index.css`.

```typescript
// ✅ Correct (depuis components/)
import { Task, Supplier } from '../types';
import { SCHEDULE_TEMPLATE } from './ScheduleTemplate';

// ❌ Faux
import { Task } from './types';
import { Task } from '../../types';
import { Task } from 'src/types';
```

Les commandes git utilisent les bons chemins :
- `components/CalendarView.tsx` ✅ (pas `src/components/CalendarView.tsx`)
- `types.ts` ✅ (pas `src/types.ts`)
- `src/App.tsx` ✅ (celui-là est bien dans `src/`)

---

## Edge Functions Supabase

- `update-supplier-email` — sync email Auth lors modification fournisseur
- `delete-supplier-auth` — supprime Auth user lors suppression fournisseur

**Déploiement :**
```bash
SUPABASE_ACCESS_TOKEN=<token> npx supabase functions deploy <nom> --use-api --project-ref sfmdlovlpwelehoughgv
```

---

## Rôles utilisateurs

- **admin** — accès complet
- **supplier** — vue lecture seule de ses tâches assignées, pas la liste des fournisseurs

### Règle sécurité
- Le rôle est **validé côté serveur uniquement** — ne jamais lire depuis localStorage
- `canEdit = roleChecked && role === 'admin'` — propagé en prop à tous les composants

---

## Conventions importantes

### Couleurs Tailwind
- **JAMAIS** de classes Tailwind générées dynamiquement (ex: `bg-${color}-500`)
- Toujours utiliser `style={{ backgroundColor: '#hex' }}` pour les couleurs runtime
- Les couleurs des fournisseurs sont stockées comme strings Tailwind complètes : `'bg-teal-500 text-white border-teal-600'`

### TypeScript
- Préférer `as Type` sur l'objet entier plutôt que sur un spread partiel
- Les interfaces Task, Supplier, Project sont dans `types.ts` (racine du projet)

### PDF
- Utiliser **jsPDF vectoriel** (pas html2canvas) pour les PDFs de cédule
- Format legal 8.5×14 pouces = 215.9×355.6mm
- Les PDFs de calendrier utilisent encore html2canvas

### Excel
- Pas de freeze panes
- Pas de classes Tailwind dans les scripts Python openpyxl
- Format monétaire : `'#,##0.00\\ "$"'`

### Icône app
- La sidebar et la page login utilisent `/icon-192.png` (pas d'icône lucide Hammer)
- Vérifier après chaque copie d'`App.tsx`

---

## Interfaces TypeScript principales

```typescript
interface Supplier {
  id, name, trade, color, email?, phone?, customInitials?, supabaseUserId?
}

interface Task {
  id, projectId, supplierId, title, description?, notes?,
  start, end, createdAt?,
  taskStatus?: 'pending' | 'confirmed' | 'declined',
  confirmedBySupplier?, adminNote?, supplierNotes?
}

interface Project {
  id, name, address, status: 'planning' | 'active' | 'completed'
}

type ViewMode = 'calendar' | 'suppliers' | 'projects' | 'ai' | 'mytasks'
```

---

## Règles métier importantes

- **Conflit d'horaire** = même fournisseur + chantiers DIFFÉRENTS + dates qui se chevauchent
- Même fournisseur + même chantier = **PAS un conflit**
- **Jamais de conflit** pour les livraisons (notes qui commencent par `📦 Livraison` ou titre qui commence par « Livraison ») ni pour les fournisseurs de fenêtres (« fenêtre » dans le nom ou le métier) ou de livraison (nom qui commence par « Livraison ») : ils ne font que livrer et ont plusieurs équipes (Simon, 2026-11-26). Helpers `isDeliveryTask` / `isNoConflictSupplier` dans `CalendarView.tsx`.
- Conflits passés (avant aujourd'hui) = **ne pas afficher** le rouge ni l'alerte
- Calendrier global = **1 seul badge par fournisseur par jour** (déduplication)
- Calendrier global = **seulement les chantiers existants et non terminés** (`status !== 'completed'`, pas `hiddenFromGlobalCalendar`). La vue d'un chantier montre toujours toutes ses tâches. Les conflits ignorent aussi les chantiers terminés ou supprimés.
- Supprimer un chantier supprime aussi ses tâches (`ProjectList.deleteProject`).

---

- **Notifier la cédule** (bouton avion en papier, admin seulement, visible seulement quand un chantier est sélectionné) : pré-coche courriel + texto des fournisseurs ayant une tâche à venir/en cours (fin ≥ aujourd'hui) dans ce chantier; les autres fournisseurs sont listés décochés. Courriel = `mailto:` en BCC; texto = lien `sms:` (app Messages du cell, texto de groupe envoyé du numéro de l'admin). Pas de Twilio pour l'instant.

- **Décaler une tâche** (`components/ShiftTaskModal.tsx`, admin) : bouton « Déplacer et décaler la cédule » dans la fiche de la tâche, ou automatiquement quand on sauvegarde une tâche dont la date de début a changé et que d'autres tâches du même chantier commencent le même jour ou après sa date d'origine. La fenêtre liste ces tâches : cochées d'avance = tâches intérieures de la cédule + tâches ajoutées à la main (titre absent du template); décochées = catégorie `exterieur` du template (Brique, Revêtement, Balcon bois, Ligne gaz / thermopompe, Gouttière, Nivellement final). Les tâches cochées bougent du même nombre de jours ouvrables (lun–ven hors `CCQ_HOLIDAYS`). Chaque tâche (y compris celle qu'on déplace) garde sa **durée en jours ouvrables** et commence toujours un jour ouvrable : si la date choisie tombe une fin de semaine ou un congé, elle est ramenée au prochain jour ouvrable (`placeTask` dans `lib/ccqHolidays.ts`). L'affichage du calendrier, lui, montre toujours la tâche en continu du début à la fin. Lien tâche ↔ template = titre (insensible à la casse). Après « Appliquer », proposition de notifier les fournisseurs touchés (réutilise la notif cédule avec `notifProjectId`).
- **Jours de fin de semaine / congé travaillés** (`components/OffDayPrompt.tsx`) : partout où une tâche touche un jour non ouvrable (création/modif dans la fiche quand la période change ou que le champ n'existe pas encore, « Enregistrer seulement cette tâche », décalage, génération depuis la cédule), une fenêtre demande quels jours le fournisseur travaille (chaque samedi/dimanche/férié/congé CCQ au choix). Stocké dans `Task.workedOffDays` (AAAA-MM-JJ). Ces jours comptent comme jours de travail dans les durées (`isWorkDay`, `placeTask`). Affichage : `taskShowsOn` cache la tâche les jours non ouvrables non cochés; `workedOffDays === undefined` = ancienne tâche, affichée tous les jours comme avant; une tâche sans aucun jour de travail reste visible.
- **Congés CCQ** : `lib/ccqHolidays.ts` (déplacé de CalendarView) — liste 2026–2027 à METTRE À JOUR CHAQUE ANNÉE, sinon le décalage ne saute que les fins de semaine. Helpers `isBusinessDay`, `addBusinessDays`, `businessDaysBetween`.

## Cédule de chantier (template v2)

Ordre exact des tâches — **ne jamais réorganiser sans instruction explicite** :

**Fondation** : Excavation, Footing, Coffrage fondation, Backfill  
**Structure** : Livraison trust/poutrelle*, Structure, Trust, Bardeaux, Livraison fenêtres*, Mat électrique  
**Mécanique brute** : Plomberie SS, Uréthane roche, Division, Coulée béton, Prise de mesure Intermat, Élévation plomberie, Élévation ventilation, Tuyauterie aspiration centrale, Électricité élévation  
**Isolation** : Uréthane mur, Porte de garage, Cellulose, Tôle système centrale  
**Gypse** : Livraison gypse*, Installation gypse, Joints, Ménage, Peinture  
**Céramique** : Livraison céramique*, Installation céramique  
**Planchers & Escaliers** : Livraison plancher*, Livraison escalier*, Installation escalier, Installation plancher  
**Armoires & Boiseries** : Livraison armoires*, Installation armoire, Livraison boiseries*, Installation boiseries  
**Finitions** : Plomberie finale, Finition électricité, Finition ventilation, Ménage rough, Peinture finale, Ménage final  
**Extérieur** : Brique, Revêtement, Balcon bois, Ligne gaz/thermopompe, Gouttière, Nivellement final  

`*` = Livraison (badge jaune dans le PDF)

---

## Types de fournisseurs (TRADES)

Électricien, Plombier, Ventilation, Charpentier, Peintre, Maçon, Couvreur, Paysagiste, Cuisiniste, Plâtrier, Cimentier, Isolation, Général

---

## Commandes utiles

```bash
# Vérifier les fichiers modifiés
git status

# Commit standard
git add <fichiers> && git commit -m "message" && git push

# Déployer une Edge Function
SUPABASE_ACCESS_TOKEN=<token> npx supabase functions deploy <nom> --use-api --project-ref sfmdlovlpwelehoughgv
```

---

## Journal des sessions

- **2026-10-02** — v2.2.4 (branche `feature/notif-cedule-sms`) : notification de cédule par courriel + texto (lien sms:), pré-sélection des fournisseurs de la cédule du chantier (tâches à venir), bouton caché en vue globale et visible sur mobile, nouveau champ `phone` sur Supplier (création + édition + affichage), fix initiales non enregistrées à la création.
- **2026-10-02** — v2.2.5 : vue « 1 mois » desktop admin = tous les mois cédulés empilés et défilables (même logique `autoMonthsData` que mobile/fournisseur, plage étendue au mois navigué), flèches ◀ ▶ scrollent au mois; nouvelle catégorie fournisseur `Isolation` (icône ThermometerSnowflake). Push maintenant fait depuis le PC Windows de Simon (Desktop Commander, credentials git locaux) directement dans son dossier local.
- **2026-10-07** — v2.2.6 (branche `feature/decalage-taches`) : décalage de tâches. Nouvelle `ShiftTaskModal` (nouvelle date au calendrier natif, liste des tâches suivantes du chantier avec cases à cocher, extérieur décoché, intérieur + manuelles cochées, aperçu ancienne → nouvelle date, jours ouvrables CCQ), interception de `saveTask` quand la date de début change, bouton dans la fiche, notif des fournisseurs touchés. `CCQ_HOLIDAYS` déplacé dans `lib/ccqHolidays.ts`. Spec définie et code poussé depuis le cell de Simon (claude.ai, jeton GitHub temporaire).
- **2026-10-07** — fix v2.2.6 (même branche) : au test, la tâche déplacée perdait des jours (ex. 5–9 oct. déplacée au 12 oct., Action de grâce → 12–16 oct., 4 jours ouvrables). Nouveau `placeTask` : départ ramené au prochain jour ouvrable + durée conservée en jours ouvrables (→ 13–19 oct.). Même logique pour les tâches décalées. Affichage « Nouvelle période » dans la fenêtre.
- **2026-10-07** — v2.2.6 (même branche) : question « le fournisseur travaille-t-il cette fin de semaine? » (`OffDayPrompt`) dans la fiche, le décalage et la génération de cédule; champ `workedOffDays` sur Task; tâches cachées les jours non travaillés (`taskShowsOn` dans les 5 vues : mois, semaine, agenda, jour, mini-calendrier du chantier).
- **2026-10-07** — v2.2.7 (branche `feature/liste-fournisseurs`) : `SupplierList` refaite en liste compacte (une ligne = le nom seulement), recherche sans accents (nom, métier, courriel, tél.), filtres + groupes par métier, la ligne s'ouvre en dessous (infos, Modifier, glisser pour supprimer, édition sur place), formulaire d'ajout caché derrière « Ajouter ».
- **2026-10-07** — v2.2.7 (même branche) : `OffDayPrompt` — interrupteur « Travaille toutes les fins de semaine » qui coche/décoche tous les samedis et dimanches de toutes les tâches de la fenêtre; fériés et congés CCQ restent au choix un par un.
- **2026-10-07** — v2.2.7 (même branche) : pastille couleur devant le nom dans `SupplierList`; fiche de tâche : section Notes remplacée par un lien discret « Note perso » (champ `notes`, admin seulement, caché aux fournisseurs aussi dans l'agenda et la fenêtre du jour), note admin et note fournisseur affichées seulement si elles contiennent déjà du texte (le fournisseur garde sa zone de note); `OffDayPrompt` : pastilles fin de semaine bleues, fériés/congés CCQ orange.
- **2026-10-07** — v2.2.8 (branche `fix/chantiers-termines`) : pastilles grises vides dans le calendrier global = tâches orphelines du chantier « test » supprimé (la suppression de chantier ne supprimait pas ses tâches; la fiche affichait alors le 1er chantier/fournisseur de la liste, 3910 Caron / Armoires LM). Fix : global sans chantiers terminés/supprimés, suppression de chantier → tâches supprimées, listes déroulantes à « Choisir... » si l'id n'existe plus, conflits sans chantiers terminés.
- **2026-10-20** — Supabase `sfmdlovlpwelehoughgv` (CrewFloDB), sans changement de version : préparation du changement Data API de Supabase du 30 oct. 2026 (les nouvelles tables de `public` ne seront plus exposées sans `GRANT` explicite; les tables existantes ne changent pas). Aucune nouvelle table prévue. Fait : `REVOKE ALL` sur toutes les tables `public` pour le rôle `anon` (clé publique), vérifié après coup. Aucune RLS ni aucun code touché, aucun effet sur l'app connectée. Le REVOKE a été fait directement sur la base de prod, pas dans une migration du dépôt : à reporter dans `supabase/migrations` si on veut que le dépôt le garde. D'ici le 30 oct., une nouvelle table reçoit encore les droits par défaut d'`anon` : à retirer, ou à corriger avec le `GRANT` de la migration.
- **2026-11-26** — v2.2.9 (directement sur `main`) : Simon — les fournisseurs de fenêtres (Fenêtres ULTIMA) et toutes les livraisons ne peuvent pas avoir de conflit d'horaire (livraison seulement, plusieurs équipes). La détection des conflits (`CalendarView.tsx`) ignore maintenant les tâches de livraison (étiquette 📦 ou titre « Livraison… », car les « Livraison fenêtres » générées n'avaient pas l'étiquette dans les notes) et les fournisseurs « fenêtre » / « Livraison… ». Seul conflit affiché avant le changement : ULTIMA, « Livraison fenêtres » au Carré de Grand Pré et au Carré M-V le 15 déc. 2026.
